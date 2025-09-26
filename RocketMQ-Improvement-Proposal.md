In the last few years, we use the [Jira](https://issues.apache.org/jira/projects/ROCKETMQ)(migrated to Issues) to trace issues or collect the new idea from the community. It’s a nice way for a feature request but not very formal and easy to trace and manage. So We introduce the RIP - RocketMQ Improvement Proposal mechanism to replace the current Feature Request Process. 

RIPs should be used for significant user-facing or cross-cutting changes, not small incremental improvements. When in doubt, if a committer thinks a change needs a RIP, it does. 

It is easy to start a RIP from sending proposals to dev mail lists. And the whole procedure of a RIP may follow the process:

1. Create a proposal as the [template](https://docs.google.com/document/d/19JssoEGnNp1x9MoXVMoeGCWSBnBdyv97FuGcIH1fV1g/edit). Take the next available RIP number and give your proposal a descriptive heading. 

2. Start a [DISCUSS] thread on the Apache RocketMQ dev mailing list. Please ensure that the subject of the thread is of the format [DISCUSS] RIP-{your RIP number} {your RIP heading} The discussion should happen on the mailing list not on the wiki since the wiki comment system doesn't work well for larger discussions. In the process of the discussion, you may update the proposal. You should let people know the changes you are making. When you feel you have a finalized proposal.

3. Once the proposal is finalized and some committers(Shepherd) are willing to support, please call a [VOTE] to have the proposal adopted. These proposals are more serious than code changes and more serious even than release votes. The criteria for acceptance is the lazy majority. The vote should remain open for 72 hours.

4. Please update the RIP wiki page, and the index below, to reflect the current stage[accept, reject, active, inactive, waiting for owners] of the RIP after a vote. This acts as the permanent record indicating the result of the RIP (e.g., Accepted or Rejected). Also, report the result of the RIP vote to the voting thread on the mailing list so the conclusion is clear.

5. Regarding the citation and description documentation for RIP, please directly use the public GitHub Wiki. Avoid using platforms like Shimo or other online documents to prevent situations where others may lack access permissions or be unable to open the links. For the GitHub Wiki link format, refer to:
[**https://github.com/apache/rocketmq/wiki/RIP-Number-Title**], for Example:https://github.com/apache/rocketmq/wiki/RIP-65-Tiered-Storage-Optimization.

### RIP List

| RIP Number |Description| Accepted | Activity |Release|
| ------ | ------ | ------ |------ |------ |
| RIP-1|[RocketMQ MQTT Bridge](https://github.com/apache/rocketmq/wiki/RIP-1-MQTT-Bridge)| yes| inactive | no |
| RIP-2 |[RocketMQ Spring](https://github.com/apache/rocketmq/wiki/RIP-2-RocketMQ-Spring) | yes|active|yes|
| RIP-3 |[RocketMQ Python Client](https://github.com/apache/rocketmq/wiki/RIP-3-RocketMQ-Python-Client) | yes|active|yes|
| RIP-4 |[RocketMQ Go Client](https://github.com/apache/rocketmq/wiki/RIP-4-RocketMQ-Go-Client)|yes |active|yes|
| RIP-5 |[RocketMQ ACL](https://github.com/apache/rocketmq/wiki/RIP-5-RocketMQ-ACL)| yes|active|yes|
| RIP-6 |[RocketMQ Message Tracing](https://github.com/apache/rocketmq/wiki/RIP-6-Message-Trace)|yes|active|yes|
| RIP-7 |[Multiple Directories Storage Support](https://github.com/apache/rocketmq/wiki/RIP-7-Multiple-Directories-Storage-Support) |yes|active|yes|
| RIP-8 |[Consumer RACK Support](https://github.com/apache/rocketmq/wiki/RIP-8-Consumer-RACK-Support) |yes |waiting for owners|no|
| RIP-9 |[RocketMQ Develop Guide](https://github.com/apache/rocketmq/wiki/RIP-9-RocketMQ-Developer-Guide) |yes |active|yes|
| RIP-10 |[RocketMQ Unit Test](https://github.com/apache/rocketmq/wiki/RIP-10-RocketMQ-Unit-Test) |yes |waiting for owners|yes|
| RIP-11 |[Evolution of The Next Decade Architecture for RocketMQ](https://github.com/apache/rocketmq/wiki/RIP-11-Evolution-of-The-Next-Decade-Architecture-for-RocketMQ) |yes |active|no|
| RIP-12 |[RocketMQ Replicator](https://github.com/apache/rocketmq/wiki/RIP-12-Message-Connector) |yes |active|yes|
| RIP-13 |[RocketMQ Console Project](https://github.com/apache/rocketmq/wiki/RIP-13-RocketMQ-Console-Project) |yes |active|yes|
| RIP-14 |[RocketMQ Community Operation Conventions](https://github.com/apache/rocketmq/wiki/RIP-14-RocketMQ-Community-Operation-Conventions) |yes |active|yes|
| RIP-15 |[RocketMQ IPv6 Support Project](https://github.com/apache/rocketmq/wiki/RIP-15-RocketMQ-IPv6-Support-Project) |yes |active|yes|
| RIP-16 |[RocketMQ RPC(Request-Response model) Support](https://github.com/apache/rocketmq/wiki/RIP-16-RocketMQ-RPC(Request-Response-model)-Support) |yes |active|yes|
| RIP-17 |[RocketMQ HTTP Proxy Support](https://github.com/apache/rocketmq/wiki/RIP-17-RocketMQ-HTTP-Proxy-Support) |yes |waiting for owners|no|
| RIP-18 |[Metadata Management Architecture Upgrade](https://github.com/apache/rocketmq/wiki/RIP-18-Metadata-management-architecture-upgrade) |yes|active|no|
| RIP-19 |[Server-side Rebalance, Lightweight Consumer Client](https://github.com/apache/rocketmq/wiki/%5BRIP-19%5D-Server-side-rebalance,--lightweight-consumer-client-support) |yes|active|yes|
| RIP-20 |[Streaming Tiered Storage Optimize](https://github.com/apache/rocketmq/wiki/RIP-20-Streaming-Tiered-Storage-Optimize) |yes|active|no|
| RIP-21 |[Logical Queue Abstraction for Static Topic and Fast Scale-out](https://github.com/apache/rocketmq/wiki/RIP-21-logical-queue-abstraction-for-static-topic-and-fast-scale-out) |yes|active|yes|
| RIP-26 |[Improve Batch Message Processing Throughput](https://github.com/apache/rocketmq/wiki/RIP-26-Improve-Batch-Message-Processing-Throughput) |yes|active|yes|
| RIP-27 |[Auto Batching in Producer](https://github.com/apache/rocketmq/wiki/RIP-27-Auto-batching-in-producer) |yes|active|no|
| RIP-28 |[Light Message Queue (LMQ)](https://github.com/apache/rocketmq/wiki/RIP-28-Light-message-queue-(LMQ)) |yes|active|yes|
| RIP-29 |[Optimize RocketMQ NameServer](https://github.com/apache/rocketmq/wiki/RIP-29-Optimize-RocketMQ-NameServer) |yes|active|no|
| RIP-30 |[Support Compaction Topic](https://github.com/apache/rocketmq/wiki/RIP-30-Support-Compaction-topic) |yes|active|yes|
| RIP-31 |[Support RocketMQ BrokerContainer](https://github.com/apache/rocketmq/wiki/RIP-31-Support-RocketMQ-BrokerContainer) |yes|active|no|
| RIP-32 |[Slave Acting Master Mode](https://github.com/apache/rocketmq/wiki/RIP-32-Slave-Acting-Master-Mode) |yes|active|yes|
| RIP-33 |[RocketMQ MQTT](https://github.com/apache/rocketmq/wiki/RIP-33-RocketMQ-MQTT) |yes|active|yes|
| RIP-34 |[Support Quorum Write and Adaptive Degradation in Master Slave Architecture](https://github.com/apache/rocketmq/wiki/RIP-34-Support-quorum-write-and-adaptive-degradation-in-master-slave-architecture) |yes|active|no|
| RIP-35 |[Use Rocketmq Instead of MySQL as State Store](https://shimo.im/docs/pjDRKHqtdQC9RWCg) |yes|active|no|
| RIP-37 |[New and Unified APIs](https://shimo.im/docs/m5kv92OeRRU8olqX) |yes|active|yes|
| RIP-38 |[RocketMQ EventBridge](https://docs.google.com/document/d/1RWPeORHY_-ukq8qs1a1lH80fH8vSQ44U1R9xbxgEX_c/) |yes|active|yes|
| RIP-39 |[Support gRPC Protocol](https://shimo.im/docs/gXqmeEPYgdUw5bqo) |yes|active|yes|
| RIP-40 |[RocketMQ Play Book](https://shimo.im/docs/EXvRnkuM5joy8d0E) |yes|active|no|
| RIP-41 |[RocketMQ E2E Test](https://github.com/apache/rocketmq/wiki/RIP-41-RocketMQ-E2E-Test) |yes|active|no|
| RIP-42 |[Support Schema Registry](https://github.com/apache/rocketmq/wiki/RIP-42-Support-Schema-Registry) |yes|active|no|
| RIP-43 |[Support Timing Messages with Arbitrary Time Delay](https://docs.google.com/document/d/1D6XWwY39p531c2aVi5HQll9iwzTUNT1haUFHqMoRkT0/edit) |yes|active|yes|
| RIP-44 |[Support DLedger Controller](https://github.com/apache/rocketmq/wiki/RIP-44-Support-DLedger-Controller) |yes|active|yes|
| RIP-45 |[RocketMQ Replicator 2.0](https://github.com/apache/rocketmq/wiki/RIP-45-RocketMQ-Replicator-2.0) |yes|active|no|
| RIP-46 |[Observability Improvement for RocketMQ](https://github.com/apache/rocketmq/wiki/RIP-46-Observability-improvement-for-RocketMQ) |yes|active|yes|
| RIP-47 |[Data Layout V2](https://github.com/apache/rocketmq/wiki/RIP-47-Data-Layout-V2) |Discussing|active|no|
| RIP-48 |[Enhance Server-side Offset Management Ability](https://github.com/apache/rocketmq/wiki/RIP-48-Enhance-server-side-offset-management-ability) |yes|active|yes|
| RIP-49 |[RocketMQ Remoting Module Improvement](https://github.com/apache/rocketmq/wiki/RIP-49-RocketMQ-remoting-module-improvement)|yes|active|yes|
| RIP-50 |[RocketMQ Transaction Message Improvement](https://github.com/apache/rocketmq/wiki/RIP-50-RocketMQ-Transaction-Message-Improvement)|yes|active|yes|
| RIP-51 |[Pop Orderly Improvement](https://github.com/apache/rocketmq/wiki/RIP-51-Pop-orderly-improvement)|yes|active|yes|
| RIP-52 |[Optimize Building ConsumeQueue](https://github.com/apache/rocketmq/wiki/RIP-52-Optimize-Building-ConsumeQueue)|yes|active|yes|
| RIP-54 |[Backporting of Remoting-based Client](https://github.com/apache/rocketmq/wiki/RIP-54-Backporting-of-Remoting-based-Client)| yes |active|no|
| RIP-55 |[Support Remoting Protocol in RocketMQ Proxy Module](https://github.com/apache/rocketmq/wiki/RIP-55-Support-remoting-protocol-in-rocketmq-proxy-module)|yes|active|yes|
| RIP-56 |[Replace Logging Module with Shaded Loback](https://github.com/apache/rocketmq/wiki/RIP-56-Replace-Logging-Module-with-Shaded-Logback)| yes |active|yes|
| RIP-57 |[Tiered storage for RocketMQ](https://github.com/apache/rocketmq/wiki/RIP-57-Tiered-storage-for-RocketMQ)| yes|active|yes|
|RIP-58| [RocketMQ Streams improvement](https://github.com/apache/rocketmq/wiki/%5BRIP-58%5D-RocketMQ-Streams-improvement)|yes|active|no|
|RIP-59| [Support DLedger Controller Snapshot](https://docs.google.com/document/d/1jiKtv5WRDqlgZLGYK0oHuZww1r7KKrnTdRGf_eDIQy8/edit#heading=h.au5yeews2yp4)|yes|active|no|
|RIP-61| [RocketMQ EventBridge Runtime](https://github.com/apache/rocketmq-eventbridge/wiki/EventBridge-Runtime)|yes|active|no|
|RIP-62| [Cold read control](https://docs.google.com/document/d/1P8JPX5b9CwYMlaFi_UBxqwxFoIiOXWuAEjV4yWdfFUw/edit)|yes|active|yes|
|RIP-63| [Queue selection strategy optimization](https://github.com/apache/rocketmq/wiki/RIP-63-Queue-selection-strategy-optimization)|Yes|active|yes|
|RIP-64| [Heartbeat Optimization](https://docs.google.com/document/d/174p0N7yDX0p_jvaujwHGFsZ410FKbq3vqGT1RUUyV1c/edit)|Yes|active|yes|
|RIP-65| [Tiered Storage Optimization](https://github.com/apache/rocketmq/wiki/RIP-65-Tiered-Storage-Optimization)|Yes|active|no|
|RIP-66| [Support KV(Rocksdb) Storage](https://github.com/apache/rocketmq/wiki/RIP-66-Support-KV(Rocksdb)-Storage)|Yes|active|no|
|RIP-67| [jRaft-Controller Implemention](https://github.com/apache/rocketmq/wiki/RIP%E2%80%9067-jRaft%E2%80%90Controller-Implemention)|Yes|active|no|
|RIP-68| [RocketMQ ACL 2.0](https://github.com/apache/rocketmq/issues/7560)| Yes | active | Yes|
|RIP-70| [Optimizing Lock Mechanisms](https://github.com/apache/rocketmq/wiki/%5BRIP%E2%80%9070%5D-Optimizing-Lock-Mechanisms)| Yes | active | No|
|RIP-73| [Pop Consumption Improvement Based on RocksDB](https://github.com/apache/rocketmq/wiki/%5BRIP%E2%80%9073%5D-Pop-Consumption-Improvement-Based-on-RocksDB)| Yes | active | No|
|RIP-74| [Flink-Connector-RocketMQ Dynamic Load Balancing](https://github.com/apache/rocketmq/wiki/%5BRIP%E2%80%9074%5D-Flink%E2%80%90Connector%E2%80%90RocketMQ-Dynamic-Load-Balancing)| Yes | active | No|
|RIP-77| [Deprecate and Remove ACL 1.0](https://github.com/apache/rocketmq/wiki/%5BRIP%E2%80%9077%5D-Deprecate-and-Remove-ACL-1.0)| yes | active | yes|
|RIP-78| [Modernizing the RocketMQ Management UI with React and Ant Design](https://docs.google.com/document/d/1VWtonLh2uwQ1hU3rhYwUAhw2KNi803pZMW4KJkQFoYY/edit?usp=sharing)| Yes | active | No|
|RIP-80| [Priority Message](https://github.com/apache/rocketmq/wiki/RIP%E2%80%9080-Priority-Message)| pending | active | No|
|RIP-82| [Implement Timer message, transaction message, and index based on RocksDB](https://github.com/apache/rocketmq/wiki/RIP%E2%80%9082-Implement-Timer-message,-transaction-message,-and-index-based-on-RocksDB)| yes| active | No|
|RIP-83| [RIP-83 Lite Topic: A New Message Model](https://github.com/apache/rocketmq/wiki/RIP%E2%80%9083-Lite-Topic:-A-New-Message-Model)| pending| active | No|