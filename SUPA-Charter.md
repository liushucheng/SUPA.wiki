SUPA (Shared Unified Policy Automation) charter v1.12 
Target Area: Operations and Management

Description of Working Group:

Many network operators are considering programmatic ways, often called software-defined, to configure networks, to shift the balance [of costs?] in their favor. Automating the way to expose a view of the network to applications may provide significant improvements in configuration agility, error detection and uptime for operators. However the real value behind central configuration schemes lies with possible simplification through models provided by such systems to applications and network services running above them (on the so-called northbound side).

Well-designed models are able to provide a wide range of granularity for various applications and network service needs, from the lower-level physical network to high-level application services. Several organizations outside of the IETF have defined various schemes for the configuration of network devices and specific network controllers, but none of them offer a vendor-neutral standardized way for applications and network services to transmit their needs to network controllers. The SUPA (Shared Unified Policy Automation) working group will work on the definition of such a standardized interface for applications and network services to communicate with network controllers of all types.

In particular, SUPA will focus on service specific models that allow applications to request certain network services to be created/deleted/modified. A network service can for example be a virtual link between two endpoints that uses certain properties, traffic engineering, implementation of IPv6 transition mechanism and their enforcement to users. Each network service can be represented by a service based POLICY model that can model a group of demands (i.e., actions and constraints) that are being initiated by applications that impose similar requirements on the communication network.

The terms "UNIFIED" and "SHARED" used in the SUPA abbreviation, relate to the way the service policy model is generated, since it groups, unifies and shares the similar requirements imposed by a bulk of applications. SUPA will provide guidelines for mechanisms that can dynamically and in an interoperable manner, AUTOMATICALLY map services and policies defined on an abstract topology graph down to more detailed network graphs and specific network management and controlling policies.

Some IETF working groups such as I2RS (L3 and routing topologies), ALTO (cost maps), and SFC (service chain) have started work relating to the description of various topologies. None of these groups aim:
  (1) at offering truly generic topology models for the standard
      northbound interface, and
  (2) to allow an application to communicate with network
      boxes, such as network controllers, and NEs, developed by
      different vendors.

SUPA will work on defining vendor-neutral standardized interfaces based on the concept of network graph, an entity describing an arbitrary topology of nodes and links at any level of granularity. Such a network graph describes:
  (1) topologies at different levels of abstraction,
  (2) the relationships between the abstraction levels and
  (3) applied service based policy, which is a set of actions and
      constraints applied on these topologies.
SUPA may also define any mappings to any other network topology data models defined within the IETF.

The main goal of SUPA is to provide service specific models that allow applications to request network services to be created/deleted/modified. 
This can be realized by:
   o) modelling multiple topologies at different levels of abstraction
     using a network graph,
   o) modelling the relationships between the abstraction levels;
   o) transporting model instances using either NETCONF or RESTCONF

SUPA will ensure that in case any specific NETCONF/RESTCONF protocol requirements are identified, they will be communicated in a timely manner to the NETCONF working group. SUPA will consult with the YANG doctors to ensure that data models follow common practices.

Work items for SUPA include:
============================
1) The definition of a standardized model for a network graph, using YANG. This model may be used to describe topologies at any functional layer, from physical networks to network services.

2) The definition and standardization of a number of basic policy and data models using network graphs. These might include, but are not limited to L3VPNs, traffic engineering, implementation of IPv6 transition mechanisms and their enforcement to users.

3) Provide guidelines for mechanisms that can dynamically and on an interoperable manner, automatically map services and policies defined on an abstract topology graph down to more detailed network graphs and specific network management and controlling policies.

4) Guidelines on how to use NETCONF (or RESTCONF) authentication and authorization mechanisms to achieve protection and isolation.

Deliverables:
=============
  o) Produce an informational RFC "Problem Statement and Use Cases".
  o) Produce a standards-track RFC that specifies YANG models
     for a generic multi-layer network graph.
  o) Produce standards-track RFCs that specify extensions for
     the generic YANG models defined above for network services
     that manage virtual links, traffic engineering and implementation
     of IPv6 transition mechanism and their enforcement to users.
  o) Produce an informational RFC that provides the guidelines
     for mechanisms that can dynamically and on interoperable manner,
     automatically map services and policies defined on an abstract
     topology graph down to more detailed network graphs and specific
     network management and controlling policies.
  o) Produce an informational RFC that provides the guidelines on
     using NETCONF (or RESTCONF) authentication and authorization
     mechanisms to achieve security protection and isolation' as
     an Informational RFC.

Milestones:
===========
Dec 2014  Initial "Problem Statement and Use Cases" WG I-D 
Feb 2015  Initial "Multi-layer Network Graph YANG Model" WG I-D 
Apr 2015  Initial service specific data model WG I-Ds 
May 2015  Initial "Mapping Guidelines" WG I-D 
Jun 2015  Submit "Problem Statement and Use Cases" I-D to IESG 
Jul 2015  Initial "Authentication and Authorization" WG I-D 
Sep 2015  Submit "Multi-layer Network Graph YANG Model" I-D to IESG 
Nov 2015  Submit service specific data model I-Ds to IESG 
Feb 2016  Submit "Mapping Guidelines" I-D to IESG 
Apr 2016  Submit "Authentication and Authorization" I-D to IESG
