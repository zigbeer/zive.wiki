<a name="Overview"></a>
## 1. Overview  

**zive** is a Class that helps you create a _ZigBee Application_. With **zive**, you just need to prepare the ZCL Clusters of your _ZigBee Application_, and it will handle all ZCL messages automatically without the need to deal with by yourself.

<a name="Installation"></a>
<br />
## 2. Installation  

> $ npm install zive --save  

<a name="Usage"></a>
<br />
## 3. Usage  

Here is a quick example to show you how to create your ZigBee Application:  

```js
// Import the Zive Class
var Zive = require('zive');

// Prepare your endpoint information
var epInfo = {
        profId: 260,  // 'HA'
        devId: 257,   // 'dimmableLight'
        discCmds: []
    };

// Prepare your clusters and initialize with its attributes, access control flags, etc.
var Ziee = require('ziee'),
    ziee = new Ziee();

ziee.init('lightingColorCtrl', 'dir', ...);
ziee.init('lightingColorCtrl', 'attrs', ...);
ziee.init('lightingColorCtrl', 'acls', ...);
ziee.init('lightingColorCtrl', 'cmds', ...);

// New a zive instance to be your ZigBee Application
var zive = new Zive(epInfo, ziee);
```

<a name="APIs"></a>
<br />
## 4. APIs  

### Zive Class
Exposed by `require('zive')`.  

<a name="API_zive"></a>
<br />
*************************************************
### new Zive(epInfo, clusters)
Create a new instance of `Zive` class. This document will use `zive` to denote the instance of this class. A `zive` represents a _ZigBee Application_.  

**Arguments:**  

1. `epInfo` (_Object_): Endpoint information. The following table shows the `epInfo` properties.
2. `clusters` (_Object_): ZCL Clusters. Please refer to [ziee](https://github.com/zigbeer/ziee) for how to create clusters in your application.

| Property | Type   | Mandatory | Description           |
|----------|--------|-----------|-----------------------|
| profId   | Number | required  | Profile ID            |
| devId    | Number | required  | Device ID             |
| discCmds | Array  | optional  | Discoverable Commands |

**Returns**  

* (_Object_): zive

**Example:**  

```js
var Zive = require('zive'),
    Ziee = require('ziee');

var epInfo = {
        profId: 260,  // 'HA'
        devId: 257,   // 'dimmableLight'
        discCmds: []
    },
    ziee = new Ziee();

ziee.init(...);

var zive = new Zive(epInfo, ziee);
```

<a name="API_found"></a>
<br />
*************************************************
### foundation(dstAddr, dstEpId, cId, cmd, zclData[, cfg], callback)  
Send ZCL foundation command to another endpoint. Response will be passed through second argument of the callback.  

**Arguments:**  

1. `dstAddr` (_String_ | _Number_): Address of the destination device. `dstAddr` will be taken as an IEEE address if it is given with a string, or a network address if it is given with a number.  
2. `dstEpId` (_Number_): The endpoint id of the destination device.  
3. `cId` (_String_ | _Number_): [Cluster id](https://github.com/zigbeer/zcl-id/wiki#Table), i.e. `'genBasic'`, `0`, `'genOnOff'`, `6`.  
4. `cmd` (_String_ | _Number_): [ZCL foundation command id](https://github.com/zigbeer/zcl-packet/wiki/6.-Appendix#FoundCmdTbl), i.e. `'read'`, `0`, `'discover'`, `12`.  
5. `zclData` (_Object_ | _Array_): ZCL data, which depends on the specified command. Please see [ZCL Foundation Command Reference Tables](https://github.com/zigbeer/zcl-packet/wiki/6.-Appendix#FoundCmdTbl) for `zclData` format of different foundation command.  
6. `cfg` (_Object_): The following description shows the detail of `cfg` properties.  
    - `manufSpec` (_Number_): Tells if this is a manufacturer-specific command. Default is `0`.  
    - `direction` (_Number_): Tells whether a command is sent from client-to-server (c2s) or from server-to-client (s2c). Default is `1` to send command from server-to-client.  
    - `disDefaultRsp` (_Number_): Disable default response. Default is `0` to enable the default response.  
7. `callback` (_Function_): `function (err, rsp) { }`. Get called when receive the response of foundation command. Please refer to [**Payload** in foundation command table](https://github.com/zigbeer/zcl-packet/wiki/6.-Appendix#FoundCmdTbl) to learn more about the `rsp` object.  

**Returns**  

* (_None_)

**Example:**  

```js
zive.foundation(0x1234, 1, 'genBasic', 'read', [ { attrId: 3 }, { attrId: 4 } ], function (err, rsp) {
    if (!err)
        console.log(rsp);
// [
//     {
//         attrId: 3,     // hwVersion
//         status: 0,     // success
//         dataType: 32,  // uint8
//         attrData: 0
//     },
//     {
//         attrId: 4,     // manufacturerName
//         status: 0,     // success
//         dataType: 66,  // charStr
//         attrData: 'TexasInstruments'
//     }
// ]
});
```

<a name="API_func"></a>
<br />
*************************************************
### functional(dstAddr, dstEpId, cId, cmd, zclData[, cfg], callback)  
Send ZCL functional command to another endpoint. The response will be passed to the second argument of the callback.  

**Arguments:**  

1. `dstAddr` (_String_ | _Number_): Address of the destination device. `dstAddr` will be taken as an IEEE address if it is given with a string, or a network address if it is given with a number.  
2. `dstEpId` (_Number_): The endpoint id of the destination device.  
3. `cId` (_String_ | _Number_): [Cluster id](https://github.com/zigbeer/zcl-id/wiki#Table).  
4. `cmd` (_String_ | _Number_): [ZCL functional command id](https://github.com/zigbeer/zcl-packet/wiki/6.-Appendix#FuncCmdTbl).  
5. `zclData` (_Object_ | _Array_): ZCL data, which depends on the specified command. Please see [ZCL Functional Command Reference Table](https://github.com/zigbeer/zcl-packet/wiki/6.-Appendix#FuncCmdTbl) for `zclData` format of different functional command.  
6. `cfg` (_Object_): The following description shows the detail of `cfg` properties.  
    - `manufSpec` (_Number_): Tells if this is a manufacturer-specific command. Default is `0`.  
    - `direction` (_Number_): Tells whether a command is sent from client-to-server (c2s) or from server-to-client (s2c). Default is `1` to send command from server-to-client.  
    - `disDefaultRsp` (_Number_): Disable default response. Default is `0` to enable the default response.  
7. `callback` (_Function_): `function (err, rsp) { }`. Get called when receive the response of functional command. Please refer to [**Arguments** in functional command table](https://github.com/zigbeer/zcl-packet/wiki/6.-Appendix#FuncCmdTbl) to learn more about the functional command `rsp` object.  

**Returns**  

* (_None_)

**Example:**  

```js
zive.functional('0x00124b0001ce4beb', 1, 'lightingColorCtrl', 'moveHue', { movemode: 20, rate: 50 }, function (err, rsp) {
    if (!err)
        console.log(rsp);
// This example receives a 'defaultRsp'
// {
//     cmdId: 2,
//     statusCode: 0
// }
});
```