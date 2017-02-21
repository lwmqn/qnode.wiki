##[[Home]]

**Overview**

* [What is LWMQN?](#LWMQN)  
* [Features](#Features)  
* [Installation](#Installation)  

**Basic Usage**
   * [Step 1](#API_MqttNode): Init sensors
   * [Step 2](#API_getSmartObject): Create a client
   * [Step 3](#API_getSmartObject): Connect to server

**[MqttNodeClass](#MqttNodeClass)**
* Basic APIs 
   * [new MqttNode()](#API_MqttNode)
   * [getSmartObject()](#API_getSmartObject)
   * [isConnected()](#API_isConnected)
   * [setDevAttrs() ](#API_setDevAttrs) -- _**Deprecated**_
* Networking APIs 
   * [connect()](#API_connect)
   * [close()](#API_close)
   * [register()](#API_register)
   * [deregister()](#API_deregister)
   * [update()](#API_update)
   * [checkout()](#API_checkout)
   * [checkin()](#API_checkin)
   * [notify()](#API_notify)
   * [ping()](#API_ping)
* Generic MQTT Interfaces 
   * [publish()](#API_publish)
   * [subscribe()](#API_subscribe)
   * [unsubscribe()](#API_unsubscribe)
* Events  
   * ['registered'](#EVT_registered)
   * ['deregistered'](#EVT_deregistered)
   * ['login'](#EVT_login)
   * ['logout'](#EVT_logout)
   * ['offline'](#EVT_offline)
   * ['reconnect'](#EVT_reconnect)
   * ['message'](#EVT_message)
   * ['error'](#EVT_error)

**Advanced Topics**

   * [Message Encryption](#Encryption)  

**Appendix**

   * [Status Code](#StatusCode)  
   * [Debug Messages](#Debug)
   * [Under the Hood(TBD)](#Hood)