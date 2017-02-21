Welcome to the mqtt-node wiki!

<a name="LWMQN"></a>
<br />
## 1. What is LWMQN

Lightweight MQTT machine network ([**LWMQN**](http://lwmqn.github.io)) is an open source project that follows part of [**OMA LWM2M v1.0**](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-lightweightm2m-v1-0) specification to meet the minimum requirements of machine network management.  

###Server-side and Client-side Libraries:
   - LWMQN project provides you with a server-side [**mqtt-shepherd**](https://github.com/lwmqn/mqtt-shepherd) library and a machine-side **mqtt-node** library to run your machine network with JavaScript and node.js. By these two libraries and node.js, you can have your own authentication, authorization and encryption subsystems to secure your network easily.

![LWMQN Network](https://raw.githubusercontent.com/lwmqn/documents/master/media/lwmqn_net.png)

<a name="Features"></a>
<br />
********************************************
## 2. Features

* Communication based on MQTT protocol and [mqtt.js](https://www.npmjs.com/package/mqtt) client.
* Hierarchical Smart Object data model ([IPSO](http://www.ipso-alliance.org/)), which leads to a comprehensive and consistent way in describing real-world gadgets.
* LWM2M-like interfaces for Client/Server interaction.
* Auto handles many REQ/RSP things for you. All you have to do is to plan your _Resources_ well.

<br />
#### Acronyms and Abbreviations
* **Server**: LWMQN server  
* **Client** or **Client Device**: LWMQN client, which is a machine node in the network  
* **MqttNode**: Class exposed by `require('mqtt-node')`  
* **SmartObject**: Class exposed by `require('smartobject')`  
* **qnode**: Instance of MqttNode class  
* **so**: Instance of SmartObject class  
