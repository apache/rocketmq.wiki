##  Status

- Current State: Proposed
- Authors: lizhimins ([lizhimin@apache.org](mailto:lizhimin@apache.org))
- Shepherds: lollipopjin, fuyou001
- Mailing List Discussion: [dev@rocketmq.apache.org](mailto:dev@rocketmq.apache.org)
- Pull Request: Pending
- Released: No

## Background & Motivation

### What do we need to do

- Will we add a new module? No.
- Will we add new APIs? No.
- Will we add a new feature? Yes.

### Why should we do that

#### Are there any problems with our current project?

Pop consumption is a new consumption model with the advantages of being lightweight, stateless on the client side, and non-exclusive queueing. However, the current pop implementation has a large codebase, high disk write traffic when the buffer is closed, and more complex state maintenance when the buffer is enabled. Therefore, we propose a new implementation based on KV storage to elegantly solve the compatibility issues between PopRetry v1 and v2 formats and the probabilistic retry problem. Other improvements include full asynchrony operation, optimized cache design, accelerated encoding and decoding, and fairness weighting. Performance Testing with a read-write ratio of 1:1 in the same environment compared to the current mainline (Version 5.3.1), the new pop implementation saves 28% of the overall CPU usage of the Broker when the Buffer is closed, and reduces the overall CPU usage by 4.5% when the Buffer is enabled, with the pop part showing a reduction of 17%.

Pop 消费是一种全新的消费模式，具有轻量，客户端无状态，无队列独占等优点，目前 Pop 实现代码量大，关闭 buffer 时磁盘写入流量高，开启 buffer 后状态维护较为复杂。因此我们提出了一个基于 KV 来存储状态的新实现，优雅的处理了 PopRetry v1 v2 格式兼容和概率重试的问题，其余改进还包括全异步、缓存设计优化、编解码加速以及公平性加权等多个细节。在相同环境下，对比当前主干分支（5.3.1版本）进行读写比为1:1的流量性能测试。数据表明，改进后的 Pop 实现在相同的，关闭 buffer 时节约 Broker 整体 CPU 的 28%，开启 buffer 时降低整体 CPU 使用率的 4.5%，其中 Pop 部分对比降低了 17%。

#### What can we benefit from proposed changes?

1. The new POP KV implementation no longer relies on scheduled (timer / delay) messages.
2. The new POP KV implementation significantly reduces the codebase, to about one-third of the original (excluding comments, unit tests, and switch logic).
3. Due to the sequential writes of the CommitLog, the old implementation's Pop Revive would occupy disk space, which this solution effectively mitigates, reducing disk usage.
4. Performance improvement, as most consumers can immediately return a successful consumption response upon receiving a message, leading to the introduction of cache design:
   1. When consumers quickly ACK, enabling the Buffer reduces the overall CPU usage by 4.5%, with the POP part showing a 17% reduction.
   2. When consumers slowly ACK (cache expires) or the Buffer is disabled, it reduces the overall CPU usage of the Broker by 28%.
   3. During a large number of change invisible time operations, performance is improved several times over.   

1. 新的 POP KV 实现不再依赖定时消息。
2. 新的 POP KV 实现代码量显著减少，大约是原来的三分之一（不计算注释，单测和切换逻辑）。
3. 旧实现由于在 CommitLog 顺序写 Pop Revive 记录，会挤占磁盘空间，本方案有效解决。
4. 性能提升，由于绝大部分消费者对于收到的消息都能立刻返回消费成功。
   现有实现已经有 PopBufferMerge 的缓存设计，经过性能测试，可以发现启用新版实现后：
   1. 消费者快速 ack 时且开启 buffer 时降低整体 CPU 使用率的 4.5%，其中 POP 部分对比降低 17%
   2. 消费者慢速 ack 时（缓存过期淘汰）或者关闭 Buffer 时，降低 Broker 整体 CPU 的 28%
   3. 大量 change invisible time 操作时，提升数倍性能。

## Goals
What problem is this proposal designed to solve?

如上所述，去除 Pop 消费对定时消息的依赖，减少代码量和实现复杂度，一定程度提升性能。

As mentioned above, the proposal aims to eliminate the dependency of Pop consumption on scheduled messages, reduce the codebase and implementation complexity, and improve performance to some extent.


## Non-Goals

What problem is this proposal NOT designed to solve?

1. To maintain compatibility, the protocol for Pop consumption will not be modified.
2. Metrics related to Pop can be measured more accurately, but this will not be included in this submission.

3. 为了保持兼容性，本提案不会修改 Pop 消费的协议，做到向前兼容和无损升级。
4. 和 Pop 有关的部分 Metrics 可以被更加精准的统计，但不会在本提交中。