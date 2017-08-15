#### enable RPC debug logs

1. show debug logs info(add dub config, versions:["RpcDebug"])

2. close all logs info(add dub config, versions:["UltraHigh"])

3. write logs to file, call tunction:setOutputLogPath("./info.log")

##### log functions
* ﻿module KissRpc.Logs;

1. logInfo(...)
2. logWarning(...)
3. logError(...)
4. logCritical(...)
5. logFatal(...)
*  debug log(versions:["RpcDebug"])
1. deWritefln(...)
2. deWriteln(....)

* setting all logs to file
1. call function: ```setOutputLogPath("./info.log")```

* code demo
```
import KissRpc.Logs;
deWriteln("debug");
logInfo("info");
logError("errro");
```