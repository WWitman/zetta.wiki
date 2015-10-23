# Zetta Overview

Zetta is an API-first platform for the Internet of Things. This is a general overview of core concepts Zetta developers need to know.

![Zetta logo](http://www.zettajs.org/images/logos/zetta-logo.png)

- [Architecture overview](#arch)
    + [Zetta Server](#server)
    + [Drivers](#drivers)
    + [Scouts](#scouts)
    + [Apps](#apps)
    + [Server Extensions](#extensions)
* [Linking](#linking)
* [Apps](#apps)
* [Zetta Deployment](#deployment)
* [Zetta API](#where)


## <a name='arch'></a>Architecture overview

![Core Concepts Diagram](http://www.zettajs.org/images/zetta-core-concepts.png)

### <a name='server'></a>Zetta Server

The Zetta server is the highest level of abstraction in Zetta. The Zetta server contains Drivers, Scouts, Apps, and Server Extensions. A Zetta server will typically run on a hardware hub such as a BeagleBone Black, Intel Edison, or Raspberry Pi. The server itself coordinates interactions between all of the contained components to communicate with devices, and generate HTTP APIs that an API consumer can interact with. 

### <a name='scouts'></a>Scouts

Zetta scouts serve as a discovery mechanism for devices that may be on the network, or require system resources to speak a specific protocol. Scouts will search for devices on a particular protocol, and report back to Zetta when they've been found. Scouts can also use identifying information about devices (e.g. a device's MAC address) to identify whether or not Zetta has interacted with the device before, and ensure any relevant data or security credentials are maintained when interacting with that device an additional time. 

### <a name='drivers'></a>Drivers

Zetta drivers are state machine representations of devices. Drivers are primarily responsible for modeling devices, and interacting with the device on the physical level. These device models are then used to generate HTTP and JavaScript APIs for use in Zetta.

### <a name='extensions'></a>Server Extensions

Zetta follows a pluggable model for extending functionality. Most of these will be server extensions. Server extensions will deal with API management, defining addtional APIs, or even adding security to your API.

### <a name='registry'></a>Registry

The registry is a persistence layer for Zetta. It's a small database that lives in the server context, and holds information about devices connected to the server itself.

## <a name='linking'></a>Linking

Zetta servers allow for establishing a secure tunneled link between two servers. This connection takes care of network configurations, and firewalls that make cloud connected IoT solutions difficult to maintain. 

## <a name='apps'></a>Apps

Apps are interactions between devices written in JavaScript. Zetta allows developers to create local interactions based on sensor streams, or changes in devices. These apps will function regardless of inter-Zetta connectivity, and allow for quick response times to certain events in the system.


## <a name='deployment'></a>How Zetta is deployed

This section describes a typical Zetta deployment. 

1.  One Zetta server runs on a hardware hub. This hub is typically something like a BeagleBone Black, Intel Edison, or Raspberry Pi.
  - The Zetta hub connects to devices. Zetta mediates from HTTP to the particular protocols used in a deployment.
2.  Another Zetta server runs in the Cloud. This server uses the exact same Node.js packages as Zetta running on the hub.
  - The Zetta server on the hardware hub connets to the server in the Cloud.
3. Zetta then exposes an API at the Cloud endpoint for developers to consume. 


![Zetta Deployment](http://www.zettajs.org/images/zetta-deployment.png)

## <a name='where'></a>Where do my APIs live?

APIs exist on each instance of a Zetta server. Zetta uses hypermedia to expose a walkable set of links for navigating the API from a response, and affordances for streaming and interacting with devices. Zetta APIs conform to the [Siren specification](http://sirenspec.org/). Zetta APIs allow:

* Querying for devices on a particular server
* Setting up links between servers
* Interacting with devices
* Streaming sensor data with websockets
* Registering hubless devices