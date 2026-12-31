---
author: "Bírd Màn"
title: "$0: Decoding Google: Converting a Black Box to a White Box"
date: "2026-12-31"
description: "Exploring Google's hidden APIs through discovery documents, authentication mechanisms, and error analysis to uncover their underlying architecture for security research."
summary: "A story of how discovering discovery documents, abusing authentication mechanisms, and leveraging error messages can transform Google's opaque APIs into a transparent landscape for security research"
tags: ["Security", "Research"]
categories: ["Engineering", "Publication"]
aliases: ["decoding-google-converting-a-black-box-to-a-white-box"]
thumbnail: "images/banner-decoding-google-converting-a-black-box-to-a-white-box.webp"
---

# $0: Decoding Google: Converting a Black Box to a White Box

> *A story of how discovering discovery documents, abusing authentication mechanisms, and leveraging error messages can transform Google's opaque APIs into a transparent landscape for security research*

***

## References

- [Original Research: Decoding Google: Converting a Black Box to a White Box](https://brutecat.com/articles/decoding-google/)
- [Google APIs Discovery Service Documentation](https://developers.google.com/discovery)
- [Google Cloud Authentication Documentation](https://cloud.google.com/docs/authentication)
- [Google Identity Platform Documentation](https://developers.google.com/identity)
- [Google Play Services Documentation](https://developers.google.com/android/guides/overview)
- [gRPC Documentation](https://grpc.io/)
- [Protocol Buffers Documentation](https://protobuf.dev/)
- [SAPISIDHASH Authentication](https://stackoverflow.com/questions/24426053/what-is-sapisidhash)
- [DroidGuard Investigation](https://gist.github.com/brutecat/4e2156a7f6c7832641a9f36408ebdd1f)
- [req2proto Tool](https://github.com/ddd/req2proto)

***

## Ruse

### Overview

Google operates a vast ecosystem of public and private APIs that power its services, from YouTube and Gmail to internal tools and infrastructure. These APIs are built on a sophisticated infrastructure that includes RESTful endpoints, gRPC services, and Protocol Buffers. Understanding how to interact with these APIs is crucial for security research.

A key component of Google's API ecosystem is the **Discovery Document**. Similar to OpenAPI/Swagger documents, discovery documents describe the available API methods, parameters, and data structures. They are essential for understanding how an API works and are used by Google's client libraries and API Explorer.

The discovery documents are accessible at a well-known endpoint for many Google APIs:
```
GET /$discovery/rest
```

**Authentication and Authorization**

Google APIs use multiple layers of authentication:

1.  **API Keys (`X-Goog-Api-Key`)**: A simple, project-level identifier used for unauthenticated access. They provide context about which Google Cloud project is making the request, enabling or disabling specific APIs.

2.  **Cookie-Based Authentication (Web)**: For web applications, authentication is handled via cookies (e.g., `SAPISID`). The `Authorization: SAPISIDHASH <HASH>` header is generated from the `SAPISID` cookie and is used to authenticate the user.

3.  **Bearer Tokens (Android/iOS)**: On mobile platforms, Google uses OAuth 2.0 bearer tokens (e.g., `Authorization: Bearer ya29.<TOKEN>`). These tokens are scoped to specific permissions and are generated from a refresh token tied to the user's account.

4.  **Spatula Header (`X-Goog-Spatula`)**: This is a keyless authentication header used in Android app traffic. It provides the context of an Android app's Google Cloud project, effectively acting like an API key but with app-specific context.

**Protocol Buffers and gRPC**

Google heavily uses Protocol Buffers (protobufs) for efficient, structured data serialization. Many APIs are built on gRPC, a high-performance RPC framework. Google APIs support multiple wire formats for requests and responses:
- **`application/json`**: Standard JSON
- **`application/json+protobuf`**: A JSON array representation of a protobuf message (also called ProtoJson)
- **`application/x-protobuf`**: Raw binary protobuf data (Proto over HTTP)
- **`application/grpc`**: Native gRPC

A crucial component in Google's API infrastructure is the **Extensible Service Proxy (ESP)**. The ESP sits in front of the actual Google microservices and handles:
- Transcoding between different request formats (JSON, ProtoJson, Protobuf) and gRPC.
- Request validation and routing.
- Authentication and authorization checks.
- Error handling and response formatting.

### Mechanics

**1. Standard Discovery Document Access**

For public Google APIs (like the YouTube Data API v3), the discovery document is publicly accessible and requires no authentication:
```
GET https://youtube.googleapis.com/youtube/v3/$discovery/rest
```
This returns a comprehensive JSON description of the API, including all methods, parameters, and data structures. This document is often used by Google's client libraries and tools like the Google APIs Explorer.

**2. Private API Discovery Documents**

Many internal or private Google APIs (like the Takeout Private API or the Internal People API) also have discovery documents. However, accessing them typically requires authentication or the correct context.

- **With API Key**: An API key might be required to access the discovery document.
- **With Spatula Header**: For Android-specific APIs, the `X-Goog-Spatula` header provides the necessary app context.
- **With Bearer Token**: Authenticated endpoints can be accessed with an OAuth 2.0 bearer token.

**3. Staging and Testing Environments**

Google provides staging and testing environments for many APIs, accessible at domains like `*.sandbox.googleapis.com` (e.g., `staging-people-pa.sandbox.googleapis.com`). These environments often have different security configurations. In some cases, they are less restrictive or include debugging information. For instance, the staging discovery document for the Internal People API at the time of research contained extensive developer comments, leaking internal design details.

**4. Visibility Labels and Hidden Capabilities**

Google APIs support a feature called **Visibility Labels**. These labels control which API methods and features are visible and accessible. Different Google Cloud projects or API clients may have different visibility labels enabled, granting them access to additional functionality. The `labels` parameter can be used to request a discovery document with specific visibility labels:
```
GET /$discovery/rest?labels=PANTHEON
```
This can reveal hidden methods and parameters not shown in the standard, unlabeled discovery document.

### Usage

**1. Web Authentication (Cookie-Based)**

When a user is logged into a Google web application (like Gmail or Google Chat), their browser maintains cookies that authenticate their session. API requests from these web apps include:

- **`Cookie` Header**: Contains session cookies (e.g., `SAPISID`, `HSID`, `SSID`).
- **`Authorization: SAPISIDHASH`**: A hash generated from the `SAPISID` cookie value.
- **`X-Goog-Api-Key`**: An API key associated with the Google Cloud project that owns the web application.
- **`Referer` Header**: Often used as an additional security check.

**2. Android Authentication (Bearer Token)**

On Android, Google Play Services manages the user's Google account. Applications use a refresh token (stored securely by Play Services) to obtain short-lived OAuth 2.0 bearer tokens.

- **Bearer Token**: The `Authorization: Bearer ya29.<TOKEN>` header authenticates the request.
- **Spatula Header**: The `X-Goog-Spatula` header provides the app context. This header is a base64-encoded protobuf containing the app's package name and the SHA1 hash of its signing certificate.
- **No API Key Required**: The bearer token itself contains the context of the Google Cloud project associated with the requesting app.

**3. Obtaining an Android Refresh Token**

The researcher describes a method to obtain an Android refresh token:
1.  Authenticate via `https://accounts.google.com/EmbeddedSetup`.
2.  Capture the `oauth_token` cookie.
3.  Exchange the `oauth_token` for an Android refresh token via `android.googleapis.com/auth`.
4.  Use the refresh token to generate bearer tokens with specific scopes.

### Limitations

The Google API ecosystem relies on several intended security controls:

- **Authentication and Authorization**: APIs require either authentication (user context) or authorization (API key/project context).
- **Scope Enforcement**: Bearer tokens are limited to specific OAuth scopes, restricting access to only authorized functionality.
- **API Key Enforcement**: APIs are only accessible if the provided API key has the necessary API enabled in its associated Google Cloud project.
- **Input Validation**: The ESP validates request payloads against the protobuf definitions, rejecting malformed or invalid data.
- **Visibility Labels**: Hidden methods are protected by visibility labels, intended to restrict them to internal testing or specific clients.
- **Access Control on Staging Environments**: Staging environments are intended to be internal and not publicly accessible.

***

## Research

### Discovery

This research by the author of the blog post (who goes by the handle "brutecat") focuses on a systematic approach to mapping and understanding Google's internal API attack surface. The core methodology involves "converting a black box to a white box"—transforming an opaque, unknown system into a well-understood, documented one.

**Phase 1: Finding Discovery Documents**

The researcher began by exploring the existence of discovery documents beyond public Google APIs. They discovered that many private APIs also have discovery documents, though they may be protected.

- **Takeout Private API**: A `403 Forbidden` error when accessing `/$discovery/rest` indicated that the API required an API key.
- **Internal People API**: The discovery document was accessible with the correct context (API key + Referer header).
- **Staging Environment**: The staging version of the Internal People API (`staging-people-pa.sandbox.googleapis.com`) contained extensive comments in its discovery document, revealing internal design details and documentation that Google later removed.

**Phase 2: Understanding Authentication Contexts**

To access protected discovery documents, the researcher analyzed how Google API authentication works on the web and on Android.

- **Web (Cookie + API Key)**: They identified that the `X-Goog-Api-Key` header, combined with the `Referer` and cookie-based authentication, grants access to the Internal People API's discovery document.
- **Android (Spatula Header)**: They identified the `X-Goog-Spatula` header as a keyless authentication mechanism. By reverse-engineering its format (a protobuf containing `package_name` and an encoded `SHA1`), they realized they could impersonate any Android app client and gain access to its associated Google Cloud project context.

**Phase 3: Leaking Request Parameters Through Error Messages**

For APIs where discovery documents were inaccessible (e.g., `youtubei.googleapis.com`), the researcher found an innovative method to brute-force the API's structure using error messages.

They observed that when making a request with the `application/json+protobuf` content type and sending an array of values `[1, 2, 3, ...]`, the Extensible Service Proxy (ESP) attempted to match each array element to the protobuf fields in order. If a field type was incorrect, the error message would reveal the correct field name and type.

**Example from YouTube InnerTube API:**

```
Invalid value at 'context' (type.googleapis.com/youtube.api.pfiinnertube.YoutubeApiInnertube.InnerTubeContext), 1
Invalid value at 'browse_id' (TYPE_STRING), 2
Invalid value at 'params' (TYPE_STRING), 3
...
```

By iterating through array positions and data types (integers, booleans, strings), the researcher could reconstruct the entire protobuf message definition for any endpoint. They automated this process with the `req2proto` tool.

**Phase 4: Enumerating Visibility Labels**

Building on prior research (from Ezequiel Pereira), the researcher discovered the `labels=PANTHEON` parameter. Using this with an API key from `console.cloud.google.com` revealed a significantly larger discovery document for `servicemanagement.googleapis.com` (329k vs 214k bytes), exposing hidden methods and documentation.

### Exploitation

The researcher's findings provide a powerful set of primitives for enumerating and attacking Google's internal APIs. The exploitation chain is as follows:

**Step 1: Obtain Contextual Authentication**

- **For Web APIs**: Obtain an API key and `SAPISIDHASH` from a Google web app session.
- **For Android APIs**:
    1.  Obtain an Android refresh token.
    2.  Generate a bearer token in the context of a specific Android app (e.g., Google Chat, Google Play Games). This is done by using the refresh token with the correct `app`, `client_sig`, and scopes.
    3.  Alternatively, forge a `X-Goog-Spatula` header with the app's package name and signature hash to act as a keyless authentication.

**Step 2: Access Discovery Documents**

With the correct authentication context, access the discovery document of target internal APIs:
```
GET /$discovery/rest?labels=PANTHEON
Host: <API_HOST>
X-Goog-Api-Key: <API_KEY>
Authorization: <AUTH_TOKEN>
X-Goog-Spatula: <FORGED_HEADER>
```
This reveals all available methods, parameters, and data structures, including hidden ones.

**Step 3: Enumerate Unknown API Structures (Proto-Recon)**

For APIs where the discovery document is not accessible (e.g., `youtubei.googleapis.com`), use the `req2proto` technique:
1.  Send a request to the target endpoint with `Content-Type: application/json+protobuf`.
2.  Send an array of integers (e.g., `[1,2,3,...,50]`) as the request body.
3.  Parse the error response, which reveals all field names and types at each array position.
4.  Refine the enumeration by sending arrays with different data types (booleans, strings) to discover all possible fields.
5.  For nested messages, repeat the process by sending structured data (e.g., `[{"field": 1, "array": [1,2,3]}]`) to map the full protobuf definition.

**Step 4: Analyze and Attack**

With a complete understanding of the API's structure and methods, the researcher can now:

- Identify interesting or sensitive endpoints.
- Discover hidden methods and parameters.
- Fuzz endpoints with malicious payloads.
- Find logic bugs or authorization flaws.
- Understand internal services and their capabilities.

### Impact

This systematic approach to understanding Google's internal APIs has a profound impact on security research and the potential for discovering vulnerabilities.

- **Complete API Enumeration**: Attackers can map the entire attack surface of Google's internal APIs, discovering endpoints and methods that were never intended to be public. This transforms the "black box" of Google's infrastructure into a "white box."
- **Discovery of Hidden and Sensitive Functionality**: The `labels=PANTHEON` technique reveals hidden methods, bypassing Google's attempt to keep certain functionality internal.
- **Bypass of API Key and Project Restrictions**: The ability to forge `X-Goog-Spatula` headers or generate bearer tokens in the context of any Google app allows attackers to impersonate legitimate clients and access APIs that might otherwise be restricted to specific internal projects.
- **Identification of Private Services**: The discovery of endpoints like `playatoms-pa.googleapis.com`, `gameswhitelisted.googleapis.com`, and `staging-people-pa.sandbox.googleapis.com` reveals the existence and internal URLs of private services.
- **Information Leakage**: Staging discovery documents, especially before Google removed the comments, contained internal developer documentation, design decisions, and cross-references to other internal systems (e.g., "go/reachability").

### Lessons

#### 1. Discovery Documents Are a Vast Attack Surface

The presence of publicly accessible (or partially accessible) discovery documents for private APIs is a significant security concern. While discovery documents are essential for API development, they provide attackers with a comprehensive blueprint of an API's attack surface. Organizations must strictly control access to discovery documents, especially for internal APIs, and ensure they do not leak sensitive comments or development details.

#### 2. Authentication Context Is a Boundary

The research demonstrates that the "context" of an API request (which Google Cloud project, which Android app) is a critical security boundary. The ability to forge `X-Goog-Spatula` headers or generate tokens with a different `client_sig` and `app` effectively allows attackers to impersonate any client project, bypassing restrictions tied to that context. This is a powerful form of privilege escalation.

#### 3. Staging Environments Are a Rich Target

Staging and testing environments, often less locked down and more verbose, are prime targets for reconnaissance. The `staging-people-pa.sandbox.googleapis.com` discovery document leaked internal comments, and the staging environment for Deployment Manager was where a previous critical RCE bug was found. Security controls in staging environments should mirror production as closely as possible.

#### 4. Error Messages Are a Vector for Information Disclosure

The "Proto-Recon" technique is a brilliant example of how error messages can be abused to reconstruct internal data structures. This is a reminder to keep error messages generic and avoid exposing implementation details to unauthenticated or low-privileged users. The Extensible Service Proxy's validation errors were far too verbose.

#### 5. Protocol Buffers Are Not Opaque

While protobufs are binary and efficient, they are not secure by obscurity. The Proto-Recon technique shows that with a little ingenuity, the entire structure of a protobuf message can be reverse-engineered simply by observing error messages. Organizations should not rely on the binary nature of protobufs for security.

#### 6. The Combination of Vulnerabilities Is More Dangerous

The researcher's methodology is a powerful combination of:
- Finding discovery documents (attack surface mapping).
- Impersonating clients (authentication context bypass).
- Reconstructing API structures (proto-recon).

Each step alone is concerning, but together they provide a comprehensive toolkit for exploring and attacking Google's private infrastructure.

#### 7. Client IDs and Package Names Are Not Secrets

The discovery that `client_sig` is not the SHA1 hash of the app signature in all cases, and the solution of brute-forcing combinations, highlights that developers should not treat these as secrets. The security model should not rely on the secrecy of client identifiers.
