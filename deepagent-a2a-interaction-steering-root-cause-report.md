# DeepAgent A2A 中断恢复错误 Steering 注入根因分析报告

## 结论

在 `agent-runtime-java/service/agent-service-demo/example/a2a` 的 Agent A -> Agent B -> Agent C 用例中，Langfuse 捕获到 Agent C 第二轮恢复后传给 LLM 的第 4 条消息：

```text
role: "user"
content: "[STEERING] com.openjiuwen.core.session.interaction.InteractionOutput@362f3460"
```

根因在 `agent-core-java` 的 DeepAgent task loop 交互事件处理逻辑，不在 runtime 侧。具体错误代码位置是：

- `src/main/java/com/openjiuwen/harness/task_loop/TaskLoopEventHandler.java`
  - `handleTaskInteraction(...)` 第 137-140 行：把 task interaction 中抽取出的 `message` 放入 steering 队列。
  - `extractFirstText(...)` 第 353-361 行：当 JSON frame 中没有 `message` 字段，但有 `payload` 字段时，直接 `String.valueOf(payload)`。
- `src/main/java/com/openjiuwen/core/singleagent/agents/ReActAgent.java`
  - `injectPendingSteering(...)` 第 769-775 行：把 steering 队列内容追加为 `UserMessage("[STEERING] ...")`，进入下一次模型调用上下文。

当 `payload` 是 `InteractionOutput` 对象时，`InteractionOutput` 没有覆盖 `toString()`，所以 `String.valueOf(payload)` 得到 Java 默认对象地址字符串，例如：

```text
com.openjiuwen.core.session.interaction.InteractionOutput@362f3460
```

随后该字符串被注入为 `[STEERING] ...` user message，形成 Langfuse 中的错误第 4 条输入。

## 现象与关键事实

Langfuse 中第 3 条消息是正确的：

```text
role: "tool"
content: "Agent C received confirmation: ok, confirmed; food recommendation: ..."
tool_call_id: "call_jZb5N2jI2sakyehTBMzx5c7L"
```

这说明 Agent C 的工具中断恢复本身已经成功，`food_recommend` 的恢复输入 `"ok, confirmed"` 已正确变成 tool result。

错误只发生在恢复后的下一次模型调用前，额外追加了一条 user message：

```text
[STEERING] com.openjiuwen.core.session.interaction.InteractionOutput@362f3460
```

这条消息不是用户输入，也不是工具结果，而是 DeepAgent task loop 的 steering 队列被错误填充后，由 ReActAgent 注入上下文。

## 触发条件

Agent C 的 demo 工厂明确开启了 DeepAgent task loop：

```java
DeepAgentConfig config = DeepAgentConfig.builder()
        ...
        .enableTaskLoop(true)
        ...
        .build();
```

位置：

- `agent-runtime-java/service/agent-service-demo/example/support/src/main/java/com/openjiuwen/service/demo/example/support/ExampleDeepAgentFactory.java`
  - 第 40-43 行

Agent C 使用 `FoodRecommendInterruptRail`：

- 首轮调用 `food_recommend` 时抛出 interrupt。
- 第二轮恢复时返回 synthetic tool result。

位置：

- `agent-runtime-java/service/agent-service-demo/example/a2a/src/main/java/com/openjiuwen/service/demo/example/a2a/FoodRecommendInterruptRail.java`
  - 第 46-53 行

该 rail 恢复逻辑正确：

```java
if (resumeInput != null) {
    return reject("Agent C received confirmation: " + resumeInput + "; food recommendation: "
            + recommendation(extractRequest(toolCall)));
}
```

这也解释了为什么 Langfuse 第 3 条 tool message 是正确的。

## 数据流追踪

### 1. ReActAgent 生成 interrupt 输出

Agent C 内层 ReActAgent 工具中断时，`commitInterrupt(...)` 会把中断状态包装成 `OutputSchema("__interaction__", ..., InteractionOutput)`：

位置：

- `src/main/java/com/openjiuwen/core/singleagent/agents/ReActAgent.java`
  - 第 857-887 行

关键代码：

```java
stateOutputs.add(new OutputSchema(
        Constant.INTERACTION,
        index,
        new InteractionOutput(interruptId, payload)
));
```

这里的 `payload` 是 `InteractionOutput`，属于正常中断事件载荷。

### 2. DeepAgent task loop 把内层 interrupt 转成 TASK_INTERACTION

