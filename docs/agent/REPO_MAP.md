# AeroShield Repository Map (`docs/agent/REPO_MAP.md`)

Generated from direct inspection of `fluid-fx-master/AegisCore` (base commit `491d16241e98ec2a44a5e059300d3531f495fcd6`, Windscribe Desktop-App `v2.26.6` fork). Every path, symbol, signature, and line reference below is verified against the actual source files.

---

## 1. Real Repository Structure & Build System

### 1.1 Top-Level Source Layout
- `src/client/`
  - `src/client/client-common/` — Shared static library (`client-common`); **NOT** `src/client/common/`. Contains `api_responses/`, `ipc/`, `licenses/`, `tests/`, `types/`, `utils/`, `version/`, and `ws_branding.h`.
  - `src/client/engine/` — Core VPN engine static library (`engine`), containing `engine/` and `utils/`.
  - `src/client/frontend/` — Frontend layer (**NOT** `src/client/gui/`):
    - `src/client/frontend/gui/` — Qt Widgets desktop GUI (`loginwindow/`, `connectwindow/`, `locationswindow/`, `preferenceswindow/`, `externalconfig/`, `emergencyconnectwindow/`, `newsfeedwindow/`, `protocolwindow/`, etc.).
    - `src/client/frontend/cli/` — Pure CLI frontend (Linux headless integration).
    - `src/client/frontend/frontend-common/` — Shared frontend controller (`backend/`, `launchonstartup/`, `localipcserver/`, `locations/`, `multipleaccountdetection/`, `utils/`).
- `src/helper/`
  - `src/helper/common/` — Cross-platform helper IPC protocol (`helper_commands.h`) and POSIX helper utilities.
  - `src/helper/windows/` — Native Win32 SYSTEM service (`${WS_APP_IDENTIFIER}Service`, currently `WindscribeService.exe`).
  - `src/helper/linux/`, `src/helper/macos/` — Platform helpers (untouched per scope).
- `src/installer/`
  - `src/installer/gui/windows/` — Windows `installer/`, `bootstrap/`, `uninstaller/`, `utils/`, and `additional_files/` (`qt/`, `driver_utils/`, signed `splittunnel/` driver).
  - `src/installer/gui/{linux,macos}/`, `src/installer/cli/linux/`, `src/installer/windscribe/linux/`
- `src/splittunneling/` — Kernel/system split-tunneling drivers (`windows/`, `macos/`).
- `src/utils/windows/` — `install_helper/` (`InstallHelper.exe`) and `wireguard_service/` (`WireguardService.exe`).
- `src/windscribe-cli/` — Desktop CLI tool (`windscribe-cli.exe`).
- `cmake/` — CMake modules: `vcpkg.cmake`, `fetch_wsnet.cmake`, `architectures.cmake`, `utilities.cmake`, `signing.cmake`, `packaging_windows.cmake`, and `integrations/{windscribe,gui,cli}.cmake`.
- `tools/` — Build entrypoints (`build_all`, `build_all.bat`, `build_all.py`, `requirements.txt`, `base/arghelper.py`), dependency scripts (`deps/install_openvpn_dco.{bat,py}`, `deps/install_wintun.{bat,py}`), and `signing/code_signing.der`.

### 1.2 Build Commands, Artifacts & Hardening
- **Windows dependency scripts** (`README.md:83-90`, `tools/deps/`):
  - `cd tools\deps`
  - `install_openvpn_dco` (`install_openvpn_dco.bat` → `python3 install_openvpn_dco.py`)
  - `install_wintun` (`install_wintun.bat` → `python3 install_wintun.py`)
  - Outputs placed in `build-libs/` (or `build-libs-arm64/`).
- **Windows dev build command** (`README.md:94`, `tools/build_all.bat`, `tools/build_all.py:97-164`):
  - `cd tools && build_all --dev-mode` (on Windows CMD resolves to `tools\build_all.bat --dev-mode`, invoking `python3 tools\build_all.py --dev-mode`).
  - Optional test build flag: `--build-app --build-tests --dev-mode` (note: `tools/base/arghelper.py:62` states `--build-tests` only takes effect when `BUILD_APP` is ON; omitting all `--build-*` flags defaults `BUILD_APP`, `BUILD_INSTALLER`, and `BUILD_BOOTSTRAP` to ON in `CMakeLists.txt:106-113`).
- **Build & output paths** (`tools/build_all.py:147`, `CMakeLists.txt:414-420`, `cmake/packaging_windows.cmake:161-186`, `cmake/integrations/windscribe.cmake:9-44`):
  - CMake build directory: `<repo_root>/build` (Ninja generator on Windows: `cmake -S <ROOT_DIR> -B <ROOT_DIR>/build -G Ninja ...`).
  - Incremental fast build (`BUILD_FAST`): `cmake --build build --parallel` (or `ninja -C build <target>`).
  - Staging directory: `build/temp/InstallerFiles`.
  - Final installer output directory: `build-exe/`.
  - Default resolved filename: `build-exe/Windscribe_2.26.6_guinea_pig_amd64.exe` (`WS_WIN_OUTPUT_NAME = "${WS_OUTPUT_PREFIX}_@VERSION@_@SUFFIX@_@ARCH@"`, `WS_BUILD_TYPE = "guinea_pig"`).
- **Windows target OS floor & binary hardening** (`CMakeLists.txt:51, 59-64, 178-193`):
  - Compile definitions pin `WINVER=0x0A00`, `_WIN32_WINNT=0x0A00`, `NTDDI_VERSION=0x0A000008` (**Windows 10 2004 / Build 19041**, while `README.md:23` lists runtime support down to Build 17763).
  - Static CRT: `CMAKE_MSVC_RUNTIME_LIBRARY = "MultiThreaded$<$<CONFIG:Debug>:Debug>"` (`/MT`).
  - Hardening flags: `/guard:cf`, `/sdl`, `/Qspectre`, `/ZH:SHA_256`; linker `/guard:cf`, `/DYNAMICBASE`, `/NXCOMPAT`, `/HIGHENTROPYVA`, `/DEPENDENTLOADFLAG:0x800`, `/CETCOMPAT` (x64).
  - `DEV_MODE=ON` defines `WINDSCRIBE_DEV_MODE` and is mutually exclusive with `CI_MODE`, `SIGN_APP`, `SIGN_INSTALLER`, `SIGN_BOOTSTRAP`, `ENABLE_NOTARIZE` (`CMakeLists.txt:84-86, 298-302`). `DEV_MODE=OFF` defines `USE_SIGNATURE_CHECK`.
- **Windows code signing** (`cmake/signing.cmake:14-38`):
  - Uses `tools/signing/code_signing.der` (`cmake/signing.cmake:17`, NOT `installer/windows/signing/code_signing.pfx` as claimed by `README.md:71` / `SPEC §11.1`) with hardware token CSP `"eToken Base Cryptographic Provider"` (`cmake/signing.cmake:21`), env vars `WINDOWS_SIGNING_TOKEN_PASSWORD` and `CONTAINER_NAME` (`cmake/signing.cmake:32-38`), and `WINDOWS_CERT_SUBJECT_NAME` (`"Windscribe Limited"`, duplicated in `cmake/signing.cmake:19` and `src/client/client-common/utils/executable_signature/executable_signature_defs.h:5`).
- **External dependency `wsnet`** (`cmake/fetch_wsnet.cmake:1-9`):
  - Fetched via CMake `FetchContent` from `https://github.com/Windscribe/wsnet.git` tag `1.5.43` and linked into `client-common`, `engine`, `Windscribe`, `windscribe-cli`, and `WindscribeService` (helper).
- **Existing test executables** (built into `<repo_root>/build/` via `ws_add_test` when `-DBUILD_TESTS=ON`):
  - ConnectionManager (`src/client/engine/engine/connectionmanager/tests/CMakeLists.txt:21-26`): `connectionattemptstrategy.test`, `connectionmanager.test`, `emergencyconnectionattemptstrategy.test`, `ikev2connection.test`, `openvpnconnection.test`, `wireguardconnection.test`.
  - Windows Helper (`src/helper/windows/tests/CMakeLists.txt:1-104`): `phantomwireguarddevices.test` (skips with 77 if non-elevated), `networkvalidation.test`, `ovpnmsgparse.test`, `wireguardconfigwriter.test`, `wfputils.test` (skips with 77 if non-elevated; uses `FWPM_SESSION_FLAG_DYNAMIC` for test isolation), `firewallincremental.test`.
- **Actual log filenames**:
  - Service log (`src/helper/windows/main.cpp:16`): `<install_dir>\<WS_PRODUCT_NAME_LOWER>_service.log` → **`windscribe_service.log`** (with underscore; NOT `windscribeservice.log`).
  - Client data/log folder (`src/helper/windows/utils.cpp:243-258`, line 256): `%LOCALAPPDATA%\<WS_SETTINGS_ORG>\<WS_SETTINGS_APP>` → `%LOCALAPPDATA%\Windscribe\Windscribe2`.

---

## 2. Helper / Windows (`src/helper/windows/` & `src/helper/common/`)

### 2.1 Qt Linkage & Binary Profile
- **Does the Windows helper link Qt?** **NO.**
- Verified in `src/helper/windows/CMakeLists.txt:72-114`:
  - Comment (lines 75–76): *"a native, statically-linked (/MT) SYSTEM service with no Qt."*
  - Target name: `${WS_APP_IDENTIFIER}Service` (`CMakeLists.txt:72`).
  - Compile definitions (`CMakeLists.txt:83-87`): `UNICODE`, `_UNICODE`, `WINDSCRIBE_SERVICE`, `WIN32_LEAN_AND_MEAN`, `DEBUG_TRACE_SPDLOG`, `WS_ENABLE_PROCESS_MITIGATIONS`, `WS_DISABLE_SIGNATURE_POLICY`.
  - Linked libraries (`CMakeLists.txt:89-114`): `Dnsapi`, `Iphlpapi`, `rpcrt4`, `Fwpuclnt`, `Ws2_32`, `Setupapi`, `wbemuuid`, `ntdll`, `Newdev`, `Shlwapi`, `Rstrtmgr`, `wevtapi`, `wsnet::wsnet`, `Boost::serialization`, `spdlog::spdlog`.
  - Include dirs: `../../client/client-common`, `${WINREG_INCLUDE_DIRS}`.
  - Directly compiled `client-common` sources (all Qt-free): `crashdump.cpp`, `crashhandler.cpp`, `executable_signature.cpp`, `executable_signature_win.cpp`, `types/ipaddress.cpp`, `servicecontrolmanager.cpp`, `debug_trace.cpp`.
