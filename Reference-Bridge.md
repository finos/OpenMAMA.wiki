* [referenceBridgeFunctions.h](Reference Bridge#referenceBridgeFunctions.h)
* [bridge.c](Reference Bridge#bridce.c)
* [inbox.c](Reference Bridge#inbox.c)
* [io.c](Reference Bridge#io.c)
* [msg.c](Reference Bridge#msg.c)
* [publisher.c](Reference Bridge#publisher.c)
* [queue.c](Reference Bridge#queue.c)

This is an example illustrating the structure of a middleware bridge. Please note that this is an initial version and will be further developed to include sudo code and information on the intended use of each function.

# referenceBridgeFunctions.h
```
 #include <mama/mama.h>
 #include <bridge.h>
 
 #if defined(__cplusplus)
 extern "C" {
 #endif
 
 /*Definitions for all of the bridge functions which will be used by the
  *             MAMA code when delegating calls to the bridge         */
 
  /*=========================================================================
   =                    Functions for the bridge                           =
   =========================================================================*/
 MAMAExpDLL
 extern void
 refBridge_createImpl (mamaBridge* result);
 
 extern const char*
 refBridge_getVersion (void);
 
 mama_status
 refBridge_getDefaultPayloadId (char***name, char** id);
 
 extern mama_status
 refBridge_open (mamaBridge bridgeImpl);
 
 extern mama_status
 refBridge_close (mamaBridge bridgeImpl);
 
 extern mama_status
 refBridge_start (mamaQueue defaultEventQueue);
 
 extern mama_status
 refBridge_stop (mamaQueue defaultEventQueue);
 
 extern const char*
 refBridge_getName (void);
 
 
 /*=========================================================================
   =                    Functions for the mamaQueue                        =
   =========================================================================*/
 extern mama_status
 refBridgeMamaQueue_create (queueBridge *queue, mamaQueue parent);
 
 extern mama_status
 refBridgeMamaQueue_create_usingNative (queueBridge *queue, 
                                        mamaQueue    parent, 
                                        void*        nativeQueue);
 
 extern mama_status
 refBridgeMamaQueue_destroy (queueBridge queue);
 
 extern mama_status
 refBridgeMamaQueue_getEventCount (queueBridge queue, size_t* count);
 
 extern mama_status
 refBridgeMamaQueue_dispatch (queueBridge queue);
 
 extern mama_status
 refBridgeMamaQueue_timedDispatch (queueBridge queue, uint64_t timeout);
 
 extern mama_status
 refBridgeMamaQueue_dispatchEvent (queueBridge queue);
 
 extern mama_status
 refBridgeMamaQueue_enqueueEvent (queueBridge        queue,
                                  mamaQueueEnqueueCB callback,
                                  void*              closure);
 
 extern mama_status
 refBridgeMamaQueue_stopDispatch (queueBridge queue);
 
 extern mama_status
 refBridgeMamaQueue_setEnqueueCallback (queueBridge        queue,
                                        mamaQueueEnqueueCB callback,
                                        void*              closure);
 
 extern mama_status
 refBridgeMamaQueue_removeEnqueueCallback (queueBridge queue);
 
 extern mama_status
 refBridgeMamaQueue_getNativeHandle (queueBridge  queue,
                                     void**       result);
 
 extern mama_status
 refBridgeMamaQueue_setLowWatermark (queueBridge  queue,
                                     size_t       lowWatermark);
 extern mama_status
 refBridgeMamaQueue_setHighWatermark (queueBridge queue,
                                      size_t      highWatermark);
 
 
 /*=========================================================================
   =                    Functions for the mamaTransport                    =
   =========================================================================*/
 extern int
 refBridgeMamaTransport_isValid (transportBridge transport);
 
 extern mama_status
 refBridgeMamaTransport_destroy (transportBridge transport);
 
 extern mama_status
 refBridgeMamaTransport_create (transportBridge* result,
                                const char*      name,
                                mamaTransport    parent);
 extern mama_status
 refBridgeMamaTransport_findConnection (transportBridge* transports,
                                        int              numTransports,
                                        mamaConnection*  result,
                                        const char*      ipAddress,
                                        uint16_t         port);
 extern mama_status
 refBridgeMamaTransport_getAllConnections (transportBridge*  transports,
                                           int               numTransports,
                                           mamaConnection**  result,
                                           uint32_t*         len);
 
 extern mama_status
 refBridgeMamaTransport_getAllConnectionsForTopic (
                                              transportBridge* transports,
                                              int              numTransports,
                                              const char*      topic,
                                              mamaConnection** result,
                                              uint32_t*        len);
 extern mama_status
 refBridgeMamaTransport_freeAllConnections (transportBridge*  transports,
                                            int               numTransports,
                                            mamaConnection*   connections,
                                            uint32_t          len);
 extern mama_status
 refBridgeMamaTransport_getAllServerConnections (
                                         transportBridge*       transports,
                                         int                    numTransports,
                                         mamaServerConnection** result,
                                         uint32_t*              len);
 
 extern mama_status
 refBridgeMamaTransport_freeAllServerConnections (
                                         transportBridge*       transports,
                                         int                    numTransports,
                                         mamaServerConnection*  connections,
                                         uint32_t               len);
 
 extern mama_status
 refBridgeMamaTransport_getNumLoadBalanceAttributes (
                                     const char* name,
                                     int*        numLoadBalanceAttributes);
 extern mama_status
 refBridgeMamaTransport_getLoadBalanceSharedObjectName (
                                     const char*  name,
                                     const char** loadBalanceSharedObjectName);
 
 extern mama_status
 refBridgeMamaTransport_getLoadBalanceScheme (const char*    name,
                                              tportLbScheme* scheme);
 
 extern mama_status
 refBridgeMamaTransport_sendMsgToConnection (
                                     transportBridge transport,
                                     mamaConnection  connection,
                                     mamaMsg         msg,
                                     const char*     topic);
 extern mama_status
 refBridgeMamaTransport_isConnectionIntercepted (
                                     mamaConnection connection,
                                     uint8_t*       result);
 
 extern mama_status
 refBridgeMamaTransport_installConnectConflateMgr (
                                     transportBridge       transport,
                                     mamaConflationManager mgr,
                                     mamaConnection        connection,
                                     conflateProcessCb     processCb,
                                     conflateGetMsgCb      msgCb);
 
 extern mama_status
 refBridgeMamaTransport_uninstallConnectConflateMgr (
                                     transportBridge       transport,
                                     mamaConflationManager mgr,
                                     mamaConnection        connection);
 
 extern mama_status
 refBridgeMamaTransport_startConnectionConflation (
                                     transportBridge        transport,
                                     mamaConflationManager  mgr,
                                     mamaConnection         connection);
 
 extern mama_status
 refBridgeMamaTransport_requestConflation (transportBridge* transports,
                                           int              numTransports);
 extern mama_status
 refBridgeMamaTransport_requestEndConflation (transportBridge* transports,
                                              int              numTransports);
 
 extern mama_status
 refBridgeMamaTransport_getNativeTransport (transportBridge transport,
                                            void**          result);
 extern mama_status
 refBridgeMamaTransport_getNativeTransportNamingCtx (transportBridge transport,
                                                     void**          result);
 
 extern mama_status 
 refBridgeMamaTransport_forceClientDisconnect (transportBridge* transports,
                                               int              numTransports,
                                               const char*      ipAddress,
                                               uint16_t         port);
 
 
 /*=========================================================================
   =                    Functions for the mamaSubscription                 =
   =========================================================================*/
 extern mama_status refBridgeMamaSubscription_create (
                                 subscriptionBridge* subsc_,
                                 const char*         source,
                                 const char*         symbol,
                                 mamaTransport       transport,
                                 mamaQueue           queue,
                                 mamaMsgCallbacks    callback,
                                 mamaSubscription    subscription,
                                 void*               closure );
 
 extern mama_status
 refBridgeMamaSubscription_createWildCard (
                                 subscriptionBridge* subsc_,
                                 const char*         source,
                                 const char*         symbol,
                                 mamaTransport       transport,
                                 mamaQueue           queue,
                                 mamaMsgCallbacks    callback,
                                 mamaSubscription    subscription,
                                 void*               closure );
 
 extern mama_status refBridgeMamaSubscription_mute
                                 (subscriptionBridge subscriber);
 
 extern  mama_status refBridgeMamaSubscription_destroy
                                 (subscriptionBridge subscriber);
 
 extern int refBridgeMamaSubscription_isValid
                                 (subscriptionBridge bridge);
 
 extern mama_status refBridgeMamaSubscription_getSubject
                                 (subscriptionBridge subscriber,
                                  const char**       subject);
 
 extern int refBridgeMamaSubscription_hasWildcards
                                 (subscriptionBridge subscriber);
 
 extern mama_status refBridgeMamaSubscription_getPlatformError
                                 (subscriptionBridge subsc, void** error);
 
 extern mama_status refBridgeMamaSubscription_setTopicClosure
                                 (subscriptionBridge subsc, void* closure);
 
 extern mama_status refBridgeMamaSubscription_muteCurrentTopic
                                 (subscriptionBridge subsc);
 
 extern int refBridgeMamaSubscription_isTportDisconnected
                                 (subscriptionBridge subsc);
 
 
 /*=========================================================================
   =                    Functions for the mamaTimer                        =
   =========================================================================*/
 extern mama_status refBridgeMamaTimer_create (timerBridge* timer,
                                               void*        nativeQueueHandle,
                                               mamaTimerCb  action,
                                               mamaTimerCb  onTimerDestroyed,
                                               mama_f64_t   interval,
                                               mamaTimer    parent,
                                               void*        closure);
 
 extern mama_status refBridgeMamaTimer_destroy (timerBridge timer);
 
 extern mama_status refBridgeMamaTimer_reset (timerBridge timer);
 
 extern mama_status refBridgeMamaTimer_setInterval (timerBridge timer,
                                                    mama_f64_t  interval);
 
 extern mama_status refBridgeMamaTimer_getInterval (timerBridge timer,
                                                    mama_f64_t* interval);
 
 
 /*=========================================================================
   =                    Functions for the mamaIo                           =
   =========================================================================*/
 extern mama_status
 refBridgeMamaIo_create (ioBridge*   result,
                         void*       nativeQueueHandle,
                         uint32_t    descriptor,
                         mamaIoCb    action,
                         mamaIoType  ioType,
                         mamaIo      parent,
                         void*       closure);
 
 extern mama_status
 refBridgeMamaIo_destroy (ioBridge io);
 
 extern mama_status
 refBridgeMamaIo_getDescriptor (ioBridge io, uint32_t* result);
 
 
 /*=========================================================================
   =                    Functions for the mamaPublisher                    =
   =========================================================================*/
 extern mama_status 
 refBridgeMamaPublisher_createByIndex (
                                publisherBridge*  result,
                                mamaTransport     tport,
                                int               tportIndex,
                                const char*       topic,
                                const char*       source,
                                const char*       root,
                                void*             nativeQueueHandle,
                                mamaPublisher     parent);
 
 extern mama_status
 refBridgeMamaPublisher_create (publisherBridge* result,
                                mamaTransport    tport,
                                const char*      topic,
                                const char*      source,
                                const char*      root,
                                void*            nativeQueueHandle,
                                mamaPublisher    parent);
 
 extern mama_status
 refBridgeMamaPublisher_destroy (publisherBridge publisher);
 
 extern mama_status
 refBridgeMamaPublisher_send (publisherBridge publisher, mamaMsg msg);
 
 extern mama_status
 refBridgeMamaPublisher_sendReplyToInbox (publisherBridge publisher,
                                          mamaMsg         request,
                                          mamaMsg         reply);
 
 extern mama_status
 refBridgeMamaPublisher_sendFromInbox (publisherBridge publisher,
                                       mamaInbox       inbox,
                                       mamaMsg         msg);
 extern mama_status
 refBridgeMamaPublisher_sendFromInboxByIndex (publisherBridge publisher,
                                              int             tportIndex,
                                              mamaInbox       inbox,
                                              mamaMsg         msg);
 extern mama_status
 refBridgeMamaPublisher_sendReplyToInboxHandle (publisherBridge publisher,
                                                void *          wmwReply,
                                                mamaMsg         reply);
 
 
 /*=========================================================================
   =                    Functions for the mamaInbox                        =
   =========================================================================*/
 extern mama_status
 refBridgeMamaInbox_create (
             inboxBridge*             bridge,
             mamaTransport            tport,
             mamaQueue                queue,
             mamaInboxMsgCallback     msgCB,
             mamaInboxErrorCallback   errorCB,
             mamaInboxDestroyCallback onInboxDestroyed,
             void*                    closure,
             mamaInbox                parent);
 
 extern mama_status
 refBridgeMamaInbox_createByIndex (
             inboxBridge*             bridge,
             mamaTransport            tport,
             int                      tportIndex,
             mamaQueue                queue,
             mamaInboxMsgCallback     msgCB,
             mamaInboxErrorCallback   errorCB,
             mamaInboxDestroyCallback onInboxDestroyed,
             void*                    closure,
             mamaInbox                parent);
 
 extern mama_status
 refBridgeMamaInbox_destroy (inboxBridge inbox);
 
 
 /*=========================================================================
   =                    Functions for the mamaMsg                           =
   =========================================================================*/
 extern mama_status
 refBridgeMamaMsg_create (msgBridge* msg, mamaMsg parent);
 
 extern int
 refBridgeMamaMsg_isFromInbox (msgBridge msg);
 
 extern mama_status
 refBridgeMamaMsg_destroy (msgBridge msg, int destroyMsg);
 
 extern mama_status
 refBridgeMamaMsg_destroyMiddlewareMsg (msgBridge msg);
 
 extern mama_status
 refBridgeMamaMsg_detach (msgBridge msg);
 
 extern mama_status
 refBridgeMamaMsg_getPlatformError (msgBridge msg, void** error);
 
 extern mama_status
 refBridgeMamaMsg_setSendSubject (msgBridge   msg,
                                  const char* symbol,
                                  const char* subject);
 
 extern mama_status
 refBridgeMamaMsg_getNativeHandle (msgBridge msg, void** result);
 
 extern mama_status
 refBridgeMamaMsg_duplicateReplyHandle (msgBridge msg, void** result);
 
 extern mama_status
 refBridgeMamaMsg_copyReplyHandle (void* src, void** dest);
 
 extern mama_status
 refBridgeMamaMsg_destroyReplyHandle (void* result);
 
 extern mama_status
 refBridgeMamaMsgImpl_setReplyHandle (msgBridge msg, void* result);
 
 extern mama_status
 refBridgeMamaMsgImpl_setReplyHandleAndIncrement (msgBridge msg, void* result);
 
 extern mama_status
 refBridgeMamaMsgImpl_setAttributesAndSecure (msgBridge msg, void* attributes, uint8_t secure);
 
```

# bridge.c
```
  #define BRIDGE_VERSION "1.0"
 #define BRIDGE_NAME "ref"
 
 #include "referencebridgefunctions.h"
 #include <mama/mama.h>
 #include <timers.h>
 #include <queueimpl.h>
 
  /*=========================================================================
   =                         Mandatory Functions                            =
   =========================================================================*/
 
 void refBridge_createImpl (mamaBridge* result)
 {
 }
 
 
 const char*
 refBridge_getVersion (void)
 {
     return BRIDGE_VERSION;
 }
 
 
 const char*
 refBridge_getName (void)
 {
     return BRIDGE_NAME;
 }
 
 
 mama_status
 refBridge_getDefaultPayloadId (char***name, char** id)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridge_open (mamaBridge bridgeImpl)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridge_close (mamaBridge bridgeImpl)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridge_start(mamaQueue defaultEventQueue)
 {
    return MAMA_STATUS_PLATFORM;
     
 }
 
 
 mama_status
 refBridge_stop(mamaQueue defaultEventQueue)
 {
    return MAMA_STATUS_PLATFORM;
 }
```

# inbox.c
```c
 #include <uuid/uuid.h>
 #include <mama/mama.h>
 #include <bridge.h>
 #include <string.h>
 #include "referencebridgefunctions.h"
 
 typedef struct refInboxImpl
 {
     mamaSubscription          mSubscription;
     void*                     mClosure;
     mamaInboxMsgCallback      mMsgCB;
     mamaInboxErrorCallback    mErrCB;
     mamaInboxDestroyCallback  mOnInboxDestroyed;
     mamaInbox                 mParent;
 } refInboxImpl;
 
  /*=========================================================================
   =                         Mandatory Functions                            =
   =========================================================================*/
 
 mama_status
 refBridgeMamaInbox_createByIndex (inboxBridge*             bridge,
                                   mamaTransport            transport,
                                   int                      tportIndex,
                                   mamaQueue                queue,
                                   mamaInboxMsgCallback     msgCB,
                                   mamaInboxErrorCallback   errorCB,
                                   mamaInboxDestroyCallback onInboxDestroyed,
                                   void*                    closure,
                                   mamaInbox                parent)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaInbox_create (inboxBridge*             bridge,
                            mamaTransport            transport,
                            mamaQueue                queue,
                            mamaInboxMsgCallback     msgCB,
                            mamaInboxErrorCallback   errorCB,
                            mamaInboxDestroyCallback onInboxDestroyed,
                            void*                    closure,
                            mamaInbox                parent)
 {
     return refBridgeMamaInbox_createByIndex (bridge,
                                              transport,
                                              0,
                                              queue,
                                              msgCB,
                                              errorCB,
                                              onInboxDestroyed,
                                              closure,
                                              parent);
 }
 
 
 mama_status
 refBridgeMamaInbox_destroy (inboxBridge inbox)
 {
     return MAMA_STATUS_PLATFORM;
 }
```

# io.c
```c
 #include <mama/mama.h>
 #include <mama/io.h>
 #include <bridge.h>
 #include "referencebridgefunctions.h"
 
  /*=========================================================================
   =                        Reccomended Functions                           =
   =========================================================================*/
 
 mama_status
 refBridgeMamaIo_create(ioBridge*   result,
                        void*       nativeQueueHandle,
                        uint32_t    descriptor,
                        mamaIoCb    action,
                        mamaIoType  ioType,
                        mamaIo      parent,
                        void*       closure)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaIo_destroy (ioBridge io)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaIo_getDescriptor (ioBridge io, uint32_t *result)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
```

# msg.c
```c
 #include <stdlib.h>
 #include <string.h>
 #include <mama/mama.h>
 #include <msgimpl.h>
 #include "referencebridgefunctions.h"
 
  /*=========================================================================
   =                        Reccomended Functions                           =
   =========================================================================*/
 
 mama_status
 refBridgeMamaMsg_create (msgBridge* msg, mamaMsg parent)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsg_destroy (msgBridge msg, int destroyMsg)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsg_destroyMiddlewareMsg (msgBridge msg)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsg_detach (msgBridge msg)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsg_getPlatformError (msgBridge msg, void** error)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsgImpl_setReplyHandle (msgBridge msg, void* result)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsgImpl_setReplyHandleAndIncrement (msgBridge msg, void* result)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 int
 refBridgeMamaMsg_isFromInbox (msgBridge msg)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsg_setSendSubject (msgBridge  msg,
                                 const char* symbol,
                                 const char* subject)
 { 
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsg_getNativeHandle (msgBridge msg, void** result)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsg_duplicateReplyHandle (msgBridge msg, void** result)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsg_copyReplyHandle (void* src, void** dest)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsg_destroyReplyHandle (void* result)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaMsgImpl_setAttributesAndSecure (msgBridge msg, void* attributes, uint8_t secure)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }

# publisher.c
```c
 #include <string.h>
 #include <mama/mama.h>
 #include <mama/inbox.h>
 #include <mama/publisher.h>
 #include <bridge.h>
 #include <inboximpl.h>
 #include "referencebridgefunctions.h"
 
 typedef struct refPublisherBridge
 {
     mamaTransport  mTransport;
     const char*    mTopic;
     const char*    mSource;
     const char*    mRoot;
     char*          mSubject;
 } refPublisherBridge;
 
  /*=========================================================================
   =                         Mandatory Functions                            =
   =========================================================================*/
 
 mama_status
 refBridgeMamaPublisher_createByIndex (publisherBridge*  result,
                                       mamaTransport     tport,
                                       int               tportIndex,
                                       const char*       topic,
                                       const char*       source,
                                       const char*       root,
                                       void*             nativeQueueHandle,
                                       mamaPublisher     parent)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaPublisher_create (publisherBridge*  result,
                                mamaTransport     tport,
                                const char*       topic,
                                const char*       source,
                                const char*       root,
                                void*             nativeQueueHandle,
                                mamaPublisher     parent)
 {
     return refBridgeMamaPublisher_createByIndex (result,
                                                  tport,
                                                  0,
                                                  topic,
                                                  source,
                                                  root,
                                                  nativeQueueHandle,
                                                  parent);
 }
 
 
 
 mama_status
 refBridgeMamaPublisher_send (publisherBridge publisher, mamaMsg msg)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaPublisher_sendReplyToInbox (publisherBridge   publisher,
                                          mamaMsg           request,
                                          mamaMsg           reply)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaPublisher_destroy (publisherBridge publisher)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaPublisher_sendFromInboxByIndex (publisherBridge  publisher,
                                              int              tportIndex,
                                              mamaInbox        inbox,
                                              mamaMsg          msg)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaPublisher_sendFromInbox (publisherBridge  publisher,
                                       mamaInbox        inbox,
                                       mamaMsg          msg)
 {
     return refBridgeMamaPublisher_sendFromInboxByIndex (
                                             publisher, 0, inbox, msg);
 }
 
  /*=========================================================================
   =                        Reccomended Functions                           =
   =========================================================================*/
 
 mama_status
 refBridgeMamaPublisher_sendReplyToInboxHandle (publisherBridge  publisher,
                                                void *           inbox,
                                                mamaMsg          reply)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
```
# queue.c
```c
 #include <mama/mama.h>
 #include <bridge.h>
 #include "referencebridgefunctions.h"
 #include <wombat/queue.h>
 
  /*=========================================================================
   =                         Mandatory Functions                            =
   =========================================================================*/
 
 mama_status
 refBridgeMamaQueue_create (queueBridge*  queue,
                            mamaQueue     parent)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaQueue_destroy (queueBridge queue)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaQueue_dispatch (queueBridge queue)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaQueue_timedDispatch (queueBridge queue, uint64_t timeout)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaQueue_dispatchEvent (queueBridge queue)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaQueue_enqueueEvent (queueBridge      queue,
                                  mamaQueueEventCB callback,
                                  void*            closure)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
 
 mama_status
 refBridgeMamaQueue_stopDispatch (queueBridge queue)
 {
     return MAMA_STATUS_PLATFORM;
 }
 
  /*=========================================================================
   =                        Reccomended Functions                           =
   =========================================================================*/
 
 mama_status
 refBridgeMamaQueue_create_usingNative (queueBridge*  queue,
                                        mamaQueue     parent,
                                        void*         nativeQueue)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaQueue_setEnqueueCallback (queueBridge        queue,
                                        mamaQueueEnqueueCB callback,
                                        void*              closure)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaQueue_removeEnqueueCallback (queueBridge queue)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaQueue_getNativeHandle (queueBridge  queue,
                                     void**       result)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaQueue_setHighWatermark (queueBridge  queue,
                                      size_t       highWatermark)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaQueue_setLowWatermark (queueBridge  queue,
                                     size_t       lowWatermark)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
 
 
 mama_status
 refBridgeMamaQueue_getEventCount (queueBridge queue, size_t* count)
 {
     return MAMA_STATUS_NOT_IMPLEMENTED;
 }
```