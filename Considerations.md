Please, take in mind the following considerations before programming anything:

- Network events are processed on a queue after each OpenFL frame (`ENTER_FRAME` event); that's why *openfl* is a required library.
- Currently, only TCP sockets are supported.
- Server mode is only available in native targets (*hxcpp* and *neko*).
- Messages are limited to a size of 65535 bytes (16-bit unsigned integer).
- Flash clients needs some extra configuration. Please, check [[Manage flash clients]].

## Supported platforms

| Mode | Platforms |
| ---- | --------- |
| Server | hxcpp (windows, linux, mac), neko |
| Client | hxcpp, neko, flash |

## Unsupported/untested platforms

- android: **Not tested**. Should work in client mode.
- html5: **Not supported**; HTML5 sockets connects via *WebSockets*, which are *"not"* compatible with TCP sockets in the current implementation.

If you need support for one platform that's unsupported, please [create an issue](https://github.com/wikiti/extension-networking/issues/new).