- **Implication for AeroShield**: Any shared profile/validator/config-builder code compiled into both `engine` and `helper/windows` **must be pure C++17 STL (no `QString`, `QJsonObject`, `QCborMap`)** — confirmed with `rapidjson` in `DECISIONS.md` `SEC-002`.

### 2.2 Helper Command Enum & IPC Serialization
- **Real location**: `src/helper/common/helper_commands.h` (NOT `src/helper/windows/process_command.h`).
- **Frame size cap**: `inline constexpr std::size_t kMaxHelperFrameSize = 4 * 1024 * 1024;` (`helper_commands.h:22`).
- **Command enum**: `enum class HelperCommand` (`helper_commands.h:24-97`), unscoped integer values assigned sequentially starting at 0 (no explicit hex IDs like `0x1001`). Includes Windows commands (`firewallOn`, `firewallOff`, `firewallActualState`, `executeOpenVPN`, `executeTaskKill`, `startWireGuard`, `stopWireGuard`, `configureWireGuard`, `getWireGuardStatus`, `setCustomDnsWhileConnected`, `setIPv6EnabledInFirewall`, `setFirewallOnBoot`, `enableDnsLeaksProtection`, `disableDnsLeaksProtection`, `addHosts`, `removeHosts`, `disableDohSettings`, `enableDohSettings`, `installerStageAndVerify`, `installerCleanupStaged`, `setDebugTrace`, etc.).
- **Supporting IPC enums & structs** (`helper_commands.h:100-272`):
  - `enum CmdKillTarget` (`kTargetApp`, `kTargetOpenVpn`, `kTargetStunnel`, `kTargetWStunnel`, `kTargetWireGuard`, `kTargetCtrld`)
  - `enum CmdProtocolType` (`kCmdProtocolIkev2`, `kCmdProtocolOpenvpn`, `kCmdProtocolStunnelOrWstunnel`, `kCmdProtocolWireGuard`)
  - `enum WireGuardServiceState` (`kWgStateNone`, `kWgStateError`, `kWgStateStarting`, `kWgStateListening`, `kWgStateConnecting`, `kWgStateActive`)
  - `struct ADAPTER_GATEWAY_INFO`, `struct ConnectStatus`, `struct FirewallConfig`, `struct DnsLeakProtectConfig`, `struct AmneziawgConfig`
- **Serialization mechanism** (`helper_commands.h:274-409`):
  - Boost.Serialization binary archives (`boost::archive::binary_oarchive` / `binary_iarchive` with `boost::archive::no_header`):
  - `template<typename... Args> std::string serializeResult(const Args&... args)` (`helper_commands.h:383-391`)
  - `template<typename... Args> void deserializePars(const std::string &data, Args&... args)` (`helper_commands.h:399-409`) — throws `std::runtime_error` on empty/malformed payload; caught in `Helper::processClientRequests()` (`helper.cpp:223-228`).
- **Wire protocol over Named Pipe**:
  - Pipe name: `L"\\\\.\\pipe\\" WS_APP_IDENTIFIER_W L"Service"` (`helper.cpp:167`, `helperbackend_win.cpp:11`).
  - Request frame (`helperbackend_win.cpp:106-127`, `helper.cpp:193-220`):
    1. `int cmdId` (4 bytes, cast from `HelperCommand`)
    2. `unsigned long requestSize` (4 bytes; rejected if `> kMaxHelperFrameSize`)
    3. `char[requestSize]` (Boost binary archive body)
  - Response frame (`helper.cpp:230-235`, `helperbackend_win.cpp:129-151`):
    1. `unsigned long responseSize` (4 bytes; rejected by client if `> kMaxHelperFrameSize`)
    2. `char[responseSize]` (Boost binary archive body)

### 2.3 Named-Pipe Authentication Already Implemented
1. **Pipe creation & DACL** (`src/helper/windows/helper.cpp:146-176`):
   - SDDL (`helper.cpp:155-157`): `D:(D;OICI;GA;;;AN)(A;OICI;GRGWGX;;;IU)` — explicitly denies Anonymous (`AN`), grants Read/Write/Execute only to Interactive Users (`IU`, `S-1-5-4`). Services, network logons, and batch jobs cannot open the pipe.
   - Flags (`helper.cpp:167-169`): `PIPE_ACCESS_DUPLEX | FILE_FLAG_OVERLAPPED`, `PIPE_TYPE_MESSAGE | PIPE_READMODE_MESSAGE | PIPE_WAIT | PIPE_REJECT_REMOTE_CLIENTS`, max instances = `1`.
2. **Per-connection caller verification** (`src/helper/windows/helper.cpp:178-184`, `src/helper/windows/utils.cpp:315-369`):
   - In `Helper::processClientRequests()`, compiled only when `!defined(WINDSCRIBE_DEV_MODE)`: calls `Utils::verifyAppProcessPath(clientPipe_.getHandle())`. If false, disconnects immediately.
   - `Utils::verifyAppProcessPath(HANDLE hPipe)` performs:
     1. `GetNamedPipeClientProcessId(hPipe, &pidClient)` (`utils.cpp:320`)
     2. `OpenProcess(PROCESS_QUERY_INFORMATION | PROCESS_VM_READ, FALSE, pidClient)` (`utils.cpp:325`)
     3. `ProcessIdToSessionId(pidClient, &clientSessionId)` → rejects `clientSessionId == 0` (`utils.cpp:335-342`)
     4. `GetModuleFileNameEx(processHandle, NULL, path, MAX_PATH)` → case-insensitive compare (`iequals`) against `getExePath() + L"\\" WS_PRODUCT_NAME_W L".exe"` (`utils.cpp:345-355`)
     5. Under `#if defined(USE_SIGNATURE_CHECK)`: `ExecutableSignature sigCheck; sigCheck.verify(path)` (`utils.cpp:357-363`).
3. **Existing pipe-client token helper** (`src/helper/windows/utils.cpp:260-306`):
   - `Utils::getPipeClientPrimaryToken(HANDLE hPipe, HANDLE *outToken)` already uses `GetNamedPipeClientProcessId`, rejects Session 0, opens with `PROCESS_QUERY_LIMITED_INFORMATION`, and duplicates a `TokenPrimary`.
4. **Gaps vs. `SPEC §6` (documented in `DECISIONS.md` `SEC-003`)**:
   - Uses `GetModuleFileNameEx` (`PROCESS_QUERY_INFORMATION | PROCESS_VM_READ`) instead of `QueryFullProcessImageNameW` (`PROCESS_QUERY_LIMITED_INFORMATION`) + `GetFinalPathNameByHandleW`.
   - Checks `clientSessionId != 0` rather than `clientSessionId == WTSGetActiveConsoleSessionId()` and does not compare caller SID against `WTSQueryUserToken`.
   - DACL allows any `IU` (`S-1-5-4`), not dynamically restricted to SYSTEM + active console user SID.
   - No per-PID rate limiting.
   - In `WINDSCRIBE_DEV_MODE`, `verifyAppProcessPath` is compiled out completely (not logged as a warning).

### 2.4 WFP Session Lifecycle & Service Crash Behavior
- **How the WFP session is opened** (`src/helper/windows/fwpm_wrapper.cpp:18-32`):
  ```cpp
  DWORD dwFwAPiRetCode = FwpmEngineOpen0(NULL, RPC_C_AUTHN_WINNT, NULL, NULL, &engineHandle_);
  ```
  - The 4th parameter (`const FWPM_SESSION0 *session`) is **`NULL`**.
  - **`FWPM_SESSION_FLAG_DYNAMIC` IS NOT USED** in production code! (It is used ONLY in the unit test `src/helper/windows/tests/wfputils.test.cpp:218` for test cleanup.)
  - `Utils::ensureWfpProvider(engineHandle_)` (`wfp_utils.cpp:83-101`) registers a persistent WFP provider (`kWfpProviderGuid = {0836a32c-3afd-44e5-a5f4-7ae4d3fc0a8e}`, `FWPM_PROVIDER_FLAG_PERSISTENT`).
