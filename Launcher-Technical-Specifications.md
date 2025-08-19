# Overview
This document provides technical guidance for implementing the authlib-injector specification in Minecraft launchers. Since this functionality requires calling the Yggdrasil API, we recommend reading the [Yggdrasil Server Specifications](Yggdrasil-Server-Specifications) first.

In launchers, this authentication method can be referred to as either "External Login (authlib-injector)" or "authlib-injector Login". We recommend using the former for clearer understanding.

# Authentication Server
The authentication server (Yggdrasil server) is the core of the verification system, handling all authentication-related requests.

To identify an authentication server, launchers should store the server's API address (API Root, e.g. `https://example.com/api/yggdrasil/`).

Launchers may support either a single authentication server or multiple servers. Supporting multiple servers means the launcher can maintain accounts from different authentication servers simultaneously.

## Authentication Server Configuration
Server configuration is typically done by players, but may also be preset by server administrators or distributed with the launcher. Below are common configuration methods:

### Configuration File Specification
Launchers can store the API address directly in a configuration file, allowing users to modify it. This simple approach works well for server-specific launchers.

### URL Input in Launcher
Users can configure the authentication server by entering a URL in the launcher. This may be a full API address (e.g. `https://example.com/api/yggdrasil/`) or a shortened address (e.g. `example.com`).

When the protocol (HTTPS/HTTP) isn't specified, it should default to HTTPS. For example, `example.com/api/yggdrasil/` should be interpreted as `https://example.com/api/yggdrasil/`.

> For security reasons, launchers must never downgrade to unencrypted HTTP, even if HTTPS connection fails.

authlib-injector implements a service discovery mechanism called API Location Indication (ALI) to convert shortened/incomplete addresses into full API addresses.

#### Handling API Location Indication (ALI)
To resolve user-input addresses to actual API addresses:
1. If URL lacks protocol, default to HTTPS
2. Send GET request to URL (follow redirects)
3. If response contains ALI header (`X-Authlib-Injector-API-Location`), the indicated URL is the API address
   * ALI may be absolute or relative URLs
   * If ALI points to itself, current URL is the API address
4. If no ALI header exists, current URL is the API address

Pseudocode:
```
function resolve_api_url(url)
    response = http_get(url) // follow redirects

    if response.headers["x-authlib-injector-api-location"] exists
        new_url = to_absolute_url(response.headers["x-authlib-injector-api-location"])
        if new_url != url
            return new_url

    // if you are going to fetch the metadata next, 'response' can be reused
    return url
```

### Drag-and-Drop Configuration
This method allows users to configure authentication servers by dragging content from browsers or other applications into the launcher.

#### Drag Data Format
Drag data uses MIME type `text/plain` with this URI format:
```
authlib-injector:yggdrasil-server:{authentication_server_API_address}
```
The API address should be URI-encoded.

Drag effect should be "copy".

