# Implementation of Service Mesh Technology

## Problem statement
So we would focus on deep - diving into and exploring the Service Mesh Technologies (Istio, LinkerD & Envoy Proxy). Use it's capabilities to solve our problems.

Although our framework is currently being deployed on a Kubernetes cluster that offers in-built load balancing capabilities, we are experiencing unexplained failures. 

Our Problems ::
- **Traffic Distribution** - Have to come up with an intelligent system to control the flow of traffic between the various services.

- **Load Balancing** - Have to work on an optimized technique for our application.

- **Logging** - Able to log the performed actions , can be helpful in detecting cause of failure. Debugging the errors would be quick.

- **Secure service-to-service communication** - The communication between microservices is not encrypted and thus increasing the security vulnerability of the web application. 

## Proposed Solution
As mentioned above , we have planned to use the Service Mesh Technologies using Istio. 

* It would make our application visible by providing the logging. Log the communication between multiple services.

* Help us control the traffic load between multiple micro-services.

* Help us add extra security by providing Certificate Management.

## Plan 
Service meshes are a novel, but beneficial technology for developers itching to solve the many problems that result from running a containerized microservice architecture. Fundamentally, service meshes solve the problem of discovering, and routing calls to, the best service instance. Aside from “linking” services, however, service meshes can also provide developers with valuable observability, traffic control and security benefits




 