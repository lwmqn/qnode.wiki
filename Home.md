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
  
********************************************
### Events

<a name="EVT_registered"></a>
********************************************
<br />
#### Event: 'registered'  
Listener: `function () {}`  
Fires when qnode is at its first time of registering to the LWMQN Server successfully. If qnode has registered before, only the 'login' event will be fired at each success of registration.  

<a name="EVT_deregistered"></a>
********************************************
<br />
#### Event: 'deregistered'  
Listener: `function () {}`  
Fires when qnode deregisters from the LWMQN Server successfully.  

<a name="EVT_login"></a>
********************************************
<br />
#### Event: 'login'  
Listener: `function () {}`  
Fires when qnode connects and login to the Server successfully.  

<a name="EVT_logout"></a>
********************************************
<br />
#### Event: 'logout'  
Listener: `function () {}`  
Fires when qnode disconnects and logout from the Server successfully.  

<a name="EVT_reconnect"></a>
********************************************
<br />
#### Event: 'reconnect'  
Listener: `function () {}`  
Fires when qnode starts to reconnect to the Server.  

<a name="EVT_offline"></a>
********************************************
<br />
#### Event: 'offline'  
Listener: `function () {}`  
Fires when qnode loses its connection to the Server, e.g., the Server is down or qnode goes offline.  

<a name="EVT_message"></a>
********************************************
<br />
#### Event: 'message'  
Listener: `function (topic, message, packet) {}`  
Fires when qnode receives a generic publish packet. You should have your own message listener if you'd like to subscribe to generic MQTT topics.  
* `topic` (_String_): topic of the received packet
* `message` (_Buffer_ | _String_): payload of the received packet
* `packet` (_Object_): received packet, as defined in [mqtt-packet](https://github.com/mqttjs/mqtt-packet#publish)

<a name="EVT_error"></a>
********************************************
<br />
#### Event: 'error'
Listener: `function (err) {}`  
* The low-layer errors from mqtt.js will propagate through this event.
* When invoking `connect()` or `close()` methods without a callback, the error occurring in these methods will be fired along with the `error` event instead.
* **Most importantly, if there is no `error` event listener attached on qnode, errors will be rethrown to crash your program.**

<a name="Encryption"></a>
<br />
********************************************
## 6. Message Encryption  

By default, the qnode won't encrypt the message. You can override the encrypt() and decrypt() methods to implement your own message encryption and decryption. If you did, you should implement the encrypt() and decrypt() methods at your Server as well.  

***********************************************
### qnode.encrypt(msg, cb)
Method of encryption. Overridable.  

**Arguments:**  

1. `msg` (_String_ | _Buffer_): The outgoing message.  
2. `cb` (_Function_): `function (err, encrypted) {}`, the callback you should call and pass the encrypted message to it after encryption.  
  

***********************************************
### qnode.decrypt(msg, cb)
Method of decryption. Overridable.  

**Arguments:**  

1. `msg` (_Buffer_): The incoming message which is a raw buffer.  
2. `cb` (_Function_): `function (err, decrypted) {}`, the callback you should call and pass the decrypted message to it after decryption.  
  
***********************************************
**Encryption/Decryption Example:**  

```js
// In this example, I simply encrypt the message with a constant password 'mysecrete'.

qnode.encrypt = function (msg, callback) {
    var msgBuf = new Buffer(msg),
        cipher = crypto.createCipher('aes128', 'mysecrete'),
        encrypted = cipher.update(msgBuf, 'binary', 'base64');
    try {
        encrypted += cipher.final('base64');
        callback(null, encrypted);
    } catch (err) {
        callback(err);
    }
};

qnode.decrypt = function (msg, callback) {
    msg = msg.toString();
    var decipher = crypto.createDecipher('aes128', 'mypassword'),
        decrypted = decipher.update(msg, 'base64', 'utf8');

    try {
        decrypted += decipher.final('utf8');
        callback(null, decrypted);
    } catch (e) {
        // log 'decrytion fails'
        console.log('decrytion fails.');
        callback(e);
    }
};

```

<a name="Debug"></a>
<br />
********************************************
## 7. Debug Messages

Like many node.js modules do, **mqtt-node** utilizes [debug](https://www.npmjs.com/package/debug) module to print out messages that may help in debugging. The namespaces include `mqtt-node`, `mqtt-node:init`, `mqtt-node:request`, and `mqtt-node:msgHdlr`. The `mqtt-node:request` logs requests that qnode sends to the Server, and `mqtt-node:msgHdlr` logs the requests that comes from the Server.  

If you like to print the debug messages, run your app.js with the DEBUG environment variable:

```sh
$ DEBUG=mqtt-node* app.js          # use wildcard to print all mqtt-node messages
$ DEBUG=mqtt-node:msgHdlr app.js   # if you are only interested in mqtt-node:msgHdlr messages
```

Example:

```sh
simen@ubuntu:~/develop/mqtt-node$ DEBUG=mqtt-node* node client
  mqtt-node:init Initialize lwm2mServer object, lifetime: 2000 +0ms
  ...
  mqtt-node qnode created, clientId: test_node_01 +4ms
  mqtt-node:init ip: 192.168.1.102, mac: 00:0c:29:ff:ed:7c, router ip: 192.168.1.1 +20ms
  mqtt-node:init Local init done! Wait for LWMQN network establishment +0ms
  mqtt-node Connect to broker +1s
  mqtt-node:init LWMQN establishing stage 1: register, deregister, and ...
  mqtt-node:request REQ --> register, transId: 1 +2ms
  mqtt-node:msgHdlr REQ <-- ping, transId: 0 +14ms
  mqtt-node:msgHdlr RSP --> ping, transId: 0 +0ms
  mqtt-node:request RSP <-- register, transId: 1, status: 200 +1ms
  mqtt-node:init LWMQN establishing stage 2: notify, update, ping, announce, ...
  mqtt-node:init LWMQN establishing done! - Old client rejoined +0ms
  mqtt-node:msgHdlr REQ <-- read, transId: 1 +12ms
  mqtt-node:msgHdlr REQ <-- read, transId: 2 +0ms
  mqtt-node:msgHdlr REQ <-- read, transId: 3 +1ms
  mqtt-node:msgHdlr REQ <-- read, transId: 4 +0ms
  mqtt-node:msgHdlr REQ <-- read, transId: 5 +0ms
  mqtt-node:msgHdlr REQ <-- read, transId: 6 +0ms
  mqtt-node:msgHdlr RSP --> read, transId: 1, status: 205 +9ms
  mqtt-node:msgHdlr RSP --> read, transId: 2, status: 205 +0ms
  mqtt-node:msgHdlr RSP --> read, transId: 4, status: 205 +3ms
  mqtt-node:msgHdlr RSP --> read, transId: 5, status: 205 +0ms
  mqtt-node:msgHdlr RSP --> read, transId: 6, status: 205 +1ms
  mqtt-node:msgHdlr RSP --> read, transId: 3, status: 205 +29ms
  ...
  mqtt-node:msgHdlr REQ <-- writeAttrs, transId: 15 +6ms
  mqtt-node:msgHdlr RSP --> writeAttrs, transId: 15, status: 204 +12ms
```