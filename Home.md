# Welcome to SUPA(Shared Unified Policy Automation).
This page shows the information of SUPA.

## Mailing List
supa@ietf.org ; to subscribe https://www.ietf.org/mailman/listinfo/supa

## Charter
https://github.com/liushucheng/SUPA/wiki/SUPA-Charter

## Draft List
https://github.com/liushucheng/SUPA/wiki/Draft-List

## Brief introduction

Description: Programmatic ways to configure networks, often called software-defined, are considered by many network operators in order to shift the balance in their favor. Automating the way of exposing a view of the network to applications may provide significant improvements in configuration agility, error detection and uptime for operators. However the real value behind central configuration schemes lies within the possible simplification through models provided by such systems to applications and network services running above them (on the so-called northbound side).

SUPA will focus on service specific models that allow applications to request certain network services to be created/deleted/modified. A network service can for example be a virtual link between two endpoints that uses certain properties, traffic engineering, implementation of IPv6 transition mechanism and their enforcement to users.

Each network service can be represented by a service based POLICY model that can model a group of demands (i.e., actions and constraints) that are being initiated by applications that impose similar requirements on the communication network. The terms "UNIFIED" and "SHARED" used in the SUPA abbreviation, relate to the way of how the service policy model is generated, since it groups, unifies and shares the similar requirements imposed by a bulk of applications. SUPA will provide guidelines for mechanisms that can dynamically and on an interoperable manner, AUTOMATICALLY map services and policies defined on an abstract topology graph down to more detailed network graphs and specific network management and controlling policies.

Please note that this is a new version of aponf bof proposal based on comments received.

The main goal of SUPA is to provide service specific models that allow applications to request network services to be created/deleted/modified. This can be realized by:
*   o) model multiple topologies at different levels of abstraction using a network graph, 
*   o) model the relationships between the abstraction levels.
*   o) transporting model instances using either NETCONF or RESTCONF 