#### HTML Example
> [Demo Page](https://rawgit.com/wiki/yushijinhun/authlib-injector/yggdrasil-server-dnd-example.html)

Add `draggable="true"` to DOM nodes and handle `dragstart`:
```html
<span id="dndLabel" draggable="true" ondragstart="dndLabel_dragstart(event);">example.yggdrasil.yushi.moe</span>
```

```javascript
function dndLabel_dragstart(event) {
	let yggdrasilApiRoot = "https://example.yggdrasil.yushi.moe/";
	let uri = "authlib-injector:yggdrasil-server:" + encodeURIComponent(yggdrasilApiRoot);
	event.dataTransfer.setData("text/plain", uri);
	event.dataTransfer.dropEffect = "copy";
}
```

## Authentication Server Information Display
Launchers can GET API metadata ([response format](Yggdrasil-Server-Specifications#api-metadata)) from the API address to enhance user experience.

### Server Name Display
Authentication servers specify their names in `meta.serverName`. Launchers should display this name while providing access to the full API address (e.g. via tooltip).

## Non-HTTPS Server Warnings
When users attempt to configure HTTP servers, launchers should display prominent warnings about security risks from unencrypted password transmission.

# Accounts
Each account represents a game player. Users select an account when launching the game.

> **Account, User and Profile Relationships**: Launcher accounts differ from authentication server users. Launcher accounts correspond to authentication server Profiles. Authentication server users own one or more Profiles.

## Account Information Storage
Launchers identify accounts by three immutable properties:
* Authentication server
* Account identifier (typically email)
  * When `feature.non_email_login` is true, identifiers may not be emails
  * Launchers should use "account" instead of "email" in UI when this feature is enabled
* Corresponding Profile UUID

These three properties uniquely identify accounts since:
* Multiple Profiles may exist on one server
* Multiple Profiles may belong to one user
* Different servers may have Profiles with identical UUIDs

Additional account properties:
* Tokens (accessToken and clientToken)
* Profile name
* User ID
* User properties

> Security Warning:
>   * Only store tokens, never store passwords in plaintext

All properties are mutable and should be updated after each login/refresh operation.

## Adding Accounts
To add an account:
1. Prompt for authentication server, account identifier, and password
2. Call authentication server's [authenticate endpoint](Yggdrasil-Server-Specifications#authenticate)
3. If response contains `selectedProfile`, update account properties - done
4. If `availableProfiles` is empty, show error (no available Profiles)
5. Prompt user to select Profile from `availableProfiles`
6. Call [refresh endpoint](Yggdrasil-Server-Specifications#refresh) with selected Profile
7. Update account properties from refresh response

## Validating Credentials
Before game launch, validate credentials:
1. Call [validate endpoint](Yggdrasil-Server-Specifications#validate) with accessToken/clientToken
2. If valid - done
3. Else call [refresh endpoint](Yggdrasil-Server-Specifications#refresh)
4. If refresh succeeds, update properties - done
5. Else prompt for password
6. Call authenticate endpoint with credentials
7. If `selectedProfile` matches original Profile UUID, update properties - done
8. Else if matching Profile exists in `availableProfiles`, refresh with it
9. Else show error (Profile unavailable)

## Displaying Account Information
Display both Profile name and authentication server name to avoid confusion between same-named Profiles on different servers.

To display skins, call [profile endpoint](Yggdrasil-Server-Specifications#query-profile-properties) and extract [skin information](Yggdrasil-Server-Specifications#profile-serialization).

# Launching the Game
Before game launch:
1. [Download authlib-injector](#download-authlib-injector) (if needed)
2. [Validate credentials](#validating-credentials)
3. [Prefetch configuration](#prefetch-configuration)
4. [Add launch arguments](#adding-launch-arguments)

Steps 1-3 may run in parallel to improve launch speed.

## Downloading authlib-injector
Launchers may bundle authlib-injector.jar or download it at launch (with caching). A [download API](Obtaining-authlib-injector#download-api) is available.

For users in mainland China, we recommend using the [BMCLAPI mirror](Obtaining-authlib-injector#bmclapi-mirror).

## Prefetch Configuration
Before launch, GET API metadata from the authentication server. Passing this to the game improves launch speed and prevents crashes from network issues.

## Adding Launch Arguments
### Configuring authlib-injector
Add these JVM arguments (before main class arguments):
1. javaagent parameter:
    ```
    -javaagent:{path/to/authlib-injector.jar}={authentication_server_API_address}
    ```
2. Prefetch configuration:
    ```
    -Dauthlibinjector.yggdrasil.prefetched={Base64_encoded_API_metadata}
    ```

Example for `https://example.yggdrasil.yushi.moe/`:
 * authlib-injector.jar at `/home/user/.launcher/authlib-injector.jar`
 * API metadata from GET request (Base64-encoded): `eyJza2luRG9tYWluc...`
 * JVM arguments:
    ```
    -javaagent:/home/user/.launcher/authlib-injector.jar=https://example.yggdrasil.yushi.moe/
    -Dauthlibinjector.yggdrasil.prefetched=eyJza2luRG9tYWluc...
    ```

### Replacing Parameter Templates
Game version JSON files (`versions/<version>/<version>.json`) contain launch parameters. Replace these authentication-related templates:

|Template|Replace With|
|--------|------------|
|${auth_access_token}|Account's accessToken|
|${auth_session}|Account's accessToken|
|${auth_player_name}|Profile name|
|${auth_uuid}|Profile UUID (unsigned)|
|${user_type}|`mojang`|
|${user_properties}|User properties (JSON) (or `{}` if unsupported)|
