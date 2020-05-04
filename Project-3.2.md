# Implementation of Service Mesh Technology

## Final Problem statement

Our application in its current form lacks several capabilities such as effective load balancing, traffic distribution among different versions of micro-services, and limit the impact of failures through circuit breaking. We have noticed that our API gateway at times have become extremely unstable as the volume of traffic increased and often crashed and often our data pipeline crashes due to Postgres data migrations and we did not have any mechanism in place to roll out and test our newer versions of our applications and direct traffic across version deployments and we have also noticed that as the traffic increased, multiple threads in our data pipeline resulted in deployment failures and latency issues .So we would like to address these issues by exploring the Service Mesh layers  - Istio and evaluate the performance.

## Differences from the earlier plan

Earlier we also planned for service authorization during service to service communication, but we could not identify the apt use case for incorporating this feature for our system. We have also planned to compare different service mesh technologies , but could not do it due to the time constraints and configuring istios didn't go according to our plans.

## Problem Statement Development

One of the key drivers for problem statement developement was the whitepapers shared by professors which gave a 
detailed introduction to service mesh and the need for service mesh .

The references to white papers are : 
1. [Modern Service Networking for Cloud and Microservices](https://www.hashicorp.com/resources/modern-service-networking-cloud-microservices/) - Service Discovery for the Cloud Operating Model
2. [Service mesh and microservices networking](https://www.hashicorp.com/resources/service-mesh-microservices-networking/)

Apart from these papers , we have also referred the usecase of CustOS ,where the envoy-side car pattern was used, which has helped refine our understanding of various features which we can incorporate, some weren't feasible for our application due to the messaging protocols we were using .

The reference to the CustOS paper is here : 
1. [Custos: Security Middleware for Science Gateways](https://iu.instructure.com/courses/1857048/discussion_topics/9294043) 

Later, we also stumbled upon using kafka with service mesh, we were trying to understand if these two complement each other or does istio support kafka protocols . After discussing with the professor during the classes and some meaningful research, we were convinced to use Istio for implementing service mesh.

The references to Kafka-Service mesh is here : 
1. [A detailed thread about Lyft trying to fund Kafka protocol support in Envoy ](https://github.com/envoyproxy/envoy/issues/2852) 
2. [Service Mesh and Cloud-Native Microservices with Apache Kafka, Kubernetes and Envoy, Istio, Linkerd](https://www.kai-waehner.de/blog/2019/09/24/cloud-native-apache-kafka-kubernetes-envoy-istio-linkerd-service-mesh/)
3. [Kafka and The Service Mesh | Gwen Shapira, Confluent](https://www.youtube.com/watch?v=Fi292CqOm8A)
4. [Service Mesh vs Kafka ](https://medium.com/@javier.ramos1/service-mesh-vs-kafka-f60c00044f20)

## Methodology 

1. Initially ,we have installed istios, configured istios ingress gateways and also configured kiali for vizulizing service mesh .
2. Then we have focussed on injecting side-cars for our deployments.We have preferred using automatic injection mechanism , where a sidecar injection is done automatically when a microservice is deployed.
![side-car](https://github.com/airavata-courses/Noodle/blob/master/sidecar-injection.PNG)
3. Later,For traffic distribution we wanted multiple version deployments to route traffic and manage the traffic .Since we had kube-services only for UI, API Gateway ,Session Management , User Management we were able to create virtual services for these with only one version of the microservice being deployed, later we have deployed multiple versions of these services and have written destination rules and specified the amount of traffic to be routed to each version of the deployment .
4. Once the traffic routing is in place, we then worked on limiting the effect of failures, networking issues by defining a set of rules for circuit breaking.
![ciruit breaking ](https://github.com/airavata-courses/Noodle/blob/master/circuit-breaking.PNG)
5. We have tested our application with Jmeter to evaluate the various traffic management routing rules, network constraints.

## Implementation

We have followed the Istios official documentation for installation and understanding of various features.

1. [Istio Installation ](https://istio.io/docs/setup/install/istioctl/) - Customizable Install with Istioctl.
2. [Istio Sidecar](https://istio.io/docs/setup/additional-setup/sidecar-injection/) -Sidecar Injection for our deployments. 
3. [Traffic Shifting](https://istio.io/docs/concepts/traffic-management/) - We have created virtual services for our UI,API Gateway, Session Service, and User Management and routed traffic to different deployment versions, we have specified the destination rules for these deployments and added weights for each deployment version which are essentially used to route traffic.We have followed the samples provided in the documentation and implemented them accordingly.
4. [Circuit Breaking]( https://istio.io/docs/tasks/traffic-management/circuit-breaking/) -  After injecting sidecars, creating a gateway, virtual services and destination rules we worked on limiting the impact of failures, latency spikes, network issues by defining rules for circuit breaking which essentially limit the number of connections, number of requests per connection, allowed pending connections etc. We have followed the samples provided in the documentation and implemented them accordingly.
5. Please find the YAML files here  -  
a. [Destination Rules](https://github.com/airavata-courses/Noodle/blob/integration/kubedeploy/micro-dr.yaml)  
b. [Virtual Services](https://github.com/airavata-courses/Noodle/blob/integration/kubedeploy/micro-vs.yaml)

6.Here, we can check if the destination rules have been applied correctly. 
![API](https://github.com/airavata-courses/Noodle/blob/master/api-vs-dr.PNG)
![UI](https://github.com/airavata-courses/Noodle/blob/master/ui-dr-vs.PNG)
### Additionally
1. We have worked on the visualization of our mesh and also visualize the traffic flowing and the number of requests per second on a particular connection through kiali service . In these images we can observe that Uservervice has both virtual service and circuit breaking enabled as indicated by the node badges.<br>
Our kiali console can be accessed at - http://149.165.168.99:32445/kiali/ <br>
**user name : admin**<br>
**password : noodle**
![Mesh](https://github.com/airavata-courses/Noodle/blob/master/mesh.PNG)
                  Service Mesh
![user](https://github.com/airavata-courses/Noodle/blob/master/user.PNG)
                 User Service

2. [Jaeger Tracing ](https://istio.io/docs/tasks/observability/distributed-tracing/jaeger/) - We also wanted to implement the tracing feature provided by the istios for tracking requests across the application . We did try to configure jaeger for our system to trace the requests across microservices, but unfortunately  our services weren't being detected by jaeger ,so a corresponding issue has been raised. [Jaeger Issue](https://github.com/airavata-courses/Noodle/issues/84)


## Evaluation : 
1. So, we have evaluated our results through Jmeter, where we have sent huge volumes of requests to our services and we could visualize the traffic distribution. 

2. We have also noticed that our error rate for 3000 samples has decreased from 60 % to 39.52 % when we have routed traffic to different versions.
![evaluation](https://github.com/airavata-courses/Noodle/blob/master/evaluation.PNG)
3. Later,in order to test our system based on the traffic management roules we have written, we have restricted the number of connections for api-gateway service and later on relaxed the limit and observed the the traffic flow and distribution changes across multiple versions.

4. As you can see in the image below , the traffic has been limited due to the limited number of requests allowed per connection and also a limited number of connections allowed for api-gateway service.
![Less](https://github.com/airavata-courses/Noodle/blob/master/api-gateway.PNG) 
5. And, Now in the image below we can observe an increase in traffic when we have relaxed the connection and request limits. 

![More](https://github.com/airavata-courses/Noodle/blob/master/api-gateway3.PNG) 


## Conculsion 
![Datapipeline](https://github.com/airavata-courses/Noodle/blob/master/complete-sys.PNG)

1. As mentioned earlier we have observed an improvement in our error rate for 3000 samples from 60 % to 39.52% when we have routed traffic to different versions for our api gateway which was highly unstable as the traffic increased .
2. But, most of the microservices in data pipeline did not have dedicated kube services , since there wasn't need for it ,which prevented us from routing traffic for  multiple version deployments and resolve latency issues for our datapipeline .
3. If they were having dedicated kube-services, we could have created virtual services and could have written dedicated traffic management roules and deploy multiple versions of these services and prevented failures in the pipeline as it is evident from the above image where our data-retrieveal service failed on high number of requests .

![UI](https://github.com/airavata-courses/Noodle/blob/master/ui.PNG)
2. One of the key takeways is , istio service mesh helps in adding another level of abstract layer and deal with design issues without worrying much about the compatability with our microservices .But, inorder to fully incorporate and test our system with istio , we have to make changes to our system design and find better use cases.


## Contribution 

#### Naga Anjaneyulu 
- Worked on istio configuration,kiali configuration for mesh visualization, identifying the system issues and finding ways to leverage istio for resolving these issues , multiple version deployments, creating virtual services, implementing circuit breaking , designing destination rules .Have also worked on request tracing through Jaeger.

1. [Istio Configuration](https://github.com/airavata-courses/Noodle/issues/82) 
2. [Jaeger Configuration](https://github.com/airavata-courses/Noodle/issues/84)
3. [Kiali Configuration](https://github.com/airavata-courses/Noodle/issues/83)
4. [Virtual Services ](https://github.com/airavata-courses/Noodle/commit/e5166cd2da0c8b9e53a82374e4fc8c96bcb6cbca)
5. [Deployment versioning](https://github.com/airavata-courses/Noodle/commit/e5166cd2da0c8b9e53a82374e4fc8c96bcb6cbca)
6. [Multiple Versions](https://github.com/airavata-courses/Noodle/commit/e7f85f9ffd0857277737e6ad2ced1830f634f673)
7. [Destination Rules for Traffic shifting](https://github.com/airavata-courses/Noodle/commit/a278881b9dac7756bd2096b7ff0007e3db1910ec)
8. [Destination Rules for Circuit Breaking](https://github.com/airavata-courses/Noodle/commit/79b4bcb954d4d16eadfb33cd610158af40f9125f)


#### Rutvik Parvataneni 
- Worked on setting up Kiali , virtual services , testing circuit breaking , implementing destination rules and testing load on services using Jmeter (varying number of threads, ramp-up time, loop-count).

1. [circuit breaking destination rules](https://github.com/airavata-courses/Noodle/commit/3400e64d38c84e3a3b9243cbefc363bf7e2937e3)
2. [Virtual Services ](https://github.com/airavata-courses/Noodle/commit/ae62d33cb4335db563253e090bdebfe84f050522)
3. [Jmeter Testing](https://github.com/airavata-courses/Noodle/commit/91493483a5f103b8dd6124de764449e636951dd6#diff-e011dc737bb8110f3b2c59608a213a7c)

#### Nayeemullah Baig
- Worked on setting up Kiali dashboard, virtual services , testing circuit breaking , implementing destination rules.
- Had discussions about accessing Kiali with NodePort
1. [Canary deployment changes](https://github.com/airavata-courses/Noodle/commit/330209cbab01eef89357b886be0cc2165864ddae)
2. Setup Istio locally and tested the services frontend, api gateway and user management. 






 