- **Sublayers & persistence flags**:
  - `FirewallFilter` (`firewallfilter.h:14-15`, `firewallfilter.cpp:72-77`):
    - Sublayer GUID `367016b3-3af8-4966-8442-d8bb6435f4a0` (`WS_APP_IDENTIFIER_W L"Firewall"`), `FWPM_SUBLAYER_FLAG_PERSISTENT`, weight `0xFFFF`.
    - **Persistent filters** (`persistent = true`, sets `FWPM_FILTER_FLAG_PERSISTENT`; block filters also set `FWPM_FILTER_FLAG_CLEAR_ACTION_RIGHT` veto flag in `wfp_utils.cpp:218-224`):
      - Block-all V4 & V6: weight **0** (`firewallfilter.cpp:350-360`)
      - Server/API IP whitelist (`addIpPermitFilter`): weight **2** (`firewallfilter.cpp:589-596`)
      - LAN private/multicast/ULA allow or block: weight **4** (`firewallfilter.cpp:526-564`)
      - DHCP (67/68, 546/547) & reserved `10.255.255.0/24` off-tunnel block: weight **5** (`firewallfilter.cpp:454-480, 537`)
      - Localhost (`127.0.0.0/8`, `::1/128`), IPv6 link-local (`fe80::/10`), ICMPv6 NDP/MLD (130-137, 143): weight **8** (`firewallfilter.cpp:483-516`)
    - **Non-persistent (runtime) filters** (`persistent = false`, still in the non-dynamic BFE session):
      - Per-TAP/VPN adapter filters: `10.255.255.0/24` permit (weight **8**), local VPN addr permit (weight **8**), LAN-into-tunnel block carve-outs (weight **6**), general tunnel permit (weight **1**) (`firewallfilter.cpp:375-430`)
      - Connecting-IP permit scoped to `svchost.exe`, `System`, and `vpnAppsIds_`: weight **2** (`firewallfilter.cpp:571-585`)
      - Split-tunneling app & IP permits: weight **2** (`firewallfilter.cpp:597-631`)
    - Supports incremental updates (`firewall_incremental.h`) in a single WFP transaction (`FwpmTransactionBegin0`/`Commit0`/`Abort0`).
  - `Ipv6Firewall` (`ipv6_firewall.cpp:12-16, 69-78`):
    - Sublayer GUID `8b03e426-56a7-4669-a985-706406675e68` (`WS_APP_IDENTIFIER_W L"IPV6FirewallSublayer"`), `FWPM_SUBLAYER_FLAG_PERSISTENT`, weight `0xFFFF`.
  - `DnsFirewall` (`dns_firewall.cpp:13-14, 57-64, 109-111`):
    - Sublayer GUID `7e4a5678-bc70-45e8-8674-21a8e610fd02` (`WS_APP_IDENTIFIER_W L"DnsFirewallSublayer"`), `flags = 0` (non-persistent), weight `0xFFFF`.
    - Adds `FWP_ACTION_BLOCK` weight **6** on remote port 53 (`persistent = false`) for every non-VPN adapter DNS server IP not in `excludeIps_`.
