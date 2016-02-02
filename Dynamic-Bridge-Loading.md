_NOTE: Bridge loading functionality was changed as of OpenMAMA version 2.4.0 onwards. These changes must be implemented for middleware and payload bridges to remain compatible with OpenMAMA going forward._

* [[Middleware bridge loading|Dynamic-Bridge-Loading#middleware-bridge-loading]]
* [[Payload Bridge Loading|Dynamic-Bridge-Loading#payload-bridge-loading]]
* [[Migrating bridges to dynamic loading implementation|Dynamic-Bridge-Loading#migrating-bridges-to-dynamic-loading-implementation]]
 * [[Middleware Bridges|Dynamic-Bridge-Loading#middleware-bridges]]
   * [[bridge initialization (bridge.c)|Dynamic-Bridge-Loading#bridge-initialization-bridgec]]
    * [[Function exports|Dynamic-Bridge-Loading#function-exports]]
 * [[Payload Bridges|Dynamic-Bridge-Loading#payload-bridges]]
   * [[bridge initialization (payload.c)|Dynamic-Bridge-Loading#bridge-initialization-payloadc]]
    * [[Function exports|Dynamic-Bridge-Loading#function-exports-1]]

Previously, it was the responsibility of the bridge developer to handle the allocation and clean-up of loaded bridges.
This has been deprecated in favour of dynamic bridge loading. This means that the new procedure for bridge loading is as follows:


## Middleware bridge loading
- `mama_loadBridge()` will search for a shared object named `mama[MIDDLEWARE_NAME]impl.so` on the path and load it.
- At this time, the shared object will be searched for a function definition named `[MIDDLEWARE_NAME]_init()`. If this is not found loading will fail!
- If the _init function is found, **OpenMAMA will allocate a allocate a middleware bridge struct** and place it in the global searchable table
  `gImpl.middlewares` (as well as append it onto a convenience list `gImpl.middlewares.byIndex`). Note that in reality the bridge struct is wrapped in 
   a `mamaMiddlewareLib` struct. This is so that additional information (such as the default payload to use) can be associated with a loaded middleware
   bridge.
- Once the bridge has been successfully loaded, mama will query it for the default payload id to associate it with (stored internally in the entitlementLib object).
  This will be done by a call to `bridgeGetDefaultPayloadId` which should be implemented by the bridge. 
- Finally, [`mamaInternal_registerMiddlewareFunctions`](https://github.com/OpenMAMA/OpenMAMA/blob/next/mama/c_cpp/src/c/registerfunctions.c#L31) will be called 
  to register function pointers used by mama to map to bridge implementation functions in the shared object. This function definition  is a good reference for 
  which functions must be implemented in a middleware bridge and which are optional.


## Payload Bridge Loading
Similarly to middleware bridges above:
- Payload bridges are allocated by mama.
- A shared object named  `mama[PAYLOAD_NAME]impl.so` is searched for and loaded.
- A `[PAYLOAD_NAME]Payload_init()` function is searched for in the .so and called.
- [`mamaInternal_registerPayloadFunctions`](https://github.com/OpenMAMA/OpenMAMA/blob/next/mama/c_cpp/src/c/registerfunctions.c#L154) is called to map
  function definitions (again, this is a good reference for which payload bridge implementations are mandatory and optional).

This will automatically be done for each of the default payload's specified for each loaded middleware. Alternatively a payload may be loaded using the `mama_loadPayload()` function.


## Migrating bridges to dynamic loading implementation
For both the middleware and payload implementations, we will be using the qpid bridges as an example.
### Middleware Bridges
#### bridge initialization (bridge.c)
The older 'legacy' method lo loading the qpid bridge was done using ['qpidBridge_createImpl'](https://github.com/OpenMAMA/OpenMAMA/blob/next/mama/c_cpp/src/c/bridge/qpid/bridge.c#L64)
It was responsible for allocating the memory for the bridge implementation:
```
    /* Create the wrapping MAMA bridge */
    bridge = (mamaBridgeImpl*) calloc (1, sizeof (mamaBridgeImpl));
    if (NULL == bridge)
    {
        mama_log (MAMA_LOG_LEVEL_SEVERE, "qpidBridge_createImpl(): "
                "Could not allocate memory for MAMA bridge implementation.");
        *result = NULL;
        return;
    }
```
... registering the bridge function pointers (done through the macro call):
```
    /* Populate the bridge impl structure with the function pointers */
    INITIALIZE_BRIDGE (bridge, qpid);
```
... and finally setting the (now allocated) bridge struct to the (returned) global bridge object.
```
    /* Return the newly created bridge */
    *result = (mamaBridge) bridge;
}
```


Now, simply by adding a [`qpidBridge_init`](https://github.com/OpenMAMA/OpenMAMA/blob/next/mama/c_cpp/src/c/bridge/qpid/bridge.c#L92) method, we change the qpid bridge to be managed by OpenMAMA:
```
mama_status qpidBridge_init (void)
{
    mama_status status = MAMA_STATUS_OK;
    /* The Qpid bridge actually doesn't need to begin any initialisation at this
     * stage, thus can ignore this function.
     */

    return status;
}
```
Obviously, depending on how the bridge works internally there may be more needing done in the `_init` method, but in the case of qpid nothing is actually 
required as it doesn't store any state within the bridge object. Basically, anything that was carried out in the `_create` method **with the exception of allocating the bridge object**
should be moved into  `_init` as **`_create` will no longer be called**.
#### Function exports
For compatibility with windows, all functions being mapped in the bridge need to be properly exported. This is done through the use of the `MAMAExpBridgeDLL` macro e.g.
```
MAMAExpBridgeDLL            #<-- Add decorator here for all functions to be loaded from the shared object.  
mama_status
qpidmsgPayload_createImpl      (mamaPayloadBridge* result, char* identifier);
```

### Payload Bridges
#### bridge initialization (payload.c)
Similarly to the middleware bridge, [`qpidmsgPayload_createImpl`](https://github.com/OpenMAMA/OpenMAMA/blob/next/mama/c_cpp/src/c/payload/qpidmsg/payload.c#L506) was responsible for allocating the payload bridge:
```
    mamaPayloadBridgeImpl* impl = NULL;

    impl = (mamaPayloadBridgeImpl*) calloc (1, sizeof (mamaPayloadBridgeImpl));
```
...  registering the function pointers:
```
    /* Initialize the virtual function table (see payloadbridge.h) */
    INITIALIZE_PAYLOAD_BRIDGE (impl, qpidmsg);
```
... and returning the allocated bridge object:
```
    *result     = (mamaPayloadBridge)impl;
```
It also was responsible for setting the identifying character used for the payload:
```
    *result     = (mamaPayloadBridge)impl;
```
Now, to port this functionality to our new dynamic loading mechanism, we add a [`qpidmsgPayload_init`](https://github.com/OpenMAMA/OpenMAMA/blob/next/mama/c_cpp/src/c/payload/qpidmsg/payload.c#L532) function:
```
mama_status
qpidmsgPayload_init (char* identifier)
{
    *identifier = (char)MAMA_PAYLOAD_QPID;

    return MAMA_STATUS_OK;
}
```
Again, the only functionality actually needing porting was setting the identifying character, as **OpenMAMA will carry out the bridge allocation**.
#### Function exports
Similarly to the middleware bridges, any function being loaded from the shared objects should use the `MAMAExpBridgeDLL` macro to ensure proper loading across all platforms e.g.
```
MAMAExpBridgeDLL            #<-- Add decorator here for all functions to be loaded from the shared object.
mama_status
qpidmsgPayload_createImpl      (mamaPayloadBridge* result, char* identifier);
```