DeepAgent task loop 的执行器会把内层 `__interaction__` stream chunk 转为 controller 的 `TASK_INTERACTION` chunk：

位置：

- `src/main/java/com/openjiuwen/harness/task_loop/CoreTaskLoopEventExecutor.java`
  - 第 253-264 行

关键代码：

```java
new DataFrame.JsonDataFrame(
        Map.of(
                "type", outputSchema.getType(),
                "payload", outputSchema.getPayload()))
```

此时 JSON frame 中有：

```text
type = "__interaction__"
payload = InteractionOutput(...)
```

但没有 `message` 字段。

### 3. TaskScheduler 发布 TaskInteractionEvent

`TaskScheduler` 收到 `TASK_INTERACTION` chunk 后，会构造并发布 `TaskInteractionEvent`：

位置：

- `src/main/java/com/openjiuwen/core/controller/modules/TaskScheduler.java`
  - 第 245-249 行
  - 第 315-357 行

关键代码：

```java
TaskInteractionEvent interactionEvent = new TaskInteractionEvent(payloadData, task);
interactionEvent.setMetadata(payloadMetadata);
eventQueue.publishEvent(card.getId(), session, event);
```

### 4. TaskLoopEventHandler 错误提取 interaction 文本并入队 steering

`TaskLoopEventHandler.handleTaskInteraction(...)` 对所有 task interaction 都执行：

位置：

- `src/main/java/com/openjiuwen/harness/task_loop/TaskLoopEventHandler.java`
  - 第 134-164 行

关键代码：

```java
String message = extractFirstText(event.getInteraction());
...
if (!message.isBlank()) {
  controller.enqueueSteering(sessionId, message);
}
```

而 `extractFirstText(...)` 对 JSON frame 的处理是：

位置：

- `src/main/java/com/openjiuwen/harness/task_loop/TaskLoopEventHandler.java`
  - 第 345-365 行

关键代码：

```java
Object message = jsonDataFrame.data().get("message");
if (message != null) {
  return String.valueOf(message);
}
Object payload = jsonDataFrame.data().get("payload");
if (payload != null) {
  return String.valueOf(payload);
}
```

这里的问题是：`payload` 是结构化 `InteractionOutput`，不是可注入给模型的用户 steering 文本。直接 `String.valueOf(payload)` 会变成 Java 对象地址字符串。

### 5. ReActAgent 将错误 steering 注入下一次 LLM 输入

恢复后，ReActAgent 每轮模型调用前都会 drain steering 队列并追加为 user message：

位置：

- `src/main/java/com/openjiuwen/core/singleagent/agents/ReActAgent.java`
  - 第 769-775 行

关键代码：

```java
List<String> steering = ctx.drainSteering();
if (steering.isEmpty()) {
    return;
}
context.addMessages(new UserMessage("[STEERING] " + String.join("\n", steering)));
```

因此错误的 `InteractionOutput@...` 被最终注入到 LLM 输入中，形成 Langfuse 第 4 条消息。

## 为什么 runtime 侧不像根因

runtime 的 `JiuwenCoreAgentHandler` 对 `OutputSchema("__interaction__")` 的处理是结构化提取：

位置：

- `agent-runtime-java/service/agent-service-adapters/agent-service-adapters-agentcore/src/main/java/com/openjiuwen/service/adapters/agentcore/agentfw/JiuwenCoreAgentHandler.java`
  - 第 314-381 行

它在 `toInterruptData(...)` 中保留 `payload`，并且当 payload 是 `InteractionOutput` 时提取 `message/context/toolCallId/toolName` 等结构化字段。该代码不会生成 `[STEERING] ...`，也没有把 `InteractionOutput` 拼成 user message 的逻辑。

`[STEERING]` 字符串只在 `agent-core-java` 的 `ReActAgent.injectPendingSteering(...)` 中生成，因此错误源头应在 core 的 DeepAgent/task loop steering 链路。

## 根因归纳

根因不是工具恢复失败，而是 DeepAgent task loop 把“中断交互事件”误当作“下一轮 steering 指令”处理。

更具体地说：

1. `CoreTaskLoopEventExecutor` 把内层 ReActAgent 的 `__interaction__` chunk 包成 `TaskInteractionEvent`，payload 是 `InteractionOutput`。
2. `TaskLoopEventHandler.handleTaskInteraction(...)` 无条件从 interaction 中抽文本，并把非空文本加入 steering 队列。
3. `extractFirstText(...)` 对 JSON `payload` 使用 `String.valueOf(payload)`，没有识别 `InteractionOutput`。
4. `ReActAgent.injectPendingSteering(...)` 将队列内容作为 `[STEERING] ...` user message 注入模型上下文。

