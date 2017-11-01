# What is ThreadConnect?
ThreadConnect is an integration product, built to automate the flow of data between systems. It’s an efficient and extensible platform for building powerful and scalable integrations and orchestrations across cloud applications through configurable connectors. This provides an ability to help quickly integrate with APIs and native calls on devices, machines, services, and cloud applications. Currently ThreadConnect Integration Platform is offered as a service (IPAAS). As an IPAAS service, developers can rapidly build data flows and integrations using 200+ connectors.
ThreadConnect can also work with cloud services for data aggregation, data orchestration and transformations for different business use cases. It supports native connectivity through different protocols, abstracting the complexity to connect to Enterprise ERPs. Easy to use graphical interface helps developers and business users assemble the flows rapidly which helps in developer productivity.

# Features
## Flow Management
### •	Guaranteed Delivery
A core philosophy of ThreadConnect has been that even at very high scale, guaranteed delivery is a must. This is achieved through effective use of a purpose-built persistent write-ahead log and content repository. Together they are designed in such a way as to allow for very high transaction rates, effective load-spreading, copy-on-write, and play to the strengths of traditional disk read/writes.
###  •	Data Buffering w/ Back Pressure and Pressure Release
ThreadConnect supports buffering of all queued data as well as the ability to provide back pressure as those queues reach specified limits or to age off data as it reaches a specified age (its value has perished).
### •	Prioritized Queuing
ThreadConnect allows the setting of one or more prioritization schemes for how data is retrieved from a queue. The default is oldest first, but there are times when data should be pulled newest first, largest first, or some other custom scheme.
### •	Flow Specific QoS (latency v throughput, loss tolerance, etc.)
There are points of a dataflow where the data is absolutely critical and it is loss intolerant. There are also times when it must be processed and delivered within seconds to be of any value. ThreadConnect enables the fine-grained flow specific configuration of these concerns.
## Ease of Use
### •	Visual Command and Control
Dataflows can become quite complex. Being able to visualize those flows and express them visually can help greatly to reduce that complexity and to identify areas that need to be simplified. ThreadConnect enables not only the visual establishment of dataflows but it does so in real-time. Rather than being *design and deploy* it is much more like molding clay. If you make a change to the dataflow that change immediately takes effect. Changes are fine-grained and isolated to the affected components. You don’t need to stop an entire flow or set of flows just to make some specific modification.
### •	Flow Templates
Dataflows tend to be highly pattern oriented and while there are often many different ways to solve a problem, it helps greatly to be able to share those best practices. Templates allow subject matter experts to build and publish their flow designs, allowing others to collaborate on them and benefiting from them as well.
### •	Data Provenance
ThreadConnect automatically records, indexes, and makes available provenance data as objects flow through the system even across fan-in, fan-out, transformations, and more. This information becomes extremely critical in supporting compliance, troubleshooting, optimization, and other scenarios.
### •	Recovery / Recording a rolling buffer of fine-grained history
ThreadConnect content repository is designed to act as a rolling buffer of history. Data is removed only as it ages off the content repository or as space is needed. This combined with the data provenance capability makes for an incredibly useful basis to enable click-to-content, download of content, and replay, all at a specific point in an object’s lifecycle which can even span generations.
## Security
 ### •	System to System
A dataflow is only as good as it is secure. ThreadConnect at every point in a dataflow offers secure exchange through the use of protocols with encryption such as 2-way SSL. In addition, ThreadConnect enables the flow to encrypt and decrypt content and use shared-keys or other mechanisms on either side of the sender/recipient equation.
### •	User to System
ThreadConnect enables 2-Way SSL authentication and provides pluggable authorization so that it can properly control a user’s access and at particular levels (read-only, dataflow manager, admin). If a user enters a sensitive property like a password into the flow, it is immediately encrypted server side and never again exposed on the client side even in its encrypted form.
### •	Scale-out (Clustering)
ThreadConnect is designed to scale-out through the use of clustering many nodes together as described above. If a single node is provisioned and configured to handle hundreds of MB per second, then a modest cluster could be configured to handle GB per second. This then brings about interesting challenges of load balancing and fail-over between ThreadConnect and the systems from which it gets data. Use of asynchronous queuing based protocols like messaging services, Kafka, etc., can help. 
### •	Scale-up & down
ThreadConnect is also designed to scale-up and down in a very flexible manner. In terms of increasing throughput from the standpoint of the ThreadConnect framework, it is possible to increase the number of concurrent tasks on the processor under the Scheduling tab when configuring. This allows more processes to execute simultaneously, providing greater throughput. On the other side of the spectrum, you can perfectly scale ThreadConnect down to be suitable to run on edge devices where a small footprint is desired due to limited hardware resources. To specifically solve the first mile data collection challenge and edge use cases, you can find more details.

# Quality Features
|Critical to Quality Parameters | Description|
|--|--
|Light Weight | It has a very small and lightweight footprint |
|Scalable | It easily scales up/down horizontally via cluster |
|Ease/Fast to Develop/Deploy | It has a web based user interface for design/develop|
|Cost- Effective | It is cost effective; pay-per-use subscription model|
|Highly Configurable | It is highly configurable along several dimensions of Quality of Service|
|Cloud Native | It is cloud native / agnostic|
|Visibility of Data Flow | It enables comprehensive data monitoring|
|Security  | It enables and manages security centrally including authentication and authorization |

## ThreadConnect Offerings in cloud
## IPAAS
ThreadConnect is an integration product, built to automate the flow of data between systems. It’s a very efficient and extensible platform for building powerful and scalable integrations and orchestrations across cloud applications through configurable connectors. This provides an ability to help quickly integrate with APIs on devices, machines, services, and cloud applications and communicate natively to ERPs.  ThreadConnect Integration Platform can be seen as a service (IPAAS). As a IPAAS service, developers can rapidly build data flows and integrations using 200+ connectors. 
ThreadConnect can also work with cloud services for data aggregation, data orchestration and transformations for different business use cases. It supports native connectivity through different protocols, abstracting the complexity to connect to Enterprise ERPs.
## SAAS 
SAAS (Software as a Service), is provided as a list of reusable business API’s that clients can subscribe to provide and enable particular business functionality.
## Examples
- ThreadConnect is used to connect ERP systems with platforms allowing for online business to businesses selling.
- Threadconnect works with cloud based web application to on premise data sources.  It invokes REST API’s hosted by ThreadConnect middleware, which in turn communicates natively with SAP Business API’s (BAPI) and interchanged documents (IDOCS) to retrieve the data.
- ThreadConnect is currently working with an application which estimates repair schedules for machine parts and turbines  that foresee schedules for finance and billing departments. As well as, seeking to work on an application to replace legacy systems to register assets to replace attributes.
and billing departments.
## FAQ
How is ThreadConnect different compared to other integration platforms?
ThreadConnect offers the following:
-  light Weight
-  Scalable
-  Ease/Fast to Develop/Deploy
-  Cost- Effective
-  Highly Configurable 
-  Cloud Native 
-  Visibility of Data Flow 
-  Security     

**What pre-requisites do I need to use ThreadConnect?** |
Luckily, the platform comes with all requisites all you do is install the platform. 

**What support does ThreadConnect offer?** |
ThreadConnect offers around the clock support as well as information that further help explain what the product can do and can help.
**How do I contact customer support?**|
You can send an email to the following link and team-member will be happy to help.











