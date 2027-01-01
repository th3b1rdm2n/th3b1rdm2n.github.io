---
author: "Bírd Màn"
title: "WebView IPC: Understanding the JavaScript–Native Boundary"
date: "2027-01-01"
description: "Web content interactions with native application functionality through WebView bridges."
summary: "How embedded web content communicates with native application functionality: the architecture, exposed interfaces, message exchange, and security implications of crossing the boundary."
tags: ["Technology", "Tools"]
categories: ["Engineering", "Publication"]
aliases: ["webview-ipc---understanding-the-javascript-native-boundary"]
thumbnail: "images/banner-webview-ipc---understanding-the-javascript-native-boundary.webp"
---

# WebView IPC: Understanding the JavaScript–Native Boundary

> How embedded web content communicates with native application functionality: the architecture, exposed interfaces, message exchange, and security implications of crossing the boundary.

***

## References

- [Android WebView](https://developer.android.com/develop/ui/views/layout/webapps/webview)
- [addJavascriptInterface](https://developer.android.com/reference/android/webkit/WebView#addJavascriptInterface\(java.lang.Object,%20java.lang.String\))
- [WKScriptMessageHandler](https://developer.apple.com/documentation/webkit/wkscriptmessagehandler)
- [Electron Context Isolation](https://www.electronjs.org/docs/latest/tutorial/context-isolation)
- [Electron IPC](https://www.electronjs.org/docs/latest/tutorial/ipc)
- [WebView2](https://learn.microsoft.com/en-us/microsoft-edge/webview2/)

***

## Architecture

A **WebView** is an embeddable browser component that allows a **native application** (compiled or platform code running outside the browser engine) to load and execute web content. It provides the browser environment; the host application provides the native functionality.

The page and host application operate in separate execution environments. JavaScript runs inside the browser's JavaScript runtime, while native code runs within the application's runtime. Depending on the platform, these runtimes may share a process or communicate across separate processes.

| Component | Responsibility | Access |
| --- | --- | --- |
| Page | HTML (HyperText Markup Language), CSS (Cascading Style Sheets) and JavaScript | Browser capabilities |
| Browser engine | JavaScript execution, rendering and browser APIs (Application Programming Interfaces) | Browser environment |
| WebView | Embeds and manages the browser component | Host integration |
| Native application | Handles bridge requests and application functionality | Application privileges |
| Operating system (OS) | Provides files, devices and system services | Enforces application permissions |

Three concepts define the boundary:

- **Sandbox:** Isolates web content and restricts its access to resources outside the browser environment.
- **Bridge:** An interface deliberately exposed by the native application, allowing JavaScript to invoke native functionality or exchange messages with native handlers.
- **IPC (Inter-Process Communication):** Communication between separate operating-system processes, commonly through messages or other transport mechanisms.

**Bridge and IPC are not interchangeable.** A bridge describes the exposed communication interface; IPC describes communication between processes. A bridge may use IPC internally, but it can also operate through in-process bindings, callbacks or framework-specific dispatch mechanisms.

The distinction between a runtime and a process is equally important. A **runtime** is the engine that executes code (such as V8 or JavaScriptCore); a **process** is an OS-isolated execution unit with its own memory address space. Separate runtimes do not necessarily imply separate processes—two runtimes can live inside one process or communicate across separate processes.

The architecture can be understood as a restricted environment communicating with a more privileged host through an explicitly exposed interface. Crossing this **privilege (or trust) boundary** means the receiver must treat all incoming inputs as untrusted, even if the caller looks legitimate.

```mermaid
flowchart LR
  P["Web page<br/>JavaScript runtime"] -->|"Bridge invocation"| B["Bridge<br/>API / message endpoint"]
  B -->|"Dispatch / IPC"| N["Native handler<br/>Application privileges"]
  N --> O["Operating system<br/>Files · Tokens · Devices"]
  N -->|"Response / callback"| B
  B --> P
```

**Browser** = untrusted user interface; **Bridge** = native access interface; **Native** = privileged application code; **Boundary** = trust enforcement.

***

## Implementation

The communication mechanism differs between platforms, but the general exchange follows the same pattern:

- **Invocation:** JavaScript calls an exposed method, posts a message or triggers a host-recognized event.
- **Marshaling:** Arguments are converted into a representation the receiving environment understands.
- **Dispatch:** The bridge delivers the request to the appropriate native handler.
- **Execution:** Native code performs the requested operation using the host application's privileges.
- **Response:** Results return through a synchronous value, Promise, callback or separate message.

**Serialization** encodes data into a transferable format (bytes or text), such as **JSON (JavaScript Object Notation)**. **Marshaling** packages, translates and moves values between execution environments (including type or handle mapping). They are related but not identical.

> **Synchronous vs. Asynchronous responses:** A **synchronous** call pauses JavaScript execution until the native code returns a value. An **asynchronous** call (using messages, callbacks or Promises) sends the request and lets JavaScript keep running while waiting for the reply.

### Platform implementations

| Platform | JavaScript interface | Native registration / handler | Response |
| --- | --- | --- | --- |
| Android WebView | `window.Android.method(args)` | `addJavascriptInterface(obj, "Android")` | Synchronous return |
| iOS WKWebView | `window.webkit.messageHandlers.name.postMessage(x)` | `WKScriptMessageHandler` + `add(_:name:)` | Asynchronous message; native can evaluate JavaScript or use reply-capable handlers (`WKScriptMessageHandlerWithReply`) |
| Electron | `window.api.method()` | `contextBridge.exposeInMainWorld` + `ipcMain.handle` | Promise via `invoke` |
| WebView2 | `chrome.webview.postMessage(x)` / `chrome.webview.hostObjects.name.method()` | `WebMessageReceived` / `AddHostObjectToScript` | Message response / host-object result |
| CEF (Chromium Embedded Framework) / CefSharp | `cefQuery(...)` / registered JavaScript objects | Message router / `RegisterAsyncJsObject` | Callback |
| React Native WebView | `window.ReactNativeWebView.postMessage(str)` | `onMessage` | Message response through injected JavaScript |
| Flutter WebView | `window.flutter_inappwebview.callHandler(...)` | `addJavaScriptHandler` | Promise-style response |

### Platform-specific mechanics

**Android WebView**

`addJavascriptInterface()` exposes a Java object to JavaScript under a specified name.

```java
webView.addJavascriptInterface(new WebAppInterface(), "Android");
```

JavaScript can then invoke its exposed methods:

```javascript
window.Android.method("value");
```

On Android 4.2+ (API level 17 and newer), methods must be annotated with `@JavascriptInterface` to be exposed to JavaScript. However, the interface is exposed to all frames (including `iframe` elements), and the API does not provide a reliable per-caller origin authorization mechanism. On modern Android, the primary risk is over-privileged JavaScript interfaces exposed without adequate origin, frame, or navigation controls.

**iOS WKWebView**

`WKUserContentController` registers native message handlers accessible through:

```javascript
window.webkit.messageHandlers.bridge.postMessage({
  action: "example",
  value: "data"
});
```

The native application receives a `WKScriptMessage` through `WKScriptMessageHandler`. Communication is message-oriented; returning data requires an appropriate reply mechanism (such as `WKScriptMessageHandlerWithReply`) or a separate JavaScript evaluation.

**Electron**

Electron separates renderer and main processes. The renderer hosts web content; the main process has access to native application functionality.

A **preload script** runs with selective access before page scripts execute, wiring safe wrappers to IPC channels. With `contextIsolation: true` (and `nodeIntegration: false`), `contextBridge.exposeInMainWorld()` exposes a controlled API to the renderer, while `ipcRenderer` and `ipcMain` provide communication between processes.

```javascript
// Preload
contextBridge.exposeInMainWorld("api", {
  readData: () => ipcRenderer.invoke("read-data")
});
```

```javascript
// Main process
ipcMain.handle("read-data", async () => {
  return readData();
});
```

This distinction matters: exposing a controlled function is safer than exposing unrestricted IPC access.

**WebView2**

WebView2 supports message communication through `chrome.webview.postMessage()` and native host objects through `AddHostObjectToScript()`.

These are different interfaces: one exchanges messages, while the other exposes native objects and methods directly to JavaScript.

**CEF / CefSharp, React Native and Flutter**

These frameworks provide their own message routers, registered JavaScript objects or handler mechanisms. Despite differences in registration and response handling, they all create a communication path between web content and host functionality.

### Less obvious communication interfaces

Not every bridge appears as an injected object.

- **Custom URL (Uniform Resource Locator) schemes:** JavaScript navigates to an application-defined scheme (such as `app://action`), which native navigation handlers intercept and interpret as a command rather than a document fetch.
- **Intercepted browser APIs:** The host intercepts calls such as `prompt()` or `console.log()` and interprets their arguments as messages.
- **Legacy Windows interfaces:** `window.external.notify()` provides a native communication mechanism in older WebView integrations.
- **Message handlers:** Named endpoints such as `window.webkit.messageHandlers` expose message-based communication.
- **Host objects:** Native objects can be registered directly into the JavaScript environment, exposing callable methods.

### Enumerating exposed interfaces

Inspect the JavaScript environment for host-injected properties and framework-specific objects. A basic property comparison can identify candidates:

```javascript
// Create a fresh iframe to obtain a baseline window environment.
const frame = document.createElement("iframe");
document.body.appendChild(frame);

// Capture the iframe's global properties as the baseline.
const baseline = new Set(
  Object.getOwnPropertyNames(frame.contentWindow)
);

// Remove the iframe after capturing its properties.
frame.remove();

// Identify global properties present in the current window but absent from the baseline.
const candidates = Object.getOwnPropertyNames(window)
  .filter(name => !baseline.has(name));

// Display the properties for further investigation.
console.log(candidates);
```

This is a **heuristic** (a practical best-guess scan), not a definitive enumeration technique. Frame-specific properties, prototype-chain properties, non-enumerable interfaces, access restrictions and differences between execution contexts can affect the result.

Also inspect:

- `window` and other global objects for injected interfaces.
- `window.webkit.messageHandlers` for WKWebView handlers.
- `chrome.webview` and `chrome.webview.hostObjects` namespaces for WebView2.
- Custom URL schemes and navigation delegates.
- Intercepted browser APIs and message channels.
- Native application binaries and source/configuration for bridge registration, handler names and exposed methods.

The objective is to establish the complete communication surface: every exposed interface, its native destination, accepted arguments and response mechanism.

***

## Security

A WebView bridge connects restricted web content to functionality running with the native application's privileges. It is therefore a potential privilege-conferral mechanism.

The security of the boundary depends on two things: **who can invoke the bridge and what the bridge permits them to do.**

| Flaw | Mechanism | Potential impact |
| --- | --- | --- |
| Missing origin restrictions | Bridge exposed to untrusted pages or navigation not properly controlled | Untrusted content invokes privileged methods |
| Over-broad interface | Generic `eval`, `loadUrl`, file access or arbitrary command forwarding | Unauthorized native operations |
| Missing input validation | Native handlers trust attacker-controlled paths, URLs, intents or queries | Path traversal, unintended actions or sensitive-data access |
| Unsafe Android JavaScript interface | Legacy (pre-API 17) interfaces expose unintended Java methods through **reflection** (inspecting or calling code dynamically at runtime) | Unauthorized Java functionality; historically, Remote Code Execution (RCE) |
| Electron IPC passthrough | Preload exposes arbitrary channel names or unrestricted IPC methods | Renderer reaches unintended main-process handlers |
| Unsafe reply construction | Native code interpolates untrusted values into executable JavaScript | Script injection into the page or bridge context |
| Weak frame validation | Native handler does not establish which frame or document sent a message | Untrusted frames invoke privileged operations |
| Excessive bridge lifetime | Bridge remains available after navigation or across untrusted content | Privileged interface becomes reachable by unintended callers |

### Origin and frame security

**Origin** validation checks the combination of scheme, host and port (for example, `https://app.example.com`) to determine which web origins may access a bridge. **Frame** validation determines which specific document context (`window` or `iframe`) is making the request.

These are related but distinct checks. A trusted page can contain an attacker-controlled `iframe`, suffer **XSS (Cross-Site Scripting)** or load compromised third-party content. A check that only considers the top-level page may therefore be insufficient.

The host must enforce its intended navigation policy, establish the actual caller context where the framework supports it, and avoid treating JavaScript-supplied origin values as proof of identity.

### Native input and privilege boundaries

Even an authorized origin should not automatically receive unrestricted native functionality.

Every native handler must validate its arguments and enforce authorization for the requested operation. A trusted page can still contain exploitable JavaScript, and a compromised page should not automatically gain access to every native capability.

Particular attention belongs on:

- File paths and filesystem operations.
- URLs, redirects and navigation destinations.
- Intents and application activity launches.
- Authentication tokens and session data.
- Generic command execution or method forwarding.
- Cross-frame and cross-origin message handling.

### Return-path security

The response path is another boundary crossing.

If native code inserts untrusted data into JavaScript passed to `evaluateJavaScript`, attacker-controlled values may become executable code. Prefer safe argument-passing and data serialization over constructing executable scripts through string concatenation.

The same principle applies to logging, callbacks, coercion and convenience APIs: they can create indirect paths through which data crosses a security boundary.

The transferable lesson is that **every path to a sensitive operation must enforce the same security assumptions**, not just the obvious entry point.

### Security assessment

The investigation reduces to three questions:

- **Which doors exist?** Enumerate injected globals, message handlers, host objects, custom schemes, intercepted APIs and navigation-based channels.
- **What can each door do?** Identify methods, message names, accepted arguments, native handlers, response paths and the privileges behind them.
- **Who can use each door, and what is actually checked?** Establish caller context, origin and frame restrictions, input validation, authorization and navigation lifecycle.

For example, finding an unguarded `iframe` that can call a native file-read handler answers all three: *the door* is the injected bridge, *the capability* is arbitrary file read, and *the missing check* is frame/origin validation paired with path validation.

A bridge is not inherently a vulnerability. The finding exists when attacker-controlled content can invoke a native operation it should not be permitted to access, producing demonstrable security impact. **The security boundary is not the bridge's existence. It is the authority the bridge grants to its caller.**