- **What happens to firewall filters if the helper/service crashes?**
  - **CRITICAL CORRECTION TO `ENGINEERING_SPEC.md` (§4.4, §7.1) AND `PLAYBOOK.md` (P3-T14, Checklist #13)**:
  - Because `FwpmEngineOpen0` is opened **without** `FWPM_SESSION_FLAG_DYNAMIC`, **BFE does NOT remove ANY installed filters when the service crashes (`taskkill /f`)**.
  - Both persistent and non-persistent filters remain active in BFE → **the firewall stays FAIL-CLOSED across a service crash** (zero packet leaks out the physical NIC).
  - Persistent filters also survive reboot. On next service startup, `Helper::onInit()` (`helper.cpp:64-67`) checks `FirewallOnBootManager::instance().isEnabled()` (`HKLM\SOFTWARE\<WS_SETTINGS_ORG>\<WS_SETTINGS_APP>\FirewallOnBoot`); if disabled, it calls `FirewallFilter::instance().off()` to tear down any leftover filters.
  - Emergency/uninstall manual teardown exists via `WindscribeService.exe -firewall_off` (`main.cpp:50-53` → `Utils::disableFirewall()` in `utils.cpp:570-593`).
  - Note also on weights: existing `FirewallFilter` uses weights **0..8** (and `DnsFirewall` uses **6**), whereas `SPEC §7.1` proposed weights **1, 12, 13, 14, 15**. Adding higher-weight rules (12–15) in the same sublayer would outrank existing LAN blocks (4) and reserved blocks (5/6) — resolved in `DECISIONS.md` (`SEC-001`) by keeping Xray rules within the 0..8 hierarchy.

### 2.5 Windows Helper Headers & Exact Public Signatures

- **`src/helper/windows/win32service.h`** (`namespace wsl`, class `Win32Service`):
  - `bool serviceExiting(void) const;` (line 13)
  - `void startService();` (line 16)
  - `const std::wstring& serviceName(void) const;` (line 18)
  - Protected virtuals: `onInit()`, `runService()`, `onUserControl(DWORD)`, `onStopRequest()`, `onWindowsShutdown()`, `setStatus(DWORD state, DWORD waitHint = 0)`.
- **`src/helper/windows/helper.h`** (`namespace wsl`, class `Helper : public Win32Service`):
  - `Helper();` (`helper.cpp:31`: passes `WS_APP_IDENTIFIER_W L"Service"` to `Win32Service`)
  - `~Helper() override;`
  - Private: `createClientPipe()`, `processClientRequests()`, `stop()`, `readAll(HANDLE, char*, DWORD)`, `writeAll(HANDLE, const char*, DWORD)`, `clientHandlerThreadProc(LPVOID)`.
- **`src/helper/windows/process_command.h`**:
  - `static const std::map<const HelperCommand, std::function<std::string(const std::string &)>> kCommands` (lines 55–103)
  - `std::string processCommand(HelperCommand cmdId, const std::string &pars, HANDLE clientPipe);` (line 105)
  - All 46 handler declarations `std::string <cmd>(const std::string &pars);` plus `std::string executeOpenVPN(const std::string &pars, HANDLE clientPipe);` (lines 9–53).
- **`src/helper/windows/fwpm_wrapper.h`** (class `FwpmWrapper`):
  - `HANDLE getHandleAndLock();` (line 15)
  - `void unlock();` (line 16)
  - `bool initialize();` (line 18)
  - `void release();` (line 19)
  - `bool beginTransaction();` (line 21)
  - `bool endTransaction();` (line 22)
  - `bool abortTransaction();` (line 23)
- **`src/helper/windows/firewallfilter.h`** (class `FirewallFilter`):
  - `static FirewallFilter &instance(FwpmWrapper *wrapper = nullptr)` (line 20)
  - `void release();` (line 26)
  - `void on(const wchar_t *connectingIp, const std::vector<std::wstring> &ips, bool bAllowLocalTraffic, bool bIsCustomConfig);` (line 28)
  - `void off();` (line 29)
  - `bool currentStatus();` (line 30)
  - `void setSplitTunnelingEnabled(bool isExclusiveMode);` (line 33)
  - `void setSplitTunnelingDisabled();` (line 34)
  - `void setSplitTunnelingAppsIds(const AppsIds &appsIds);` (line 36)
  - `void setSplitTunnelingWhitelistIps(const std::vector<types::IpAddressRange> &ips);` (line 39)
  - `void setVpnAppsIds(const AppsIds &appsIds);` (line 40)
- **`src/helper/windows/firewall_incremental.h`** (`namespace firewall_incremental`):
  - `struct TapSnapshot`, `struct Inputs`, `struct BuiltState`, `struct Plan`
  - `inline Plan fullRebuild(std::string reason)` (line 69)
  - `inline Plan planIncremental(const std::optional<BuiltState> &built, const Inputs &in)` (line 79)
- **`src/helper/windows/wfp_utils.h`** (`namespace Utils`):
  - `inline constexpr GUID kWfpProviderGuid` (line 23)
  - `bool ensureWfpProvider(HANDLE engineHandle);` (line 27)
  - `void deleteWfpProvider(HANDLE engineHandle);` (line 29)
  - `DWORD addFilterWithProvider(HANDLE engineHandle, FWPM_FILTER0 *filter, UINT64 *id);` (line 34)
  - `bool deleteSublayerAndAllFilters(HANDLE engineHandle, const GUID *subLayerGUID);` (line 41)
  - `bool deleteSublayerAndAllFilters(HANDLE engineHandle, const GUID *subLayerGUID, const std::vector<GUID> &layers);` (line 42)
  - `bool addFilterV4(HANDLE engineHandle, std::vector<UINT64> *filterId, FWP_ACTION_TYPE type, UINT8 weight, GUID subLayerKey, wchar_t *subLayerName, PNET_LUID pluid = nullptr, const std::vector<types::IpAddressRange> *range = nullptr, uint16_t localPort = 0, uint16_t remotePort = 0, AppsIds *appsIds = nullptr, bool persistent = true);` (lines 48–51)
  - `bool addFilterV6(...)` (lines 52–55; identical signature)
  - `bool addPermitFilterV6IcmpTypeRange(HANDLE engineHandle, uint16_t typeLow, uint16_t typeHigh, UINT8 weight, GUID subLayerKey, wchar_t *subLayerName, bool persistent = true);` (lines 61–62)
- **`src/helper/windows/dns_firewall.h`** (class `DnsFirewall`):
  - `static DnsFirewall &instance(FwpmWrapper *wrapper = nullptr)` (line 13)
  - `void release();`, `void disable();`, `void enable();`, `void setExcludeIps(const std::vector<std::wstring>& ips);` (lines 19–24)
- **`src/helper/windows/ipv6_firewall.h`** (class `Ipv6Firewall`):
  - `enum class SplitTunnelMode { Disabled, Inclusive, Exclusive };` (line 13)
  - `static Ipv6Firewall &instance(FwpmWrapper *wrapper = nullptr)` (line 15)
  - `void release();`, `void enableIPv6();`, `void disableIPv6(bool allowLanTraffic, bool isCustomConfig);` (lines 21–24)
  - `void setSplitTunnelingState(SplitTunnelMode mode, const AppsIds &apps);` (line 29)
  - `void setSplitTunnelingWhitelistIps(const std::vector<types::IpAddressRange> &ips);` (line 35)
- **`src/helper/windows/apps_ids.h`** (class `AppsIds`):
  - `void setFromList(const std::vector<std::wstring> &apps);` (line 14)
  - `void addFrom(const AppsIds &a);` (line 15)
  - `size_t count() const;` (line 17)
  - `const FWP_BYTE_BLOB *getAppId(size_t ind) const;` (line 18)
- **`src/helper/windows/executecmd.h`** (`struct ExecuteCmdResult`, class `ExecuteCmd`):
  - `static ExecuteCmd &instance()` (line 17)
  - `ExecuteCmdResult executeBlockingCmd(const std::wstring &cmd);` (line 25)
  - `ExecuteCmdResult executeNonblockingCmd(const std::wstring &cmd, const std::wstring &workingDir, HANDLE *outProcessHandle = nullptr);` (line 30)
  - `ExecuteCmdResult executeNonblockingCmdAsUser(const std::wstring &exePath, const std::wstring &cmdLine, const std::wstring &workingDir, HANDLE userToken, HANDLE inheritHandle, HANDLE *outProcessHandle = nullptr);` (lines 34–36)
- **`src/helper/windows/utils.h`** (`namespace Utils`):
  - `std::wstring getExePath();` (line 13), `std::wstring getConfigPath();` (line 15), `std::wstring getUpdatePath(bool create = true);` (line 18), `std::wstring getSystemDir();` (line 19)
  - `int terminateProcessesByPath(const std::wstring &exePath);` (line 23)
  - `bool createRestrictedFile(const std::wstring &path);` (line 28)
  - `bool createRestrictedFileForUser(const std::wstring &path, PSID userSid);` (line 31)
  - `std::wstring getClientLogFolder(HANDLE userToken);` (line 35)
  - `bool verifyAppProcessPath(HANDLE hPipe);` (line 36)
  - `bool getPipeClientPrimaryToken(HANDLE hPipe, HANDLE *outToken);` (line 39)
  - `bool iequals(const std::wstring &a, const std::wstring &b);` (line 40)
  - `void disableFirewall();` (line 47)
- **`src/helper/windows/network_validation.h`** (`namespace NetworkValidation`):
  - `bool isValidIpAddress(const std::wstring &ip);` (line 7)
  - `bool isValidIpOrCidr(const std::wstring &value);` (line 11)
  - `bool isValidHostname(const std::wstring &hostname);` (line 16)
  - `bool isValidPortList(const std::wstring &ports);` (line 22)
  - `bool isValidGuid(const std::wstring &guid);` (line 28)
- **`src/helper/windows/adapters_info.h`** (class `AdaptersInfo`):
  - `bool isAppVpnAdapter(NET_IFINDEX index) const;`, `bool getIkev2AdapterInfo(NET_IFINDEX &outIfIndex, std::wstring &outIp);`, `std::vector<NET_IFINDEX> getTAPAdapters();`, `std::vector<std::string> getAdapterAddresses(NET_IFINDEX idx);`, `bool hasNonLinkLocalV6(NET_IFINDEX idx) const;`
- **`src/helper/windows/dohdata.h`** (class `DohData`):
  - **Note**: Manages Windows 11 `HKLM\SYSTEM\CurrentControlSet\Services\Dnscache\Parameters\EnableAutoDoh` (`disableDohSettings()`, `enableDohSettings()`). Contains **NO** Windscribe hostnames or DoH server URLs (contradicting `SPEC §9.2` and `PLAYBOOK P1-T05`).
- **`src/helper/windows/openvpn/openvpncontroller.h`** (class `OpenVPNController`):
  - `ExecuteCmdResult runOpenvpn(std::wstring &config, const std::wstring &httpProxy, unsigned int httpPort, const std::wstring &socksProxy, unsigned int socksPort, HANDLE clientPipe, unsigned int &outPort, std::string &outDetail);` (lines 33–35)
- **`src/helper/windows/wireguard/wireguardcontroller.h`** (class `WireGuardController`):
  - `bool installService(bool isAmneziaWG);`, `bool configure(...);`, `bool deleteService();`, `UINT getStatus(ULONG64 &lastHandshake, ULONG64 &txBytes, ULONG64 &rxBytes) const;`

### 2.6 Checklist: Adding a New Helper Command (End-to-End Trace)
Traced from `HelperCommand::startWireGuard` / `configureWireGuard` and `executeOpenVPN`:
1. **Register enum value (and any IPC struct + Boost `serialize` template)** in `src/helper/common/helper_commands.h`:
   - Add enumerator to `enum class HelperCommand` (lines 24–97, under the `// Windows` section — append at end or keep existing order to preserve wire IDs).
   - If passing a structured payload, define a pure-STL `struct` (lines 100–272) and a `boost::serialization::serialize` free function (lines 274–380).
2. **Declare helper handler** in `src/helper/windows/process_command.h`:
   - Add declaration `std::string myCommand(const std::string &pars);` (lines 9–53; or `..., HANDLE clientPipe` if caller token/pipe is needed).
   - Add entry `{ HelperCommand::myCommand, myCommand },` to `kCommands` map (lines 55–103) — unless it requires `HANDLE clientPipe`, in which case dispatch it directly inside `processCommand()` (`process_command.cpp:52-67`, like `executeOpenVPN`).
3. **Implement helper handler & validation** in `src/helper/windows/process_command.cpp`:
   - Call `deserializePars(pars, ...)` (cf. `startWireGuard` line 252, `configureWireGuard` line 272, `executeOpenVPN` line 200).
   - Validate all untrusted fields (using `NetworkValidation::*` or shared STL validator).
   - Invoke the target Windows controller singleton (e.g., `WireGuardController::instance()`, `OpenVPNController::instance()`, `FirewallFilter::instance()`).
   - Return `serializeResult(...)` (or `std::string()` for void commands).
4. **Add new helper source files (if any)** to `src/helper/windows/CMakeLists.txt` (`set(SOURCES ...)` lines 12–51). Keep them **Qt-free** (`/MT` native Win32/STL).
5. **Add typed engine wrapper** in `src/client/engine/engine/helper/helper_win.h` and `helper_win.cpp` (do **NOT** add per-command methods to `IHelperBackend` — `IHelperBackend` only exposes `sendCmd(int, const std::string&)`!):
   - Declare method on `class Helper_win : public HelperBase` (`helper_win.h:16-108`).
   - Implement in `helper_win.cpp`: call `sendCommand(HelperCommand::myCommand, ...)` (inherited from `HelperBase`, `helper_base.h:29-33`) and `deserializeAnswer(result, ...)` (`helper_base.h:47-63`), cf. `Helper_win::executeOpenVPN` (`helper_win.cpp:100-120`) and `Helper_win::configureWireGuard` (`helper_win.cpp:138-162`).
6. **Guard cross-platform callers**: Because `src/client/engine/engine/helper/helper.h:5-16` typedefs `Helper` to `Helper_win` on Windows and `Helper_mac`/`Helper_linux` (derived from `Helper_posix`) on POSIX, Windows-only commands on `Helper_win` only need `#ifdef Q_OS_WIN` at call sites (or matching stubs on `Helper_posix` only if called from cross-platform code).
7. **Add helper shutdown cleanup** (if the command holds processes/handles/WFP state): release in `Helper::runService()` (`src/helper/windows/helper.cpp:86-110`) and in `Utils::disableFirewall()` (`src/helper/windows/utils.cpp:570-593`) if WFP filters are added.

---

## 3. Engine: Helper Backend (`src/client/engine/engine/helper/`)

### 3.1 IPC Flow: Engine → Helper Pipe
```
Caller (Engine / FirewallController_win / Connector)
  │ calls typed method on Helper (typedef Helper_win on Windows, helper.h:6-7)
  ▼
Helper_win::someCommand(...)                        [helper_win.cpp]
  │ converts Qt types -> std::string/std::wstring/IPC structs
  │ calls HelperBase::sendCommand(HelperCommand::..., args...)
  ▼
HelperBase::sendCommand / serializeArgs             [helper_base.h:29-44]
  │ boost::archive::binary_oarchive (no_header) -> std::string
  │ calls backend_->sendCmd((int)cmdId, data)
  ▼
HelperBackend_win::sendCmd(int cmdId, const std::string &data)  [helperbackend_win.cpp:85-102]
  │ QMutexLocker(&mutex_) -> connectToHelper() (CreateFileW/WaitNamedPipe on
  │   L"\\\\.\\pipe\\" WS_APP_IDENTIFIER_W L"Service")
  │ -> exchange(cmdId, data, answer)                [helperbackend_win.cpp:104-152]
  │    writes: int cmdId | ulong size | bytes
  │    reads:  ulong replySize (checked <= kMaxHelperFrameSize) | replyBytes
  ▼
WindscribeService.exe: Helper::processClientRequests()          [helper.cpp:178-237]
  │ !WINDSCRIBE_DEV_MODE -> Utils::verifyAppProcessPath(hPipe)
  │ reads frame -> processCommand((HelperCommand)cmdId, req, hPipe) -> writes reply
  ▼
HelperBase::deserializeAnswer(result, outArgs...)   [helper_base.h:47-63]
```

### 3.2 Real Signatures
- **`src/client/engine/engine/helper/ihelperbackend.h`** (`class IHelperBackend : public QThread`):
  - `enum class State { kInit, kConnected, kFailedConnect, kUserCanceled, kInstallFailed };` (line 14)
  - `virtual void startInstallHelper(bool bForceDeleteOld = false) = 0;` (line 19)
  - `virtual State currentState() const = 0;` (line 20)
  - `virtual bool reinstallHelper() = 0;` (line 21)
  - `virtual std::string sendCmd(int cmdId, const std::string &data) = 0;` (line 24)
  - `void setConnectCommand(int cmdId, const std::string &data)` (line 26)
  - Signal: `void lostConnectionToHelper();` (line 29)
- **`src/client/engine/engine/helper/helperbackend_win.h`** (`class HelperBackend_win : public IHelperBackend`):
  - Overrides `startInstallHelper`, `currentState`, `reinstallHelper`, `sendCmd`, `run`.
  - On `startInstallHelper()` (`helperbackend_win.cpp:27-38`), verifies `WS_APP_IDENTIFIER "Service.exe"` via `ExecutableSignature::verify()` before launching SCM start thread (`run()` opens service `WS_APP_IDENTIFIER_W L"Service"` at line 61).
  - Pipe constant (`helperbackend_win.cpp:11`): `#define SERVICE_PIPE_NAME (L"\\\\.\\pipe\\" WS_APP_IDENTIFIER_W L"Service")`.
- **`src/client/engine/engine/helper/helper_base.h`** (`class HelperBase`):
  - `explicit HelperBase(std::unique_ptr<IHelperBackend> backend, spdlog::logger *logger)` (line 15)
  - `IHelperBackend *backend()` (line 18)
  - `void setDebugTraceOnConnect(bool enabled)` (line 20)
  - Protected: `sendCommand(HelperCommand, const Args&...)`, `serializeArgs(const Args&...)`, `deserializeAnswer(const std::string &, Args&...)`.
- **`src/client/engine/engine/helper/helper_win.h`** (`class Helper_win : public HelperBase`):
  - Typed Windows wrappers (lines 23–104): `getHelperVersion`, `setSplitTunnelingSettings`, `sendConnectStatus`, `changeMtu`, `executeOpenVPN`, `executeTaskKill`, `startWireGuard`, `stopWireGuard`, `configureWireGuard`, `getWireGuardStatus`, `firewallOn`, `firewallOff`, `firewallActualState`, `setCustomDnsWhileConnected`, `executeSetMetric`, `isWanIkev2AdapterDisabled`, `isIcsSupported`/`startIcs`/`changeIcs`/`stopIcs`, `queryBFEStatus`/`enableBFE`, `queryRASStatus`/`enableRAS`, `setIPv6EnabledInFirewall`, `setFirewallOnBoot`, `clearWifiHistoryData`, `addHosts`/`removeHosts`, `closeAllTcpConnections`, `whitelistPorts`/`deleteWhitelistPorts`, `enableDnsLeaksProtection`/`disableDnsLeaksProtection`, `reinstallWanIkev2`/`enableWanIkev2`, `addIKEv2DefaultRoute`, `removeAppNetworkProfiles`, `disableIKEv2MODP2048Support`, `setCustomDnsIps`, `createOpenVpnAdapter`/`removeOpenVpnAdapter`, `disableDohSettings`/`enableDohSettings`, `ssidFromInterfaceGUID`, `installerStageAndVerify`/`installerCleanupStaged`.
- **`src/client/engine/engine/helper/installhelper_win.cpp`**:
  - `bool InstallHelper_win::executeInstallHelperCmd()` verifies `InstallHelper.exe` via `ExecutableSignature`, checks `WS_APP_IDENTIFIER "Service.exe"` exists, runs `InstallHelper.exe /InstallService` via `ShellExecuteEx`.

---

## 4. Engine: Connectors & ConnectionManager (`src/client/engine/engine/connectionmanager/`)

### 4.1 Real Connector & Protocol Signatures
- **`src/client/client-common/types/protocol.h`** (`class types::Protocol`):
  - `enum TYPE { IKEV2 = 0, OPENVPN_UDP = 1, OPENVPN_TCP = 2, STUNNEL = 3, WSTUNNEL = 4, WIREGUARD = 5, UNINITIALIZED = 100000 };` (lines 9–17)
  - Predicates: `isOpenVpnProtocol()`, `isStunnelOrWStunnelProtocol()`, `isIkev2Protocol()`, `isWireGuardProtocol()`, `isValid()`.
  - Statics: `fromString(const QString &)`, `supportedProtocols()`, `defaultPortForProtocol(Protocol)`.
  - Note: Constructor `Protocol(int a)` (`protocol.h:21-27`) currently range-checks `0 <= a <= 5`! Adding a new protocol enum value requires updating this range check, `toShortString()`, `toLongString()`, `fromString()`, `supportedProtocols()`, and `defaultPortForProtocol()`.
- **`src/client/engine/engine/connectionmanager/connectors/iconnection.h`**:
  - `struct ConnectorCapabilities` (lines 13–18): `int connectTimeoutMs = 30 * 1000;`, `bool supportsCachedConfig = false;`, `bool needsSystemDnsRestore = false;`.
  - `struct AttemptEnvironment` (lines 24–33): `types::PacketSize packetSize;`, `AdapterGatewayInfo defaultAdapterInfo;`, `QString primaryDnsServer;`, `ConfigFetchMode configFetchMode;`, `IpStack ipStackEgress;`.
  - `class IConnection : public QThread` (lines 60–128):
    - Constructor: `IConnection(QObject *parent, types::Protocol protocol)`
    - Non-virtual `prepare(const CurrentConnectionDescr &descr, const AttemptEnvironment &env)` (lines 77–83) → calls protected virtual `prepareImpl()` (default emits `prepared()`).
    - Pure virtuals: `virtual void startConnect() = 0;`, `virtual void startDisconnect() = 0;`, `virtual bool isDisconnected() const = 0;`.
    - Optional virtuals: `teardown()`, `waitForDisconnect()`, `isAllowFirewallAfterConnectionRuntime()`, `effectiveHostname()`, `effectiveIp()`, `tunnelDefaultDns()`, `isDualStackEgress()`, `continueWithUserInput(const UserInputResponse &)`, `takeConnectErrorDetail()`.
    - Signals (lines 110–120):
      - `void prepared();`
      - `void prepareFailed(ConnectError err);`
      - `void userInputRequired(UserInputType type);`
      - `void connected(const AdapterGatewayInfo &connectionAdapterInfo);`
      - `void disconnected();`
      - `void reconnecting();`
      - `void error(ConnectError err);`
      - `void statisticsUpdated(quint64 bytesIn, quint64 bytesOut, bool isTotalBytes);`
      - `void interfaceUpdated(const QString &interfaceName);`
- **`src/client/engine/engine/connectionmanager/connectors/iconnectionfactory.h` & `connectionfactory.{h,cpp}`**:
  - `virtual IConnection *createConnection(types::Protocol protocol, QObject *parent, const ConnectRequest &request) = 0;`
  - `virtual void removeIkev2ConnectionFromOS() = 0;`
  - `virtual bool hasUsableStoredConfig() const = 0;`
  - `virtual void removeStoredConfig() = 0;`
  - Static on `ConnectionFactory`: `static void finishActiveConnections(Helper *helper);` (kills orphaned VPN processes at startup, `connectionfactory.cpp:58-84`).
  - Current dispatch (`connectionfactory.cpp:20-38`): `isWireGuardProtocol()` → `WireGuardConnection`; `isOpenVpnProtocol()` (covers `OPENVPN_UDP`, `OPENVPN_TCP`, `STUNNEL`, `WSTUNNEL`) → `OpenVPNConnection`; `isIkev2Protocol()` → `IKEv2Connection_{win,mac,linux}`.
- **`src/client/engine/engine/connectionmanager/connectors/iconnectionplatformpolicy.h` & `connectionplatformpolicy.{h,cpp}`**:
  - **Note**: Does **NOT** gate protocol availability per platform (unlike `PLAYBOOK P3-T10`'s assumption). Its methods are: `isLockdownMode()`, `needsSleepEventAwareDisconnect()`, `shouldReconnectOnOnlineStateChange()`, `disableDohIfNeeded()`, `setGaiIpv4PriorityEnabled(bool)`, `detectDefaultAdapter()`.
- **`src/client/engine/engine/connectionmanager/connectrequest.h`** (`struct ConnectRequest`):
  - Holds `OpenVpnSessionParams openVpn;`, `WireGuardSessionParams wireGuard;`, `Ikev2SessionParams ikev2;`, `QSharedPointer<locationsmodel::BaseLocationInfo> bli;`, `types::ConnectionSettings connectionSettings;`, `api_responses::PortMap portMap;`, `types::ProxySettings proxySettings;`, `IpStack ipStackEgress;`, `bool bEmitAuthError;`, `QString preferredNodeHostname;`.
- **`src/client/engine/engine/connectionmanager/classifyconnecterror.{h,cpp}`**:
  - Input enum: `enum class ConnectError` (`src/client/client-common/types/enums.h:54-77`, 22 values `kNoError`..`kHydraNeedsWireGuard`).
  - Output enums (`classifyconnecterror.h:5-19`):
    - `enum class ConnectErrorClassification { ErrorAfterDisconnect, ErrorImmediately, Retry, Unknown };`
    - `enum class PrepareErrorRouting { Failover, HardStop };`
  - Functions:
    - `ConnectErrorClassification classifyConnectError(ConnectError err, bool isAutomaticMode, bool emitAuthError, bool retryOnAttemptFailure);`
    - `PrepareErrorRouting classifyPrepareError(ConnectError err, bool isAutomaticMode);`
- **`src/client/engine/engine/connectionmanager/connectionmanager.h`** (`class ConnectionManager : public QObject`):
  - Takes injected seams: `INetworkDetectionManager*`, `IDnsConfigurator*`, `IConnectionFactory*`, `IConnectionPlatformPolicy*`, `IConnectionAttemptStrategyFactory*`, `ISleepEvents*`.
  - Lifecycle: `clickConnect(const ConnectRequest &req)` → `recreateAttemptStrategy(...)` → `startAttempt()` → `resolveHostnames()` → `recreateConnector(protocol)` → `connector_->prepare(descr, env)` → `onConnectionPrepared()` → `connector_->startConnect()` → `onConnectionConnected(adapterInfo)`.
  - Disconnect/error: `clickDisconnect(DISCONNECT_REASON)`, `blockingDisconnect(bool isSleepEvent)`, `onConnectionError(ConnectError)` → `classifyConnectError(...)`.

### 4.2 Checklist: Adding a New Connector (e.g., Xray)
1. **Extend `types::Protocol`** in `src/client/client-common/types/protocol.h` & `protocol.cpp`:
   - Add enumerator (e.g., `XRAY = 6`) to `Protocol::TYPE` (`protocol.h:9-17`), update `Protocol(int)` bounds (`protocol.h:21-27`), add `isXrayProtocol()`, and update `toShortString()`, `toLongString()`, `fromString()`, `supportedProtocols()` (guard with `#ifdef Q_OS_WIN` if Windows-only), `defaultPortForProtocol()`.
2. **Extend helper protocol enum** (if `sendConnectStatus` is called with the new protocol):
   - Add enumerator to `enum CmdProtocolType` in `src/helper/common/helper_commands.h:132-137` and map it in `Helper_win::sendConnectStatus` (`src/client/engine/engine/helper/helper_win.cpp:60-71`).
3. **Define session params & wire into `ConnectRequest`**:
   - Create `connectors/<name>/<name>sessionparams.h` (parallel to `wireguardsessionparams.h`) and add member to `struct ConnectRequest` (`src/client/engine/engine/connectionmanager/connectrequest.h:12-28`).
4. **Extend `CurrentConnectionDescr`** (if per-attempt profile/payload travels from attempt strategy):
   - Add sub-struct (parallel to `openVpn` / `wireGuard` in `src/client/engine/engine/connectionmanager/attemptstrategy/iconnectionattemptstrategy.h:42-57`) and, if needed, a `CONNECTION_NODE_TYPE` enumerator (lines 16–21).
5. **Implement `IConnection` subclass** in `src/client/engine/engine/connectionmanager/connectors/<name>/`:
   - Inherit `IConnection` (`connectors/iconnection.h:60`), set `capabilities_` in ctor, override `prepareImpl()` (emit `prepared()`/`prepareFailed(ConnectError)`), `startConnect()`, `startDisconnect()`, `isDisconnected()`, `teardown()`, `waitForDisconnect()`, and emit `connected(AdapterGatewayInfo)`, `disconnected()`, `error(ConnectError)`, `statisticsUpdated(quint64, quint64, bool)`.
6. **Register in `ConnectionFactory`**:
   - Add `else if (protocol.isXrayProtocol())` branch in `ConnectionFactory::createConnection` (`src/client/engine/engine/connectionmanager/connectors/connectionfactory.cpp:20-38`).
   - Add startup orphan cleanup in `ConnectionFactory::finishActiveConnections(Helper *helper)` (`connectionfactory.cpp:58-84`).
7. **Register sources & unit tests in CMake**:
   - Add files to `src/client/engine/engine/connectionmanager/CMakeLists.txt` and unit test target via `add_connectionmanager_test(...)` in `src/client/engine/engine/connectionmanager/tests/CMakeLists.txt`.

---

## 5. Attempt Strategy, Custom Configs & Locations Model

### 5.1 Attempt Strategy Architecture
- **`IConnectionAttemptStrategy`** (`src/client/engine/engine/connectionmanager/attemptstrategy/iconnectionattemptstrategy.h:64-170`):
  - Pure virtuals: `reset()`, `debugLocationInfoToLog()`, `putFailedConnection()`, `isFailed()`, `getCurrentConnectionSettings()`, `isAutomaticMode()`.
  - Virtual hooks: `resolveHostnames()`, `hasProtocolChanged()`, `preResolveProtocol()`, `shouldWaitForNetwork()`, `shouldRetryOnAttemptFailure()`, `usesConnectTimeout()`, `surfacesTunnelTestFailure()`, `giveUpError()`.
  - Concrete helpers: `recordFailureAndAdvance(bool)`, `takeCachedConfigAdvice()`, `selectNodeForAttempt(...)`, `descrForSelectedNode(...)`.
  - Signals: `protocolStatusChanged(const QVector<types::ProtocolStatus> &, bool)`, `hostnamesResolved()`.
- **`IConnectionAttemptStrategyFactory` / `ConnectionAttemptStrategyFactory`** (`connectionattemptstrategyfactory.{h,cpp}`):
  - Single factory method `createStrategy(bli, connectionSettings, portMap, proxySettings, preferredNodeHostname, isFirewallAlwaysOnPlusEnabled, hasUsableCachedWgConfig, isLockdownMode)`.
  - Dispatch order (`connectionattemptstrategyfactory.cpp:42-95`):
    1. `bli->locationId().isCustomConfigsLocation()` → `CustomConfigConnectionAttemptStrategy(bli)`
    2. `isHydraFronted(bli)` → `ManualConnectionAttemptStrategy` with `HydraLock::kThroughFront` / `kRefused`
    3. `connectionSettings.isAutomatic()` → `AutoConnectionAttemptStrategy`
    4. Else → `ManualConnectionAttemptStrategy`
  - Separate `EmergencyConnectionAttemptStrategyFactory` (`emergencyconnectionattemptstrategy.h:81-94`) is used by `Engine`'s dedicated `emergencyConnectionManager_`.
- **`CustomConfigConnectionAttemptStrategy` (line-by-line summary, `customconfigconnectionattemptstrategy.cpp:1-71`)**:
  - Ctor (lines 5–12): dynamic-casts `BaseLocationInfo` to `CustomConfigLocationInfo`, asserts `isCustomConfigsLocation()`, forwards `hostnamesResolved` signal.
  - `reset()` (lines 14–17): no-op.
  - `putFailedConnection()` (lines 24–27): calls `locationInfo_->selectNextNode()`.
  - `isFailed()` (lines 29–32): always returns `false` (cycles through custom config remotes).
  - `getCurrentConnectionSettings()` (lines 34–51): populates `CurrentConnectionDescr` with `CONNECTION_NODE_CUSTOM_CONFIG`, `ip`, `port`, `protocol`, and either `ccd.wireGuard.customConfig` or `ccd.openVpn.customConfig`.
  - `isAutomaticMode()` (lines 53–56): returns `false`.
  - `resolveHostnames()` (lines 58–61): delegates to `locationInfo_->resolveHostnames()`.
  - `preResolveProtocol()` (lines 63–69): returns `WIREGUARD` if `CUSTOM_CONFIG_WIREGUARD`, else `OPENVPN_UDP`.
  - `usesConnectTimeout()` → `false`; `surfacesTunnelTestFailure()` → `true` (`.h:22-23`).

### 5.2 Custom Configs → `ConnectRequest` Flow
1. `customconfigs::CustomConfigs` (`customconfigs/customconfigs.{h,cpp}`) watches a directory (`CustomConfigsDirWatcher`) and parses `.ovpn` / `.conf` files into `QVector<QSharedPointer<const ICustomConfig>>` (`OvpnCustomConfig`, `WireguardCustomConfig`), emitting `changed()`.
2. `Engine::onCustomConfigsChanged()` passes the vector to `locationsModel_->setCustomConfigLocations(...)` (`locationsmodel/enginelocationsmodel.h:21`).
3. `CustomConfigLocationsModel` (`locationsmodel/customconfiglocationsmodel.h`) resolves hostnames via `wsnet::WSNet::instance()->dnsResolver()`, pings them via `PingManager`, and emits `locationsUpdated(QSharedPointer<types::Location>)` + `whitelistIpsChanged(QStringList)`.
4. On connect (`Engine::connectClickImpl` → `Engine::doConnect`, `engine.cpp:2885-2965`):
   - Fetches `bli = locationsModel_->getMutableLocationInfoById(locationId_)` (`CustomConfigLocationInfo`).
   - Builds `ConnectRequest req` (`req.bli = bli`, `req.connectionSettings = ...`, `req.proxySettings = ...`).
   - Notice `engine.cpp:2958-2963`: `Engine::doConnect` **already has an `else` branch for custom configs without login (`!isLoggedIn_`)**, and `Engine::gotoCustomOvpnConfigMode()` (`engine.cpp:1238-1246`) already lets the GUI enter custom-config mode without logging in (though it still calls `apiResourcersManager()->serverLocations()`, `myIpManager_->getIP(1)`, and `doCheckUpdate()`!).
5. `ConnectionManager::clickConnect(req)` calls `ConnectionAttemptStrategyFactory::createStrategy(...)` → `CustomConfigConnectionAttemptStrategy` → `resolveHostnames()` → `ConnectionFactory::createConnection(...)` → `IConnection::prepare(descr, env)` → `startConnect()`.

### 5.3 Auxiliary Engine Subsystems Verified
- **`src/client/engine/engine/proxy/`**: Contains `AutoDetectProxy_win` (`autodetectproxy_win.{h,cpp}`) and `ProxyServerController` (`proxyservercontroller.{h,cpp}`). **Only reads/auto-detects existing OS proxy settings** (using `QNetworkProxyFactory::systemProxyForQuery` against `HardcodedSettings::instance().windscribeServerUrl()`) so VPN tunnels can dial through an upstream proxy. **Does NOT set or restore Windows System Proxy registry keys (`Internet Settings` / `InternetSetOptionW`).** SystemProxy transport (SPEC §4.3 / P3-T13) will require a new writer class.
- **`src/client/engine/engine/testvpntunnel.{h,cpp}`**: Does **not** contain hardcoded URLs; delegates to `wsnet::WSNet::instance()->tunnelTest()->start(isBridgeAllowed, ...)`.
- **`src/client/engine/engine/autoupdater/`**: Contains `DownloadHelper` (uses `wsnet::WSNet::instance()->httpNetworkManager()`) and `AutoUpdaterHelper_mac`. Update-check metadata currently arrives from `wsnet` (`apiResourcersManager`), not an in-repo `autoupdater` check class.
- **`src/client/engine/engine/connectivitydiagnostic/`**: `connectivitydiagnostic.cpp:26` hardcodes `const QString kApiProbeUrl = QStringLiteral("https://api.windscribe.com/");`; probes use `wsnet` (`dnsprobes`, `httpprobes`).
- **`src/client/client-common/utils/hardcodedsettings.h`**: Hardcodes `windscribeHost() = "windscribe.com"` (also `src/client/client-common/utils/network_utils/dnschecker.cpp:92` resolves `"windscribe.com"`).
- **`src/client/client-common/types/firewallsettings.h`**: Defaults are `FIREWALL_MODE_AUTOMATIC` and `FIREWALL_WHEN_BEFORE_CONNECTION`. `FirewallOnBoot` is stored in Windows Registry (`HKLM\SOFTWARE\<WS_SETTINGS_ORG>\<WS_SETTINGS_APP>\FirewallOnBoot`, `firewallonboot.cpp:7-8`, defaults to disabled when absent, `firewallonboot.cpp:26-46`).
- **`QFuture` usage**: `Qt6::Concurrent` is **not** in `WS_QT_COMPONENTS` (`cmake/integrations/gui.cmake:13`: `Widgets Network LinguistTools Test`), and `QFuture` is not used anywhere on Windows (only one `#include <QFuture>` in `src/client/client-common/utils/exithandler_mac.h:3`). Async interfaces in `engine/` use Qt signals/slots or callbacks.

---

## 6. API Coupling Map (Phase 1 Input — Approved per `OPEN-002`)

### 6.1 Critical Discovery: `wsnet` vs. `apiresources/`
The draft `PLAYBOOK.md` P0-T05 command `grep -rl "apiresources\|bridgeapi" src/client/engine/ src/client/gui/` fails on `src/client/gui/` (directory does not exist; real path is `src/client/frontend/gui/`) and only finds **10 files** because Windscribe moved its cloud API client out of `src/client/engine/engine/apiresources/` into the external **`wsnet::wsnet`** library (`cmake/fetch_wsnet.cmake`, tag `1.5.43`) and **`src/client/client-common/api_responses/`**!

Empirical totals across the repository:
- Files referencing `apiresources` or `bridgeapi`: **10**
- Files including `api_responses/`: **35**
- Files referencing `wsnet` / `WSNet`: **68** in `src/client/` + **7** in `src/helper/` (+ **4** in `src/windscribe-cli/`)
- `WSNet::instance()->` sub-service breakdown across `src/`:
  - **Windscribe Cloud API (must eliminate/abstract behind `IBackendProvider`)**:
    - `apiResourcersManager` (**59** calls; 57 in `engine.cpp`) — login, session, server list, credentials, port map, notifications, checkUpdate, AmneziaWG params
    - `serverAPI` (**15** calls; 13 in `engine.cpp`, 1 in `myipmanager.cpp`, 1 in `getwireguardconfig.cpp`) — MyIP, ROBERT, debug log upload, confirm email, web session token, WG key init
    - `bridgeAPI` (**6** calls; 4 in `bridgeapimanager.cpp`, 2 in `engine.cpp`) — IP rotate/pin
    - `emergencyConnect` (**4** calls; 3 in `engine.cpp`, 1 in `emergencyconnectionattemptstrategy.cpp`) — Windscribe emergency OpenVPN endpoints
    - `tunnelTest` (**1** call; `testvpntunnel.cpp`) — Windscribe tunnel check
    - `decoyTraffic` (**9** calls; `engine.cpp`) — decoy traffic generator
  - **Generic local/network utilities & runtime state inside `wsnet` (Keep temporarily or replace independently)**:
    - `dnsResolver` (**18** calls; `engine.cpp`, `locationsmodel/`, `connectivitydiagnostic/`, `vpnshare/`, `helper/*/split_tunneling/hostnames_manager/dns_resolver.cpp`)
    - `httpNetworkManager` (**12** calls; `autoupdater/downloadhelper.cpp`, `connectivitydiagnostic/httpprobes.cpp`, `engine.cpp` ControlD)
    - `pingManager` (**4** calls; `ping/pingmanager.cpp`, `ping/keepalivemanager.cpp`)
    - `advancedParameters` (**6** calls; `engine.cpp`)
    - Global state setters/getters (**4** calls total in `engine.cpp`: `setLanguage`, `setConnectivityState`, `currentPersistentSettings`, `setIsConnectedToVpnState`)

### 6.2 Per-File API Coupling Table & Initial Phase 1 Disposition
Columns count **token occurrences** across each file group: **API/Br** = `apiresources|bridgeapi`; **Resp** = `api_responses/`; **WSNet** = `wsnet|WSNet` (**Cloud** = Windscribe cloud-API symbols `apiResourcersManager|serverAPI|bridgeAPI|emergencyConnect|tunnelTest|decoyTraffic|LoginResult`; **Util** = local utility symbols `dnsResolver|httpNetworkManager|pingManager|advancedParameters|WSNetDnsResolver`).

| File | API/Br | Resp | WSNet (Cloud / Util) | Initial Disposition | Rationale |
|---|---:|---:|---:|---|---|
| `src/client/engine/engine/apiresources/apiutils.{h,cpp}` | 0 | 1 | 0 (0/0) | **DELETE** | Windflix location merge helper (Windscribe-only). |
| `src/client/engine/engine/apiresources/myipmanager.{h,cpp}` | 0 | 1 | 7 (1/0) | **ABSTRACT** | Calls `serverAPI()->myIP()`; route behind `IBackendProvider::checkConnectivity()` or self-hosted IP probe. |
| `src/client/engine/engine/apiresources/tests/**` (5 files) | 17 | 0 | 0 (6/0) | **DELETE** | Stale visual test referencing already-removed `apiresourcesmanager.h`/`checkupdatemanager.h`. |
| `src/client/engine/engine/bridgeapi/**` (`bridgeapimanager.{h,cpp}`, `CMakeLists.txt`) | 3 | 0 | 19 (4/0) | **DELETE** | Windscribe Bridge API (IP rotate/pin). |
| `src/client/engine/engine/engine.{h,cpp}` | 4 | 10 | 143 (176/22) | **ABSTRACT** | Main orchestration hub (`engine.cpp` has 127 matching lines / 136 token hits of `wsnet|WSNet`); decouple login/session/locations/update/ROBERT/bridge/emergency via `IBackendProvider`. |
| `src/client/engine/engine/testvpntunnel.{h,cpp}` | 0 | 0 | 7 (1/0) | **ABSTRACT** | Calls `wsnet::tunnelTest()`; replace with `IBackendProvider::checkConnectivity()`. |
| `src/client/engine/engine/autoupdater/downloadhelper.{h,cpp}` | 0 | 0 | 11 (0/2) | **ABSTRACT** | Uses `wsnet::httpNetworkManager`; wire update source to `IBackendProvider::checkUpdate()` + Ed25519 verify. |
| `src/client/engine/engine/connectionmanager/attemptstrategy/emergencyconnectionattemptstrategy.{h,cpp}` | 0 | 0 | 14 (1/0) | **DELETE / DISABLE** | Fetches hardcoded Windscribe emergency OpenVPN endpoints via `wsnet::emergencyConnect`. |
| `src/client/engine/engine/wireguardconfig/getwireguardconfig.{h,cpp}` | 0 | 1 | 9 (2/0) | **ABSTRACT / GUARD** | Calls `serverAPI()->wgConfigsInit/Connect`; unused for local/Xray profiles, keep stubbed if custom WG kept. |
| `src/client/engine/engine/wireguardconfig/wireguardconfig.{h,cpp}` | 0 | 1 | 1 (0/0) | **KEEP** | Local WG config representation (only references `AmneziawgUnblockParam` DTO). |
| `src/client/engine/engine/locationsmodel/apilocationsmodel.{h,cpp}` | 0 | 2 | 2 (0/12) | **ABSTRACT** | Replace `api_responses::Location` feed with `IBackendProvider::fetchProfiles()`. |
| `src/client/engine/engine/locationsmodel/enginelocationsmodel.h`, `locationnode.h` | 0 | 4 | 0 (0/0) | **ABSTRACT** | Maintain `types::Location` output contract for GUI while swapping input source. |
| `src/client/engine/engine/locationsmodel/customconfiglocationinfo.{h,cpp}`, `customconfiglocationsmodel.{h,cpp}` | 0 | 0 | 24 (0/10) | **KEEP** | Uses only `wsnet::dnsResolver` (utility); primary pattern for local/Xray profiles. |
| `src/client/engine/engine/connectionmanager/{connectionmanager.h,connectrequest.h}`, `attemptstrategy/{auto,manual,iconnectionattemptstrategy*}.h`, `connectors/*sessionparams.h`, `connectors/openvpn/makeovpnfile.cpp` | 0 | 12 | 4 (1/0) | **KEEP / LIGHT ABSTRACT** | Uses `api_responses::{PortMap,ServerCredentials,StaticIps}` as pure value DTOs; avoid broad churn in Phase 1. |
| `src/client/engine/engine/firewall/firewallcontroller{,_mac}.h` | 0 | 2 | 0 (0/0) | **KEEP** | Only uses `api_responses::StaticIpPortsVector` DTO. |
| `src/client/engine/engine/customconfigs/wireguardcustomconfig.h` | 0 | 1 | 0 (0/0) | **KEEP** | Uses `AmneziawgUnblockParam` DTO. |
| `src/client/engine/engine/connectivitydiagnostic/{connectivitydiagnostic*,dnsprobes*,httpprobes*}.{h,cpp}` | 0 | 0 | 59 (0/5) | **KEEP / RETARGET** | Uses `wsnet` DNS/HTTP utilities; replace hardcoded `https://api.windscribe.com/` (`connectivitydiagnostic.cpp:26`). |
| `src/client/engine/engine/ping/{pingmanager,keepalivemanager}.{h,cpp}` | 0 | 0 | 20 (0/5) | **KEEP** | Uses `wsnet::pingManager` utility (verify keepalive target is not `windscribe.com`). |
| `src/client/engine/engine/vpnshare/{proxydestinationfilter,httpproxyconnection,socksproxyconnection}.{h,cpp}` | 0 | 0 | 18 (0/1) | **KEEP** | Uses `wsnet::dnsResolver` utility for local proxy sharing. |
| `src/client/client-common/api_responses/*` | 0 | — | 25 (0/0) | **KEEP (DTOs) / PRUNE LATER** | Plain JSON/DTO structs coupled across 35 files; prune unused ones (`robertfilter`, `sessionstatus`, `notification`) after GUI removal. |
| `src/client/client-common/ipc/clicommands.h`, `types/enginesettings.h`, `utils/log/logger.cpp` | 0 | 0 | 5 (8/0) | **ABSTRACT** | Contains `wsnet::LoginResult` / `wsnet` logger hooks; decouple login commands. |
| `src/client/frontend/frontend-common/backend/backend.{h,cpp}` | 0 | 4 | 13 (30/0) | **ABSTRACT** | Main GUI↔Engine bridge; bypass login/account/ROBERT/notifications when `!provider->requiresAccount()`. |
| `src/client/frontend/frontend-common/backend/{notificationscontroller,preferences/preferenceshelper}.h` | 0 | 2 | 0 (0/0) | **ABSTRACT / PRUNE** | Newsfeed notifications & `PortMap` preferences helper. |
| `src/client/frontend/frontend-common/localipcserver/localipcserver.{h,cpp}` | 0 | 1 | 7 (13/0) | **ABSTRACT** | CLI↔GUI local IPC; remove Windscribe login/account commands. |
| `src/client/frontend/gui/mainwindow.{h,cpp}` | 0 | 2 | 16 (19/2) | **ABSTRACT** | Remove login/signup/newsfeed/ROBERT transitions; route startup directly to main connect view. |
| `src/client/frontend/gui/loginwindow/*`, `twofactorauth/*`, `newsfeedwindow/*`, `preferenceswindow/robertwindow/*`, `preferenceswindow/accountwindow/*` | 0 | 4 | 0 (6/0) | **DELETE** | Windscribe account/login/signup/2FA/newsfeed/R.O.B.E.R.T. UI pages. |
| `src/helper/{windows,linux}/split_tunneling/hostnames_manager/dns_resolver.{h,cpp}` | 0 | 0 | 43 (0/4) | **KEEP** | Uses `wsnet::WSNetDnsResolver` (c-ares) purely as a local DNS resolver. |
| `src/windscribe-cli/{backendcommander.cpp,strings.{h,cpp}}` (+ `CMakeLists.txt`) | 0 | 0 | 8 (28/0) | **ABSTRACT** | Remove Windscribe account/login CLI commands in Phase 1/5. |

---

## 7. Installer Paths & Safe Renaming Analysis

### 7.1 Centralized Branding vs. Hardcoded Installer Paths
- **Centralized CMake branding** (`cmake/integrations/windscribe.cmake`, `CMakeLists.txt:216-283`, `src/client/client-common/ws_branding.h`):
  - `WS_APP_IDENTIFIER` (`"Windscribe"`) drives: helper service target (`${WS_APP_IDENTIFIER}Service`), Win32 service name (`WS_APP_IDENTIFIER_W L"Service"` in `helper.cpp:31`, `helperbackend_win.cpp:61`, `install_service_command.cpp:25`), pipe name (`\\.\pipe\<WS_APP_IDENTIFIER>Service` in `helper.cpp:167`, `helperbackend_win.cpp:11`), WFP sublayer display names, and `src/helper/windows/version.rc.in` (`@WS_APP_IDENTIFIER@Service.exe`).
  - `WS_PRODUCT_NAME` (`"Windscribe"`) drives: `verifyAppProcessPath` expected exe (`WS_PRODUCT_NAME_W L".exe"`), `WS_WIN_CONFIG_SUBDIR`, `version.rc.in`, WFP provider display name.
  - `WS_PRODUCT_NAME_LOWER` (`"windscribe"`) drives: service log (`windscribe_service.log`), `packaging_windows.cmake:101-135` 7z archive names (`windscribe.7z`, `windscribeinstaller.7z`), and bootstrap output (`windscribe_installer.exe`).
  - `WS_SETTINGS_ORG` (`"Windscribe"`) & `WS_SETTINGS_APP` (`"Windscribe2"`) drive: client `%LOCALAPPDATA%\<Org>\<App>` folder (`utils.cpp:256`), `HKLM\SOFTWARE\<Org>\<App>\FirewallOnBoot` (`firewallonboot.cpp:7-8`), and `ApplicationInfo::appRegistryKey()` (`applicationinfo.cpp:63`).
- **Hardcoded in `src/installer/gui/windows/` (NOT using `WS_*` macros!)**:
  - `src/installer/gui/windows/utils/applicationinfo.cpp`: hardcodes `name() = L"Windscribe"`, `appExeName() = L"Windscribe.exe"`, `serviceName() = L"WindscribeService"`, `publisher() = L"Windscribe Limited"`, `guid() = L"{fa690e90-ddb0-4f0c-b3f1-136c084e5fc7}"`, `installerRegistryKey() = L"Software\\Windscribe\\Installer"`, `defaultInstallPath() = ProgramFiles\Windscribe`.
  - `src/installer/gui/windows/installer/installer/blocks/service.cpp:43,59`: hardcodes `\\WindscribeService.exe` and display name `L"Windscribe Service"`.
  - `src/installer/gui/windows/installer/CMakeLists.txt:59` & `installer.rc:3` & `blocks/files.cpp:59`: hardcodes `resources/windscribe.7z` and resource name `L"Windscribe"`.
  - `src/installer/gui/windows/bootstrap/CMakeLists.txt:32` & `installer.rc:3`: hardcodes `resources/windscribeinstaller.7z`.
  - `src/installer/gui/windows/installer/installer/blocks/icons.cpp:43-55`: hardcodes shortcut names `Windscribe.lnk` / `Uninstall Windscribe.lnk`.
  - `src/installer/gui/windows/installer/installer/blocks/install_splittunnel.cpp:26-44`: hardcodes WHQL-signed driver `windscribesplittunnel.sys` and driver service `WindscribeSplitTunnel` (renaming a signed kernel driver breaks Windows driver signature enforcement unless re-signed with an EV certificate + Microsoft WHQL attestation).

### 7.2 When Renaming Can Safely Occur
- **CRITICAL**: Renaming `WS_PRODUCT_NAME`, `WS_PRODUCT_NAME_LOWER`, `WS_APP_IDENTIFIER`, or `WS_APP_TARGET` while keeping `src/installer/` frozen/read-only (as draft `PLAYBOOK.md §1.3` requires until Phase 5, while scheduling `P0-T06` and `P0-T07` in Phase 0!) **will break both the build (`packaging_windows.cmake` vs `installer.rc` 7z mismatch) and installation (`service.cpp` installs `WindscribeService.exe`, `applicationinfo.cpp` launches `Windscribe.exe`)**.
- **Safe options** (recorded in `DECISIONS.md` `OPEN-001`):
  1. **Defer binary/service/pipe/installer renaming to a single coordinated change** (either Phase 5 or a dedicated human-approved rename task that updates `cmake/integrations/` AND `src/installer/gui/windows/` together), while optionally changing only `WS_SETTINGS_ORG` / `WS_SETTINGS_APP` earlier if desired.
  2. Never rename `windscribesplittunnel.sys` unless an EV certificate + WHQL signing pipeline is procured (or split tunneling driver is dropped/replaced).

---

## 8. Path Validation Matrix (`PLAYBOOK.md` & `ENGINEERING_SPEC.md` vs. Real Repo)

| Path Named in SPEC / PLAYBOOK | Status | Real Repository Path / Correction |
|---|---|---|
| `src/client/common/` | **INVALID** | `src/client/client-common/` |
| `src/client/common/utils/executable_signature/executable_signature_defs.h` | **INVALID** | `src/client/client-common/utils/executable_signature/executable_signature_defs.h` (also wrong in `README.md:77` as `client/common/...`) |
| `src/client/common/types/` | **INVALID** | `src/client/client-common/types/` |
| `src/client/gui/` | **INVALID** | `src/client/frontend/gui/` (plus `src/client/frontend/frontend-common/` and `src/client/frontend/cli/`) |
| `src/client/engine/engine/connectionmanager/testvpntunnel` | **INVALID** | `src/client/engine/engine/testvpntunnel.{h,cpp}` (one directory up) |
| `installer/windows/signing/code_signing.pfx` | **INVALID** | `tools/signing/code_signing.der` (hardware eToken in `cmake/signing.cmake:17`; PFX path in `README.md` is stale) |
| `<install_path>\windscribeservice.log` | **INVALID** | `<install_path>\windscribe_service.log` (`src/helper/windows/main.cpp:16`, with underscore) |
| Command enum in `src/helper/windows/process_command.h` (`AeroCmd`) | **INVALID** | `enum class HelperCommand` in `src/helper/common/helper_commands.h:24-97` |
| `src/helper/windows/dohdata.{h,cpp}` as hardcoded DoH/Windscribe URLs | **MISCHARACTERIZED** | Manages Windows 11 `EnableAutoDoh` registry value only; Windscribe hostnames live in `wsnet`, `hardcodedsettings.h`, `dnschecker.cpp`, `connectivitydiagnostic.cpp` |
| `src/client/engine/engine/proxy/` as Windows SystemProxy writer | **MISCHARACTERIZED** | Read-only upstream proxy auto-detection (`AutoDetectProxy_win`, `ProxyServerController`); no registry write / `InternetSetOptionW` |
| `src/helper/windows/win32service.cpp` for service name | **MISCHARACTERIZED** | Generic base class; service name is passed in `src/helper/windows/helper.cpp:31` via `WS_APP_IDENTIFIER_W L"Service"` from `cmake/integrations/windscribe.cmake:13` |
| `src/helper/windows/firewallfilter.h`, `firewall_incremental.h`, `wfp_utils.h`, `dns_firewall.h`, `ipv6_firewall.h`, `firewallonboot.h`, `fwpm_wrapper.h`, `apps_ids.h`, `executecmd.h`, `utils.h`, `network_validation.h`, `adapters_info.h`, `hostsedit.h`, `ikev2route.h`, `simple_xor_crypt.h`, `version.rc.in`, `CMakeLists.txt`, `tests/` | **VALID** | All exist at exact paths. |
| `src/client/engine/engine/helper/{ihelperbackend,helperbackend_win,helper_win,helper_base}.h`, `installhelper_win.cpp` | **VALID** | All exist at exact paths. |
| `src/client/engine/engine/connectionmanager/{connectionmanager,connectrequest,classifyconnecterror}.h`, `connectors/{iconnection,iconnectionfactory,connectionfactory,connectionplatformpolicy,iconnectionplatformpolicy}.h`, `attemptstrategy/*.h`, `tests/` | **VALID** | All exist at exact paths. |
| `src/client/engine/engine/{customconfigs,locationsmodel,apiresources,bridgeapi,autoupdater,firewall,dns,proxy,vpnshare,networkdetectionmanager,connectivitydiagnostic,connectstatecontroller,engine.h,packetsizecontroller.h,adapterutils_win.h,adaptermetricscontroller_win.h}` | **VALID** | All exist at exact paths. |
| `tools/build_all`, `tools/build_all.bat`, `tools/build_all.py`, `tools/deps/install_wintun.{bat,py}`, `tools/deps/install_openvpn_dco.{bat,py}` | **VALID** | All exist at exact paths. |
| `src/installer/`, `src/installer/gui/windows/`, `src/windscribe-cli/` | **VALID** | All exist; Windows installer lives specifically under `src/installer/gui/windows/`. |
