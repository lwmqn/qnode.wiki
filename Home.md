Welcome to the mqtt-node wiki!

<a name="LWMQN"></a>
<br />
## 1. What is LWMQN

Lightweight MQTT machine network ([**LWMQN**](http://lwmqn.github.io)) is an open source project that follows part of [**OMA LWM2M v1.0**](http://technical.openmobilealliance.org/Technical/technical-information/release-program/current-releases/oma-lightweightm2m-v1-0) specification to meet the minimum requirements of machine network management.  

###Server-side and Client-side Libraries:
   - LWMQN project provides you with a server-side [**mqtt-shepherd**](https://github.com/lwmqn/mqtt-shepherd) library and this machine-side **mqtt-node** library to run your machine network with JavaScript and node.js. By these two libraries and node.js, you can have your own authentication, authorization and encryption subsystems to secure your network easily.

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

<a name="Installation"></a>
<br />
********************************************
## 3. Installation

> $ npm install mqtt-node --save
  
<a name="Basic"></a>
<br />
********************************************
## 4. Basic Usage

Here is a quick example to show you how to use **mqtt-node** and **smartobject** on your machine node:  

* **Step 1**: Import the modules and initialize two humidity sensors and one custom Object within the smart object `so`:
    ```js
    var MqttNode = require('mqtt-node'),
        SmartObject = require('smartobject');

    var so = new SmartObject();

    // Humidity sensor - the first instance
    so.init('humidity', 0, {    // oid = 'humidity', iid = 0
        sensorValue: 20,
        units: 'percent'
    });

    // Humidity sensor - the second instance
    so.init('humidity', 1, {    // oid = 'humidity', iid = 1
        sensorValue: 16,
        units: 'percent'
    });

    // A custom Object with two Resources: myResrc1 and myResrc2
    so.init('myObject', 0, {    // oid = 'myObject', iid = 0
        myResrc1: 20,
        myResrc2: 'hello world!'
    });
    ```
    - You can bundle your smart object into a plugin or a separated module, and then use it like:
    ```js
        var so = require('foo-ipso-temperature-plugin');
        // or
        var so = require('./hal/my_temp_sensor.js');
    ```

* **Step 2**: Create a qnode with a client id and your smart object. And have your 'ready' and 'registered' event listeners:  
    - **'ready'** event fires when the device is ready, but not yet remotely register to a Server.
    - **'registered'** event fires when registration procedure completes successfully, whicn means your device has joined the network and managed by the Server. After a success of registration, you can take the LWMQN Server as a simple MQTT broker. Your device can subscribe to any topic or publish any topic to the network (if authorized).
    ```js
    var qnode = new MqttNode('my_foo_client_id', so);

    qnode.on('ready', function () {
        // You can start to run your local app, such as showing the sensed value on an OLED monitor.
        // To interact with your Resources, simply use the handy APIs provided by SmartObject class.
    });

    qnode.on('registered', function () {
        // Your qnode is now in the network. This event only fires at the first time of qnode registered to the Server.
    });

    qnode.on('login', function () {
        // Your qnode is now ready to accept remote requests from the Server. Don't worry about the 
        // REQ/RSP things, qnode itself will handle them for you.  
    });

    ```

* **Step 3**: Connect and register to a Server, that's it!
    ```js
    qnode.connect('mqtt://192.168.0.2');
    ```

The following example shows how to operate upon this qnode **at server-side** (please go to [mqtt-shepherd](https://github.com/lwmqn/mqtt-shepherd/wiki#Major) document for details):  

```js
var qnode = qserver.find('my_foo_client_id');   // find the registered device by its client id

if (qnode) {
    qnode.readReq('humidity/0/sensorValue', function (err, rsp) {
        if (!err) console.log(rsp);   // { status: 205, data: 20 }
    });

    qnode.readReq('myObject/0/myResrc2', function (err, rsp) {
        if (!err) console.log(rsp);   // { status: 205, data: 'hello world!' }
    });
}
```
  