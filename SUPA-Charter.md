SUPA (Shared Unified Policy Automation) charter v1.13 

Target Area: Operations and Management

Description of Working Group:
============================
The rapid increase in the amount and type of traffic, along with the increasing complexity of network architectures, make it significantly more challenging for operations and management applications (OAMA) to manage networks and to deploy new services. Two ways to combat this growing complexity are the use of software abstractions to simplify management, and to increase the Programmatic control over the configuration and operation of these networks. The former enables simplified views of the network to be constructed, which hides complex configuration detail and provides a smaller number of standard control points to configure common functions. The latter uses the abstractions and control points of the former to more quickly define and manage network services. This provides significant benefits in design and deployment agility. 

This WG introduces the concepts of multi-level and multi-technology network abstractions to address the current separation between development and deployment operations. Business agility, along with OpEx reduction, cannot be obtained unless it becomes possible to deploy changes as products. 
Policy-based management is one way to help do this, but better abstractions of network resources and services are needed to achieve these goals. 

The purpose of the SUPA (Shared Unified Policy Automation) working group is to develop a methodology by which the management and monitoring of network services can be done using standardized policy rules. Three types of YANG data models are envisioned, each at a different level of abstraction:

  1) model of network at the protocol level
  2) model of the service that relates the needs of the service to the physical and/or virtual topology used by the service
  3) model of the policy rules for managing the service

Using the above three models, the network is first defined as a topology.
A service is then defined as a graph that uses that topology. A set of policy rules is then defined to manage the service. In this approach, the service data models, as well as the policy model, will be derived from a single information model, ensuring that each can be shared and reused as managed objects. Policy rules will be used to define the operational aspects of both the "southbound" (e.g., controller to network device) and "northbound" (e.g., controller to network application) portions of the service environment. The first example that the working group will focus on will be VPN management.


Work items for this WG include:

1) A set of Yang models that represent the capabilities of a network within a single administrative domain. This will later be expanded to accommodate multiple administrative domains.

2) A set of Yang models that map network services to the capabilities of a network.

3) A set of Yang models that specify how policy rules may control the operational, administrative, and management aspects of a network service.
