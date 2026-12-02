# Third-party components

The service and desktop host use the root MIT license for independently authored code. The OBS adapter uses GPL-2.0-or-later. The official OBS template at `apps/obs-plugin/template` supplies the build configuration and GPL text. The browser-panel header comes from [obs-browser revision 08a0ada](https://github.com/obsproject/obs-browser/blob/08a0ada1d77b7003735823ff07cf1be1fb427ac1/panel/browser-panel.hpp), panel ABI 3. A different runtime ABI selects the browser fallback. Preserve the OBS source and build instructions with any corresponding-source distribution.

SPA.js and its local jQuery and Bootstrap assets are embedded from the pinned submodule. SPA.js supplies its MIT license. The upstream jQuery and Bootstrap distributions carry their own MIT copyright notices in the distributed scripts and stylesheet.

The Go module manifest and checksum file identify the linked Wails, coder/websocket, go-keyring, WinCred, D-Bus, x/sys, gRPC, protobuf and transitive modules. Windows packages collect their available license and notice files under `licenses/`, alongside the Go toolchain license.

The YouTube protocol definition is Google's Apache-2.0 code sample. It adds the standard Duration import and a Go package declaration. Generated Go bindings are checked in so a normal build needs only Go and the submodules. [Official schema and streaming example](https://developers.google.com/youtube/v3/live/streaming-live-chat)
