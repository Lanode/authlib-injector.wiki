## Obtaining authlib-injector

First, you need to download the latest version of authlib-injector from [here](https://authlib-injector.yushi.moe/).

## Vanilla Server / Spigot / Paper / ...
> Since authlib-injector v1.2.0, you need to set `enforce-secure-profile` to `true`, which differs from previous versions!
>
> If you encounter chat message signature issues on MC 1.19+, please read:  
> :point_right: [authlib-injector v1.2.0 Upgrade FAQ #174](https://github.com/yushijinhun/authlib-injector/discussions/174) :point_left:

Set `online-mode` to `true` in your server's `server.properties`. For servers running 1.19+, you must also **set `enforce-secure-profile` to `true`**.

Then add the following JVM parameter to your server's startup command (the parameter should be placed **before** `-jar`):

```
-javaagent:{path/to/authlib-injector.jar}={https://your-yggdrasil-api-root.com}
```

- `{path/to/authlib-injector.jar}` is the location of the JAR file you downloaded in the [previous step](#obtaining-authlib-injector) (relative or absolute path).
- `{https://your-yggdrasil-api-root.com}` is the URL of your authentication server.

For example, here's the original startup command:

```
java -jar minecraft_server.1.12.2.jar nogui
```

Assuming:
- The downloaded authlib-injector JAR is named `authlib-injector.jar`
- It's placed in the same directory as the server JAR `minecraft_server.1.12.2.jar`
- The authentication server URL is `https://example.yggdrasil.yushi.moe`

The modified command would be:

```
java -javaagent:authlib-injector.jar=https://example.yggdrasil.yushi.moe -jar minecraft_server.1.12.2.jar nogui
```

## BungeeCord / Velocity
If using BungeeCord or Velocity, you need to load authlib-injector on **all servers including BungeeCord/Velocity** (using the method above), while enabling `enforce-secure-chat`. However, only BungeeCord/Velocity should have `online-mode` enabled - backend MC servers should have it disabled.

## Using Mojang Skins
After loading authlib-injector, all skins are by default obtained from your specified authentication server. For example:
* `/give @p minecraft:skull 1 3 {SkullOwner:"notch"}`
* (Citizens2 plugin) `/npc skin notch`

These commands will use the skin of the player named `notch` from your **custom authentication server**.

To use Mojang's skins instead, append `@mojang` to the player name:
* `/give @p minecraft:skull 1 3 {SkullOwner:"notch@mojang"}`
* `/npc skin notch@mojang`

For more details, see [README § Parameters](https://github.com/yushijinhun/authlib-injector#parameters) about the `-Dauthlibinjector.mojangNamespace` option.

### Accessing Mojang via Proxy
The Mojang skin functionality requires your server to be able to access Mojang's API. If your server needs a proxy to access Mojang, you can specify the proxy with this **JVM parameter** at startup:
```
-Dauthlibinjector.mojangProxy=socks://<host>:<port>
```
Notes:
* Only Mojang profile queries use this proxy - texture downloads don't use the proxy (even for Mojang textures)
* Currently only SOCKS5 is supported