这条链路直接解释了 Langfuse 第 4 条的完整形态：

```text
UserMessage("[STEERING] " + String.valueOf(InteractionOutput))
```

## 影响范围

该问题主要影响开启 `DeepAgentConfig.enableTaskLoop(true)` 的 DeepAgent，尤其是内层 ReActAgent 产生 `__interaction__` / `InteractionOutput` 的中断恢复链路。

潜在影响包括：

- A2A 场景中下游 DeepAgent 中断恢复后，模型收到无意义 steering。
- 任意 task loop 内的结构化交互事件，如果没有显式 `message` 字段，都可能被 `payload.toString()` 注入。
- 如果 payload 是其他复杂对象，也可能出现类似 `ClassName@hash` 的错误上下文污染。

## 修复建议

建议从源头修复 `TaskLoopEventHandler` 对 interaction 事件的语义处理：

1. `handleTaskInteraction(...)` 不应把所有 task interaction 都入队 steering。只有明确来自用户 steer 的事件才应进入 steering 队列。
2. `extractFirstText(...)` 不应对任意 JSON `payload` 执行 `String.valueOf(payload)` 后返回。
3. 对 `InteractionOutput` 应结构化提取其 `value` 中的 `InterruptRequest.message`，用于对外展示/interrupt result，而不是作为 steering 注入下一轮模型。
4. 至少应增加防御：当 payload 是 `InteractionOutput`、`OutputSchema`、Map/List 等结构化对象时，不返回 Java 默认 `toString()` 结果作为 steering。

一个低风险方向是：

- 对 `stream_kind=inner_agent` 且 `type=__interaction__` 的 `TASK_INTERACTION`，只构造 interrupt result/state，不调用 `controller.enqueueSteering(...)`。
- `extractFirstText(...)` 仅接受明确的 text frame 或 JSON `message` 字段；不要 fallback 到 `payload.toString()`。

## 建议补充测试

建议在 `agent-core-java` 中补充以下回归测试：

1. `TaskLoopEventHandler` 收到 `DataFrame.JsonDataFrame(Map.of("type", "__interaction__", "payload", new InteractionOutput(...)))` 时，不应向 `LoopQueues` 注入 steering。
2. DeepAgent task loop 中断恢复后，下一次模型调用的 messages 不包含 `[STEERING] com.openjiuwen.core.session.interaction.InteractionOutput@`。
3. 保留真正 steer 场景：显式 `DeepAgent.steer("...")` 或 `TaskInteractionEvent` 中有明确 text/message 时，仍能注入 `[STEERING] ...`。

## 证据索引

- Agent C 开启 task loop：
  - `/home/x00550472/gitcode.com/agent-runtime-java/service/agent-service-demo/example/support/src/main/java/com/openjiuwen/service/demo/example/support/ExampleDeepAgentFactory.java:40`
- Agent C food tool 恢复返回正确 tool result：
  - `/home/x00550472/gitcode.com/agent-runtime-java/service/agent-service-demo/example/a2a/src/main/java/com/openjiuwen/service/demo/example/a2a/FoodRecommendInterruptRail.java:46`
- ReActAgent 中断输出包装为 `InteractionOutput`：
  - `/home/x00550472/gitcode.com/agent-core-java/src/main/java/com/openjiuwen/core/singleagent/agents/ReActAgent.java:857`
- DeepAgent task loop 将 `__interaction__` 转为 `TASK_INTERACTION`：
  - `/home/x00550472/gitcode.com/agent-core-java/src/main/java/com/openjiuwen/harness/task_loop/CoreTaskLoopEventExecutor.java:253`
- Task interaction 被错误入队 steering：
  - `/home/x00550472/gitcode.com/agent-core-java/src/main/java/com/openjiuwen/harness/task_loop/TaskLoopEventHandler.java:134`
- JSON `payload` 被 `String.valueOf(payload)`：
  - `/home/x00550472/gitcode.com/agent-core-java/src/main/java/com/openjiuwen/harness/task_loop/TaskLoopEventHandler.java:353`
- Steering 最终注入 LLM 输入：
  - `/home/x00550472/gitcode.com/agent-core-java/src/main/java/com/openjiuwen/core/singleagent/agents/ReActAgent.java:769`
