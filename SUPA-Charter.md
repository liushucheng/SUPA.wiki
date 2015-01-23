# SUPA (Shared Unified Policy Automation) charter v1.14 

http://www.ietf.org/mail-archive/web/supa/current/msg00328.html

Target Area: Operations and Management

Description of Working Group:
============================
The rapid increase in the amount and type of traffic, along with the increasing complexity of network architectures, make it significantly more challenging for operations and management applications to manage networks and to deploy new services. Two mechanisms in dealing with this growing complexity are the use of software abstractions to simplify management, and the increase in Programmatic control over the configuration and operation of these networks. The former enables simplified views of the network to be constructed, which hides complex configuration detail and provides a smaller number of standard control points to configure common functions. The latter uses the abstractions and control points of the former to more quickly define and manage network services. However, combining these two mechanisms provide additional and significant benefits in design and deployment agility.


This WG introduces the concepts of multi-level (multiple levels of abstraction) and multi-technology (e.g. IP, optical) network abstractions to address the current separation between development and deployment operations. Multiple levels of abstraction enable common concepts present in different technologies and implementations to be represented in a common manner. This facilitates using different components and technologies to implement a network service.

The purpose of the SUPA (Shared Unified Policy Automation) working group is to develop a methodology by which the management and monitoring of network services can be done using standardized policy rules. Three types of YANG data models are envisioned, each at a different level of abstraction:

1)	model of the physical and virtual network topology including the capabilities (e.g., data rate or latency of links) and operational parameters needed to support service deployment over the network topology
  2) model of the network service that network resources required by the network service to be correctly executed to the physical and/or virtual topology in order to deploy and perform the service
  3) model of the policy rules for managing the network service

Using the above three models, the network is first defined as a topology. A service is then defined as a graph that uses that topology. A set of policy rules is then defined to manage the service. In this approach, the service data models, as well as the policy model, will be derived from a single information model, ensuring that each can be shared and reused as managed objects. Policy rules will be used to define the operational aspects of both the "southbound" (e.g., controller to network device) and "northbound" (e.g., controller to network application) portions of the service environment. The first example that the working group will focus on will be VPN management.


Work items for this WG include:

1) A Yang data model that represents a generic form of the physical and virtual topology and capabilities of a network within a single administrative domain. 

2) A Yang data model that maps network services to the capabilities of a network.

3) A Yang data model that specifies how policy rules may control the operational, administrative, and management aspects of a network service.
