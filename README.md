# Cumuline

> English documentation · [中文文档](README.zh-CN.md)

## Contents

- [Overview](#overview)
- [Packet delivery](#packet-delivery)
- [Current support](#current-support)
- [Requirements](#requirements)
- [API usage](#api-usage)
- [Building](#building)
- [Manual client test plugin](#manual-client-test-plugin)
- [License and upstream dependencies](#license-and-upstream-dependencies)

## Overview

Cumuline is an experimental Paper plugin toolkit for sending Bedrock Edition packets to Floodgate players from a Java Edition server.

It is intended for Java plugins that need Bedrock-only presentation features, such as popups, jukebox popups, and future UI experiments. Cumuline currently exposes a small API and keeps the protocol implementation private so that more packet families can be added without exposing Cloudburst Protocol types to plugin authors.

> **Experimental and unsafe**
>
> Cumuline sends raw Bedrock packet payloads through Floodgate's unsafe API. An incorrect packet ID, payload, field order, or protocol version can disconnect a client, make the client behave unexpectedly, or crash the client. Test every change with the exact Bedrock client versions used by your server before deploying it to production.

## Packet delivery

The delivery path is:

```text
Cumuline
  -> Cloudburst Protocol encodes a Bedrock packet
  -> Floodgate unsafe().sendPacket(...)
  -> floodgate:packet plugin message
  -> Geyser forwards the raw packet unchanged
  -> Bedrock client
```

Geyser does not decode and re-encode packets received through Floodgate's `floodgate:packet` channel. Cumuline therefore performs the encoding locally with Cloudburst Protocol. Geyser remains responsible for the Java-to-Bedrock connection and for forwarding the raw packet to the Bedrock client.

## Current support

Cumuline currently supports:

- server-provided `POPUP` text;
- server-provided `JUKEBOX_POPUP` text;
- client-translated `JUKEBOX_POPUP` text with a translation key and parameters;
- server-provided toast notification title and content (`toast_request`);
- a deliberately unsafe raw packet API for future packet families.

Cumuline uses [Cloudburst Protocol](https://github.com/CloudburstMC/Protocol) for Bedrock protocol encoding and [bedrock-protocol-mappings](https://github.com/EnderRealmMC/bedrock-protocol-mappings) for codec selection.

Unknown client versions and mappings whose Cloudburst codec is not present in the configured Cloudburst dependency are rejected explicitly; Cumuline never silently falls back to the newest codec. The mapping data and public lookup API are maintained in the separate [`EnderRealmMC/bedrock-protocol-mappings`](https://github.com/EnderRealmMC/bedrock-protocol-mappings) repository.

## Requirements

- Paper API `1.21.4-R0.1-SNAPSHOT` for compilation;
- Java 21;
- Floodgate 2.2.x with the unsafe packet API;
- Geyser configured to accept the Bedrock client connection;
- a Bedrock client compatible with the configured Cloudburst codec.

Floodgate is a runtime dependency and is not bundled into Cumuline. Cloudburst Protocol is bundled and relocated into the production JAR. Bukkit, Floodgate, and Netty remain server-provided dependencies.

## API usage

The public API is registered through Bukkit's `ServicesManager` and can also be looked up with `CumulineApi.get()`:

```java
import cn.enderrealm.cumuline.api.CumulineApi;
import org.bukkit.entity.Player;

import java.util.List;

public void showBedrockMessage(Player player) {
    CumulineApi cumuline = CumulineApi.get();

    cumuline.sendPopup(player, "Welcome to the server");
    cumuline.sendJukeboxPopup(player, "Now playing: Ender Realm");
    cumuline.sendTranslatedJukeboxPopup(
            player,
            "record.nowPlaying",
            List.of("Artist", "Track")
    );
    cumuline.sendToast(player, "Ender Realm", "Welcome to the server");
}
```

The translated method sends the key and parameters to the Bedrock client. The raw text methods send the server-provided text directly and do not use client-side i18n.

`sendRawPacket(Player, int, byte[])` is intentionally part of the public API so future packet families can be tested without changing the transport layer. The payload must not contain the packet ID; Floodgate adds the packet ID to its plugin message envelope. This method is experimental and unsafe, and should only be used with a verified packet definition.

When the target is offline or is not a Floodgate Bedrock player, Cumuline throws `NotBedrockPlayerException`. Floodgate delivery failures are reported as `PacketSendException`.

## Building

Cumuline is an independent Gradle project. It resolves `cn.enderrealm:bedrock-protocol-mappings:1.0.0` from GitHub Packages when the mapping source repository is not checked out beside it.

```text
gradle build
```

GitHub Packages requires a classic personal access token with package read access. Configure it without editing the build file:

```text
gradle build -PgprUser=YOUR_GITHUB_USERNAME -PgprToken=YOUR_GITHUB_TOKEN
```

When working in the parent EnderRealm repository, the checked-out mapping submodule is detected automatically and substituted through Gradle composite build. This local substitution is only a development convenience; consumers are expected to use the published Maven coordinate above.

The production plugin is generated as:

```text
build/libs/Cumuline-1.0-SNAPSHOT-all.jar
```

The manual test plugin is generated separately as:

```text
build/libs/Cumuline-TestPlugin-1.0-SNAPSHOT.jar
```

Install both JARs together with Floodgate and Geyser in an isolated test server.

## Manual client test plugin

The `testPlugin` source set produces a separate plugin containing only manual test commands. It sends packets to the command executor and does not run an automatic packet loop.

Commands:

```text
/cumulinetest popup <message>
/cumulinetest jukebox-raw <message>
/cumulinetest jukebox <translation-key> [parameters...]
/cumulinetest toast <title> <message>
```

The command has the `cumuline.test` permission and defaults to operators. Java players are rejected by the Cumuline API; Bedrock players can observe the actual client rendering.

## License and upstream dependencies

Cumuline is licensed under the [GNU Lesser General Public License v3.0](https://www.gnu.org/licenses/lgpl-3.0.html) (LGPL-3.0). The complete license text is in [`LICENSE`](LICENSE).

Cumuline is a plugin library. Other plugins may declare it as a dependency and call `CumulineApi` under any license of their own; modifications to Cumuline itself must stay under LGPL-3.0. Because Cumuline is shipped as a separate plugin jar, the "work that uses the library" and "replaceable library" requirements of LGPL-3.0 section 4 are satisfied by simply replacing the jar — do not shade Cumuline into another plugin.

Bundled upstream code keeps its own license: Cloudburst Protocol and Cloudburst NBT are Apache-2.0, Cloudburst Math and bedrock-protocol-mappings are MIT. Those components remain under their respective licenses. Floodgate is an external runtime dependency (MIT) and is not redistributed by Cumuline.
