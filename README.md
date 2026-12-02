# Stream.html Helper

Stream.html Helper connects local streaming resources to platform events, controller input and Now Playing. The Windows desktop development build runs a Wails window and a separate Go service. The OBS adapter uses the same service and settings pages. See the [verification record](docs/VERIFICATION.md) for the observations and outstanding release gates.

## Run on Windows x64

Unpack `dist/stream-helper-desktop-windows-x64.zip` into a folder and run **StreamHelper.exe**. Keep `helperd.exe` beside it. Windows WebView2 Runtime is required. Use the tray menu to restore settings, start or stop Helper, or quit. **Settings → Close to system tray** keeps the host lease when the window closes. Stop Helper applies to every attached host. Start Helper clears the explicit stop.

Open **Configure overlays** for the online stream.html configurator. The external-browser button is available when embedding fails. The online site's existing resources work independently. Helper integration requires a resource that consumes its protocol. The included reference resource and client can be hosted on any HTTP(S) origin. The daemon only hosts its own settings.

### Try a resource

1. In the repository, run `python -m http.server 8000 --bind 127.0.0.1 --directory client`. Open `http://127.0.0.1:8000/resource.html` in a browser or browser source.
2. In Helper, open **Permissions** and approve the exact origin for chat. **Allow this session** lasts until the shared service exits. **Allow and remember** survives a restart. Revoke either grant in the same view.
3. Under **Settings**, select **Send test chat message**. Both the chat viewer and the approved resource show the marked test. Connecting a configured platform account supplies real events when the provider makes them available.
4. Use `?show=activity`, `?show=controller`, `?show=media` or `?show=keyboard&layout=fps` for other displays. Enable local modules in **Modules**. Keyboard presets include `fps`, `lol`, `warcraft` and `dota`. A comma-separated `keys` argument selects a custom subset of supported gameplay keys. A wider subset requires approval.
5. For all physical key codes delivered to the focused input pad, use `?show=keyboardAll`, grant its separate permission, enable the pad and focus it. Escape or loss of focus releases its keys. The configurable F8–F11 pause shortcut applies across modules on Windows. The advanced pad captures only while focused.

The controller resource uses Helper by default. Select the browser's Gamepad API explicitly with `?show=controller&capture=browser&device=0` to run independently of Helper.

Copy `client/resource.html` and `client/helper-client.js` together to use the sample as a local file. Opaque or file origins receive a separate, connection-only approval. Reopen the resource and request approval again after a disconnect. Public pages may need browser permission to reach devices on the local network.

### Accounts

Twitch opens device authorization in the system browser. YouTube opens Google desktop OAuth and receives its PKCE callback on the loopback server. A public release needs registered application credentials, approved scopes where applicable and YouTube API quota. This checkout ships without those registrations.

For a developer build, set `STREAM_HELPER_TWITCH_CLIENT_ID`, `STREAM_HELPER_GOOGLE_CLIENT_ID` and the Google **Desktop app** registration's `STREAM_HELPER_GOOGLE_CLIENT_SECRET` in the build or launch environment. The packaging script can embed those installed-app parameters. Only use credentials intended for distribution in a public desktop client. Start the service after setting them. Use a Twitch **public** device-flow client. Enable YouTube Data API v3 and authorize the test account in Google's consent configuration. The Google callback is `http://127.0.0.1:22092/oauth/youtube`. Disconnect before switching accounts.

The experimental TikTok option reads the local Event API of a separately running TikFinity Desktop instance. Set up the account and LIVE room in TikFinity, then connect in Helper. The connection has no Helper API key or paid plan. Kick's public webhook receiver and the centrally capped TikTok allowance are outstanding. [Platform capability record](docs/PLATFORMS.md)

### Storage and recovery

Windows uses Credential Manager. macOS and Linux use the keyring library's platform backends. Normal settings and the hashes of remembered overlay credentials live under the user's configuration directory in `stream.html.helper`. On Windows this defaults to `%APPDATA%\stream.html.helper`. When the vault is unavailable on first use, the desktop tray or OBS dock offers **Start using restricted JSON**. A new profile can also select it with `STREAM_HELPER_CREDENTIAL_STORE=file`. Settings displays the storage mode. Existing profiles keep their recorded mode. Unlock a failing vault before retrying.

If port **22092** is occupied or versions are incompatible, the host reports the conflict. Resolve it and use **Start Helper**. After the final lease ends the service exits after a 20-second grace period. Unpacking the desktop ZIP registers no startup item or permanent system service. Quit before removing its directory. The shared profile and vault entries remain available to another edition. Disconnect accounts and revoke grants before removing the shared profile.

## Build and verify

Use Go 1.27.4 and initialize the pinned submodules. On Windows, from the repository root:

```powershell
git submodule update --init --recursive
go test ./...
go vet ./...
.\packaging\windows.ps1 Desktop
.\verification\desktop.ps1
node --test verification/lifecycle.cjs
```

To build OBS, install Visual Studio 2022 with the C++ desktop workload and Windows SDK plus CMake 3.28 or later. Run `.\packaging\windows.ps1 OBS`. The official OBS template downloads the pinned OBS and Qt build dependencies. The resulting ZIP places the plugin DLL under `stream-html-helper/bin/64bit` and its matching service under `stream-html-helper/data`. Unpack the plugin folder under `%PROGRAMDATA%\obs-studio\plugins` with OBS closed. The dock uses obs-browser panel ABI 3 when available. Its browser fallback opens authenticated settings. Windows OBS packaging and installation still require native verification.

On Linux x64 with the Go toolchain, a C++17 compiler, pkg-config, Qt 6 Widgets and the libobs development package, run `sh packaging/linux-obs.sh`. Unpack `dist/stream-helper-obs-linux-x64.tar.gz` under `~/.config/obs-studio/plugins/` with OBS closed. This development adapter targets OBS 30 or later and Qt 6. Linux controller input uses the selected readable `/dev/input/js0` through `js3` and media reads the user's MPRIS session bus. See the verification record before relying on these integrations.

A service-only build uses `go build -o helperd.exe ./cmd/helperd`. Run `.\helperd.exe browser` to hold a host lease and open authenticated settings in the default browser. In the terminal, `open`, `start`, `stop` and `quit` control that host.

See the [wire protocol](protocol/v1.md), [verification procedures](docs/VERIFICATION.md) and [third-party notices](docs/THIRD_PARTY.md).
