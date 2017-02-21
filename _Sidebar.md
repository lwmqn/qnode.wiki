##[[Home]]

**Overview**

* [What is LWMQN?](#LWMQN)  
* [Features](#Features)  
* [Installation](#Installation)  
* [Basic Usage](#Basic)  
* [Quick Demo](#Demo)  

**[Major Classes](#Major)**

**[MqttShepherd Class](#MqttShepherdClass)**
* APIs 
    * [new MqttShepherd()](#API_MqttShepherd)
    * [start()](#API_start)
    * [stop()](#API_stop)
    * [reset()](#API_reset)
    * [permitJoin()](#API_permitJoin)
    * [info()](#API_info)
    * [list()](#API_list)
    * [find()](#API_find)
    * [findByMac()](#API_findByMac)
    * [remove()](#API_remove)
    * [announce()](#API_announce)
* Events  
   * [ready](#EVT_ready)
   * [error](#EVT_error)
   * [permitJoining](#EVT_permit)
   * [ind](#EVT_ind)
   * [message](#EVT_message)

**[MqttNode Class](#MqttNodeClass)**
* APIs
   * [readReq()](#API_readReq)
   * [writeReq()](#API_writeReq)
   * [executeReq()](#API_executeReq)
   * [writeAttrsReq()](#API_writeAttrsReq)
   * [discoverReq()](#API_discoverReq)
   * [observeReq()](#API_observeReq)
   * [pingReq()](#API_pingReq)
   * [maintain()](#API_maintain)
   * [dump()](#API_dump)


**Advanced Topics**

   * [Message Encryption](#Encryption)  
   * [Auth Policies](#Auth)  

**Appendix**

   * [Status Code](#StatusCode)  
   * [Debug Messages](#Debug)
   * [Under the Hood(TBD)](#Hood)