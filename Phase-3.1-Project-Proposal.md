# Implementation of Service Mesh Technology

## Problem statement
So we would focus on deep - diving into and exploring the Service Mesh Technologies (Istio, LinkerD & Envoy Proxy). Use it's capabilities to solve our problems.

Although our application is currently being deployed on a Kubernetes cluster that offers in-built load balancing capabilities, we are experiencing unexplained failures. 

Our Problems ::
- **Traffic Distribution** - Have to effectively deal with traffic between the different versions of services.

- **Load Balancing** - We are facing load balancing issues with API Gateway over huge number of requests which is leading to gateway failures.

- **Logging** - Able to log the states of applications at various stages would help in tracking the initial request ,which was done is CustOS , which keeps track of calls.


## Proposed Solution
As mentioned above , we have planned to use the Service Mesh Technologies - LinkerD/Istio. 

*

* Help us control the traffic load between multiple micro-services.

* Help us add extra security by providing Certificate Management.

## Plan 
Service meshes are a novel, but beneficial technology for developers itching to solve the many problems that result from running a containerized microservice architecture. Fundamentally, service meshes solve the problem of discovering, and routing calls to, the best service instance. Aside from “linking” services, however, service meshes can also provide developers with valuable observability, traffic control and security benefits




 