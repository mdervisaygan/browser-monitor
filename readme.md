# WIP

## Browser APIs

<!-- browserapis:start -->
### chrome-stable
  
#### 159.0.8154.112 (`2026-12-17`) 
No browser API changes.

  
#### 159.0.8154.107 (`2026-12-15`) 
No browser API changes.

  
#### 159.0.8154.58 (`2026-12-8`) ⚡
Added 20 APIs, removed 12 (see: [diff](./browser_apis/chrome-stable_158.0.8127.107_to_159.0.8154.58.diff), [json](./browser_apis/chrome-stable_158.0.8127.107_to_159.0.8154.58.json), [full list](./browser_apis/chrome-stable_159.0.8154.58.json))
 ```diff
--- ./browser_apis/chrome-stable_158.0.8127.107.json	2026-12-09 01:07:04.852596850 +0000
+++ ./browser_apis/chrome-stable_159.0.8154.58.json	2026-12-09 01:07:35.954112209 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-stable",
-  "browserApiCount": 9524,
+  "browserApiCount": 9532,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -2088,7 +2088,6 @@
     "HTMLAllCollection.prototype.namedItem",
     "HTMLAnchorElement",
     "HTMLAnchorElement.prototype",
-    "HTMLAnchorElement.prototype.attributionSrc",
     "HTMLAnchorElement.prototype.charset",
     "HTMLAnchorElement.prototype.coords",
     "HTMLAnchorElement.prototype.download",
@@ -2120,7 +2119,6 @@
     "HTMLAreaElement",
     "HTMLAreaElement.prototype",
     "HTMLAreaElement.prototype.alt",
-    "HTMLAreaElement.prototype.attributionSrc",
     "HTMLAreaElement.prototype.coords",
     "HTMLAreaElement.prototype.download",
     "HTMLAreaElement.prototype.hash",
@@ -2391,12 +2389,10 @@
     "HTMLHtmlElement.prototype.version",
     "HTMLIFrameElement",
     "HTMLIFrameElement.prototype",
-    "HTMLIFrameElement.prototype.adAuctionHeaders",
     "HTMLIFrameElement.prototype.align",
     "HTMLIFrameElement.prototype.allow",
     "HTMLIFrameElement.prototype.allowFullscreen",
     "HTMLIFrameElement.prototype.allowPaymentRequest",
-    "HTMLIFrameElement.prototype.browsingTopics",
     "HTMLIFrameElement.prototype.contentDocument",
     "HTMLIFrameElement.prototype.contentWindow",
     "HTMLIFrameElement.prototype.credentialless",
@@ -2659,7 +2655,6 @@
     "HTMLScriptElement",
     "HTMLScriptElement.prototype",
     "HTMLScriptElement.prototype.async",
-    "HTMLScriptElement.prototype.attributionSrc",
     "HTMLScriptElement.prototype.blocking",
     "HTMLScriptElement.prototype.charset",
     "HTMLScriptElement.prototype.crossOrigin",
@@ -3097,9 +3092,7 @@
     "Image.prototype",
     "Image.prototype.align",
     "Image.prototype.alt",
-    "Image.prototype.attributionSrc",
     "Image.prototype.border",
-    "Image.prototype.browsingTopics",
     "Image.prototype.complete",
     "Image.prototype.constructor",
     "Image.prototype.crossOrigin",
@@ -5180,9 +5173,6 @@
     "PromiseRejectionEvent.prototype",
     "PromiseRejectionEvent.prototype.promise",
     "PromiseRejectionEvent.prototype.reason",
-    "ProtectedAudience",
-    "ProtectedAudience.prototype",
-    "ProtectedAudience.prototype.queryFeatureSupport",
     "Proxy",
     "Proxy.revocable",
     "PublicKeyCredential",
@@ -6430,6 +6420,7 @@
     "Sanitizer.prototype.replaceElementWithChildren",
     "Sanitizer.prototype.setComments",
     "Sanitizer.prototype.setDataAttributes",
+    "Sanitizer.prototype.setJavascriptURLs",
     "Scheduler",
     "Scheduler.prototype",
     "Scheduler.prototype.postTask",
@@ -8406,10 +8397,13 @@
     "WebTransport.prototype.anticipatedConcurrentIncomingUnidirectionalStreams",
     "WebTransport.prototype.close",
     "WebTransport.prototype.closed",
+    "WebTransport.prototype.congestionControl",
     "WebTransport.prototype.createBidirectionalStream",
+    "WebTransport.prototype.createSendGroup",
     "WebTransport.prototype.createUnidirectionalStream",
     "WebTransport.prototype.datagrams",
     "WebTransport.prototype.draining",
+    "WebTransport.prototype.exportKeyingMaterial",
     "WebTransport.prototype.incomingBidirectionalStreams",
     "WebTransport.prototype.incomingUnidirectionalStreams",
     "WebTransport.prototype.protocol",
@@ -8423,6 +8417,7 @@
     "WebTransportBidirectionalStream.prototype.writable",
     "WebTransportDatagramDuplexStream",
     "WebTransportDatagramDuplexStream.prototype",
+    "WebTransportDatagramDuplexStream.prototype.createWritable",
     "WebTransportDatagramDuplexStream.prototype.incomingHighWaterMark",
     "WebTransportDatagramDuplexStream.prototype.incomingMaxAge",
     "WebTransportDatagramDuplexStream.prototype.incomingMaxBufferedDatagrams",
@@ -8432,10 +8427,25 @@
     "WebTransportDatagramDuplexStream.prototype.outgoingMaxBufferedDatagrams",
     "WebTransportDatagramDuplexStream.prototype.readable",
     "WebTransportDatagramDuplexStream.prototype.writable",
+    "WebTransportDatagramsWritable",
+    "WebTransportDatagramsWritable.prototype",
+    "WebTransportDatagramsWritable.prototype.sendGroup",
+    "WebTransportDatagramsWritable.prototype.sendOrder",
     "WebTransportError",
     "WebTransportError.prototype",
     "WebTransportError.prototype.source",
     "WebTransportError.prototype.streamErrorCode",
+    "WebTransportReceiveStream",
+    "WebTransportReceiveStream.prototype",
+    "WebTransportReceiveStream.prototype.getStats",
+    "WebTransportSendGroup",
+    "WebTransportSendGroup.prototype",
+    "WebTransportSendGroup.prototype.getStats",
+    "WebTransportSendStream",
+    "WebTransportSendStream.prototype",
+    "WebTransportSendStream.prototype.getStats",
+    "WebTransportSendStream.prototype.sendGroup",
+    "WebTransportSendStream.prototype.sendOrder",
     "WheelEvent",
     "WheelEvent.prototype",
     "WheelEvent.prototype.altKey",
@@ -8548,7 +8558,6 @@
     "XMLDocument.prototype.ariaNotify",
     "XMLDocument.prototype.bgColor",
     "XMLDocument.prototype.body",
-    "XMLDocument.prototype.browsingTopics",
     "XMLDocument.prototype.captureEvents",
     "XMLDocument.prototype.caretPositionFromPoint",
     "XMLDocument.prototype.caretRangeFromPoint",
@@ -8803,7 +8812,6 @@
     "XMLHttpRequest.prototype.responseURL",
     "XMLHttpRequest.prototype.responseXML",
     "XMLHttpRequest.prototype.send",
-    "XMLHttpRequest.prototype.setAttributionReporting",
     "XMLHttpRequest.prototype.setPrivateToken",
     "XMLHttpRequest.prototype.setRequestHeader",
     "XMLHttpRequest.prototype.status",
```

  
#### 158.0.8127.107 (`2026-12-1`) 
No browser API changes.

  
#### 158.0.8127.88 (`2026-11-23`) 
No browser API changes.

  
#### 158.0.8127.36 (`2026-11-17`) ⚡
Added 27 APIs, removed 10 (see: [diff](./browser_apis/chrome-stable_157.0.8103.78_to_158.0.8127.36.diff), [json](./browser_apis/chrome-stable_157.0.8103.78_to_158.0.8127.36.json), [full list](./browser_apis/chrome-stable_158.0.8127.36.json))
 ```diff
--- ./browser_apis/chrome-stable_157.0.8103.78.json	2026-11-18 01:24:12.716258993 +0000
+++ ./browser_apis/chrome-stable_158.0.8127.36.json	2026-11-18 01:24:50.879469222 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-stable",
-  "browserApiCount": 9507,
+  "browserApiCount": 9524,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -2479,6 +2479,13 @@
     "HTMLInputElement.prototype.webkitdirectory",
     "HTMLInputElement.prototype.width",
     "HTMLInputElement.prototype.willValidate",
+    "HTMLInstallElement",
+    "HTMLInstallElement.prototype",
+    "HTMLInstallElement.prototype.invalidReason",
+    "HTMLInstallElement.prototype.isValid",
+    "HTMLInstallElement.prototype.manifest",
+    "HTMLInstallElement.prototype.manifestId",
+    "HTMLInstallElement.prototype.onvalidationstatuschange",
     "HTMLLIElement",
     "HTMLLIElement.prototype",
     "HTMLLIElement.prototype.type",
@@ -3185,6 +3192,9 @@
     "InputEvent.prototype.getTargetRanges",
     "InputEvent.prototype.inputType",
     "InputEvent.prototype.isComposing",
+    "InstallResultEvent",
+    "InstallResultEvent.prototype",
+    "InstallResultEvent.prototype.result",
     "Int16Array",
     "Int16Array.prototype",
     "Int32Array",
@@ -3602,6 +3612,7 @@
     "MathMLElement.prototype.onformdata",
     "MathMLElement.prototype.ongotpointercapture",
     "MathMLElement.prototype.oninput",
+    "MathMLElement.prototype.oninstallresult",
     "MathMLElement.prototype.oninvalid",
     "MathMLElement.prototype.onkeydown",
     "MathMLElement.prototype.onkeypress",
@@ -4005,6 +4016,7 @@
     "Navigator.prototype.hardwareConcurrency",
     "Navigator.prototype.hid",
     "Navigator.prototype.ink",
+    "Navigator.prototype.install",
     "Navigator.prototype.javaEnabled",
     "Navigator.prototype.keyboard",
     "Navigator.prototype.language",
@@ -4209,6 +4221,7 @@
     "OfflineAudioContext",
     "OfflineAudioContext.prototype",
     "OfflineAudioContext.prototype.audioWorklet",
+    "OfflineAudioContext.prototype.close",
     "OfflineAudioContext.prototype.constructor",
     "OfflineAudioContext.prototype.createAnalyser",
     "OfflineAudioContext.prototype.createBiquadFilter",
@@ -4557,6 +4570,7 @@
     "Option.prototype.constructor.prototype.onfullscreenerror",
     "Option.prototype.constructor.prototype.ongotpointercapture",
     "Option.prototype.constructor.prototype.oninput",
+    "Option.prototype.constructor.prototype.oninstallresult",
     "Option.prototype.constructor.prototype.oninvalid",
     "Option.prototype.constructor.prototype.onkeydown",
     "Option.prototype.constructor.prototype.onkeypress",
@@ -4869,11 +4883,13 @@
     "PerformanceLongAnimationFrameTiming.prototype",
     "PerformanceLongAnimationFrameTiming.prototype.blockingDuration",
     "PerformanceLongAnimationFrameTiming.prototype.firstUIEventTimestamp",
+    "PerformanceLongAnimationFrameTiming.prototype.layoutDuration",
     "PerformanceLongAnimationFrameTiming.prototype.paintTime",
     "PerformanceLongAnimationFrameTiming.prototype.presentationTime",
     "PerformanceLongAnimationFrameTiming.prototype.renderStart",
     "PerformanceLongAnimationFrameTiming.prototype.scripts",
     "PerformanceLongAnimationFrameTiming.prototype.styleAndLayoutStart",
+    "PerformanceLongAnimationFrameTiming.prototype.styleDuration",
     "PerformanceLongAnimationFrameTiming.prototype.toJSON",
     "PerformanceLongTaskTiming",
     "PerformanceLongTaskTiming.prototype",
@@ -4951,14 +4967,18 @@
     "PerformanceResourceTiming.prototype.toJSON",
     "PerformanceResourceTiming.prototype.transferSize",
     "PerformanceResourceTiming.prototype.workerCacheLookupStart",
+    "PerformanceResourceTiming.prototype.workerFinalRouterSource",
     "PerformanceResourceTiming.prototype.workerFinalSourceType",
+    "PerformanceResourceTiming.prototype.workerMatchedRouterSource",
     "PerformanceResourceTiming.prototype.workerMatchedSourceType",
     "PerformanceResourceTiming.prototype.workerRouterEvaluationStart",
     "PerformanceResourceTiming.prototype.workerStart",
     "PerformanceScriptTiming",
     "PerformanceScriptTiming.prototype",
     "PerformanceScriptTiming.prototype.executionStart",
+    "PerformanceScriptTiming.prototype.forcedLayoutDuration",
     "PerformanceScriptTiming.prototype.forcedStyleAndLayoutDuration",
+    "PerformanceScriptTiming.prototype.forcedStyleDuration",
     "PerformanceScriptTiming.prototype.invoker",
     "PerformanceScriptTiming.prototype.invokerType",
     "PerformanceScriptTiming.prototype.pauseDuration",
@@ -6209,6 +6229,7 @@
     "SVGTextPathElement.prototype",
     "SVGTextPathElement.prototype.href",
     "SVGTextPathElement.prototype.method",
+    "SVGTextPathElement.prototype.side",
     "SVGTextPathElement.prototype.spacing",
     "SVGTextPathElement.prototype.startOffset",
     "SVGTextPositioningElement",
@@ -6327,6 +6348,7 @@
     "SVGViewElement.prototype.onformdata",
     "SVGViewElement.prototype.ongotpointercapture",
     "SVGViewElement.prototype.oninput",
+    "SVGViewElement.prototype.oninstallresult",
     "SVGViewElement.prototype.oninvalid",
     "SVGViewElement.prototype.onkeydown",
     "SVGViewElement.prototype.onkeypress",
@@ -8380,11 +8402,14 @@
     "WebSocketStream.prototype.url",
     "WebTransport",
     "WebTransport.prototype",
+    "WebTransport.prototype.anticipatedConcurrentIncomingBidirectionalStreams",
+    "WebTransport.prototype.anticipatedConcurrentIncomingUnidirectionalStreams",
     "WebTransport.prototype.close",
     "WebTransport.prototype.closed",
     "WebTransport.prototype.createBidirectionalStream",
     "WebTransport.prototype.createUnidirectionalStream",
     "WebTransport.prototype.datagrams",
+    "WebTransport.prototype.draining",
     "WebTransport.prototype.incomingBidirectionalStreams",
     "WebTransport.prototype.incomingUnidirectionalStreams",
     "WebTransport.prototype.protocol",
@@ -8650,6 +8675,7 @@
     "XMLDocument.prototype.onfullscreenerror",
     "XMLDocument.prototype.ongotpointercapture",
     "XMLDocument.prototype.oninput",
+    "XMLDocument.prototype.oninstallresult",
     "XMLDocument.prototype.oninvalid",
     "XMLDocument.prototype.onkeydown",
     "XMLDocument.prototype.onkeypress",
@@ -9129,16 +9155,6 @@
     "XRWebGLSubImage.prototype.motionVectorTexture",
     "XRWebGLSubImage.prototype.motionVectorTextureHeight",
     "XRWebGLSubImage.prototype.motionVectorTextureWidth",
-    "XSLTProcessor",
-    "XSLTProcessor.prototype",
-    "XSLTProcessor.prototype.clearParameters",
-    "XSLTProcessor.prototype.getParameter",
-    "XSLTProcessor.prototype.importStylesheet",
-    "XSLTProcessor.prototype.removeParameter",
-    "XSLTProcessor.prototype.reset",
-    "XSLTProcessor.prototype.setParameter",
-    "XSLTProcessor.prototype.transformToDocument",
-    "XSLTProcessor.prototype.transformToFragment",
     "alert",
     "atob",
     "blur",
@@ -9289,6 +9305,7 @@
     "ongotpointercapture",
     "onhashchange",
     "oninput",
+    "oninstallresult",
     "oninvalid",
     "onkeydown",
     "onkeypress",
```

  
#### 157.0.8103.78 (`2026-11-11`) 
No browser API changes.

  
#### 157.0.8103.50 (`2026-11-9`) 
No browser API changes.

  
#### 157.0.8103.38 (`2026-11-3`) ⚡
Added 76 APIs, removed 13 (see: [diff](./browser_apis/chrome-stable_156.0.8078.79_to_157.0.8103.38.diff), [json](./browser_apis/chrome-stable_156.0.8078.79_to_157.0.8103.38.json), [full list](./browser_apis/chrome-stable_157.0.8103.38.json))
 ```diff
--- ./browser_apis/chrome-stable_156.0.8078.79.json	2026-11-03 22:05:23.220693100 +0000
+++ ./browser_apis/chrome-stable_157.0.8103.38.json	2026-11-03 22:06:54.491934754 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-stable",
-  "browserApiCount": 9444,
+  "browserApiCount": 9507,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -902,6 +902,9 @@
     "CanvasGradient",
     "CanvasGradient.prototype",
     "CanvasGradient.prototype.addColorStop",
+    "CanvasPaintEvent",
+    "CanvasPaintEvent.prototype",
+    "CanvasPaintEvent.prototype.changedElements",
     "CanvasPattern",
     "CanvasPattern.prototype",
     "CanvasPattern.prototype.setTransform",
@@ -921,6 +924,7 @@
     "CanvasRenderingContext2D.prototype.createPattern",
     "CanvasRenderingContext2D.prototype.createRadialGradient",
     "CanvasRenderingContext2D.prototype.direction",
+    "CanvasRenderingContext2D.prototype.drawElementImage",
     "CanvasRenderingContext2D.prototype.drawFocusIfNeeded",
     "CanvasRenderingContext2D.prototype.drawImage",
     "CanvasRenderingContext2D.prototype.ellipse",
@@ -1424,6 +1428,12 @@
     "EditContext.prototype.updateSelection",
     "EditContext.prototype.updateSelectionBounds",
     "EditContext.prototype.updateText",
+    "ElementGeometryUpdateEvent",
+    "ElementGeometryUpdateEvent.prototype",
+    "ElementGeometryUpdateEvent.prototype.elements",
+    "ElementImage",
+    "ElementImage.prototype",
+    "ElementImage.prototype.close",
     "ElementInternals",
     "ElementInternals.prototype",
     "ElementInternals.prototype.ariaActionsElements",
@@ -1855,6 +1865,7 @@
     "GPUQueue",
     "GPUQueue.prototype",
     "GPUQueue.prototype.copyExternalImageToTexture",
+    "GPUQueue.prototype.drawElementImageToTexture",
     "GPUQueue.prototype.label",
     "GPUQueue.prototype.onSubmittedWorkDone",
     "GPUQueue.prototype.submit",
@@ -2205,12 +2216,21 @@
     "HTMLCameraElement.prototype.track",
     "HTMLCanvasElement",
     "HTMLCanvasElement.prototype",
+    "HTMLCanvasElement.prototype.captureElementImage",
     "HTMLCanvasElement.prototype.captureStream",
+    "HTMLCanvasElement.prototype.clearElementGeometry",
+    "HTMLCanvasElement.prototype.content",
     "HTMLCanvasElement.prototype.getContext",
+    "HTMLCanvasElement.prototype.getElementImageDefaultSize",
+    "HTMLCanvasElement.prototype.getElementTransform",
     "HTMLCanvasElement.prototype.height",
+    "HTMLCanvasElement.prototype.onelementgeometryupdate",
+    "HTMLCanvasElement.prototype.onpaint",
+    "HTMLCanvasElement.prototype.requestPaint",
     "HTMLCanvasElement.prototype.toBlob",
     "HTMLCanvasElement.prototype.toDataURL",
     "HTMLCanvasElement.prototype.transferControlToOffscreen",
+    "HTMLCanvasElement.prototype.updateElementGeometry",
     "HTMLCanvasElement.prototype.width",
     "HTMLDListElement",
     "HTMLDListElement.prototype",
@@ -3964,22 +3984,15 @@
     "NavigationTransition.prototype.to",
     "Navigator",
     "Navigator.prototype",
-    "Navigator.prototype.adAuctionComponents",
     "Navigator.prototype.appCodeName",
     "Navigator.prototype.appName",
     "Navigator.prototype.appVersion",
-    "Navigator.prototype.canLoadAdAuctionFencedFrame",
     "Navigator.prototype.clearAppBadge",
-    "Navigator.prototype.clearOriginJoinedAdInterestGroups",
     "Navigator.prototype.clipboard",
     "Navigator.prototype.connection",
     "Navigator.prototype.cookieEnabled",
     "Navigator.prototype.cpuPerformance",
-    "Navigator.prototype.createAuctionNonce",
     "Navigator.prototype.credentials",
-    "Navigator.prototype.deprecatedReplaceInURN",
-    "Navigator.prototype.deprecatedRunAdAuctionEnforcesKAnonymity",
-    "Navigator.prototype.deprecatedURNToURL",
     "Navigator.prototype.deviceMemory",
     "Navigator.prototype.devicePosture",
     "Navigator.prototype.doNotTrack",
@@ -3987,18 +4000,15 @@
     "Navigator.prototype.getBattery",
     "Navigator.prototype.getGamepads",
     "Navigator.prototype.getInstalledRelatedApps",
-    "Navigator.prototype.getInterestGroupAdAuctionData",
     "Navigator.prototype.getUserMedia",
     "Navigator.prototype.gpu",
     "Navigator.prototype.hardwareConcurrency",
     "Navigator.prototype.hid",
     "Navigator.prototype.ink",
     "Navigator.prototype.javaEnabled",
-    "Navigator.prototype.joinAdInterestGroup",
     "Navigator.prototype.keyboard",
     "Navigator.prototype.language",
     "Navigator.prototype.languages",
-    "Navigator.prototype.leaveAdInterestGroup",
     "Navigator.prototype.locks",
     "Navigator.prototype.login",
     "Navigator.prototype.managed",
@@ -4015,11 +4025,9 @@
     "Navigator.prototype.presentation",
     "Navigator.prototype.product",
     "Navigator.prototype.productSub",
-    "Navigator.prototype.protectedAudience",
     "Navigator.prototype.registerProtocolHandler",
     "Navigator.prototype.requestMIDIAccess",
     "Navigator.prototype.requestMediaKeySystemAccess",
-    "Navigator.prototype.runAdAuction",
     "Navigator.prototype.scheduling",
     "Navigator.prototype.sendBeacon",
     "Navigator.prototype.serial",
@@ -4028,7 +4036,6 @@
     "Navigator.prototype.storage",
     "Navigator.prototype.storageBuckets",
     "Navigator.prototype.unregisterProtocolHandler",
-    "Navigator.prototype.updateAdInterestGroups",
     "Navigator.prototype.usb",
     "Navigator.prototype.userActivation",
     "Navigator.prototype.userAgent",
@@ -4236,12 +4243,15 @@
     "OfflineAudioContext.prototype.suspend",
     "OffscreenCanvas",
     "OffscreenCanvas.prototype",
+    "OffscreenCanvas.prototype.clearElementGeometry",
     "OffscreenCanvas.prototype.convertToBlob",
     "OffscreenCanvas.prototype.getContext",
+    "OffscreenCanvas.prototype.getElementImageDefaultSize",
     "OffscreenCanvas.prototype.height",
     "OffscreenCanvas.prototype.oncontextlost",
     "OffscreenCanvas.prototype.oncontextrestored",
     "OffscreenCanvas.prototype.transferToImageBitmap",
+    "OffscreenCanvas.prototype.updateElementGeometry",
     "OffscreenCanvas.prototype.width",
     "OffscreenCanvasRenderingContext2D",
     "OffscreenCanvasRenderingContext2D.prototype",
@@ -4259,6 +4269,7 @@
     "OffscreenCanvasRenderingContext2D.prototype.createPattern",
     "OffscreenCanvasRenderingContext2D.prototype.createRadialGradient",
     "OffscreenCanvasRenderingContext2D.prototype.direction",
+    "OffscreenCanvasRenderingContext2D.prototype.drawElementImage",
     "OffscreenCanvasRenderingContext2D.prototype.drawImage",
     "OffscreenCanvasRenderingContext2D.prototype.ellipse",
     "OffscreenCanvasRenderingContext2D.prototype.fill",
@@ -4329,8 +4340,12 @@
     "Option.prototype.constructor.prototype.accessKey",
     "Option.prototype.constructor.prototype.activeViewTransition",
     "Option.prototype.constructor.prototype.after",
+    "Option.prototype.constructor.prototype.afterHTML",
+    "Option.prototype.constructor.prototype.afterHTMLUnsafe",
     "Option.prototype.constructor.prototype.animate",
     "Option.prototype.constructor.prototype.append",
+    "Option.prototype.constructor.prototype.appendHTML",
+    "Option.prototype.constructor.prototype.appendHTMLUnsafe",
     "Option.prototype.constructor.prototype.ariaActionsElements",
     "Option.prototype.constructor.prototype.ariaActiveDescendantElement",
     "Option.prototype.constructor.prototype.ariaAtomic",
@@ -4392,6 +4407,8 @@
     "Option.prototype.constructor.prototype.autocorrect",
     "Option.prototype.constructor.prototype.autofocus",
     "Option.prototype.constructor.prototype.before",
+    "Option.prototype.constructor.prototype.beforeHTML",
+    "Option.prototype.constructor.prototype.beforeHTMLUnsafe",
     "Option.prototype.constructor.prototype.blur",
     "Option.prototype.constructor.prototype.checkVisibility",
     "Option.prototype.constructor.prototype.childElementCount",
@@ -4610,6 +4627,8 @@
     "Option.prototype.constructor.prototype.popover",
     "Option.prototype.constructor.prototype.prefix",
     "Option.prototype.constructor.prototype.prepend",
+    "Option.prototype.constructor.prototype.prependHTML",
+    "Option.prototype.constructor.prototype.prependHTMLUnsafe",
     "Option.prototype.constructor.prototype.previousElementSibling",
     "Option.prototype.constructor.prototype.pseudo",
     "Option.prototype.constructor.prototype.querySelector",
@@ -4621,6 +4640,8 @@
     "Option.prototype.constructor.prototype.removeAttributeNode",
     "Option.prototype.constructor.prototype.replaceChildren",
     "Option.prototype.constructor.prototype.replaceWith",
+    "Option.prototype.constructor.prototype.replaceWithHTML",
+    "Option.prototype.constructor.prototype.replaceWithHTMLUnsafe",
     "Option.prototype.constructor.prototype.requestFullscreen",
     "Option.prototype.constructor.prototype.requestPointerLock",
     "Option.prototype.constructor.prototype.role",
@@ -4645,6 +4666,18 @@
     "Option.prototype.constructor.prototype.slot",
     "Option.prototype.constructor.prototype.spellcheck",
     "Option.prototype.constructor.prototype.startViewTransition",
+    "Option.prototype.constructor.prototype.streamAfterHTML",
+    "Option.prototype.constructor.prototype.streamAfterHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamAppendHTML",
+    "Option.prototype.constructor.prototype.streamAppendHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamBeforeHTML",
+    "Option.prototype.constructor.prototype.streamBeforeHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamHTML",
+    "Option.prototype.constructor.prototype.streamHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamPrependHTML",
+    "Option.prototype.constructor.prototype.streamPrependHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamReplaceWithHTML",
+    "Option.prototype.constructor.prototype.streamReplaceWithHTMLUnsafe",
     "Option.prototype.constructor.prototype.style",
     "Option.prototype.constructor.prototype.tabIndex",
     "Option.prototype.constructor.prototype.tagName",
@@ -6546,6 +6579,8 @@
     "ShadowRoot.prototype.activeElement",
     "ShadowRoot.prototype.adoptedStyleSheets",
     "ShadowRoot.prototype.append",
+    "ShadowRoot.prototype.appendHTML",
+    "ShadowRoot.prototype.appendHTMLUnsafe",
     "ShadowRoot.prototype.childElementCount",
     "ShadowRoot.prototype.children",
     "ShadowRoot.prototype.clonable",
@@ -6569,6 +6604,8 @@
     "ShadowRoot.prototype.pictureInPictureElement",
     "ShadowRoot.prototype.pointerLockElement",
     "ShadowRoot.prototype.prepend",
+    "ShadowRoot.prototype.prependHTML",
+    "ShadowRoot.prototype.prependHTMLUnsafe",
     "ShadowRoot.prototype.querySelector",
     "ShadowRoot.prototype.querySelectorAll",
     "ShadowRoot.prototype.referenceTarget",
@@ -6577,6 +6614,12 @@
     "ShadowRoot.prototype.setHTML",
     "ShadowRoot.prototype.setHTMLUnsafe",
     "ShadowRoot.prototype.slotAssignment",
+    "ShadowRoot.prototype.streamAppendHTML",
+    "ShadowRoot.prototype.streamAppendHTMLUnsafe",
+    "ShadowRoot.prototype.streamHTML",
+    "ShadowRoot.prototype.streamHTMLUnsafe",
+    "ShadowRoot.prototype.streamPrependHTML",
+    "ShadowRoot.prototype.streamPrependHTMLUnsafe",
     "ShadowRoot.prototype.styleSheets",
     "SharedWorker",
     "SharedWorker.prototype",
@@ -7167,9 +7210,13 @@
     "Text",
     "Text.prototype",
     "Text.prototype.after",
+    "Text.prototype.afterHTML",
+    "Text.prototype.afterHTMLUnsafe",
     "Text.prototype.appendData",
     "Text.prototype.assignedSlot",
     "Text.prototype.before",
+    "Text.prototype.beforeHTML",
+    "Text.prototype.beforeHTMLUnsafe",
     "Text.prototype.constructor",
     "Text.prototype.data",
     "Text.prototype.deleteData",
@@ -7180,7 +7227,15 @@
     "Text.prototype.remove",
     "Text.prototype.replaceData",
     "Text.prototype.replaceWith",
+    "Text.prototype.replaceWithHTML",
+    "Text.prototype.replaceWithHTMLUnsafe",
     "Text.prototype.splitText",
+    "Text.prototype.streamAfterHTML",
+    "Text.prototype.streamAfterHTMLUnsafe",
+    "Text.prototype.streamBeforeHTML",
+    "Text.prototype.streamBeforeHTMLUnsafe",
+    "Text.prototype.streamReplaceWithHTML",
+    "Text.prototype.streamReplaceWithHTMLUnsafe",
     "Text.prototype.substringData",
     "Text.prototype.wholeText",
     "TextDecoder",
@@ -7360,6 +7415,8 @@
     "TrustedHTML.prototype",
     "TrustedHTML.prototype.toJSON",
     "TrustedHTML.prototype.toString",
+    "TrustedHTMLParserOptions",
+    "TrustedHTMLParserOptions.prototype",
     "TrustedScript",
     "TrustedScript.prototype",
     "TrustedScript.prototype.toJSON",
@@ -7371,6 +7428,7 @@
     "TrustedTypePolicy",
     "TrustedTypePolicy.prototype",
     "TrustedTypePolicy.prototype.createHTML",
+    "TrustedTypePolicy.prototype.createParserOptions",
     "TrustedTypePolicy.prototype.createScript",
     "TrustedTypePolicy.prototype.createScriptURL",
     "TrustedTypePolicy.prototype.name",
@@ -7979,6 +8037,7 @@
     "WebGL2RenderingContext.prototype.stencilMaskSeparate",
     "WebGL2RenderingContext.prototype.stencilOp",
     "WebGL2RenderingContext.prototype.stencilOpSeparate",
+    "WebGL2RenderingContext.prototype.texElementSubImage2D",
     "WebGL2RenderingContext.prototype.texImage2D",
     "WebGL2RenderingContext.prototype.texImage3D",
     "WebGL2RenderingContext.prototype.texParameterf",
@@ -8170,6 +8229,7 @@
     "WebGLRenderingContext.prototype.stencilMaskSeparate",
     "WebGLRenderingContext.prototype.stencilOp",
     "WebGLRenderingContext.prototype.stencilOpSeparate",
+    "WebGLRenderingContext.prototype.texElementSubImage2D",
     "WebGLRenderingContext.prototype.texImage2D",
     "WebGLRenderingContext.prototype.texParameterf",
     "WebGLRenderingContext.prototype.texParameteri",
@@ -8329,6 +8389,9 @@
     "WebTransport.prototype.incomingUnidirectionalStreams",
     "WebTransport.prototype.protocol",
     "WebTransport.prototype.ready",
+    "WebTransport.prototype.reliability",
+    "WebTransport.prototype.responseHeaders",
+    "WebTransport.supportsReliableOnly",
     "WebTransportBidirectionalStream",
     "WebTransportBidirectionalStream.prototype",
     "WebTransportBidirectionalStream.prototype.readable",
```

  
#### 156.0.8078.79 (`2026-10-29`) 
No browser API changes.

  
#### 156.0.8078.73 (`2026-10-27`) 
No browser API changes.

  
#### 156.0.8078.47 (`2026-10-20`) ⚡
Added 3 APIs, removed 0 (see: [diff](./browser_apis/chrome-stable_155.0.8059.84_to_156.0.8078.47.diff), [json](./browser_apis/chrome-stable_155.0.8059.84_to_156.0.8078.47.json), [full list](./browser_apis/chrome-stable_156.0.8078.47.json))
 ```diff
--- ./browser_apis/chrome-stable_155.0.8059.84.json	2026-10-20 21:57:43.269022984 +0000
+++ ./browser_apis/chrome-stable_156.0.8078.47.json	2026-10-20 21:58:09.366717991 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-stable",
-  "browserApiCount": 9441,
+  "browserApiCount": 9444,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -9372,6 +9372,7 @@
     "webkitMediaStream.prototype.onremovetrack",
     "webkitMediaStream.prototype.removeTrack",
     "webkitRTCPeerConnection",
+    "webkitRTCPeerConnection.cancelDiagnosticLogging",
     "webkitRTCPeerConnection.generateCertificate",
     "webkitRTCPeerConnection.prototype",
     "webkitRTCPeerConnection.prototype.addIceCandidate",
@@ -9419,6 +9420,8 @@
     "webkitRTCPeerConnection.prototype.setLocalDescription",
     "webkitRTCPeerConnection.prototype.setRemoteDescription",
     "webkitRTCPeerConnection.prototype.signalingState",
+    "webkitRTCPeerConnection.startDiagnosticLogging",
+    "webkitRTCPeerConnection.stopDiagnosticLogging",
     "webkitRequestAnimationFrame",
     "webkitRequestFileSystem",
     "webkitResolveLocalFileSystemURL",
```

  
#### 155.0.8059.84 (`2026-10-15`) 
No browser API changes.

  
#### 155.0.8059.79 (`2026-10-13`) 
No browser API changes.

  
#### 155.0.8059.39 (`2026-10-6`) ⚡
Added 6 APIs, removed 1 (see: [diff](./browser_apis/chrome-stable_154.0.8037.97_to_155.0.8059.39.diff), [json](./browser_apis/chrome-stable_154.0.8037.97_to_155.0.8059.39.json), [full list](./browser_apis/chrome-stable_155.0.8059.39.json))
 ```diff
--- ./browser_apis/chrome-stable_154.0.8037.97.json	2026-10-06 19:09:18.511637774 +0000
+++ ./browser_apis/chrome-stable_155.0.8059.39.json	2026-10-06 19:09:45.803645539 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-stable",
-  "browserApiCount": 9436,
+  "browserApiCount": 9441,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -6844,18 +6844,24 @@
     "Subscriber.prototype.signal",
     "SubtleCrypto",
     "SubtleCrypto.prototype",
+    "SubtleCrypto.prototype.decapsulateBits",
+    "SubtleCrypto.prototype.decapsulateKey",
     "SubtleCrypto.prototype.decrypt",
     "SubtleCrypto.prototype.deriveBits",
     "SubtleCrypto.prototype.deriveKey",
     "SubtleCrypto.prototype.digest",
+    "SubtleCrypto.prototype.encapsulateBits",
+    "SubtleCrypto.prototype.encapsulateKey",
     "SubtleCrypto.prototype.encrypt",
     "SubtleCrypto.prototype.exportKey",
     "SubtleCrypto.prototype.generateKey",
+    "SubtleCrypto.prototype.getPublicKey",
     "SubtleCrypto.prototype.importKey",
     "SubtleCrypto.prototype.sign",
     "SubtleCrypto.prototype.unwrapKey",
     "SubtleCrypto.prototype.verify",
     "SubtleCrypto.prototype.wrapKey",
+    "SubtleCrypto.supports",
     "Summarizer",
     "Summarizer.availability",
     "Summarizer.create",
@@ -9140,7 +9146,6 @@
     "eval",
     "event",
     "external",
-    "f",
     "fence",
     "fetch",
     "fetchLater",
```

  
#### 154.0.8037.97 (`2026-10-2`) 
No browser API changes.

  
#### 154.0.8037.92 (`2026-9-29`) ⚡
Added 9 APIs, removed 0 (see: [diff](./browser_apis/chrome-stable_154.0.8037.57_to_154.0.8037.92.diff), [json](./browser_apis/chrome-stable_154.0.8037.57_to_154.0.8037.92.json), [full list](./browser_apis/chrome-stable_154.0.8037.92.json))
 ```diff
--- ./browser_apis/chrome-stable_154.0.8037.57.json	2026-09-29 18:56:30.041792199 +0000
+++ ./browser_apis/chrome-stable_154.0.8037.92.json	2026-09-29 18:57:03.649938135 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-stable",
-  "browserApiCount": 9427,
+  "browserApiCount": 9436,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -333,6 +333,7 @@
     "AuthenticatorAttestationResponse.prototype.getPublicKey",
     "AuthenticatorAttestationResponse.prototype.getPublicKeyAlgorithm",
     "AuthenticatorAttestationResponse.prototype.getTransports",
+    "B",
     "BackgroundFetchManager",
     "BackgroundFetchManager.prototype",
     "BackgroundFetchManager.prototype.fetch",
@@ -4683,6 +4684,13 @@
     "OverconstrainedError",
     "OverconstrainedError.prototype",
     "OverconstrainedError.prototype.constraint",
+    "P",
+    "P.0",
+    "P.1",
+    "P.2",
+    "P.3",
+    "P.4",
+    "P.5",
     "PageRevealEvent",
     "PageRevealEvent.prototype",
     "PageRevealEvent.prototype.viewTransition",
@@ -9132,6 +9140,7 @@
     "eval",
     "event",
     "external",
+    "f",
     "fence",
     "fetch",
     "fetchLater",
```

  
#### 154.0.8037.57 (`2026-9-22`) ⚡
Added 3 APIs, removed 2 (see: [diff](./browser_apis/chrome-stable_153.0.8010.52_to_154.0.8037.57.diff), [json](./browser_apis/chrome-stable_153.0.8010.52_to_154.0.8037.57.json), [full list](./browser_apis/chrome-stable_154.0.8037.57.json))
 ```diff
--- ./browser_apis/chrome-stable_153.0.8010.52.json	2026-09-22 20:33:39.701565279 +0000
+++ ./browser_apis/chrome-stable_154.0.8037.57.json	2026-09-22 20:34:38.713484880 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-stable",
-  "browserApiCount": 9426,
+  "browserApiCount": 9427,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1560,7 +1560,6 @@
     "Fence.prototype.setReportEventDataForAutomaticBeacons",
     "FencedFrameConfig",
     "FencedFrameConfig.prototype",
-    "FencedFrameConfig.prototype.setSharedStorageContext",
     "FetchLaterResult",
     "FetchLaterResult.prototype",
     "FetchLaterResult.prototype.activated",
@@ -1668,6 +1667,7 @@
     "FontFace.prototype.variant",
     "FontFace.prototype.variationSettings",
     "FontFace.prototype.weight",
+    "FontFace.prototype.width",
     "FontFaceSet",
     "FontFaceSet.prototype",
     "FontFaceSet.prototype.add",
@@ -3311,6 +3311,7 @@
     "Iterator.prototype.find",
     "Iterator.prototype.flatMap",
     "Iterator.prototype.forEach",
+    "Iterator.prototype.includes",
     "Iterator.prototype.join",
     "Iterator.prototype.map",
     "Iterator.prototype.reduce",
@@ -8661,7 +8662,6 @@
     "XMLDocument.prototype.releaseEvents",
     "XMLDocument.prototype.replaceChildren",
     "XMLDocument.prototype.requestStorageAccess",
-    "XMLDocument.prototype.requestStorageAccessFor",
     "XMLDocument.prototype.rootElement",
     "XMLDocument.prototype.scripts",
     "XMLDocument.prototype.scrollingElement",
@@ -9307,6 +9307,7 @@
     "reportError",
     "requestAnimationFrame",
     "requestIdleCallback",
+    "requestResize",
     "resizeBy",
     "resizeTo",
     "scheduler",
```

  
#### 153.0.8010.52 (`2026-9-18`) 
No browser API changes.

  
#### 153.0.8010.47 (`2026-9-15`) 
No browser API changes.

  
#### 153.0.8010.36 (`2026-9-8`) ⚡
Added 21 APIs, removed 29 (see: [diff](./browser_apis/chrome-stable_152.0.7977.82_to_153.0.8010.36.diff), [json](./browser_apis/chrome-stable_152.0.7977.82_to_153.0.8010.36.json), [full list](./browser_apis/chrome-stable_153.0.8010.36.json))
 ```diff
--- ./browser_apis/chrome-stable_152.0.7977.82.json	2026-09-08 22:05:14.767773860 +0000
+++ ./browser_apis/chrome-stable_153.0.8010.36.json	2026-09-08 22:05:43.340832703 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-stable",
-  "browserApiCount": 9434,
+  "browserApiCount": 9426,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -2194,6 +2194,14 @@
     "HTMLButtonElement.prototype.validity",
     "HTMLButtonElement.prototype.value",
     "HTMLButtonElement.prototype.willValidate",
+    "HTMLCameraElement",
+    "HTMLCameraElement.prototype",
+    "HTMLCameraElement.prototype.error",
+    "HTMLCameraElement.prototype.oncancel",
+    "HTMLCameraElement.prototype.onerror",
+    "HTMLCameraElement.prototype.ontrack",
+    "HTMLCameraElement.prototype.setConstraints",
+    "HTMLCameraElement.prototype.track",
     "HTMLCanvasElement",
     "HTMLCanvasElement.prototype",
     "HTMLCanvasElement.prototype.captureStream",
@@ -2243,7 +2251,6 @@
     "HTMLEmbedElement.prototype.type",
     "HTMLEmbedElement.prototype.width",
     "HTMLFencedFrameElement",
-    "HTMLFencedFrameElement.canLoadOpaqueURL",
     "HTMLFencedFrameElement.prototype",
     "HTMLFencedFrameElement.prototype.allow",
     "HTMLFencedFrameElement.prototype.config",
@@ -2386,7 +2393,6 @@
     "HTMLIFrameElement.prototype.referrerPolicy",
     "HTMLIFrameElement.prototype.sandbox",
     "HTMLIFrameElement.prototype.scrolling",
-    "HTMLIFrameElement.prototype.sharedStorageWritable",
     "HTMLIFrameElement.prototype.src",
     "HTMLIFrameElement.prototype.srcdoc",
     "HTMLIFrameElement.prototype.width",
@@ -2525,6 +2531,14 @@
     "HTMLMeterElement.prototype.min",
     "HTMLMeterElement.prototype.optimum",
     "HTMLMeterElement.prototype.value",
+    "HTMLMicrophoneElement",
+    "HTMLMicrophoneElement.prototype",
+    "HTMLMicrophoneElement.prototype.error",
+    "HTMLMicrophoneElement.prototype.oncancel",
+    "HTMLMicrophoneElement.prototype.onerror",
+    "HTMLMicrophoneElement.prototype.ontrack",
+    "HTMLMicrophoneElement.prototype.setConstraints",
+    "HTMLMicrophoneElement.prototype.track",
     "HTMLModElement",
     "HTMLModElement.prototype",
     "HTMLModElement.prototype.cite",
@@ -3075,7 +3089,6 @@
     "Image.prototype.naturalHeight",
     "Image.prototype.naturalWidth",
     "Image.prototype.referrerPolicy",
-    "Image.prototype.sharedStorageWritable",
     "Image.prototype.sizes",
     "Image.prototype.src",
     "Image.prototype.srcset",
@@ -3298,11 +3311,14 @@
     "Iterator.prototype.find",
     "Iterator.prototype.flatMap",
     "Iterator.prototype.forEach",
+    "Iterator.prototype.join",
     "Iterator.prototype.map",
     "Iterator.prototype.reduce",
     "Iterator.prototype.some",
     "Iterator.prototype.take",
     "Iterator.prototype.toArray",
+    "Iterator.zip",
+    "Iterator.zipKeyed",
     "JSON",
     "JSON.isRawJSON",
     "JSON.parse",
@@ -4210,6 +4226,7 @@
     "OfflineAudioContext.prototype.listener",
     "OfflineAudioContext.prototype.oncomplete",
     "OfflineAudioContext.prototype.onstatechange",
+    "OfflineAudioContext.prototype.renderQuantumSize",
     "OfflineAudioContext.prototype.resume",
     "OfflineAudioContext.prototype.sampleRate",
     "OfflineAudioContext.prototype.startRendering",
@@ -4370,6 +4387,7 @@
     "Option.prototype.constructor.prototype.attributeStyleMap",
     "Option.prototype.constructor.prototype.attributes",
     "Option.prototype.constructor.prototype.autocapitalize",
+    "Option.prototype.constructor.prototype.autocorrect",
     "Option.prototype.constructor.prototype.autofocus",
     "Option.prototype.constructor.prototype.before",
     "Option.prototype.constructor.prototype.blur",
@@ -6551,31 +6569,6 @@
     "ShadowRoot.prototype.setHTMLUnsafe",
     "ShadowRoot.prototype.slotAssignment",
     "ShadowRoot.prototype.styleSheets",
-    "SharedStorage",
-    "SharedStorage.prototype",
-    "SharedStorage.prototype.append",
-    "SharedStorage.prototype.batchUpdate",
-    "SharedStorage.prototype.clear",
-    "SharedStorage.prototype.createWorklet",
-    "SharedStorage.prototype.delete",
-    "SharedStorage.prototype.run",
-    "SharedStorage.prototype.selectURL",
-    "SharedStorage.prototype.set",
-    "SharedStorage.prototype.worklet",
-    "SharedStorageAppendMethod",
-    "SharedStorageAppendMethod.prototype",
-    "SharedStorageAppendMethod.prototype.constructor",
-    "SharedStorageClearMethod",
-    "SharedStorageClearMethod.prototype",
-    "SharedStorageDeleteMethod",
-    "SharedStorageDeleteMethod.prototype",
-    "SharedStorageSetMethod",
-    "SharedStorageSetMethod.prototype",
-    "SharedStorageWorklet",
-    "SharedStorageWorklet.prototype",
-    "SharedStorageWorklet.prototype.addModule",
-    "SharedStorageWorklet.prototype.run",
-    "SharedStorageWorklet.prototype.selectURL",
     "SharedWorker",
     "SharedWorker.prototype",
     "SharedWorker.prototype.onerror",
@@ -9332,7 +9325,6 @@
     "sessionStorage",
     "setInterval",
     "setTimeout",
-    "sharedStorage",
     "showDirectoryPicker",
     "showOpenFilePicker",
     "showSaveFilePicker",
```

  
#### 152.0.7977.82 (`2026-9-3`) 
No browser API changes.

  
#### 152.0.7977.75 (`2026-9-1`) 
No browser API changes.

  
#### 152.0.7977.64 (`2026-8-25`) ⚡
Added 17 APIs, removed 3 (see: [diff](./browser_apis/chrome-stable_151.0.7922.173_to_152.0.7977.64.diff), [json](./browser_apis/chrome-stable_151.0.7922.173_to_152.0.7977.64.json), [full list](./browser_apis/chrome-stable_152.0.7977.64.json))
 ```diff
--- ./browser_apis/chrome-stable_151.0.7922.173.json	2026-08-25 19:20:26.360393777 +0000
+++ ./browser_apis/chrome-stable_152.0.7977.64.json	2026-08-25 19:20:55.692116855 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-stable",
-  "browserApiCount": 9420,
+  "browserApiCount": 9434,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1339,6 +1339,7 @@
     "DeviceMotionEvent.prototype.accelerationIncludingGravity",
     "DeviceMotionEvent.prototype.interval",
     "DeviceMotionEvent.prototype.rotationRate",
+    "DeviceMotionEvent.requestPermission",
     "DeviceMotionEventAcceleration",
     "DeviceMotionEventAcceleration.prototype",
     "DeviceMotionEventAcceleration.prototype.x",
@@ -1355,6 +1356,7 @@
     "DeviceOrientationEvent.prototype.alpha",
     "DeviceOrientationEvent.prototype.beta",
     "DeviceOrientationEvent.prototype.gamma",
+    "DeviceOrientationEvent.requestPermission",
     "DevicePosture",
     "DevicePosture.prototype",
     "DevicePosture.prototype.onchange",
@@ -2396,6 +2398,7 @@
     "HTMLInputElement.prototype.autocomplete",
     "HTMLInputElement.prototype.checkValidity",
     "HTMLInputElement.prototype.checked",
+    "HTMLInputElement.prototype.createValueRange",
     "HTMLInputElement.prototype.defaultChecked",
     "HTMLInputElement.prototype.defaultValue",
     "HTMLInputElement.prototype.dirName",
@@ -2766,12 +2769,15 @@
     "HTMLTemplateElement.prototype.shadowRootCustomElementRegistry",
     "HTMLTemplateElement.prototype.shadowRootDelegatesFocus",
     "HTMLTemplateElement.prototype.shadowRootMode",
+    "HTMLTemplateElement.prototype.shadowRootReferenceTarget",
     "HTMLTemplateElement.prototype.shadowRootSerializable",
+    "HTMLTemplateElement.prototype.shadowRootSlotAssignment",
     "HTMLTextAreaElement",
     "HTMLTextAreaElement.prototype",
     "HTMLTextAreaElement.prototype.autocomplete",
     "HTMLTextAreaElement.prototype.checkValidity",
     "HTMLTextAreaElement.prototype.cols",
+    "HTMLTextAreaElement.prototype.createValueRange",
     "HTMLTextAreaElement.prototype.defaultValue",
     "HTMLTextAreaElement.prototype.dirName",
     "HTMLTextAreaElement.prototype.disabled",
@@ -3950,6 +3956,7 @@
     "Navigator.prototype.clipboard",
     "Navigator.prototype.connection",
     "Navigator.prototype.cookieEnabled",
+    "Navigator.prototype.cpuPerformance",
     "Navigator.prototype.createAuctionNonce",
     "Navigator.prototype.credentials",
     "Navigator.prototype.deprecatedReplaceInURN",
@@ -4291,6 +4298,11 @@
     "OffscreenCanvasRenderingContext2D.prototype.transform",
     "OffscreenCanvasRenderingContext2D.prototype.translate",
     "OffscreenCanvasRenderingContext2D.prototype.wordSpacing",
+    "OpaqueRange",
+    "OpaqueRange.prototype",
+    "OpaqueRange.prototype.disconnect",
+    "OpaqueRange.prototype.getBoundingClientRect",
+    "OpaqueRange.prototype.getClientRects",
     "Option",
     "Option.prototype",
     "Option.prototype.constructor",
@@ -6532,6 +6544,7 @@
     "ShadowRoot.prototype.prepend",
     "ShadowRoot.prototype.querySelector",
     "ShadowRoot.prototype.querySelectorAll",
+    "ShadowRoot.prototype.referenceTarget",
     "ShadowRoot.prototype.replaceChildren",
     "ShadowRoot.prototype.serializable",
     "ShadowRoot.prototype.setHTML",
@@ -6686,12 +6699,13 @@
     "SpeechSynthesisVoice.prototype.voiceURI",
     "StaticRange",
     "StaticRange.prototype",
-    "StaticRange.prototype.collapsed",
     "StaticRange.prototype.constructor",
+    "StaticRange.prototype.constructor.prototype",
+    "StaticRange.prototype.constructor.prototype.collapsed",
+    "StaticRange.prototype.constructor.prototype.endOffset",
+    "StaticRange.prototype.constructor.prototype.startOffset",
     "StaticRange.prototype.endContainer",
-    "StaticRange.prototype.endOffset",
     "StaticRange.prototype.startContainer",
-    "StaticRange.prototype.startOffset",
     "StereoPannerNode",
     "StereoPannerNode.prototype",
     "StereoPannerNode.prototype.pan",
```

  
#### 151.0.7922.173 (`2026-8-20`) 
No browser API changes.

  
#### 151.0.7922.169 (`2026-8-18`) 
No browser API changes.

  
#### 151.0.7922.137 (`2026-8-11`) 
No browser API changes.

  
#### 151.0.7922.108 (`2026-8-6`) 
No browser API changes.

  
#### 151.0.7922.75 (`2026-8-4`) 
No browser API changes.

  
#### 151.0.7922.71 (`2026-7-29`) ⚡
Added 52 APIs, removed 0 (see: [diff](./browser_apis/chrome-stable_150.0.7871.186_to_151.0.7922.71.diff), [json](./browser_apis/chrome-stable_150.0.7871.186_to_151.0.7922.71.json), [full list](./browser_apis/chrome-stable_151.0.7922.71.json))
 ```diff
--- ./browser_apis/chrome-stable_150.0.7871.186.json	2026-07-29 21:43:47.556104342 +0000
+++ ./browser_apis/chrome-stable_151.0.7922.71.json	2026-07-29 21:44:30.046245097 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-stable",
-  "browserApiCount": 9368,
+  "browserApiCount": 9420,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -36,6 +36,7 @@
     "AnalyserNode.prototype.smoothingTimeConstant",
     "AnimationEvent",
     "AnimationEvent.prototype",
+    "AnimationEvent.prototype.animation",
     "AnimationEvent.prototype.animationName",
     "AnimationEvent.prototype.elapsedTime",
     "AnimationEvent.prototype.pseudoElement",
@@ -1422,6 +1423,7 @@
     "EditContext.prototype.updateText",
     "ElementInternals",
     "ElementInternals.prototype",
+    "ElementInternals.prototype.ariaActionsElements",
     "ElementInternals.prototype.ariaActiveDescendantElement",
     "ElementInternals.prototype.ariaAtomic",
     "ElementInternals.prototype.ariaAutoComplete",
@@ -1572,6 +1574,7 @@
     "File.prototype.slice",
     "File.prototype.stream",
     "File.prototype.text",
+    "File.prototype.textStream",
     "File.prototype.type",
     "File.prototype.webkitRelativePath",
     "FileList",
@@ -1663,6 +1666,24 @@
     "FontFace.prototype.variant",
     "FontFace.prototype.variationSettings",
     "FontFace.prototype.weight",
+    "FontFaceSet",
+    "FontFaceSet.prototype",
+    "FontFaceSet.prototype.add",
+    "FontFaceSet.prototype.check",
+    "FontFaceSet.prototype.clear",
+    "FontFaceSet.prototype.delete",
+    "FontFaceSet.prototype.entries",
+    "FontFaceSet.prototype.forEach",
+    "FontFaceSet.prototype.has",
+    "FontFaceSet.prototype.keys",
+    "FontFaceSet.prototype.load",
+    "FontFaceSet.prototype.onloading",
+    "FontFaceSet.prototype.onloadingdone",
+    "FontFaceSet.prototype.onloadingerror",
+    "FontFaceSet.prototype.ready",
+    "FontFaceSet.prototype.size",
+    "FontFaceSet.prototype.status",
+    "FontFaceSet.prototype.values",
     "FontFaceSetLoadEvent",
     "FontFaceSetLoadEvent.prototype",
     "FontFaceSetLoadEvent.prototype.fontfaces",
@@ -2799,6 +2820,14 @@
     "HTMLUListElement.prototype.type",
     "HTMLUnknownElement",
     "HTMLUnknownElement.prototype",
+    "HTMLUserMediaElement",
+    "HTMLUserMediaElement.prototype",
+    "HTMLUserMediaElement.prototype.error",
+    "HTMLUserMediaElement.prototype.oncancel",
+    "HTMLUserMediaElement.prototype.onerror",
+    "HTMLUserMediaElement.prototype.onstream",
+    "HTMLUserMediaElement.prototype.setConstraints",
+    "HTMLUserMediaElement.prototype.stream",
     "HTMLVideoElement",
     "HTMLVideoElement.prototype",
     "HTMLVideoElement.prototype.cancelVideoFrameCallback",
@@ -3129,6 +3158,13 @@
     "IntegrityViolationReportBody.prototype.documentURL",
     "IntegrityViolationReportBody.prototype.reportOnly",
     "IntegrityViolationReportBody.prototype.toJSON",
+    "InteractionContentfulPaint",
+    "InteractionContentfulPaint.prototype",
+    "InteractionContentfulPaint.prototype.interactionId",
+    "InteractionContentfulPaint.prototype.largestContentfulPaint",
+    "InteractionContentfulPaint.prototype.paintTime",
+    "InteractionContentfulPaint.prototype.presentationTime",
+    "InteractionContentfulPaint.prototype.toJSON",
     "InterestEvent",
     "InterestEvent.prototype",
     "InterestEvent.prototype.source",
@@ -4264,6 +4300,7 @@
     "Option.prototype.constructor.prototype.after",
     "Option.prototype.constructor.prototype.animate",
     "Option.prototype.constructor.prototype.append",
+    "Option.prototype.constructor.prototype.ariaActionsElements",
     "Option.prototype.constructor.prototype.ariaActiveDescendantElement",
     "Option.prototype.constructor.prototype.ariaAtomic",
     "Option.prototype.constructor.prototype.ariaAutoComplete",
@@ -4865,6 +4902,13 @@
     "PerformanceServerTiming.prototype.duration",
     "PerformanceServerTiming.prototype.name",
     "PerformanceServerTiming.prototype.toJSON",
+    "PerformanceSoftNavigation",
+    "PerformanceSoftNavigation.prototype",
+    "PerformanceSoftNavigation.prototype.getLargestInteractionContentfulPaint",
+    "PerformanceSoftNavigation.prototype.interactionId",
+    "PerformanceSoftNavigation.prototype.navigationType",
+    "PerformanceSoftNavigation.prototype.paintTime",
+    "PerformanceSoftNavigation.prototype.presentationTime",
     "PerformanceTiming",
     "PerformanceTiming.prototype",
     "PerformanceTiming.prototype.connectEnd",
@@ -5445,6 +5489,7 @@
     "Request.prototype.signal",
     "Request.prototype.targetAddressSpace",
     "Request.prototype.text",
+    "Request.prototype.textStream",
     "Request.prototype.url",
     "ResizeObserver",
     "ResizeObserver.prototype",
@@ -5480,6 +5525,7 @@
     "Response.prototype.status",
     "Response.prototype.statusText",
     "Response.prototype.text",
+    "Response.prototype.textStream",
     "Response.prototype.type",
     "Response.prototype.url",
     "Response.redirect",
@@ -6583,6 +6629,7 @@
     "SpeechRecognition.prototype.quality",
     "SpeechRecognition.prototype.start",
     "SpeechRecognition.prototype.stop",
+    "SpeechRecognition.prototype.unspokenPunctuation",
     "SpeechRecognitionErrorEvent",
     "SpeechRecognitionErrorEvent.prototype",
     "SpeechRecognitionErrorEvent.prototype.error",
@@ -7258,6 +7305,7 @@
     "TransformStreamDefaultController.prototype.terminate",
     "TransitionEvent",
     "TransitionEvent.prototype",
+    "TransitionEvent.prototype.animation",
     "TransitionEvent.prototype.elapsedTime",
     "TransitionEvent.prototype.propertyName",
     "TransitionEvent.prototype.pseudoElement",
@@ -7628,6 +7676,7 @@
     "VisibilityStateEntry.prototype.duration",
     "VisibilityStateEntry.prototype.entryType",
     "VisibilityStateEntry.prototype.name",
+    "VisibilityStateEntry.prototype.navigationId",
     "VisibilityStateEntry.prototype.startTime",
     "VisibilityStateEntry.prototype.toJSON",
     "VisualViewport",
@@ -8266,9 +8315,11 @@
     "WebTransportDatagramDuplexStream.prototype",
     "WebTransportDatagramDuplexStream.prototype.incomingHighWaterMark",
     "WebTransportDatagramDuplexStream.prototype.incomingMaxAge",
+    "WebTransportDatagramDuplexStream.prototype.incomingMaxBufferedDatagrams",
     "WebTransportDatagramDuplexStream.prototype.maxDatagramSize",
     "WebTransportDatagramDuplexStream.prototype.outgoingHighWaterMark",
     "WebTransportDatagramDuplexStream.prototype.outgoingMaxAge",
+    "WebTransportDatagramDuplexStream.prototype.outgoingMaxBufferedDatagrams",
     "WebTransportDatagramDuplexStream.prototype.readable",
     "WebTransportDatagramDuplexStream.prototype.writable",
     "WebTransportError",
@@ -8301,6 +8352,7 @@
     "WheelEvent.prototype.layerX",
     "WheelEvent.prototype.layerY",
     "WheelEvent.prototype.metaKey",
+    "WheelEvent.prototype.momentum",
     "WheelEvent.prototype.movementX",
     "WheelEvent.prototype.movementY",
     "WheelEvent.prototype.offsetX",
```

  
### chrome-unstable
  
