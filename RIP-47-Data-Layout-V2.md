
## Status
* Current State: Development
* Authors: [Li Zhanhui](https://github.com/lizhanhui)
* Shepherds: -
* Mailing List discussion: dev@rocketmq.apache.org
* Pull Request:
* Released: no
## Background & Motivation
### What do we need to do
* Will we add a new module? -- No.
* Will we add new APIs? -- No.
* Will we add new features? -- No.
### Why should we do that

#### Are there any problems with our current project?
Yes.

Clients prior to 5.x shares the exactly same data layout with store module on the server side, strictly blocking them evolving independently. Aka, brokers cannot make any changes to storage data layout unless all consumers are upgraded first, as is virtually impossible in practice. This imposes a series of blocking challenges to development of RocketMQ.

There has been a few known limitations

![Current Data Layout](assets/DataLayout_overall-v1.drawio.png)

1. Length of topic can be up to 128 bytes only; 
2. Occasional properties length run-over after more system properties are appended.
3. Deleted topic re-appear after system crash recovery; ABA issue is impossible to resolve under current data layout paradigm. For example, create a topic T, send a few messages, delete T, then re-create topic T and send another batch of messages; Once system crash and recover, it's hard to maintain data integrity.
4. Current data layout assumes IPv4 in terms of born host and store host. It is awkward to make it IPv6 compatible. 
5. System properties and user defined key-value pairs are mangled together. Newly added system properties have the risk of conflicting with existing user code.

#### What can we benefit from proposed changes?
 
* Provides out-of-the-box metrics for broker and proxy. No need to deploy any other component.
* Adapt to community observability standard.
* More metrics and more accuracy.
## Goals
### What problem is this proposal designed to solve?
* Redesign metrics. Embrace OpenTelemetry specification and community.
* Implement a metrics architecture for RocketMQ modules, such as broker, proxy, etc.
* Support pull (by Prometheus) and push (to OpenTelemetry collector) mode to get metrics data.
* Maintain compatibility. Users who use rocketmq-exporter could seamlessly migrate to the new metrics system.
## Non-Goals
### What problem is this proposal NOT designed to solve?
The goal of this RIP only involves metrics. Tracing and logging are out of scope.
### Are there any limits of this proposal?
Nothing specific.
## Changes
### Architecture
This RIP will not involve too many architectural changes. It implements a metrics manager like BrokerStatsManger to collect and export metrics. The metrics manager provides two ways to export metrics: pull or push. 

Pull mode is designed to be compatible with Prometheus. Typical, in the K8S deployment environment, Prometheus can directly pull metrics data from the endpoint provided by broker. There is no need to deploy additional components.

![image](https://user-images.githubusercontent.com/19537356/192496946-b32f869d-bd68-4641-8bca-61b33675738e.png)

Push mode is recommended by OpenTelemetry, which means it needs to deploy a collector to transfer metrics data.

![image](https://user-images.githubusercontent.com/19537356/192497003-fc259497-eabc-4872-868e-f7629d9ec72a.png)

This RIP does not discuss the metrics specification details, which will be addressed in further issues.
### Interface Design/Change

* Method signature changes -- Nothing specific.
* Method behavior changes -- Nothing specific.
* CLI command changes -- Nothing specific.
* Log format or content changes -- Nothing specific.
### Compatibility, Deprecation, and Migration Plan
Some users are now using rocketmq-exporter. New metrics require compatibility with current usage. And the control panel, such as Prometheus, is not necessarily deployed under the same network as broker. So It is also meaningful to design a proxy mode of rocketmq-exporter to access new metrics data.

We could implement an OpenTelemetry collector in rocketmq-exporter: Broker export metrics data to rocketmq-exporter, and rocketmq-exporter provide a new endpoint for Prometheus access.

![image](https://user-images.githubusercontent.com/19537356/192503154-b618b33f-3e92-43b7-821c-3d8fefd1e408.png)

### Implementation Outline
We split this proposal into several tasks:
* Task1: Define the specification of metric.
* Task2: Implement metrics collector and exporter framework in broker and proxy.
* Task3: Develop metrics for broker and proxy.
* Task4: Backport new metrics to rocketmq-exporter.
* Task5: Other ecosystem work, like document, Grafana dashboard template, etc.

## Rejected Alternatives

Keep the status quo, and continue to use rocketmq-exporter.

### How do alternatives solve the issue you proposed?