#### 162.0.8222.0 (`2026-12-18`) ⚡
Added 13 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_161.0.8212.0_to_162.0.8222.0.diff), [json](./browser_apis/chrome-unstable_161.0.8212.0_to_162.0.8222.0.json), [full list](./browser_apis/chrome-unstable_162.0.8222.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_161.0.8212.0.json	2026-12-18 20:51:46.279709207 +0000
+++ ./browser_apis/chrome-unstable_162.0.8222.0.json	2026-12-18 20:52:19.117650981 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9519,
+  "browserApiCount": 9532,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -731,6 +731,7 @@
     "CSSPseudoElement.prototype.element",
     "CSSPseudoElement.prototype.parent",
     "CSSPseudoElement.prototype.pseudo",
+    "CSSPseudoElement.prototype.selectorText",
     "CSSPseudoElement.prototype.type",
     "CSSRotate",
     "CSSRotate.prototype",
@@ -4453,6 +4454,9 @@
     "Option.prototype.constructor.prototype.constructor.prototype.textContent",
     "Option.prototype.constructor.prototype.constructor.prototype.when",
     "Option.prototype.constructor.prototype.contentEditable",
+    "Option.prototype.constructor.prototype.convertPointFromNode",
+    "Option.prototype.constructor.prototype.convertQuadFromNode",
+    "Option.prototype.constructor.prototype.convertRectFromNode",
     "Option.prototype.constructor.prototype.currentCSSZoom",
     "Option.prototype.constructor.prototype.customElementRegistry",
     "Option.prototype.constructor.prototype.dataset",
@@ -4472,6 +4476,7 @@
     "Option.prototype.constructor.prototype.getAttributeNode",
     "Option.prototype.constructor.prototype.getAttributeNodeNS",
     "Option.prototype.constructor.prototype.getBoundingClientRect",
+    "Option.prototype.constructor.prototype.getBoxQuads",
     "Option.prototype.constructor.prototype.getClientRects",
     "Option.prototype.constructor.prototype.getElementsByClassName",
     "Option.prototype.constructor.prototype.getElementsByTagName",
@@ -7219,8 +7224,12 @@
     "Text.prototype.beforeHTML",
     "Text.prototype.beforeHTMLUnsafe",
     "Text.prototype.constructor",
+    "Text.prototype.convertPointFromNode",
+    "Text.prototype.convertQuadFromNode",
+    "Text.prototype.convertRectFromNode",
     "Text.prototype.data",
     "Text.prototype.deleteData",
+    "Text.prototype.getBoxQuads",
     "Text.prototype.insertData",
     "Text.prototype.length",
     "Text.prototype.nextElementSibling",
@@ -8561,6 +8570,9 @@
     "XMLDocument.prototype.constructor.parseHTML",
     "XMLDocument.prototype.constructor.parseHTMLUnsafe",
     "XMLDocument.prototype.contentType",
+    "XMLDocument.prototype.convertPointFromNode",
+    "XMLDocument.prototype.convertQuadFromNode",
+    "XMLDocument.prototype.convertRectFromNode",
     "XMLDocument.prototype.cookie",
     "XMLDocument.prototype.createAttribute",
     "XMLDocument.prototype.createAttributeNS",
@@ -8604,6 +8616,7 @@
     "XMLDocument.prototype.fullscreenElement",
     "XMLDocument.prototype.fullscreenEnabled",
     "XMLDocument.prototype.getAnimations",
+    "XMLDocument.prototype.getBoxQuads",
     "XMLDocument.prototype.getElementById",
     "XMLDocument.prototype.getElementsByClassName",
     "XMLDocument.prototype.getElementsByName",
```

  
#### 161.0.8212.0 (`2026-12-11`) ⚡
Added 1 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_161.0.8198.0_to_161.0.8212.0.diff), [json](./browser_apis/chrome-unstable_161.0.8198.0_to_161.0.8212.0.json), [full list](./browser_apis/chrome-unstable_161.0.8212.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_161.0.8198.0.json	2026-12-12 03:48:08.735805389 +0000
+++ ./browser_apis/chrome-unstable_161.0.8212.0.json	2026-12-12 03:48:39.610811642 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9518,
+  "browserApiCount": 9519,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -3992,6 +3992,7 @@
     "Navigator.prototype.getGamepads",
     "Navigator.prototype.getInstalledRelatedApps",
     "Navigator.prototype.getUserMedia",
+    "Navigator.prototype.globalPrivacyControl",
     "Navigator.prototype.gpu",
     "Navigator.prototype.hardwareConcurrency",
     "Navigator.prototype.hid",
```

  
#### 161.0.8198.0 (`2026-12-4`) ⚡
Added 0 APIs, removed 1 (see: [diff](./browser_apis/chrome-unstable_160.0.8171.0_to_161.0.8198.0.diff), [json](./browser_apis/chrome-unstable_160.0.8171.0_to_161.0.8198.0.json), [full list](./browser_apis/chrome-unstable_161.0.8198.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_160.0.8171.0.json	2026-12-05 00:17:52.089771392 +0000
+++ ./browser_apis/chrome-unstable_161.0.8198.0.json	2026-12-05 00:18:24.981824248 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9519,
+  "browserApiCount": 9518,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -9458,7 +9458,6 @@
     "webkitRTCPeerConnection.prototype.close",
     "webkitRTCPeerConnection.prototype.connectionState",
     "webkitRTCPeerConnection.prototype.createAnswer",
-    "webkitRTCPeerConnection.prototype.createDTMFSender",
     "webkitRTCPeerConnection.prototype.createDataChannel",
     "webkitRTCPeerConnection.prototype.createOffer",
     "webkitRTCPeerConnection.prototype.currentLocalDescription",
```

  
#### 160.0.8171.0 (`2026-11-20`) ⚡
Added 0 APIs, removed 15 (see: [diff](./browser_apis/chrome-unstable_160.0.8157.0_to_160.0.8171.0.diff), [json](./browser_apis/chrome-unstable_160.0.8157.0_to_160.0.8171.0.json), [full list](./browser_apis/chrome-unstable_160.0.8171.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_160.0.8157.0.json	2026-11-20 22:00:21.512109306 +0000
+++ ./browser_apis/chrome-unstable_160.0.8171.0.json	2026-11-20 22:01:01.489059220 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9534,
+  "browserApiCount": 9519,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1565,13 +1565,6 @@
     "FederatedCredential.prototype.name",
     "FederatedCredential.prototype.protocol",
     "FederatedCredential.prototype.provider",
-    "Fence",
-    "Fence.prototype",
-    "Fence.prototype.getNestedConfigs",
-    "Fence.prototype.reportEvent",
-    "Fence.prototype.setReportEventDataForAutomaticBeacons",
-    "FencedFrameConfig",
-    "FencedFrameConfig.prototype",
     "FetchLaterResult",
     "FetchLaterResult.prototype",
     "FetchLaterResult.prototype.activated",
@@ -2270,13 +2263,6 @@
     "HTMLEmbedElement.prototype.src",
     "HTMLEmbedElement.prototype.type",
     "HTMLEmbedElement.prototype.width",
-    "HTMLFencedFrameElement",
-    "HTMLFencedFrameElement.prototype",
-    "HTMLFencedFrameElement.prototype.allow",
-    "HTMLFencedFrameElement.prototype.config",
-    "HTMLFencedFrameElement.prototype.height",
-    "HTMLFencedFrameElement.prototype.sandbox",
-    "HTMLFencedFrameElement.prototype.width",
     "HTMLFieldSetElement",
     "HTMLFieldSetElement.prototype",
     "HTMLFieldSetElement.prototype.checkValidity",
@@ -9235,7 +9221,6 @@
     "eval",
     "event",
     "external",
-    "fence",
     "fetch",
     "fetchLater",
     "find",
```

  
#### 160.0.8157.0 (`2026-11-13`) ⚡
Added 19 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_159.0.8144.0_to_160.0.8157.0.diff), [json](./browser_apis/chrome-unstable_159.0.8144.0_to_160.0.8157.0.json), [full list](./browser_apis/chrome-unstable_160.0.8157.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_159.0.8144.0.json	2026-11-13 18:12:17.448663312 +0000
+++ ./browser_apis/chrome-unstable_160.0.8157.0.json	2026-11-13 18:13:06.344439658 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9515,
+  "browserApiCount": 9534,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -314,6 +314,7 @@
     "AudioWorklet.prototype",
     "AudioWorklet.prototype.addModule",
     "AudioWorklet.prototype.constructor",
+    "AudioWorklet.prototype.port",
     "AudioWorkletNode",
     "AudioWorkletNode.prototype",
     "AudioWorkletNode.prototype.onprocessorerror",
@@ -4960,7 +4961,9 @@
     "PerformanceResourceTiming.prototype.toJSON",
     "PerformanceResourceTiming.prototype.transferSize",
     "PerformanceResourceTiming.prototype.workerCacheLookupStart",
+    "PerformanceResourceTiming.prototype.workerFinalRouterSource",
     "PerformanceResourceTiming.prototype.workerFinalSourceType",
+    "PerformanceResourceTiming.prototype.workerMatchedRouterSource",
     "PerformanceResourceTiming.prototype.workerMatchedSourceType",
     "PerformanceResourceTiming.prototype.workerRouterEvaluationStart",
     "PerformanceResourceTiming.prototype.workerStart",
@@ -6418,6 +6421,7 @@
     "Sanitizer.prototype.replaceElementWithChildren",
     "Sanitizer.prototype.setComments",
     "Sanitizer.prototype.setDataAttributes",
+    "Sanitizer.prototype.setJavascriptURLs",
     "Scheduler",
     "Scheduler.prototype",
     "Scheduler.prototype.postTask",
@@ -8396,10 +8400,12 @@
     "WebTransport.prototype.closed",
     "WebTransport.prototype.congestionControl",
     "WebTransport.prototype.createBidirectionalStream",
+    "WebTransport.prototype.createSendGroup",
     "WebTransport.prototype.createUnidirectionalStream",
     "WebTransport.prototype.datagrams",
     "WebTransport.prototype.draining",
     "WebTransport.prototype.exportKeyingMaterial",
+    "WebTransport.prototype.getStats",
     "WebTransport.prototype.incomingBidirectionalStreams",
     "WebTransport.prototype.incomingUnidirectionalStreams",
     "WebTransport.prototype.protocol",
@@ -8413,6 +8419,7 @@
     "WebTransportBidirectionalStream.prototype.writable",
     "WebTransportDatagramDuplexStream",
     "WebTransportDatagramDuplexStream.prototype",
+    "WebTransportDatagramDuplexStream.prototype.createWritable",
     "WebTransportDatagramDuplexStream.prototype.incomingHighWaterMark",
     "WebTransportDatagramDuplexStream.prototype.incomingMaxAge",
     "WebTransportDatagramDuplexStream.prototype.incomingMaxBufferedDatagrams",
@@ -8422,6 +8429,10 @@
     "WebTransportDatagramDuplexStream.prototype.outgoingMaxBufferedDatagrams",
     "WebTransportDatagramDuplexStream.prototype.readable",
     "WebTransportDatagramDuplexStream.prototype.writable",
+    "WebTransportDatagramsWritable",
+    "WebTransportDatagramsWritable.prototype",
+    "WebTransportDatagramsWritable.prototype.sendGroup",
+    "WebTransportDatagramsWritable.prototype.sendOrder",
     "WebTransportError",
     "WebTransportError.prototype",
     "WebTransportError.prototype.source",
@@ -8429,6 +8440,14 @@
     "WebTransportReceiveStream",
     "WebTransportReceiveStream.prototype",
     "WebTransportReceiveStream.prototype.getStats",
+    "WebTransportSendGroup",
+    "WebTransportSendGroup.prototype",
+    "WebTransportSendGroup.prototype.getStats",
+    "WebTransportSendStream",
+    "WebTransportSendStream.prototype",
+    "WebTransportSendStream.prototype.getStats",
+    "WebTransportSendStream.prototype.sendGroup",
+    "WebTransportSendStream.prototype.sendOrder",
     "WheelEvent",
     "WheelEvent.prototype",
     "WheelEvent.prototype.altKey",
```

  
#### 159.0.8144.0 (`2026-11-6`) ⚡
Added 5 APIs, removed 4 (see: [diff](./browser_apis/chrome-unstable_159.0.8130.0_to_159.0.8144.0.diff), [json](./browser_apis/chrome-unstable_159.0.8130.0_to_159.0.8144.0.json), [full list](./browser_apis/chrome-unstable_159.0.8144.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_159.0.8130.0.json	2026-11-06 21:49:13.426816352 +0000
+++ ./browser_apis/chrome-unstable_159.0.8144.0.json	2026-11-06 21:49:43.162063674 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9514,
+  "browserApiCount": 9515,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -2389,7 +2389,6 @@
     "HTMLHtmlElement.prototype.version",
     "HTMLIFrameElement",
     "HTMLIFrameElement.prototype",
-    "HTMLIFrameElement.prototype.adAuctionHeaders",
     "HTMLIFrameElement.prototype.align",
     "HTMLIFrameElement.prototype.allow",
     "HTMLIFrameElement.prototype.allowFullscreen",
@@ -5172,9 +5171,6 @@
     "PromiseRejectionEvent.prototype",
     "PromiseRejectionEvent.prototype.promise",
     "PromiseRejectionEvent.prototype.reason",
-    "ProtectedAudience",
-    "ProtectedAudience.prototype",
-    "ProtectedAudience.prototype.queryFeatureSupport",
     "Proxy",
     "Proxy.revocable",
     "PublicKeyCredential",
@@ -8398,10 +8394,12 @@
     "WebTransport.prototype.anticipatedConcurrentIncomingUnidirectionalStreams",
     "WebTransport.prototype.close",
     "WebTransport.prototype.closed",
+    "WebTransport.prototype.congestionControl",
     "WebTransport.prototype.createBidirectionalStream",
     "WebTransport.prototype.createUnidirectionalStream",
     "WebTransport.prototype.datagrams",
     "WebTransport.prototype.draining",
+    "WebTransport.prototype.exportKeyingMaterial",
     "WebTransport.prototype.incomingBidirectionalStreams",
     "WebTransport.prototype.incomingUnidirectionalStreams",
     "WebTransport.prototype.protocol",
@@ -8428,6 +8426,9 @@
     "WebTransportError.prototype",
     "WebTransportError.prototype.source",
     "WebTransportError.prototype.streamErrorCode",
+    "WebTransportReceiveStream",
+    "WebTransportReceiveStream.prototype",
+    "WebTransportReceiveStream.prototype.getStats",
     "WheelEvent",
     "WheelEvent.prototype",
     "WheelEvent.prototype.altKey",
```

  
#### 159.0.8130.0 (`2026-10-30`) ⚡
Added 20 APIs, removed 8 (see: [diff](./browser_apis/chrome-unstable_158.0.8117.2_to_159.0.8130.0.diff), [json](./browser_apis/chrome-unstable_158.0.8117.2_to_159.0.8130.0.json), [full list](./browser_apis/chrome-unstable_159.0.8130.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_158.0.8117.2.json	2026-10-30 16:18:24.559546211 +0000
+++ ./browser_apis/chrome-unstable_159.0.8130.0.json	2026-10-30 16:18:55.986072675 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9502,
+  "browserApiCount": 9514,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -2088,7 +2088,6 @@
     "HTMLAllCollection.prototype.namedItem",
     "HTMLAnchorElement",
     "HTMLAnchorElement.prototype",
-    "HTMLAnchorElement.prototype.attributionSrc",
     "HTMLAnchorElement.prototype.charset",
     "HTMLAnchorElement.prototype.coords",
     "HTMLAnchorElement.prototype.download",
@@ -2120,7 +2119,6 @@
     "HTMLAreaElement",
     "HTMLAreaElement.prototype",
     "HTMLAreaElement.prototype.alt",
-    "HTMLAreaElement.prototype.attributionSrc",
     "HTMLAreaElement.prototype.coords",
     "HTMLAreaElement.prototype.download",
     "HTMLAreaElement.prototype.hash",
@@ -2396,7 +2394,6 @@
     "HTMLIFrameElement.prototype.allow",
     "HTMLIFrameElement.prototype.allowFullscreen",
     "HTMLIFrameElement.prototype.allowPaymentRequest",
-    "HTMLIFrameElement.prototype.browsingTopics",
     "HTMLIFrameElement.prototype.contentDocument",
     "HTMLIFrameElement.prototype.contentWindow",
     "HTMLIFrameElement.prototype.credentialless",
@@ -2479,6 +2476,13 @@
     "HTMLInputElement.prototype.webkitdirectory",
     "HTMLInputElement.prototype.width",
     "HTMLInputElement.prototype.willValidate",
+    "HTMLInstallElement",
+    "HTMLInstallElement.prototype",
+    "HTMLInstallElement.prototype.invalidReason",
+    "HTMLInstallElement.prototype.isValid",
+    "HTMLInstallElement.prototype.manifest",
+    "HTMLInstallElement.prototype.manifestId",
+    "HTMLInstallElement.prototype.onvalidationstatuschange",
     "HTMLLIElement",
     "HTMLLIElement.prototype",
     "HTMLLIElement.prototype.type",
@@ -2652,7 +2656,6 @@
     "HTMLScriptElement",
     "HTMLScriptElement.prototype",
     "HTMLScriptElement.prototype.async",
-    "HTMLScriptElement.prototype.attributionSrc",
     "HTMLScriptElement.prototype.blocking",
     "HTMLScriptElement.prototype.charset",
     "HTMLScriptElement.prototype.crossOrigin",
@@ -3090,9 +3093,7 @@
     "Image.prototype",
     "Image.prototype.align",
     "Image.prototype.alt",
-    "Image.prototype.attributionSrc",
     "Image.prototype.border",
-    "Image.prototype.browsingTopics",
     "Image.prototype.complete",
     "Image.prototype.constructor",
     "Image.prototype.crossOrigin",
@@ -3185,6 +3186,9 @@
     "InputEvent.prototype.getTargetRanges",
     "InputEvent.prototype.inputType",
     "InputEvent.prototype.isComposing",
+    "InstallResultEvent",
+    "InstallResultEvent.prototype",
+    "InstallResultEvent.prototype.result",
     "Int16Array",
     "Int16Array.prototype",
     "Int32Array",
@@ -3602,6 +3606,7 @@
     "MathMLElement.prototype.onformdata",
     "MathMLElement.prototype.ongotpointercapture",
     "MathMLElement.prototype.oninput",
+    "MathMLElement.prototype.oninstallresult",
     "MathMLElement.prototype.oninvalid",
     "MathMLElement.prototype.onkeydown",
     "MathMLElement.prototype.onkeypress",
@@ -4005,6 +4010,7 @@
     "Navigator.prototype.hardwareConcurrency",
     "Navigator.prototype.hid",
     "Navigator.prototype.ink",
+    "Navigator.prototype.install",
     "Navigator.prototype.javaEnabled",
     "Navigator.prototype.keyboard",
     "Navigator.prototype.language",
@@ -4209,6 +4215,7 @@
     "OfflineAudioContext",
     "OfflineAudioContext.prototype",
     "OfflineAudioContext.prototype.audioWorklet",
+    "OfflineAudioContext.prototype.close",
     "OfflineAudioContext.prototype.constructor",
     "OfflineAudioContext.prototype.createAnalyser",
     "OfflineAudioContext.prototype.createBiquadFilter",
@@ -4557,6 +4564,7 @@
     "Option.prototype.constructor.prototype.onfullscreenerror",
     "Option.prototype.constructor.prototype.ongotpointercapture",
     "Option.prototype.constructor.prototype.oninput",
+    "Option.prototype.constructor.prototype.oninstallresult",
     "Option.prototype.constructor.prototype.oninvalid",
     "Option.prototype.constructor.prototype.onkeydown",
     "Option.prototype.constructor.prototype.onkeypress",
@@ -6332,6 +6340,7 @@
     "SVGViewElement.prototype.onformdata",
     "SVGViewElement.prototype.ongotpointercapture",
     "SVGViewElement.prototype.oninput",
+    "SVGViewElement.prototype.oninstallresult",
     "SVGViewElement.prototype.oninvalid",
     "SVGViewElement.prototype.onkeydown",
     "SVGViewElement.prototype.onkeypress",
@@ -8385,11 +8394,14 @@
     "WebSocketStream.prototype.url",
     "WebTransport",
     "WebTransport.prototype",
+    "WebTransport.prototype.anticipatedConcurrentIncomingBidirectionalStreams",
+    "WebTransport.prototype.anticipatedConcurrentIncomingUnidirectionalStreams",
     "WebTransport.prototype.close",
     "WebTransport.prototype.closed",
     "WebTransport.prototype.createBidirectionalStream",
     "WebTransport.prototype.createUnidirectionalStream",
     "WebTransport.prototype.datagrams",
+    "WebTransport.prototype.draining",
     "WebTransport.prototype.incomingBidirectionalStreams",
     "WebTransport.prototype.incomingUnidirectionalStreams",
     "WebTransport.prototype.protocol",
@@ -8528,7 +8540,6 @@
     "XMLDocument.prototype.ariaNotify",
     "XMLDocument.prototype.bgColor",
     "XMLDocument.prototype.body",
-    "XMLDocument.prototype.browsingTopics",
     "XMLDocument.prototype.captureEvents",
     "XMLDocument.prototype.caretPositionFromPoint",
     "XMLDocument.prototype.caretRangeFromPoint",
@@ -8655,6 +8666,7 @@
     "XMLDocument.prototype.onfullscreenerror",
     "XMLDocument.prototype.ongotpointercapture",
     "XMLDocument.prototype.oninput",
+    "XMLDocument.prototype.oninstallresult",
     "XMLDocument.prototype.oninvalid",
     "XMLDocument.prototype.onkeydown",
     "XMLDocument.prototype.onkeypress",
@@ -8782,7 +8794,6 @@
     "XMLHttpRequest.prototype.responseURL",
     "XMLHttpRequest.prototype.responseXML",
     "XMLHttpRequest.prototype.send",
-    "XMLHttpRequest.prototype.setAttributionReporting",
     "XMLHttpRequest.prototype.setPrivateToken",
     "XMLHttpRequest.prototype.setRequestHeader",
     "XMLHttpRequest.prototype.status",
@@ -9284,6 +9295,7 @@
     "ongotpointercapture",
     "onhashchange",
     "oninput",
+    "oninstallresult",
     "oninvalid",
     "onkeydown",
     "onkeypress",
```

  
#### 158.0.8117.2 (`2026-10-23`) ⚡
Added 5 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_158.0.8106.0_to_158.0.8117.2.diff), [json](./browser_apis/chrome-unstable_158.0.8106.0_to_158.0.8117.2.json), [full list](./browser_apis/chrome-unstable_158.0.8117.2.json))
 ```diff
--- ./browser_apis/chrome-unstable_158.0.8106.0.json	2026-10-23 17:59:38.313021017 +0000
+++ ./browser_apis/chrome-unstable_158.0.8117.2.json	2026-10-23 18:00:19.680379846 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9497,
+  "browserApiCount": 9502,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -4869,11 +4869,13 @@
     "PerformanceLongAnimationFrameTiming.prototype",
     "PerformanceLongAnimationFrameTiming.prototype.blockingDuration",
     "PerformanceLongAnimationFrameTiming.prototype.firstUIEventTimestamp",
+    "PerformanceLongAnimationFrameTiming.prototype.layoutDuration",
     "PerformanceLongAnimationFrameTiming.prototype.paintTime",
     "PerformanceLongAnimationFrameTiming.prototype.presentationTime",
     "PerformanceLongAnimationFrameTiming.prototype.renderStart",
     "PerformanceLongAnimationFrameTiming.prototype.scripts",
     "PerformanceLongAnimationFrameTiming.prototype.styleAndLayoutStart",
+    "PerformanceLongAnimationFrameTiming.prototype.styleDuration",
     "PerformanceLongAnimationFrameTiming.prototype.toJSON",
     "PerformanceLongTaskTiming",
     "PerformanceLongTaskTiming.prototype",
@@ -4958,7 +4960,9 @@
     "PerformanceScriptTiming",
     "PerformanceScriptTiming.prototype",
     "PerformanceScriptTiming.prototype.executionStart",
+    "PerformanceScriptTiming.prototype.forcedLayoutDuration",
     "PerformanceScriptTiming.prototype.forcedStyleAndLayoutDuration",
+    "PerformanceScriptTiming.prototype.forcedStyleDuration",
     "PerformanceScriptTiming.prototype.invoker",
     "PerformanceScriptTiming.prototype.invokerType",
     "PerformanceScriptTiming.prototype.pauseDuration",
@@ -6209,6 +6213,7 @@
     "SVGTextPathElement.prototype",
     "SVGTextPathElement.prototype.href",
     "SVGTextPathElement.prototype.method",
+    "SVGTextPathElement.prototype.side",
     "SVGTextPathElement.prototype.spacing",
     "SVGTextPathElement.prototype.startOffset",
     "SVGTextPositioningElement",
```

  
#### 158.0.8106.0 (`2026-10-16`) ⚡
Added 28 APIs, removed 10 (see: [diff](./browser_apis/chrome-unstable_157.0.8092.0_to_158.0.8106.0.diff), [json](./browser_apis/chrome-unstable_157.0.8092.0_to_158.0.8106.0.json), [full list](./browser_apis/chrome-unstable_158.0.8106.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_157.0.8092.0.json	2026-10-16 19:09:05.833760064 +0000
+++ ./browser_apis/chrome-unstable_158.0.8106.0.json	2026-10-16 19:09:38.696778226 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9479,
+  "browserApiCount": 9497,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -902,6 +902,9 @@
     "CanvasGradient",
     "CanvasGradient.prototype",
     "CanvasGradient.prototype.addColorStop",
+    "CanvasPaintEvent",
+    "CanvasPaintEvent.prototype",
+    "CanvasPaintEvent.prototype.changedElements",
     "CanvasPattern",
     "CanvasPattern.prototype",
     "CanvasPattern.prototype.setTransform",
@@ -921,6 +924,7 @@
     "CanvasRenderingContext2D.prototype.createPattern",
     "CanvasRenderingContext2D.prototype.createRadialGradient",
     "CanvasRenderingContext2D.prototype.direction",
+    "CanvasRenderingContext2D.prototype.drawElementImage",
     "CanvasRenderingContext2D.prototype.drawFocusIfNeeded",
     "CanvasRenderingContext2D.prototype.drawImage",
     "CanvasRenderingContext2D.prototype.ellipse",
@@ -1424,6 +1428,12 @@
     "EditContext.prototype.updateSelection",
     "EditContext.prototype.updateSelectionBounds",
     "EditContext.prototype.updateText",
+    "ElementGeometryUpdateEvent",
+    "ElementGeometryUpdateEvent.prototype",
+    "ElementGeometryUpdateEvent.prototype.elements",
+    "ElementImage",
+    "ElementImage.prototype",
+    "ElementImage.prototype.close",
     "ElementInternals",
     "ElementInternals.prototype",
     "ElementInternals.prototype.ariaActionsElements",
@@ -1855,6 +1865,7 @@
     "GPUQueue",
     "GPUQueue.prototype",
     "GPUQueue.prototype.copyExternalImageToTexture",
+    "GPUQueue.prototype.drawElementImageToTexture",
     "GPUQueue.prototype.label",
     "GPUQueue.prototype.onSubmittedWorkDone",
     "GPUQueue.prototype.submit",
@@ -2205,12 +2216,21 @@
     "HTMLCameraElement.prototype.track",
     "HTMLCanvasElement",
     "HTMLCanvasElement.prototype",
+    "HTMLCanvasElement.prototype.captureElementImage",
     "HTMLCanvasElement.prototype.captureStream",
+    "HTMLCanvasElement.prototype.clearElementGeometry",
+    "HTMLCanvasElement.prototype.content",
     "HTMLCanvasElement.prototype.getContext",
+    "HTMLCanvasElement.prototype.getElementImageDefaultSize",
+    "HTMLCanvasElement.prototype.getElementTransform",
     "HTMLCanvasElement.prototype.height",
+    "HTMLCanvasElement.prototype.onelementgeometryupdate",
+    "HTMLCanvasElement.prototype.onpaint",
+    "HTMLCanvasElement.prototype.requestPaint",
     "HTMLCanvasElement.prototype.toBlob",
     "HTMLCanvasElement.prototype.toDataURL",
     "HTMLCanvasElement.prototype.transferControlToOffscreen",
+    "HTMLCanvasElement.prototype.updateElementGeometry",
     "HTMLCanvasElement.prototype.width",
     "HTMLDListElement",
     "HTMLDListElement.prototype",
@@ -4223,12 +4243,15 @@
     "OfflineAudioContext.prototype.suspend",
     "OffscreenCanvas",
     "OffscreenCanvas.prototype",
+    "OffscreenCanvas.prototype.clearElementGeometry",
     "OffscreenCanvas.prototype.convertToBlob",
     "OffscreenCanvas.prototype.getContext",
+    "OffscreenCanvas.prototype.getElementImageDefaultSize",
     "OffscreenCanvas.prototype.height",
     "OffscreenCanvas.prototype.oncontextlost",
     "OffscreenCanvas.prototype.oncontextrestored",
     "OffscreenCanvas.prototype.transferToImageBitmap",
+    "OffscreenCanvas.prototype.updateElementGeometry",
     "OffscreenCanvas.prototype.width",
     "OffscreenCanvasRenderingContext2D",
     "OffscreenCanvasRenderingContext2D.prototype",
@@ -4246,6 +4269,7 @@
     "OffscreenCanvasRenderingContext2D.prototype.createPattern",
     "OffscreenCanvasRenderingContext2D.prototype.createRadialGradient",
     "OffscreenCanvasRenderingContext2D.prototype.direction",
+    "OffscreenCanvasRenderingContext2D.prototype.drawElementImage",
     "OffscreenCanvasRenderingContext2D.prototype.drawImage",
     "OffscreenCanvasRenderingContext2D.prototype.ellipse",
     "OffscreenCanvasRenderingContext2D.prototype.fill",
@@ -8013,6 +8037,7 @@
     "WebGL2RenderingContext.prototype.stencilMaskSeparate",
     "WebGL2RenderingContext.prototype.stencilOp",
     "WebGL2RenderingContext.prototype.stencilOpSeparate",
+    "WebGL2RenderingContext.prototype.texElementSubImage2D",
     "WebGL2RenderingContext.prototype.texImage2D",
     "WebGL2RenderingContext.prototype.texImage3D",
     "WebGL2RenderingContext.prototype.texParameterf",
@@ -8204,6 +8229,7 @@
     "WebGLRenderingContext.prototype.stencilMaskSeparate",
     "WebGLRenderingContext.prototype.stencilOp",
     "WebGLRenderingContext.prototype.stencilOpSeparate",
+    "WebGLRenderingContext.prototype.texElementSubImage2D",
     "WebGLRenderingContext.prototype.texImage2D",
     "WebGLRenderingContext.prototype.texParameterf",
     "WebGLRenderingContext.prototype.texParameteri",
@@ -8363,7 +8389,9 @@
     "WebTransport.prototype.incomingUnidirectionalStreams",
     "WebTransport.prototype.protocol",
     "WebTransport.prototype.ready",
+    "WebTransport.prototype.reliability",
     "WebTransport.prototype.responseHeaders",
+    "WebTransport.supportsReliableOnly",
     "WebTransportBidirectionalStream",
     "WebTransportBidirectionalStream.prototype",
     "WebTransportBidirectionalStream.prototype.readable",
@@ -9101,16 +9129,6 @@
     "XRWebGLSubImage.prototype.motionVectorTexture",
     "XRWebGLSubImage.prototype.motionVectorTextureHeight",
     "XRWebGLSubImage.prototype.motionVectorTextureWidth",
-    "XSLTProcessor",
-    "XSLTProcessor.prototype",
-    "XSLTProcessor.prototype.clearParameters",
-    "XSLTProcessor.prototype.getParameter",
-    "XSLTProcessor.prototype.importStylesheet",
-    "XSLTProcessor.prototype.removeParameter",
-    "XSLTProcessor.prototype.reset",
-    "XSLTProcessor.prototype.setParameter",
-    "XSLTProcessor.prototype.transformToDocument",
-    "XSLTProcessor.prototype.transformToFragment",
     "alert",
     "atob",
     "blur",
```

  
#### 157.0.8092.0 (`2026-10-9`) ⚡
Added 51 APIs, removed 13 (see: [diff](./browser_apis/chrome-unstable_157.0.8081.0_to_157.0.8092.0.diff), [json](./browser_apis/chrome-unstable_157.0.8081.0_to_157.0.8092.0.json), [full list](./browser_apis/chrome-unstable_157.0.8092.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_157.0.8081.0.json	2026-10-09 16:39:15.288735712 +0000
+++ ./browser_apis/chrome-unstable_157.0.8092.0.json	2026-10-09 16:39:47.107377346 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9441,
+  "browserApiCount": 9479,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -3964,22 +3964,15 @@
     "NavigationTransition.prototype.to",
     "Navigator",
     "Navigator.prototype",
-    "Navigator.prototype.adAuctionComponents",
     "Navigator.prototype.appCodeName",
     "Navigator.prototype.appName",
     "Navigator.prototype.appVersion",
-    "Navigator.prototype.canLoadAdAuctionFencedFrame",
     "Navigator.prototype.clearAppBadge",
-    "Navigator.prototype.clearOriginJoinedAdInterestGroups",
     "Navigator.prototype.clipboard",
     "Navigator.prototype.connection",
     "Navigator.prototype.cookieEnabled",
     "Navigator.prototype.cpuPerformance",
-    "Navigator.prototype.createAuctionNonce",
     "Navigator.prototype.credentials",
-    "Navigator.prototype.deprecatedReplaceInURN",
-    "Navigator.prototype.deprecatedRunAdAuctionEnforcesKAnonymity",
-    "Navigator.prototype.deprecatedURNToURL",
     "Navigator.prototype.deviceMemory",
     "Navigator.prototype.devicePosture",
     "Navigator.prototype.doNotTrack",
@@ -3987,18 +3980,15 @@
     "Navigator.prototype.getBattery",
     "Navigator.prototype.getGamepads",
     "Navigator.prototype.getInstalledRelatedApps",
-    "Navigator.prototype.getInterestGroupAdAuctionData",
     "Navigator.prototype.getUserMedia",
     "Navigator.prototype.gpu",
     "Navigator.prototype.hardwareConcurrency",
     "Navigator.prototype.hid",
     "Navigator.prototype.ink",
     "Navigator.prototype.javaEnabled",
-    "Navigator.prototype.joinAdInterestGroup",
     "Navigator.prototype.keyboard",
     "Navigator.prototype.language",
     "Navigator.prototype.languages",
-    "Navigator.prototype.leaveAdInterestGroup",
     "Navigator.prototype.locks",
     "Navigator.prototype.login",
     "Navigator.prototype.managed",
@@ -4015,11 +4005,9 @@
     "Navigator.prototype.presentation",
     "Navigator.prototype.product",
     "Navigator.prototype.productSub",
-    "Navigator.prototype.protectedAudience",
     "Navigator.prototype.registerProtocolHandler",
     "Navigator.prototype.requestMIDIAccess",
     "Navigator.prototype.requestMediaKeySystemAccess",
-    "Navigator.prototype.runAdAuction",
     "Navigator.prototype.scheduling",
     "Navigator.prototype.sendBeacon",
     "Navigator.prototype.serial",
@@ -4028,7 +4016,6 @@
     "Navigator.prototype.storage",
     "Navigator.prototype.storageBuckets",
     "Navigator.prototype.unregisterProtocolHandler",
-    "Navigator.prototype.updateAdInterestGroups",
     "Navigator.prototype.usb",
     "Navigator.prototype.userActivation",
     "Navigator.prototype.userAgent",
@@ -4329,8 +4316,12 @@
     "Option.prototype.constructor.prototype.accessKey",
     "Option.prototype.constructor.prototype.activeViewTransition",
     "Option.prototype.constructor.prototype.after",
+    "Option.prototype.constructor.prototype.afterHTML",
+    "Option.prototype.constructor.prototype.afterHTMLUnsafe",
     "Option.prototype.constructor.prototype.animate",
     "Option.prototype.constructor.prototype.append",
+    "Option.prototype.constructor.prototype.appendHTML",
+    "Option.prototype.constructor.prototype.appendHTMLUnsafe",
     "Option.prototype.constructor.prototype.ariaActionsElements",
     "Option.prototype.constructor.prototype.ariaActiveDescendantElement",
     "Option.prototype.constructor.prototype.ariaAtomic",
@@ -4392,6 +4383,8 @@
     "Option.prototype.constructor.prototype.autocorrect",
     "Option.prototype.constructor.prototype.autofocus",
     "Option.prototype.constructor.prototype.before",
+    "Option.prototype.constructor.prototype.beforeHTML",
+    "Option.prototype.constructor.prototype.beforeHTMLUnsafe",
     "Option.prototype.constructor.prototype.blur",
     "Option.prototype.constructor.prototype.checkVisibility",
     "Option.prototype.constructor.prototype.childElementCount",
@@ -4610,6 +4603,8 @@
     "Option.prototype.constructor.prototype.popover",
     "Option.prototype.constructor.prototype.prefix",
     "Option.prototype.constructor.prototype.prepend",
+    "Option.prototype.constructor.prototype.prependHTML",
+    "Option.prototype.constructor.prototype.prependHTMLUnsafe",
     "Option.prototype.constructor.prototype.previousElementSibling",
     "Option.prototype.constructor.prototype.pseudo",
     "Option.prototype.constructor.prototype.querySelector",
@@ -4621,6 +4616,8 @@
     "Option.prototype.constructor.prototype.removeAttributeNode",
     "Option.prototype.constructor.prototype.replaceChildren",
     "Option.prototype.constructor.prototype.replaceWith",
+    "Option.prototype.constructor.prototype.replaceWithHTML",
+    "Option.prototype.constructor.prototype.replaceWithHTMLUnsafe",
     "Option.prototype.constructor.prototype.requestFullscreen",
     "Option.prototype.constructor.prototype.requestPointerLock",
     "Option.prototype.constructor.prototype.role",
@@ -4645,6 +4642,18 @@
     "Option.prototype.constructor.prototype.slot",
     "Option.prototype.constructor.prototype.spellcheck",
     "Option.prototype.constructor.prototype.startViewTransition",
+    "Option.prototype.constructor.prototype.streamAfterHTML",
+    "Option.prototype.constructor.prototype.streamAfterHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamAppendHTML",
+    "Option.prototype.constructor.prototype.streamAppendHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamBeforeHTML",
+    "Option.prototype.constructor.prototype.streamBeforeHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamHTML",
+    "Option.prototype.constructor.prototype.streamHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamPrependHTML",
+    "Option.prototype.constructor.prototype.streamPrependHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamReplaceWithHTML",
+    "Option.prototype.constructor.prototype.streamReplaceWithHTMLUnsafe",
     "Option.prototype.constructor.prototype.style",
     "Option.prototype.constructor.prototype.tabIndex",
     "Option.prototype.constructor.prototype.tagName",
@@ -6546,6 +6555,8 @@
     "ShadowRoot.prototype.activeElement",
     "ShadowRoot.prototype.adoptedStyleSheets",
     "ShadowRoot.prototype.append",
+    "ShadowRoot.prototype.appendHTML",
+    "ShadowRoot.prototype.appendHTMLUnsafe",
     "ShadowRoot.prototype.childElementCount",
     "ShadowRoot.prototype.children",
     "ShadowRoot.prototype.clonable",
@@ -6569,6 +6580,8 @@
     "ShadowRoot.prototype.pictureInPictureElement",
     "ShadowRoot.prototype.pointerLockElement",
     "ShadowRoot.prototype.prepend",
+    "ShadowRoot.prototype.prependHTML",
+    "ShadowRoot.prototype.prependHTMLUnsafe",
     "ShadowRoot.prototype.querySelector",
     "ShadowRoot.prototype.querySelectorAll",
     "ShadowRoot.prototype.referenceTarget",
@@ -6577,6 +6590,12 @@
     "ShadowRoot.prototype.setHTML",
     "ShadowRoot.prototype.setHTMLUnsafe",
     "ShadowRoot.prototype.slotAssignment",
+    "ShadowRoot.prototype.streamAppendHTML",
+    "ShadowRoot.prototype.streamAppendHTMLUnsafe",
+    "ShadowRoot.prototype.streamHTML",
+    "ShadowRoot.prototype.streamHTMLUnsafe",
+    "ShadowRoot.prototype.streamPrependHTML",
+    "ShadowRoot.prototype.streamPrependHTMLUnsafe",
     "ShadowRoot.prototype.styleSheets",
     "SharedWorker",
     "SharedWorker.prototype",
@@ -7167,9 +7186,13 @@
     "Text",
     "Text.prototype",
     "Text.prototype.after",
+    "Text.prototype.afterHTML",
+    "Text.prototype.afterHTMLUnsafe",
     "Text.prototype.appendData",
     "Text.prototype.assignedSlot",
     "Text.prototype.before",
+    "Text.prototype.beforeHTML",
+    "Text.prototype.beforeHTMLUnsafe",
     "Text.prototype.constructor",
     "Text.prototype.data",
     "Text.prototype.deleteData",
@@ -7180,7 +7203,15 @@
     "Text.prototype.remove",
     "Text.prototype.replaceData",
     "Text.prototype.replaceWith",
+    "Text.prototype.replaceWithHTML",
+    "Text.prototype.replaceWithHTMLUnsafe",
     "Text.prototype.splitText",
+    "Text.prototype.streamAfterHTML",
+    "Text.prototype.streamAfterHTMLUnsafe",
+    "Text.prototype.streamBeforeHTML",
+    "Text.prototype.streamBeforeHTMLUnsafe",
+    "Text.prototype.streamReplaceWithHTML",
+    "Text.prototype.streamReplaceWithHTMLUnsafe",
     "Text.prototype.substringData",
     "Text.prototype.wholeText",
     "TextDecoder",
@@ -7360,6 +7391,8 @@
     "TrustedHTML.prototype",
     "TrustedHTML.prototype.toJSON",
     "TrustedHTML.prototype.toString",
+    "TrustedHTMLParserOptions",
+    "TrustedHTMLParserOptions.prototype",
     "TrustedScript",
     "TrustedScript.prototype",
     "TrustedScript.prototype.toJSON",
@@ -7371,6 +7404,7 @@
     "TrustedTypePolicy",
     "TrustedTypePolicy.prototype",
     "TrustedTypePolicy.prototype.createHTML",
+    "TrustedTypePolicy.prototype.createParserOptions",
     "TrustedTypePolicy.prototype.createScript",
     "TrustedTypePolicy.prototype.createScriptURL",
     "TrustedTypePolicy.prototype.name",
@@ -8329,6 +8363,7 @@
     "WebTransport.prototype.incomingUnidirectionalStreams",
     "WebTransport.prototype.protocol",
     "WebTransport.prototype.ready",
+    "WebTransport.prototype.responseHeaders",
     "WebTransportBidirectionalStream",
     "WebTransportBidirectionalStream.prototype",
     "WebTransportBidirectionalStream.prototype.readable",
@@ -9372,6 +9407,7 @@
     "webkitMediaStream.prototype.onremovetrack",
     "webkitMediaStream.prototype.removeTrack",
     "webkitRTCPeerConnection",
+    "webkitRTCPeerConnection.cancelDiagnosticLogging",
     "webkitRTCPeerConnection.generateCertificate",
     "webkitRTCPeerConnection.prototype",
     "webkitRTCPeerConnection.prototype.addIceCandidate",
@@ -9419,6 +9455,8 @@
     "webkitRTCPeerConnection.prototype.setLocalDescription",
     "webkitRTCPeerConnection.prototype.setRemoteDescription",
     "webkitRTCPeerConnection.prototype.signalingState",
+    "webkitRTCPeerConnection.startDiagnosticLogging",
+    "webkitRTCPeerConnection.stopDiagnosticLogging",
     "webkitRequestAnimationFrame",
     "webkitRequestFileSystem",
     "webkitResolveLocalFileSystemURL",
```

  
#### 157.0.8081.0 (`2026-10-3`) ⚡
Added 8 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_156.0.8072.0_to_157.0.8081.0.diff), [json](./browser_apis/chrome-unstable_156.0.8072.0_to_157.0.8081.0.json), [full list](./browser_apis/chrome-unstable_157.0.8081.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_156.0.8072.0.json	2026-10-03 02:34:40.855323945 +0000
+++ ./browser_apis/chrome-unstable_157.0.8081.0.json	2026-10-03 02:35:05.376644394 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9433,
+  "browserApiCount": 9441,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -333,6 +333,7 @@
     "AuthenticatorAttestationResponse.prototype.getPublicKey",
     "AuthenticatorAttestationResponse.prototype.getPublicKeyAlgorithm",
     "AuthenticatorAttestationResponse.prototype.getTransports",
+    "B",
     "BackgroundFetchManager",
     "BackgroundFetchManager.prototype",
     "BackgroundFetchManager.prototype.fetch",
@@ -4683,6 +4684,13 @@
     "OverconstrainedError",
     "OverconstrainedError.prototype",
     "OverconstrainedError.prototype.constraint",
+    "P",
+    "P.0",
+    "P.1",
+    "P.2",
+    "P.3",
+    "P.4",
+    "P.5",
     "PageRevealEvent",
     "PageRevealEvent.prototype",
     "PageRevealEvent.prototype.viewTransition",
```

  
#### 156.0.8072.0 (`2026-9-25`) 
No browser API changes.

  
#### 156.0.8063.3 (`2026-9-18`) ⚡
Added 6 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_155.0.8048.0_to_156.0.8063.3.diff), [json](./browser_apis/chrome-unstable_155.0.8048.0_to_156.0.8063.3.json), [full list](./browser_apis/chrome-unstable_156.0.8063.3.json))
 ```diff
--- ./browser_apis/chrome-unstable_155.0.8048.0.json	2026-09-18 18:41:17.648086323 +0000
+++ ./browser_apis/chrome-unstable_156.0.8063.3.json	2026-09-18 18:41:46.481355110 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9427,
+  "browserApiCount": 9433,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -6836,18 +6836,24 @@
     "Subscriber.prototype.signal",
     "SubtleCrypto",
     "SubtleCrypto.prototype",
+    "SubtleCrypto.prototype.decapsulateBits",
+    "SubtleCrypto.prototype.decapsulateKey",
     "SubtleCrypto.prototype.decrypt",
     "SubtleCrypto.prototype.deriveBits",
     "SubtleCrypto.prototype.deriveKey",
     "SubtleCrypto.prototype.digest",
+    "SubtleCrypto.prototype.encapsulateBits",
+    "SubtleCrypto.prototype.encapsulateKey",
     "SubtleCrypto.prototype.encrypt",
     "SubtleCrypto.prototype.exportKey",
     "SubtleCrypto.prototype.generateKey",
+    "SubtleCrypto.prototype.getPublicKey",
     "SubtleCrypto.prototype.importKey",
     "SubtleCrypto.prototype.sign",
     "SubtleCrypto.prototype.unwrapKey",
     "SubtleCrypto.prototype.verify",
     "SubtleCrypto.prototype.wrapKey",
+    "SubtleCrypto.supports",
     "Summarizer",
     "Summarizer.availability",
     "Summarizer.create",
```

  
#### 155.0.8048.0 (`2026-9-10`) ⚡
Added 0 APIs, removed 61 (see: [diff](./browser_apis/chrome-unstable_155.0.8040.2_to_155.0.8048.0.diff), [json](./browser_apis/chrome-unstable_155.0.8040.2_to_155.0.8048.0.json), [full list](./browser_apis/chrome-unstable_155.0.8048.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_155.0.8040.2.json	2026-09-10 18:44:54.546691836 +0000
+++ ./browser_apis/chrome-unstable_155.0.8048.0.json	2026-09-10 18:45:38.287362655 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9488,
+  "browserApiCount": 9427,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1388,23 +1388,11 @@
     "DocumentType",
     "DocumentType.prototype",
     "DocumentType.prototype.after",
-    "DocumentType.prototype.afterHTML",
-    "DocumentType.prototype.afterHTMLUnsafe",
     "DocumentType.prototype.before",
-    "DocumentType.prototype.beforeHTML",
-    "DocumentType.prototype.beforeHTMLUnsafe",
     "DocumentType.prototype.name",
     "DocumentType.prototype.publicId",
     "DocumentType.prototype.remove",
     "DocumentType.prototype.replaceWith",
-    "DocumentType.prototype.replaceWithHTML",
-    "DocumentType.prototype.replaceWithHTMLUnsafe",
-    "DocumentType.prototype.streamAfterHTML",
-    "DocumentType.prototype.streamAfterHTMLUnsafe",
-    "DocumentType.prototype.streamBeforeHTML",
-    "DocumentType.prototype.streamBeforeHTMLUnsafe",
-    "DocumentType.prototype.streamReplaceWithHTML",
-    "DocumentType.prototype.streamReplaceWithHTMLUnsafe",
     "DocumentType.prototype.systemId",
     "DragEvent",
     "DragEvent.prototype",
@@ -4340,12 +4328,8 @@
     "Option.prototype.constructor.prototype.accessKey",
     "Option.prototype.constructor.prototype.activeViewTransition",
     "Option.prototype.constructor.prototype.after",
-    "Option.prototype.constructor.prototype.afterHTML",
-    "Option.prototype.constructor.prototype.afterHTMLUnsafe",
     "Option.prototype.constructor.prototype.animate",
     "Option.prototype.constructor.prototype.append",
-    "Option.prototype.constructor.prototype.appendHTML",
-    "Option.prototype.constructor.prototype.appendHTMLUnsafe",
     "Option.prototype.constructor.prototype.ariaActionsElements",
     "Option.prototype.constructor.prototype.ariaActiveDescendantElement",
     "Option.prototype.constructor.prototype.ariaAtomic",
@@ -4407,8 +4391,6 @@
     "Option.prototype.constructor.prototype.autocorrect",
     "Option.prototype.constructor.prototype.autofocus",
     "Option.prototype.constructor.prototype.before",
-    "Option.prototype.constructor.prototype.beforeHTML",
-    "Option.prototype.constructor.prototype.beforeHTMLUnsafe",
     "Option.prototype.constructor.prototype.blur",
     "Option.prototype.constructor.prototype.checkVisibility",
     "Option.prototype.constructor.prototype.childElementCount",
@@ -4627,8 +4609,6 @@
     "Option.prototype.constructor.prototype.popover",
     "Option.prototype.constructor.prototype.prefix",
     "Option.prototype.constructor.prototype.prepend",
-    "Option.prototype.constructor.prototype.prependHTML",
-    "Option.prototype.constructor.prototype.prependHTMLUnsafe",
     "Option.prototype.constructor.prototype.previousElementSibling",
     "Option.prototype.constructor.prototype.pseudo",
     "Option.prototype.constructor.prototype.querySelector",
@@ -4640,8 +4620,6 @@
     "Option.prototype.constructor.prototype.removeAttributeNode",
     "Option.prototype.constructor.prototype.replaceChildren",
     "Option.prototype.constructor.prototype.replaceWith",
-    "Option.prototype.constructor.prototype.replaceWithHTML",
-    "Option.prototype.constructor.prototype.replaceWithHTMLUnsafe",
     "Option.prototype.constructor.prototype.requestFullscreen",
     "Option.prototype.constructor.prototype.requestPointerLock",
     "Option.prototype.constructor.prototype.role",
@@ -4666,18 +4644,6 @@
     "Option.prototype.constructor.prototype.slot",
     "Option.prototype.constructor.prototype.spellcheck",
     "Option.prototype.constructor.prototype.startViewTransition",
-    "Option.prototype.constructor.prototype.streamAfterHTML",
-    "Option.prototype.constructor.prototype.streamAfterHTMLUnsafe",
-    "Option.prototype.constructor.prototype.streamAppendHTML",
-    "Option.prototype.constructor.prototype.streamAppendHTMLUnsafe",
-    "Option.prototype.constructor.prototype.streamBeforeHTML",
-    "Option.prototype.constructor.prototype.streamBeforeHTMLUnsafe",
-    "Option.prototype.constructor.prototype.streamHTML",
-    "Option.prototype.constructor.prototype.streamHTMLUnsafe",
-    "Option.prototype.constructor.prototype.streamPrependHTML",
-    "Option.prototype.constructor.prototype.streamPrependHTMLUnsafe",
-    "Option.prototype.constructor.prototype.streamReplaceWithHTML",
-    "Option.prototype.constructor.prototype.streamReplaceWithHTMLUnsafe",
     "Option.prototype.constructor.prototype.style",
     "Option.prototype.constructor.prototype.tabIndex",
     "Option.prototype.constructor.prototype.tagName",
@@ -6572,8 +6538,6 @@
     "ShadowRoot.prototype.activeElement",
     "ShadowRoot.prototype.adoptedStyleSheets",
     "ShadowRoot.prototype.append",
-    "ShadowRoot.prototype.appendHTML",
-    "ShadowRoot.prototype.appendHTMLUnsafe",
     "ShadowRoot.prototype.childElementCount",
     "ShadowRoot.prototype.children",
     "ShadowRoot.prototype.clonable",
@@ -6597,8 +6561,6 @@
     "ShadowRoot.prototype.pictureInPictureElement",
     "ShadowRoot.prototype.pointerLockElement",
     "ShadowRoot.prototype.prepend",
-    "ShadowRoot.prototype.prependHTML",
-    "ShadowRoot.prototype.prependHTMLUnsafe",
     "ShadowRoot.prototype.querySelector",
     "ShadowRoot.prototype.querySelectorAll",
     "ShadowRoot.prototype.referenceTarget",
@@ -6607,12 +6569,6 @@
     "ShadowRoot.prototype.setHTML",
     "ShadowRoot.prototype.setHTMLUnsafe",
     "ShadowRoot.prototype.slotAssignment",
-    "ShadowRoot.prototype.streamAppendHTML",
-    "ShadowRoot.prototype.streamAppendHTMLUnsafe",
-    "ShadowRoot.prototype.streamHTML",
-    "ShadowRoot.prototype.streamHTMLUnsafe",
-    "ShadowRoot.prototype.streamPrependHTML",
-    "ShadowRoot.prototype.streamPrependHTMLUnsafe",
     "ShadowRoot.prototype.styleSheets",
     "SharedWorker",
     "SharedWorker.prototype",
@@ -7197,13 +7153,9 @@
     "Text",
     "Text.prototype",
     "Text.prototype.after",
-    "Text.prototype.afterHTML",
-    "Text.prototype.afterHTMLUnsafe",
     "Text.prototype.appendData",
     "Text.prototype.assignedSlot",
     "Text.prototype.before",
-    "Text.prototype.beforeHTML",
-    "Text.prototype.beforeHTMLUnsafe",
     "Text.prototype.constructor",
     "Text.prototype.data",
     "Text.prototype.deleteData",
@@ -7214,15 +7166,7 @@
     "Text.prototype.remove",
     "Text.prototype.replaceData",
     "Text.prototype.replaceWith",
-    "Text.prototype.replaceWithHTML",
-    "Text.prototype.replaceWithHTMLUnsafe",
     "Text.prototype.splitText",
-    "Text.prototype.streamAfterHTML",
-    "Text.prototype.streamAfterHTMLUnsafe",
-    "Text.prototype.streamBeforeHTML",
-    "Text.prototype.streamBeforeHTMLUnsafe",
-    "Text.prototype.streamReplaceWithHTML",
-    "Text.prototype.streamReplaceWithHTMLUnsafe",
     "Text.prototype.substringData",
     "Text.prototype.wholeText",
     "TextDecoder",
@@ -7402,10 +7346,6 @@
     "TrustedHTML.prototype",
     "TrustedHTML.prototype.toJSON",
     "TrustedHTML.prototype.toString",
-    "TrustedParserOptions",
-    "TrustedParserOptions.prototype",
-    "TrustedParserOptions.prototype.runScripts",
-    "TrustedParserOptions.prototype.sanitizer",
     "TrustedScript",
     "TrustedScript.prototype",
     "TrustedScript.prototype.toJSON",
@@ -7417,7 +7357,6 @@
     "TrustedTypePolicy",
     "TrustedTypePolicy.prototype",
     "TrustedTypePolicy.prototype.createHTML",
-    "TrustedTypePolicy.prototype.createParserOptions",
     "TrustedTypePolicy.prototype.createScript",
     "TrustedTypePolicy.prototype.createScriptURL",
     "TrustedTypePolicy.prototype.name",
```

  
#### 155.0.8040.2 (`2026-9-4`) ⚡
Added 2 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_154.0.8025.0_to_155.0.8040.2.diff), [json](./browser_apis/chrome-unstable_154.0.8025.0_to_155.0.8040.2.json), [full list](./browser_apis/chrome-unstable_155.0.8040.2.json))
 ```diff
--- ./browser_apis/chrome-unstable_154.0.8025.0.json	2026-09-04 18:37:17.140575173 +0000
+++ ./browser_apis/chrome-unstable_155.0.8040.2.json	2026-09-04 18:37:58.907625126 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9486,
+  "browserApiCount": 9488,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1679,6 +1679,7 @@
     "FontFace.prototype.variant",
     "FontFace.prototype.variationSettings",
     "FontFace.prototype.weight",
+    "FontFace.prototype.width",
     "FontFaceSet",
     "FontFaceSet.prototype",
     "FontFaceSet.prototype.add",
@@ -9367,6 +9368,7 @@
     "reportError",
     "requestAnimationFrame",
     "requestIdleCallback",
+    "requestResize",
     "resizeBy",
     "resizeTo",
     "scheduler",
```

  
#### 154.0.8025.0 (`2026-8-27`) ⚡
Added 1 APIs, removed 2 (see: [diff](./browser_apis/chrome-unstable_154.0.8013.2_to_154.0.8025.0.diff), [json](./browser_apis/chrome-unstable_154.0.8013.2_to_154.0.8025.0.json), [full list](./browser_apis/chrome-unstable_154.0.8025.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_154.0.8013.2.json	2026-08-27 23:17:14.442186739 +0000
+++ ./browser_apis/chrome-unstable_154.0.8025.0.json	2026-08-27 23:18:26.325845439 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9487,
+  "browserApiCount": 9486,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1572,7 +1572,6 @@
     "Fence.prototype.setReportEventDataForAutomaticBeacons",
     "FencedFrameConfig",
     "FencedFrameConfig.prototype",
-    "FencedFrameConfig.prototype.setSharedStorageContext",
     "FetchLaterResult",
     "FetchLaterResult.prototype",
     "FetchLaterResult.prototype.activated",
@@ -3323,6 +3322,7 @@
     "Iterator.prototype.find",
     "Iterator.prototype.flatMap",
     "Iterator.prototype.forEach",
+    "Iterator.prototype.includes",
     "Iterator.prototype.join",
     "Iterator.prototype.map",
     "Iterator.prototype.reduce",
@@ -8722,7 +8722,6 @@
     "XMLDocument.prototype.releaseEvents",
     "XMLDocument.prototype.replaceChildren",
     "XMLDocument.prototype.requestStorageAccess",
-    "XMLDocument.prototype.requestStorageAccessFor",
     "XMLDocument.prototype.rootElement",
     "XMLDocument.prototype.scripts",
     "XMLDocument.prototype.scrollingElement",
```

  
#### 154.0.8013.2 (`2026-8-21`) ⚡
Added 79 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_153.0.8003.0_to_154.0.8013.2.diff), [json](./browser_apis/chrome-unstable_153.0.8003.0_to_154.0.8013.2.json), [full list](./browser_apis/chrome-unstable_154.0.8013.2.json))
 ```diff
--- ./browser_apis/chrome-unstable_153.0.8003.0.json	2026-08-21 17:16:48.179512294 +0000
+++ ./browser_apis/chrome-unstable_154.0.8013.2.json	2026-08-21 17:17:23.249661860 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9408,
+  "browserApiCount": 9487,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1388,11 +1388,23 @@
     "DocumentType",
     "DocumentType.prototype",
     "DocumentType.prototype.after",
+    "DocumentType.prototype.afterHTML",
+    "DocumentType.prototype.afterHTMLUnsafe",
     "DocumentType.prototype.before",
+    "DocumentType.prototype.beforeHTML",
+    "DocumentType.prototype.beforeHTMLUnsafe",
     "DocumentType.prototype.name",
     "DocumentType.prototype.publicId",
     "DocumentType.prototype.remove",
     "DocumentType.prototype.replaceWith",
+    "DocumentType.prototype.replaceWithHTML",
+    "DocumentType.prototype.replaceWithHTMLUnsafe",
+    "DocumentType.prototype.streamAfterHTML",
+    "DocumentType.prototype.streamAfterHTMLUnsafe",
+    "DocumentType.prototype.streamBeforeHTML",
+    "DocumentType.prototype.streamBeforeHTMLUnsafe",
+    "DocumentType.prototype.streamReplaceWithHTML",
+    "DocumentType.prototype.streamReplaceWithHTMLUnsafe",
     "DocumentType.prototype.systemId",
     "DragEvent",
     "DragEvent.prototype",
@@ -2194,6 +2206,14 @@
     "HTMLButtonElement.prototype.validity",
     "HTMLButtonElement.prototype.value",
     "HTMLButtonElement.prototype.willValidate",
+    "HTMLCameraElement",
+    "HTMLCameraElement.prototype",
+    "HTMLCameraElement.prototype.error",
+    "HTMLCameraElement.prototype.oncancel",
+    "HTMLCameraElement.prototype.onerror",
+    "HTMLCameraElement.prototype.ontrack",
+    "HTMLCameraElement.prototype.setConstraints",
+    "HTMLCameraElement.prototype.track",
     "HTMLCanvasElement",
     "HTMLCanvasElement.prototype",
     "HTMLCanvasElement.prototype.captureStream",
@@ -2523,6 +2543,14 @@
     "HTMLMeterElement.prototype.min",
     "HTMLMeterElement.prototype.optimum",
     "HTMLMeterElement.prototype.value",
+    "HTMLMicrophoneElement",
+    "HTMLMicrophoneElement.prototype",
+    "HTMLMicrophoneElement.prototype.error",
+    "HTMLMicrophoneElement.prototype.oncancel",
+    "HTMLMicrophoneElement.prototype.onerror",
+    "HTMLMicrophoneElement.prototype.ontrack",
+    "HTMLMicrophoneElement.prototype.setConstraints",
+    "HTMLMicrophoneElement.prototype.track",
     "HTMLModElement",
     "HTMLModElement.prototype",
     "HTMLModElement.prototype.cite",
@@ -3295,6 +3323,7 @@
     "Iterator.prototype.find",
     "Iterator.prototype.flatMap",
     "Iterator.prototype.forEach",
+    "Iterator.prototype.join",
     "Iterator.prototype.map",
     "Iterator.prototype.reduce",
     "Iterator.prototype.some",
@@ -4209,6 +4238,7 @@
     "OfflineAudioContext.prototype.listener",
     "OfflineAudioContext.prototype.oncomplete",
     "OfflineAudioContext.prototype.onstatechange",
+    "OfflineAudioContext.prototype.renderQuantumSize",
     "OfflineAudioContext.prototype.resume",
     "OfflineAudioContext.prototype.sampleRate",
     "OfflineAudioContext.prototype.startRendering",
@@ -4309,8 +4339,12 @@
     "Option.prototype.constructor.prototype.accessKey",
     "Option.prototype.constructor.prototype.activeViewTransition",
     "Option.prototype.constructor.prototype.after",
+    "Option.prototype.constructor.prototype.afterHTML",
+    "Option.prototype.constructor.prototype.afterHTMLUnsafe",
     "Option.prototype.constructor.prototype.animate",
     "Option.prototype.constructor.prototype.append",
+    "Option.prototype.constructor.prototype.appendHTML",
+    "Option.prototype.constructor.prototype.appendHTMLUnsafe",
     "Option.prototype.constructor.prototype.ariaActionsElements",
     "Option.prototype.constructor.prototype.ariaActiveDescendantElement",
     "Option.prototype.constructor.prototype.ariaAtomic",
@@ -4372,6 +4406,8 @@
     "Option.prototype.constructor.prototype.autocorrect",
     "Option.prototype.constructor.prototype.autofocus",
     "Option.prototype.constructor.prototype.before",
+    "Option.prototype.constructor.prototype.beforeHTML",
+    "Option.prototype.constructor.prototype.beforeHTMLUnsafe",
     "Option.prototype.constructor.prototype.blur",
     "Option.prototype.constructor.prototype.checkVisibility",
     "Option.prototype.constructor.prototype.childElementCount",
@@ -4590,6 +4626,8 @@
     "Option.prototype.constructor.prototype.popover",
     "Option.prototype.constructor.prototype.prefix",
     "Option.prototype.constructor.prototype.prepend",
+    "Option.prototype.constructor.prototype.prependHTML",
+    "Option.prototype.constructor.prototype.prependHTMLUnsafe",
     "Option.prototype.constructor.prototype.previousElementSibling",
     "Option.prototype.constructor.prototype.pseudo",
     "Option.prototype.constructor.prototype.querySelector",
@@ -4601,6 +4639,8 @@
     "Option.prototype.constructor.prototype.removeAttributeNode",
     "Option.prototype.constructor.prototype.replaceChildren",
     "Option.prototype.constructor.prototype.replaceWith",
+    "Option.prototype.constructor.prototype.replaceWithHTML",
+    "Option.prototype.constructor.prototype.replaceWithHTMLUnsafe",
     "Option.prototype.constructor.prototype.requestFullscreen",
     "Option.prototype.constructor.prototype.requestPointerLock",
     "Option.prototype.constructor.prototype.role",
@@ -4625,6 +4665,18 @@
     "Option.prototype.constructor.prototype.slot",
     "Option.prototype.constructor.prototype.spellcheck",
     "Option.prototype.constructor.prototype.startViewTransition",
+    "Option.prototype.constructor.prototype.streamAfterHTML",
+    "Option.prototype.constructor.prototype.streamAfterHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamAppendHTML",
+    "Option.prototype.constructor.prototype.streamAppendHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamBeforeHTML",
+    "Option.prototype.constructor.prototype.streamBeforeHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamHTML",
+    "Option.prototype.constructor.prototype.streamHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamPrependHTML",
+    "Option.prototype.constructor.prototype.streamPrependHTMLUnsafe",
+    "Option.prototype.constructor.prototype.streamReplaceWithHTML",
+    "Option.prototype.constructor.prototype.streamReplaceWithHTMLUnsafe",
     "Option.prototype.constructor.prototype.style",
     "Option.prototype.constructor.prototype.tabIndex",
     "Option.prototype.constructor.prototype.tagName",
@@ -6519,6 +6571,8 @@
     "ShadowRoot.prototype.activeElement",
     "ShadowRoot.prototype.adoptedStyleSheets",
     "ShadowRoot.prototype.append",
+    "ShadowRoot.prototype.appendHTML",
+    "ShadowRoot.prototype.appendHTMLUnsafe",
     "ShadowRoot.prototype.childElementCount",
     "ShadowRoot.prototype.children",
     "ShadowRoot.prototype.clonable",
@@ -6542,6 +6596,8 @@
     "ShadowRoot.prototype.pictureInPictureElement",
     "ShadowRoot.prototype.pointerLockElement",
     "ShadowRoot.prototype.prepend",
+    "ShadowRoot.prototype.prependHTML",
+    "ShadowRoot.prototype.prependHTMLUnsafe",
     "ShadowRoot.prototype.querySelector",
     "ShadowRoot.prototype.querySelectorAll",
     "ShadowRoot.prototype.referenceTarget",
@@ -6550,6 +6606,12 @@
     "ShadowRoot.prototype.setHTML",
     "ShadowRoot.prototype.setHTMLUnsafe",
     "ShadowRoot.prototype.slotAssignment",
+    "ShadowRoot.prototype.streamAppendHTML",
+    "ShadowRoot.prototype.streamAppendHTMLUnsafe",
+    "ShadowRoot.prototype.streamHTML",
+    "ShadowRoot.prototype.streamHTMLUnsafe",
+    "ShadowRoot.prototype.streamPrependHTML",
+    "ShadowRoot.prototype.streamPrependHTMLUnsafe",
     "ShadowRoot.prototype.styleSheets",
     "SharedWorker",
     "SharedWorker.prototype",
@@ -7134,9 +7196,13 @@
     "Text",
     "Text.prototype",
     "Text.prototype.after",
+    "Text.prototype.afterHTML",
+    "Text.prototype.afterHTMLUnsafe",
     "Text.prototype.appendData",
     "Text.prototype.assignedSlot",
     "Text.prototype.before",
+    "Text.prototype.beforeHTML",
+    "Text.prototype.beforeHTMLUnsafe",
     "Text.prototype.constructor",
     "Text.prototype.data",
     "Text.prototype.deleteData",
@@ -7147,7 +7213,15 @@
     "Text.prototype.remove",
     "Text.prototype.replaceData",
     "Text.prototype.replaceWith",
+    "Text.prototype.replaceWithHTML",
+    "Text.prototype.replaceWithHTMLUnsafe",
     "Text.prototype.splitText",
+    "Text.prototype.streamAfterHTML",
+    "Text.prototype.streamAfterHTMLUnsafe",
+    "Text.prototype.streamBeforeHTML",
+    "Text.prototype.streamBeforeHTMLUnsafe",
+    "Text.prototype.streamReplaceWithHTML",
+    "Text.prototype.streamReplaceWithHTMLUnsafe",
     "Text.prototype.substringData",
     "Text.prototype.wholeText",
     "TextDecoder",
@@ -7327,6 +7401,10 @@
     "TrustedHTML.prototype",
     "TrustedHTML.prototype.toJSON",
     "TrustedHTML.prototype.toString",
+    "TrustedParserOptions",
+    "TrustedParserOptions.prototype",
+    "TrustedParserOptions.prototype.runScripts",
+    "TrustedParserOptions.prototype.sanitizer",
     "TrustedScript",
     "TrustedScript.prototype",
     "TrustedScript.prototype.toJSON",
@@ -7338,6 +7416,7 @@
     "TrustedTypePolicy",
     "TrustedTypePolicy.prototype",
     "TrustedTypePolicy.prototype.createHTML",
+    "TrustedTypePolicy.prototype.createParserOptions",
     "TrustedTypePolicy.prototype.createScript",
     "TrustedTypePolicy.prototype.createScriptURL",
     "TrustedTypePolicy.prototype.name",
```

  
#### 153.0.8003.0 (`2026-8-13`) ⚡
Added 12 APIs, removed 32 (see: [diff](./browser_apis/chrome-unstable_153.0.7993.0_to_153.0.8003.0.diff), [json](./browser_apis/chrome-unstable_153.0.7993.0_to_153.0.8003.0.json), [full list](./browser_apis/chrome-unstable_153.0.8003.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_153.0.7993.0.json	2026-08-13 18:43:24.428133278 +0000
+++ ./browser_apis/chrome-unstable_153.0.8003.0.json	2026-08-13 18:43:55.878207481 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9428,
+  "browserApiCount": 9408,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -2385,7 +2385,6 @@
     "HTMLIFrameElement.prototype.referrerPolicy",
     "HTMLIFrameElement.prototype.sandbox",
     "HTMLIFrameElement.prototype.scrolling",
-    "HTMLIFrameElement.prototype.sharedStorageWritable",
     "HTMLIFrameElement.prototype.src",
     "HTMLIFrameElement.prototype.srcdoc",
     "HTMLIFrameElement.prototype.width",
@@ -2397,6 +2396,7 @@
     "HTMLInputElement.prototype.autocomplete",
     "HTMLInputElement.prototype.checkValidity",
     "HTMLInputElement.prototype.checked",
+    "HTMLInputElement.prototype.createValueRange",
     "HTMLInputElement.prototype.defaultChecked",
     "HTMLInputElement.prototype.defaultValue",
     "HTMLInputElement.prototype.dirName",
@@ -2775,6 +2775,7 @@
     "HTMLTextAreaElement.prototype.autocomplete",
     "HTMLTextAreaElement.prototype.checkValidity",
     "HTMLTextAreaElement.prototype.cols",
+    "HTMLTextAreaElement.prototype.createValueRange",
     "HTMLTextAreaElement.prototype.defaultValue",
     "HTMLTextAreaElement.prototype.dirName",
     "HTMLTextAreaElement.prototype.disabled",
@@ -3072,7 +3073,6 @@
     "Image.prototype.naturalHeight",
     "Image.prototype.naturalWidth",
     "Image.prototype.referrerPolicy",
-    "Image.prototype.sharedStorageWritable",
     "Image.prototype.sizes",
     "Image.prototype.src",
     "Image.prototype.srcset",
@@ -3300,6 +3300,8 @@
     "Iterator.prototype.some",
     "Iterator.prototype.take",
     "Iterator.prototype.toArray",
+    "Iterator.zip",
+    "Iterator.zipKeyed",
     "JSON",
     "JSON.isRawJSON",
     "JSON.parse",
@@ -4295,6 +4297,11 @@
     "OffscreenCanvasRenderingContext2D.prototype.transform",
     "OffscreenCanvasRenderingContext2D.prototype.translate",
     "OffscreenCanvasRenderingContext2D.prototype.wordSpacing",
+    "OpaqueRange",
+    "OpaqueRange.prototype",
+    "OpaqueRange.prototype.disconnect",
+    "OpaqueRange.prototype.getBoundingClientRect",
+    "OpaqueRange.prototype.getClientRects",
     "Option",
     "Option.prototype",
     "Option.prototype.constructor",
@@ -4362,6 +4369,7 @@
     "Option.prototype.constructor.prototype.attributeStyleMap",
     "Option.prototype.constructor.prototype.attributes",
     "Option.prototype.constructor.prototype.autocapitalize",
+    "Option.prototype.constructor.prototype.autocorrect",
     "Option.prototype.constructor.prototype.autofocus",
     "Option.prototype.constructor.prototype.before",
     "Option.prototype.constructor.prototype.blur",
@@ -4814,8 +4822,6 @@
     "PerformanceMark",
     "PerformanceMark.prototype",
     "PerformanceMark.prototype.detail",
-    "PerformanceMarkConditional",
-    "PerformanceMarkConditional.prototype",
     "PerformanceMeasure",
     "PerformanceMeasure.prototype",
     "PerformanceMeasure.prototype.detail",
@@ -6545,31 +6551,6 @@
     "ShadowRoot.prototype.setHTMLUnsafe",
     "ShadowRoot.prototype.slotAssignment",
     "ShadowRoot.prototype.styleSheets",
-    "SharedStorage",
-    "SharedStorage.prototype",
-    "SharedStorage.prototype.append",
-    "SharedStorage.prototype.batchUpdate",
-    "SharedStorage.prototype.clear",
-    "SharedStorage.prototype.createWorklet",
-    "SharedStorage.prototype.delete",
-    "SharedStorage.prototype.run",
-    "SharedStorage.prototype.selectURL",
-    "SharedStorage.prototype.set",
-    "SharedStorage.prototype.worklet",
-    "SharedStorageAppendMethod",
-    "SharedStorageAppendMethod.prototype",
-    "SharedStorageAppendMethod.prototype.constructor",
-    "SharedStorageClearMethod",
-    "SharedStorageClearMethod.prototype",
-    "SharedStorageDeleteMethod",
-    "SharedStorageDeleteMethod.prototype",
-    "SharedStorageSetMethod",
-    "SharedStorageSetMethod.prototype",
-    "SharedStorageWorklet",
-    "SharedStorageWorklet.prototype",
-    "SharedStorageWorklet.prototype.addModule",
-    "SharedStorageWorklet.prototype.run",
-    "SharedStorageWorklet.prototype.selectURL",
     "SharedWorker",
     "SharedWorker.prototype",
     "SharedWorker.prototype.onerror",
@@ -6696,10 +6677,10 @@
     "StaticRange.prototype.constructor",
     "StaticRange.prototype.constructor.prototype",
     "StaticRange.prototype.constructor.prototype.collapsed",
-    "StaticRange.prototype.constructor.prototype.endContainer",
     "StaticRange.prototype.constructor.prototype.endOffset",
-    "StaticRange.prototype.constructor.prototype.startContainer",
     "StaticRange.prototype.constructor.prototype.startOffset",
+    "StaticRange.prototype.endContainer",
+    "StaticRange.prototype.startContainer",
     "StereoPannerNode",
     "StereoPannerNode.prototype",
     "StereoPannerNode.prototype.pan",
@@ -9326,7 +9307,6 @@
     "sessionStorage",
     "setInterval",
     "setTimeout",
-    "sharedStorage",
     "showDirectoryPicker",
     "showOpenFilePicker",
     "showSaveFilePicker",
```

  
#### 153.0.7993.0 (`2026-8-7`) ⚡
Added 0 APIs, removed 1 (see: [diff](./browser_apis/chrome-unstable_153.0.7979.3_to_153.0.7993.0.diff), [json](./browser_apis/chrome-unstable_153.0.7979.3_to_153.0.7993.0.json), [full list](./browser_apis/chrome-unstable_153.0.7993.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_153.0.7979.3.json	2026-08-08 00:40:41.560456615 +0000
+++ ./browser_apis/chrome-unstable_153.0.7993.0.json	2026-08-08 00:41:08.890149622 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9429,
+  "browserApiCount": 9428,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -2243,7 +2243,6 @@
     "HTMLEmbedElement.prototype.type",
     "HTMLEmbedElement.prototype.width",
     "HTMLFencedFrameElement",
-    "HTMLFencedFrameElement.canLoadOpaqueURL",
     "HTMLFencedFrameElement.prototype",
     "HTMLFencedFrameElement.prototype.allow",
     "HTMLFencedFrameElement.prototype.config",
```

  
#### 153.0.7979.3 (`2026-7-31`) ⚡
Added 1 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_152.0.7967.2_to_153.0.7979.3.diff), [json](./browser_apis/chrome-unstable_152.0.7967.2_to_153.0.7979.3.json), [full list](./browser_apis/chrome-unstable_153.0.7979.3.json))
 ```diff
--- ./browser_apis/chrome-unstable_152.0.7967.2.json	2026-07-31 15:51:12.194870541 +0000
+++ ./browser_apis/chrome-unstable_153.0.7979.3.json	2026-07-31 15:51:54.656137516 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9428,
+  "browserApiCount": 9429,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -3954,6 +3954,7 @@
     "Navigator.prototype.clipboard",
     "Navigator.prototype.connection",
     "Navigator.prototype.cookieEnabled",
+    "Navigator.prototype.cpuPerformance",
     "Navigator.prototype.createAuctionNonce",
     "Navigator.prototype.credentials",
     "Navigator.prototype.deprecatedReplaceInURN",
```

  
#### 152.0.7967.2 (`2026-7-24`) ⚡
Added 10 APIs, removed 5 (see: [diff](./browser_apis/chrome-unstable_152.0.7953.3_to_152.0.7967.2.diff), [json](./browser_apis/chrome-unstable_152.0.7953.3_to_152.0.7967.2.json), [full list](./browser_apis/chrome-unstable_152.0.7967.2.json))
 ```diff
--- ./browser_apis/chrome-unstable_152.0.7953.3.json	2026-07-24 14:40:30.306831425 +0000
+++ ./browser_apis/chrome-unstable_152.0.7967.2.json	2026-07-24 14:40:59.050959331 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9423,
+  "browserApiCount": 9428,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1339,6 +1339,7 @@
     "DeviceMotionEvent.prototype.accelerationIncludingGravity",
     "DeviceMotionEvent.prototype.interval",
     "DeviceMotionEvent.prototype.rotationRate",
+    "DeviceMotionEvent.requestPermission",
     "DeviceMotionEventAcceleration",
     "DeviceMotionEventAcceleration.prototype",
     "DeviceMotionEventAcceleration.prototype.x",
@@ -1355,6 +1356,7 @@
     "DeviceOrientationEvent.prototype.alpha",
     "DeviceOrientationEvent.prototype.beta",
     "DeviceOrientationEvent.prototype.gamma",
+    "DeviceOrientationEvent.requestPermission",
     "DevicePosture",
     "DevicePosture.prototype",
     "DevicePosture.prototype.onchange",
@@ -2766,6 +2768,7 @@
     "HTMLTemplateElement.prototype.shadowRootCustomElementRegistry",
     "HTMLTemplateElement.prototype.shadowRootDelegatesFocus",
     "HTMLTemplateElement.prototype.shadowRootMode",
+    "HTMLTemplateElement.prototype.shadowRootReferenceTarget",
     "HTMLTemplateElement.prototype.shadowRootSerializable",
     "HTMLTemplateElement.prototype.shadowRootSlotAssignment",
     "HTMLTextAreaElement",
@@ -6535,6 +6538,7 @@
     "ShadowRoot.prototype.prepend",
     "ShadowRoot.prototype.querySelector",
     "ShadowRoot.prototype.querySelectorAll",
+    "ShadowRoot.prototype.referenceTarget",
     "ShadowRoot.prototype.replaceChildren",
     "ShadowRoot.prototype.serializable",
     "ShadowRoot.prototype.setHTML",
@@ -6689,12 +6693,13 @@
     "SpeechSynthesisVoice.prototype.voiceURI",
     "StaticRange",
     "StaticRange.prototype",
-    "StaticRange.prototype.collapsed",
     "StaticRange.prototype.constructor",
-    "StaticRange.prototype.endContainer",
-    "StaticRange.prototype.endOffset",
-    "StaticRange.prototype.startContainer",
-    "StaticRange.prototype.startOffset",
+    "StaticRange.prototype.constructor.prototype",
+    "StaticRange.prototype.constructor.prototype.collapsed",
+    "StaticRange.prototype.constructor.prototype.endContainer",
+    "StaticRange.prototype.constructor.prototype.endOffset",
+    "StaticRange.prototype.constructor.prototype.startContainer",
+    "StaticRange.prototype.constructor.prototype.startOffset",
     "StereoPannerNode",
     "StereoPannerNode.prototype",
     "StereoPannerNode.prototype.pan",
```

  
#### 152.0.7953.3 (`2026-7-17`) ⚡
Added 3 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_152.0.7939.5_to_152.0.7953.3.diff), [json](./browser_apis/chrome-unstable_152.0.7939.5_to_152.0.7953.3.json), [full list](./browser_apis/chrome-unstable_152.0.7953.3.json))
 ```diff
--- ./browser_apis/chrome-unstable_152.0.7939.5.json	2026-07-17 17:54:33.117804265 +0000
+++ ./browser_apis/chrome-unstable_152.0.7953.3.json	2026-07-17 17:55:05.718740198 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9420,
+  "browserApiCount": 9423,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -2767,6 +2767,7 @@
     "HTMLTemplateElement.prototype.shadowRootDelegatesFocus",
     "HTMLTemplateElement.prototype.shadowRootMode",
     "HTMLTemplateElement.prototype.shadowRootSerializable",
+    "HTMLTemplateElement.prototype.shadowRootSlotAssignment",
     "HTMLTextAreaElement",
     "HTMLTextAreaElement.prototype",
     "HTMLTextAreaElement.prototype.autocomplete",
@@ -4810,6 +4811,8 @@
     "PerformanceMark",
     "PerformanceMark.prototype",
     "PerformanceMark.prototype.detail",
+    "PerformanceMarkConditional",
+    "PerformanceMarkConditional.prototype",
     "PerformanceMeasure",
     "PerformanceMeasure.prototype",
     "PerformanceMeasure.prototype.detail",
```

  
#### 152.0.7939.5 (`2026-7-14`) 
No browser API changes.

  
#### 152.0.7928.2 (`2026-7-6`) ⚡
Added 17 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_151.0.7912.0_to_152.0.7928.2.diff), [json](./browser_apis/chrome-unstable_151.0.7912.0_to_152.0.7928.2.json), [full list](./browser_apis/chrome-unstable_152.0.7928.2.json))
 ```diff
--- ./browser_apis/chrome-unstable_151.0.7912.0.json	2026-07-06 14:50:36.607117354 +0000
+++ ./browser_apis/chrome-unstable_152.0.7928.2.json	2026-07-06 14:51:11.252650639 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9403,
+  "browserApiCount": 9420,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -36,6 +36,7 @@
     "AnalyserNode.prototype.smoothingTimeConstant",
     "AnimationEvent",
     "AnimationEvent.prototype",
+    "AnimationEvent.prototype.animation",
     "AnimationEvent.prototype.animationName",
     "AnimationEvent.prototype.elapsedTime",
     "AnimationEvent.prototype.pseudoElement",
@@ -3157,6 +3158,13 @@
     "IntegrityViolationReportBody.prototype.documentURL",
     "IntegrityViolationReportBody.prototype.reportOnly",
     "IntegrityViolationReportBody.prototype.toJSON",
+    "InteractionContentfulPaint",
+    "InteractionContentfulPaint.prototype",
+    "InteractionContentfulPaint.prototype.interactionId",
+    "InteractionContentfulPaint.prototype.largestContentfulPaint",
+    "InteractionContentfulPaint.prototype.paintTime",
+    "InteractionContentfulPaint.prototype.presentationTime",
+    "InteractionContentfulPaint.prototype.toJSON",
     "InterestEvent",
     "InterestEvent.prototype",
     "InterestEvent.prototype.source",
@@ -4894,6 +4902,13 @@
     "PerformanceServerTiming.prototype.duration",
     "PerformanceServerTiming.prototype.name",
     "PerformanceServerTiming.prototype.toJSON",
+    "PerformanceSoftNavigation",
+    "PerformanceSoftNavigation.prototype",
+    "PerformanceSoftNavigation.prototype.getLargestInteractionContentfulPaint",
+    "PerformanceSoftNavigation.prototype.interactionId",
+    "PerformanceSoftNavigation.prototype.navigationType",
+    "PerformanceSoftNavigation.prototype.paintTime",
+    "PerformanceSoftNavigation.prototype.presentationTime",
     "PerformanceTiming",
     "PerformanceTiming.prototype",
     "PerformanceTiming.prototype.connectEnd",
@@ -7290,6 +7305,7 @@
     "TransformStreamDefaultController.prototype.terminate",
     "TransitionEvent",
     "TransitionEvent.prototype",
+    "TransitionEvent.prototype.animation",
     "TransitionEvent.prototype.elapsedTime",
     "TransitionEvent.prototype.propertyName",
     "TransitionEvent.prototype.pseudoElement",
@@ -7660,6 +7676,7 @@
     "VisibilityStateEntry.prototype.duration",
     "VisibilityStateEntry.prototype.entryType",
     "VisibilityStateEntry.prototype.name",
+    "VisibilityStateEntry.prototype.navigationId",
     "VisibilityStateEntry.prototype.startTime",
     "VisibilityStateEntry.prototype.toJSON",
     "VisualViewport",
```

  
#### 151.0.7912.0 (`2026-6-26`) ⚡
Added 29 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_151.0.7896.2_to_151.0.7912.0.diff), [json](./browser_apis/chrome-unstable_151.0.7896.2_to_151.0.7912.0.json), [full list](./browser_apis/chrome-unstable_151.0.7912.0.json))
 ```diff
--- ./browser_apis/chrome-unstable_151.0.7896.2.json	2026-06-26 15:41:46.511602233 +0000
+++ ./browser_apis/chrome-unstable_151.0.7912.0.json	2026-06-26 15:42:24.290554530 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9374,
+  "browserApiCount": 9403,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1422,6 +1422,7 @@
     "EditContext.prototype.updateText",
     "ElementInternals",
     "ElementInternals.prototype",
+    "ElementInternals.prototype.ariaActionsElements",
     "ElementInternals.prototype.ariaActiveDescendantElement",
     "ElementInternals.prototype.ariaAtomic",
     "ElementInternals.prototype.ariaAutoComplete",
@@ -1664,6 +1665,24 @@
     "FontFace.prototype.variant",
     "FontFace.prototype.variationSettings",
     "FontFace.prototype.weight",
+    "FontFaceSet",
+    "FontFaceSet.prototype",
+    "FontFaceSet.prototype.add",
+    "FontFaceSet.prototype.check",
+    "FontFaceSet.prototype.clear",
+    "FontFaceSet.prototype.delete",
+    "FontFaceSet.prototype.entries",
+    "FontFaceSet.prototype.forEach",
+    "FontFaceSet.prototype.has",
+    "FontFaceSet.prototype.keys",
+    "FontFaceSet.prototype.load",
+    "FontFaceSet.prototype.onloading",
+    "FontFaceSet.prototype.onloadingdone",
+    "FontFaceSet.prototype.onloadingerror",
+    "FontFaceSet.prototype.ready",
+    "FontFaceSet.prototype.size",
+    "FontFaceSet.prototype.status",
+    "FontFaceSet.prototype.values",
     "FontFaceSetLoadEvent",
     "FontFaceSetLoadEvent.prototype",
     "FontFaceSetLoadEvent.prototype.fontfaces",
@@ -2800,6 +2819,14 @@
     "HTMLUListElement.prototype.type",
     "HTMLUnknownElement",
     "HTMLUnknownElement.prototype",
+    "HTMLUserMediaElement",
+    "HTMLUserMediaElement.prototype",
+    "HTMLUserMediaElement.prototype.error",
+    "HTMLUserMediaElement.prototype.oncancel",
+    "HTMLUserMediaElement.prototype.onerror",
+    "HTMLUserMediaElement.prototype.onstream",
+    "HTMLUserMediaElement.prototype.setConstraints",
+    "HTMLUserMediaElement.prototype.stream",
     "HTMLVideoElement",
     "HTMLVideoElement.prototype",
     "HTMLVideoElement.prototype.cancelVideoFrameCallback",
@@ -4265,6 +4292,7 @@
     "Option.prototype.constructor.prototype.after",
     "Option.prototype.constructor.prototype.animate",
     "Option.prototype.constructor.prototype.append",
+    "Option.prototype.constructor.prototype.ariaActionsElements",
     "Option.prototype.constructor.prototype.ariaActiveDescendantElement",
     "Option.prototype.constructor.prototype.ariaAtomic",
     "Option.prototype.constructor.prototype.ariaAutoComplete",
@@ -8307,6 +8335,7 @@
     "WheelEvent.prototype.layerX",
     "WheelEvent.prototype.layerY",
     "WheelEvent.prototype.metaKey",
+    "WheelEvent.prototype.momentum",
     "WheelEvent.prototype.movementX",
     "WheelEvent.prototype.movementY",
     "WheelEvent.prototype.offsetX",
```

  
#### 151.0.7896.2 (`2026-6-18`) ⚡
Added 6 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_151.0.7886.2_to_151.0.7896.2.diff), [json](./browser_apis/chrome-unstable_151.0.7886.2_to_151.0.7896.2.json), [full list](./browser_apis/chrome-unstable_151.0.7896.2.json))
 ```diff
--- ./browser_apis/chrome-unstable_151.0.7886.2.json	2026-06-18 15:14:20.758982399 +0000
+++ ./browser_apis/chrome-unstable_151.0.7896.2.json	2026-06-18 15:14:47.635622655 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9368,
+  "browserApiCount": 9374,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1572,6 +1572,7 @@
     "File.prototype.slice",
     "File.prototype.stream",
     "File.prototype.text",
+    "File.prototype.textStream",
     "File.prototype.type",
     "File.prototype.webkitRelativePath",
     "FileList",
@@ -3765,7 +3766,9 @@
     "MediaStreamTrackGenerator.prototype.writable",
     "MediaStreamTrackProcessor",
     "MediaStreamTrackProcessor.prototype",
+    "MediaStreamTrackProcessor.prototype.discardedFrames",
     "MediaStreamTrackProcessor.prototype.readable",
+    "MediaStreamTrackProcessor.prototype.totalFrames",
     "MediaStreamTrackVideoStats",
     "MediaStreamTrackVideoStats.prototype",
     "MediaStreamTrackVideoStats.prototype.deliveredFrames",
@@ -5443,6 +5446,7 @@
     "Request.prototype.signal",
     "Request.prototype.targetAddressSpace",
     "Request.prototype.text",
+    "Request.prototype.textStream",
     "Request.prototype.url",
     "ResizeObserver",
     "ResizeObserver.prototype",
@@ -5478,6 +5482,7 @@
     "Response.prototype.status",
     "Response.prototype.statusText",
     "Response.prototype.text",
+    "Response.prototype.textStream",
     "Response.prototype.type",
     "Response.prototype.url",
     "Response.redirect",
@@ -6581,6 +6586,7 @@
     "SpeechRecognition.prototype.quality",
     "SpeechRecognition.prototype.start",
     "SpeechRecognition.prototype.stop",
+    "SpeechRecognition.prototype.unspokenPunctuation",
     "SpeechRecognitionErrorEvent",
     "SpeechRecognitionErrorEvent.prototype",
     "SpeechRecognitionErrorEvent.prototype.error",
```

  
#### 151.0.7886.2 (`2026-6-15`) ⚡
Added 6 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_151.0.7872.0_to_151.0.7886.2.diff), [json](./browser_apis/chrome-unstable_151.0.7872.0_to_151.0.7886.2.json), [full list](./browser_apis/chrome-unstable_151.0.7886.2.json))
 ```diff
--- ./browser_apis/chrome-unstable_151.0.7872.0.json	2026-06-15 16:44:12.215318812 +0000
+++ ./browser_apis/chrome-unstable_151.0.7886.2.json	2026-06-15 16:44:41.481572157 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9362,
+  "browserApiCount": 9368,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -1767,6 +1767,7 @@
     "GPUComputePassEncoder.prototype.popDebugGroup",
     "GPUComputePassEncoder.prototype.pushDebugGroup",
     "GPUComputePassEncoder.prototype.setBindGroup",
+    "GPUComputePassEncoder.prototype.setImmediates",
     "GPUComputePassEncoder.prototype.setPipeline",
     "GPUComputePassEncoder.prototype.writeTimestamp",
     "GPUComputePipeline",
@@ -1850,6 +1851,7 @@
     "GPURenderBundleEncoder.prototype.popDebugGroup",
     "GPURenderBundleEncoder.prototype.pushDebugGroup",
     "GPURenderBundleEncoder.prototype.setBindGroup",
+    "GPURenderBundleEncoder.prototype.setImmediates",
     "GPURenderBundleEncoder.prototype.setIndexBuffer",
     "GPURenderBundleEncoder.prototype.setPipeline",
     "GPURenderBundleEncoder.prototype.setVertexBuffer",
@@ -1869,6 +1871,7 @@
     "GPURenderPassEncoder.prototype.pushDebugGroup",
     "GPURenderPassEncoder.prototype.setBindGroup",
     "GPURenderPassEncoder.prototype.setBlendConstant",
+    "GPURenderPassEncoder.prototype.setImmediates",
     "GPURenderPassEncoder.prototype.setIndexBuffer",
     "GPURenderPassEncoder.prototype.setPipeline",
     "GPURenderPassEncoder.prototype.setScissorRect",
@@ -1912,6 +1915,7 @@
     "GPUSupportedLimits.prototype.maxComputeWorkgroupsPerDimension",
     "GPUSupportedLimits.prototype.maxDynamicStorageBuffersPerPipelineLayout",
     "GPUSupportedLimits.prototype.maxDynamicUniformBuffersPerPipelineLayout",
+    "GPUSupportedLimits.prototype.maxImmediateSize",
     "GPUSupportedLimits.prototype.maxInterStageShaderVariables",
     "GPUSupportedLimits.prototype.maxSampledTexturesPerShaderStage",
     "GPUSupportedLimits.prototype.maxSamplersPerShaderStage",
@@ -8260,9 +8264,11 @@
     "WebTransportDatagramDuplexStream.prototype",
     "WebTransportDatagramDuplexStream.prototype.incomingHighWaterMark",
     "WebTransportDatagramDuplexStream.prototype.incomingMaxAge",
+    "WebTransportDatagramDuplexStream.prototype.incomingMaxBufferedDatagrams",
     "WebTransportDatagramDuplexStream.prototype.maxDatagramSize",
     "WebTransportDatagramDuplexStream.prototype.outgoingHighWaterMark",
     "WebTransportDatagramDuplexStream.prototype.outgoingMaxAge",
+    "WebTransportDatagramDuplexStream.prototype.outgoingMaxBufferedDatagrams",
     "WebTransportDatagramDuplexStream.prototype.readable",
     "WebTransportDatagramDuplexStream.prototype.writable",
     "WebTransportError",
```

  
#### 151.0.7872.0 (`2026-6-4`) 
No browser API changes.

  
#### 150.0.7865.2 (`2026-6-1`) ⚡
Added 12 APIs, removed 0 (see: [diff](./browser_apis/chrome-unstable_150.0.7846.4_to_150.0.7865.2.diff), [json](./browser_apis/chrome-unstable_150.0.7846.4_to_150.0.7865.2.json), [full list](./browser_apis/chrome-unstable_150.0.7865.2.json))
 ```diff
--- ./browser_apis/chrome-unstable_150.0.7846.4.json	2026-06-01 15:58:07.515640708 +0000
+++ ./browser_apis/chrome-unstable_150.0.7865.2.json	2026-06-01 15:58:48.598353503 +0000
@@ -1,6 +1,6 @@
 {
   "browser": "chrome-unstable",
-  "browserApiCount": 9350,
+  "browserApiCount": 9362,
   "browserApis": [
     "AbsoluteOrientationSensor",
     "AbsoluteOrientationSensor.prototype",
@@ -2736,6 +2736,7 @@
     "HTMLTemplateElement",
     "HTMLTemplateElement.prototype",
     "HTMLTemplateElement.prototype.content",
+    "HTMLTemplateElement.prototype.htmlFor",
     "HTMLTemplateElement.prototype.shadowRootClonable",
     "HTMLTemplateElement.prototype.shadowRootCustomElementRegistry",
     "HTMLTemplateElement.prototype.shadowRootDelegatesFocus",
@@ -5001,8 +5002,15 @@
     "PressureRecord.prototype.toJSON",
     "ProcessingInstruction",
     "ProcessingInstruction.prototype",
+    "ProcessingInstruction.prototype.getAttribute",
+    "ProcessingInstruction.prototype.getAttributeNames",
+    "ProcessingInstruction.prototype.hasAttribute",
+    "ProcessingInstruction.prototype.hasAttributes",
+    "ProcessingInstruction.prototype.removeAttribute",
+    "ProcessingInstruction.prototype.setAttribute",
     "ProcessingInstruction.prototype.sheet",
     "ProcessingInstruction.prototype.target",
+    "ProcessingInstruction.prototype.toggleAttribute",
     "Profiler",
     "Profiler.prototype",
     "Profiler.prototype.sampleInterval",
@@ -5420,6 +5428,7 @@
     "Request.prototype.headers",
     "Request.prototype.integrity",
     "Request.prototype.isHistoryNavigation",
+    "Request.prototype.isReloadNavigation",
     "Request.prototype.json",
     "Request.prototype.keepalive",
     "Request.prototype.method",
@@ -6266,9 +6275,11 @@
     "Sanitizer.prototype",
     "Sanitizer.prototype.allowAttribute",
     "Sanitizer.prototype.allowElement",
+    "Sanitizer.prototype.allowProcessingInstruction",
     "Sanitizer.prototype.get",
     "Sanitizer.prototype.removeAttribute",
     "Sanitizer.prototype.removeElement",
+    "Sanitizer.prototype.removeProcessingInstruction",
     "Sanitizer.prototype.removeUnsafe",
     "Sanitizer.prototype.replaceElementWithChildren",
     "Sanitizer.prototype.setComments",
@@ -6563,6 +6574,7 @@
     "SpeechRecognition.prototype.onstart",
     "SpeechRecognition.prototype.phrases",
     "SpeechRecognition.prototype.processLocally",
+    "SpeechRecognition.prototype.quality",
     "SpeechRecognition.prototype.start",
     "SpeechRecognition.prototype.stop",
     "SpeechRecognitionErrorEvent",
```

  
#### 150.0.7846.4 (`2026-5-21`) 
No browser API changes.

  <!-- browserapis:end -->
