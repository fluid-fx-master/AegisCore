# AeroShield Agent Progress Log (`docs/agent/PROGRESS.md`)

Discovery & baseline reports for `P0-T01` through `P0-T05` on branch `arena/94db52b8-aegiscore` (branched from `491d16241e98ec2a44a5e059300d3531f495fcd6` of `aeroshield/main`). No production source files under `src/` were modified.

---

## P0-T01

TASK: P0-T01 — Unmodified Windows Dev Build Baseline
STATUS: BLOCKED
FILES READ:
- `docs/ENGINEERING_SPEC.md`
- `docs/PLAYBOOK.md`
- `README.md`
- `CMakeLists.txt`
- `cmake/integrations/windscribe.cmake`
- `cmake/integrations/gui.cmake`
- `cmake/packaging_windows.cmake`
- `cmake/signing.cmake`
- `tools/build_all`
- `tools/build_all.bat`
- `tools/build_all.py`
- `tools/base/arghelper.py`
- `tools/requirements.txt`
- `tools/deps/install_openvpn_dco.bat`
- `tools/deps/install_wintun.bat`
FILES WRITTEN:
- `docs/agent/PROGRESS.md` (this report)
- `docs/agent/REPO_MAP.md` (Section 1.2 build/artifact map)
- `docs/agent/DECISIONS.md` (`OPEN-004`, `SEC-004`, `OPEN-006`)
- `docs/PLAYBOOK.md` (Section 2 and P0-T01 corrections)
REAL SIGNATURES FOUND:
- Exact Windows build commands (from `README.md:83-94`, `tools/deps/install_*.bat`, `tools/build_all.bat`, `tools/build_all.py:97-164`):
  1. `python3 -m pip install -r tools\requirements.txt`
  2. `cd tools\deps && install_openvpn_dco && install_wintun`
  3. `cd .. && build_all --dev-mode` (invokes `python3 tools\build_all.py --dev-mode` → `cmake -S <ROOT_DIR> -B <ROOT_DIR>/build -G Ninja -DCMAKE_BUILD_TYPE=Release -DINTEGRATION_TYPE=gui ... -DDEV_MODE=ON` then `cmake --build <ROOT_DIR>/build --parallel <N>`)
- Expected build directory: `<repo_root>/build` (`tools/build_all.py:147`)
- Expected installer output path: `build-exe/Windscribe_2.26.6_guinea_pig_amd64.exe` (`CMakeLists.txt:414`, `cmake/packaging_windows.cmake:161-186`, `cmake/integrations/windscribe.cmake:9-44`)
- Missing Windows prerequisites on current host:
  - Windows 10/11 OS (current host is `Linux e2b.local 6.1.158+ x86_64 GNU/Linux`)
  - Visual Studio 2022 Community / MSVC toolchain (`cl`, `msbuild`: NOT FOUND)
  - Windows 11 SDK 10.0.22000
  - CMake >= 3.28 (`cmake`: NOT FOUND)
  - Ninja >= 1.10.2 (`ninja`: NOT FOUND)
  - `ws-vcpkg-registry` / `vcpkg` (`VCPKG_ROOT` unset; `vcpkg`: NOT FOUND)
  - Python packages in `tools/requirements.txt` (`colorama` missing; `ModuleNotFoundError`)
  - Prebuilt dependency binaries in `build-libs/` (`install_openvpn_dco`, `install_wintun`)
  - Windows 10 22H2 Hyper-V VM for `INSTALL_VM` and `SMOKE`
COMMANDS RUN:
- Toolchain & environment probe + `./tools/build_all --help` (elapsed: 190 ms; Windows dev build NOT attempted because host is Linux and required Windows toolchain is absent)
EXIT CODES:
- Probe command wrapper: `0`
- `./tools/build_all --help`: `1` (`ModuleNotFoundError: No module named 'colorama'`)
- Windows dev build (`cd tools && build_all --dev-mode`): NOT RUN (missing Windows OS & toolchain)
VERIFY OUTPUT:
```text
=== OS & Arch ===
Linux e2b.local 6.1.158+ #1 SMP PREEMPT_DYNAMIC Mon May 11 18:48:24 UTC 2026 x86_64 GNU/Linux
=== Tools ===
git       : /usr/bin/git
python3   : /usr/bin/python3
cmake     : NOT FOUND
ninja     : NOT FOUND
cl        : NOT FOUND
msbuild   : NOT FOUND
vcpkg     : NOT FOUND
=== Versions ===
git version 2.39.5
Python 3.11.2
/bin/bash: line 15: cmake: command not found
/bin/bash: line 16: ninja: command not found
=== Env ===
VCPKG_ROOT=<unset>
=== build_all --help ===
Traceback (most recent call last):
  File "/home/user/AegisCore/./tools/build_all.py", line 14, in <module>
    import base.pathhelper as pathhelper
  File "/home/user/AegisCore/tools/base/__init__.py", line 8, in <module>
    import colorama
ModuleNotFoundError: No module named 'colorama'
EXIT=1
=== Git info ===
## arena/94db52b8-aegiscore
491d162 docs: import AeroShield spec and playbook
```
ASSUMPTIONS:
- None; build attempt was intentionally skipped rather than worked around on Linux because target platform is Windows x64 (`README.md`, `tools/build_all.py:92-122`).
OPEN QUESTIONS:
- `OPEN-004` (OPEN — plan approved 2026-12-04): Human operator will execute baseline `build_all --dev-mode` + `INSTALL_VM` + `SMOKE` on Windows 10/11 x64 host + Windows 10 22H2 VM and provide output to unblock `P0-T01`.
- `SEC-004` (RESOLVED 2026-12-04): Keep `--dev-mode` through Phase 4; update `cmake/signing.cmake` for OV/EV or Cloud HSM signing in Phase 5.

---

## P0-T02

TASK: P0-T02 — Create `docs/agent/` Structure and `.github/CODEOWNERS`
STATUS: DONE
FILES READ:
- `CMakeLists.txt`
- `src/client/CMakeLists.txt`
- `src/helper/CMakeLists.txt`
- `src/helper/windows/CMakeLists.txt`
- `docs/PLAYBOOK.md`
FILES WRITTEN:
- `.github/CODEOWNERS` (created; 29 lines, all paths verified against real repo)
- `docs/agent/REPO_MAP.md` (created)
- `docs/agent/DECISIONS.md` (created)
- `docs/agent/PROGRESS.md` (created)
- `docs/PLAYBOOK.md` (corrected P0-T02 paths)
REAL SIGNATURES FOUND:
- Verified sensitive paths placed under CODEOWNERS: `/src/helper/windows/`, `/src/helper/common/helper_commands.h`, `/src/client/client-common/utils/executable_signature/`, `/src/client/engine/engine/helper/`, `/src/client/engine/engine/firewall/`, `/src/installer/`, `/src/utils/windows/`, `/CMakeLists.txt`, `/cmake/signing.cmake`, `/cmake/packaging_windows.cmake`, `/cmake/integrations/`, `/docs/ENGINEERING_SPEC.md`, `/docs/PLAYBOOK.md`, `/docs/agent/DECISIONS.md`.
COMMANDS RUN:
- `find src -maxdepth 4 -type d | sort && ls -la .github/`
- `git remote -v`
EXIT CODES:
- Both `0`
VERIFY OUTPUT:
```text
origin	https://github.com/fluid-fx-master/AegisCore.git (fetch)
origin	https://github.com/fluid-fx-master/AegisCore.git (push)
```
(All CODEOWNERS paths exist in the repository; no files outside the 5 allowed paths were touched.)
ASSUMPTIONS:
- Assigned `@fluid-fx-master` as the initial CODEOWNERS handle based on `git remote -v`; flagged in `DECISIONS.md` (`OPEN-005`) for human confirmation.
OPEN QUESTIONS:
- `OPEN-005` (RESOLVED 2026-12-04): `@fluid-fx-master` confirmed in `.github/CODEOWNERS`.

---

## P0-T03

TASK: P0-T03 — Map Windows Helper (`src/helper/windows/` & `src/helper/common/`)
STATUS: DONE
FILES READ:
- `src/helper/common/helper_commands.h`
- `src/helper/windows/CMakeLists.txt`
- `src/helper/windows/helper.h`
- `src/helper/windows/helper.cpp`
- `src/helper/windows/win32service.h`
- `src/helper/windows/win32service.cpp`
- `src/helper/windows/main.cpp`
- `src/helper/windows/process_command.h`
- `src/helper/windows/process_command.cpp` (lines 1–404, 1000–1106)
- `src/helper/windows/fwpm_wrapper.h`
- `src/helper/windows/fwpm_wrapper.cpp`
- `src/helper/windows/firewallfilter.h`
- `src/helper/windows/firewallfilter.cpp`
- `src/helper/windows/firewall_incremental.h`
- `src/helper/windows/firewallonboot.cpp`
- `src/helper/windows/wfp_utils.h`
- `src/helper/windows/wfp_utils.cpp`
- `src/helper/windows/dns_firewall.h`
- `src/helper/windows/dns_firewall.cpp`
- `src/helper/windows/ipv6_firewall.h`
- `src/helper/windows/ipv6_firewall.cpp`
- `src/helper/windows/apps_ids.h`
- `src/helper/windows/executecmd.h`
- `src/helper/windows/utils.h`
- `src/helper/windows/utils.cpp`
- `src/helper/windows/network_validation.h`
- `src/helper/windows/adapters_info.h`
- `src/helper/windows/dohdata.h`
- `src/helper/windows/dohdata.cpp`
- `src/helper/windows/openvpn/openvpncontroller.h`
- `src/helper/windows/wireguard/wireguardcontroller.h`
- `src/helper/windows/tests/CMakeLists.txt`
- `src/client/client-common/utils/executable_signature/executable_signature_defs.h`
FILES WRITTEN:
- `docs/agent/REPO_MAP.md` (Section 2: Windows Helper, Qt linkage, IPC protocol, pipe auth, WFP lifecycle, 7-step add-command checklist)
- `docs/agent/DECISIONS.md` (`CONF-001..005`, `SEC-001`, `SEC-002`, `SEC-003`)
- `docs/PLAYBOOK.md` (corrected P0-T03)
REAL SIGNATURES FOUND:
- `enum class HelperCommand` (`src/helper/common/helper_commands.h:24-97`)
- `inline constexpr std::size_t kMaxHelperFrameSize = 4 * 1024 * 1024;` (`helper_commands.h:22`)
- `template<typename... Args> std::string serializeResult(const Args&... args)` (`helper_commands.h:383`)
- `template<typename... Args> void deserializePars(const std::string &data, Args&... args)` (`helper_commands.h:399`)
- `std::string processCommand(HelperCommand cmdId, const std::string &pars, HANDLE clientPipe);` (`src/helper/windows/process_command.h:105`)
- `bool FwpmWrapper::initialize()` → `FwpmEngineOpen0(NULL, RPC_C_AUTHN_WINNT, NULL, NULL, &engineHandle_)` (`fwpm_wrapper.cpp:21` — NO `FWPM_SESSION_FLAG_DYNAMIC`)
- `void FirewallFilter::on(const wchar_t *connectingIp, const std::vector<std::wstring> &ips, bool bAllowLocalTraffic, bool bIsCustomConfig);` (`firewallfilter.h:28`)
- `bool Utils::addFilterV4(HANDLE engineHandle, std::vector<UINT64> *filterId, FWP_ACTION_TYPE type, UINT8 weight, GUID subLayerKey, wchar_t *subLayerName, PNET_LUID pluid = nullptr, const std::vector<types::IpAddressRange> *range = nullptr, uint16_t localPort = 0, uint16_t remotePort = 0, AppsIds *appsIds = nullptr, bool persistent = true);` (`wfp_utils.h:48-51`)
- `bool Utils::verifyAppProcessPath(HANDLE hPipe);` (`utils.h:36`, `utils.cpp:315-369`)
- `bool Utils::getPipeClientPrimaryToken(HANDLE hPipe, HANDLE *outToken);` (`utils.h:39`, `utils.cpp:260-306`)
- `ExecuteCmdResult OpenVPNController::runOpenvpn(...)` (`openvpn/openvpncontroller.h:33-35`)
- `bool WireGuardController::installService(bool isAmneziaWG);` / `configure(...)` / `deleteService()` / `getStatus(...)` (`wireguard/wireguardcontroller.h:17-26`)
COMMANDS RUN:
- `ls -la src/helper/common/ src/helper/windows/`
- `grep -rn "FWPM_SESSION_FLAG_DYNAMIC\|FwpmEngineOpen0" src/`
EXIT CODES:
- Both `0`
VERIFY OUTPUT:
```text
src/helper/windows/fwpm_wrapper.cpp:21:    DWORD dwFwAPiRetCode = FwpmEngineOpen0(NULL, RPC_C_AUTHN_WINNT, NULL, NULL, &engineHandle_);
src/helper/windows/tests/wfputils.test.cpp:4:// Safety: the engine session is dynamic (FWPM_SESSION_FLAG_DYNAMIC), so BFE deletes everything this
src/helper/windows/tests/wfputils.test.cpp:218:    session.flags = FWPM_SESSION_FLAG_DYNAMIC;
src/helper/windows/tests/wfputils.test.cpp:221:    if (FwpmEngineOpen0(NULL, RPC_C_AUTHN_WINNT, NULL, &session, &engine) != ERROR_SUCCESS) {
src/installer/gui/windows/installer/installer/blocks/service.cpp:94:        const auto result = FwpmEngineOpen0(NULL, RPC_C_AUTHN_WINNT, NULL, NULL, &engineHandle);
```
ASSUMPTIONS:
- None; all findings verified directly from source headers/implementations.
OPEN QUESTIONS:
- `SEC-001` (RESOLVED 2026-12-04): Keep non-dynamic fail-closed WFP session; integrate Xray rules within existing 0..8 weight scale.
- `SEC-002` (RESOLVED 2026-12-04): Keep Windows helper Qt-free; share `VpnProfile`/`ProfileValidator`/`XrayConfigBuilder` as pure C++17 STL + `rapidjson`.
- `SEC-003` (RESOLVED 2026-12-04): Harden `Utils::verifyAppProcessPath` with `QueryFullProcessImageNameW` + `GetFinalPathNameByHandleW` + SID + `SessionId != 0` (RDP/VM compatible), rate-limit, and dev-mode warnings.

---

## P0-T04

TASK: P0-T04 — Map Engine-Side Helper Backend and Connectors
STATUS: DONE
FILES READ:
- `src/client/engine/engine/helper/helper.h`
- `src/client/engine/engine/helper/ihelperbackend.h`
- `src/client/engine/engine/helper/helperbackend_win.h`
- `src/client/engine/engine/helper/helperbackend_win.cpp`
- `src/client/engine/engine/helper/helper_base.h`
- `src/client/engine/engine/helper/helper_win.h`
- `src/client/engine/engine/helper/helper_win.cpp` (lines 1–180)
- `src/client/engine/engine/helper/helper_posix.h`
- `src/client/engine/engine/helper/installhelper_win.cpp`
- `src/client/client-common/types/protocol.h`
- `src/client/client-common/types/enums.h` (lines 54–193)
- `src/client/engine/engine/connectionmanager/connectors/iconnection.h`
- `src/client/engine/engine/connectionmanager/connectors/iconnectionfactory.h`
- `src/client/engine/engine/connectionmanager/connectors/connectionfactory.h`
- `src/client/engine/engine/connectionmanager/connectors/connectionfactory.cpp`
- `src/client/engine/engine/connectionmanager/connectors/iconnectionplatformpolicy.h`
- `src/client/engine/engine/connectionmanager/connectors/connectionplatformpolicy.h`
- `src/client/engine/engine/connectionmanager/connectors/connectionplatformpolicy.cpp`
- `src/client/engine/engine/connectionmanager/connectionmanager.h`
- `src/client/engine/engine/connectionmanager/connectrequest.h`
- `src/client/engine/engine/connectionmanager/classifyconnecterror.h`
- `src/client/engine/engine/connectionmanager/classifyconnecterror.cpp`
- `src/client/engine/engine/connectionmanager/tests/CMakeLists.txt`
FILES WRITTEN:
- `docs/agent/REPO_MAP.md` (Sections 3 & 4: Engine helper backend IPC flow, connector interfaces, 7-step add-connector checklist)
- `docs/PLAYBOOK.md` (corrected P0-T04)
REAL SIGNATURES FOUND:
- `IHelperBackend::sendCmd(int cmdId, const std::string &data)` (`ihelperbackend.h:24`) — generic transport only; typed wrappers live on `Helper_win : public HelperBase` (`helper_win.h:16-108`).
- `HelperBackend_win::exchange(int cmdId, const std::string &data, std::string &answer)` (`helperbackend_win.cpp:104-152`)
- `IConnection`: `prepare(const CurrentConnectionDescr &, const AttemptEnvironment &)` (`iconnection.h:77`), `startConnect()`, `startDisconnect()`, `isDisconnected()`, `teardown()`, `waitForDisconnect()`, signals `prepared()`, `prepareFailed(ConnectError)`, `userInputRequired(UserInputType)`, `connected(const AdapterGatewayInfo &)`, `disconnected()`, `reconnecting()`, `error(ConnectError)`, `statisticsUpdated(quint64, quint64, bool)`, `interfaceUpdated(const QString &)`.
- `IConnectionFactory::createConnection(types::Protocol protocol, QObject *parent, const ConnectRequest &request)` (`iconnectionfactory.h:18`), `ConnectionFactory::finishActiveConnections(Helper *helper)` (`connectionfactory.h:18`).
- `types::Protocol::TYPE { IKEV2 = 0, OPENVPN_UDP = 1, OPENVPN_TCP = 2, STUNNEL = 3, WSTUNNEL = 4, WIREGUARD = 5, UNINITIALIZED = 100000 }` (`src/client/client-common/types/protocol.h:9-17`).
- `ConnectErrorClassification classifyConnectError(ConnectError err, bool isAutomaticMode, bool emitAuthError, bool retryOnAttemptFailure);` and `PrepareErrorRouting classifyPrepareError(ConnectError err, bool isAutomaticMode);` (`classifyconnecterror.h:12, 19`).
COMMANDS RUN:
- `ls -la src/client/engine/engine/helper/ && find src/client/engine/engine/connectionmanager/ -maxdepth 3 | sort`
EXIT CODES:
- `0`
VERIFY OUTPUT:
- Verified all 12 headers named in P0-T04 exist at exact paths; documented end-to-end IPC flow and 7-step add-connector checklist with line references in `docs/agent/REPO_MAP.md` Sections 3 & 4.
ASSUMPTIONS:
- None.
OPEN QUESTIONS:
- None new beyond `DECISIONS.md`.

---

## P0-T05

TASK: P0-T05 — Map Attempt Strategy, Custom Configs, Locations, API Coupling & Installer Renaming
STATUS: DONE (human review gate completed 2026-12-04; all security & architecture decisions recorded in `docs/agent/DECISIONS.md` and `docs/PLAYBOOK.md` v1.2)
FILES READ:
- `src/client/engine/engine/connectionmanager/attemptstrategy/iconnectionattemptstrategy.h`
- `src/client/engine/engine/connectionmanager/attemptstrategy/iconnectionattemptstrategyfactory.h`
- `src/client/engine/engine/connectionmanager/attemptstrategy/connectionattemptstrategyfactory.h`
- `src/client/engine/engine/connectionmanager/attemptstrategy/connectionattemptstrategyfactory.cpp`
- `src/client/engine/engine/connectionmanager/attemptstrategy/customconfigconnectionattemptstrategy.h`
- `src/client/engine/engine/connectionmanager/attemptstrategy/customconfigconnectionattemptstrategy.cpp`
- `src/client/engine/engine/connectionmanager/attemptstrategy/autoconnectionattemptstrategy.h`
- `src/client/engine/engine/connectionmanager/attemptstrategy/manualconnectionattemptstrategy.h`
- `src/client/engine/engine/connectionmanager/attemptstrategy/emergencyconnectionattemptstrategy.h`
- `src/client/engine/engine/customconfigs/customconfigs.h`
- `src/client/engine/engine/customconfigs/customconfigs.cpp`
- `src/client/engine/engine/customconfigs/icustomconfig.h`
- `src/client/engine/engine/customconfigs/ovpncustomconfig.h`
- `src/client/engine/engine/customconfigs/wireguardcustomconfig.h`
- `src/client/engine/engine/locationsmodel/enginelocationsmodel.h`
- `src/client/engine/engine/locationsmodel/baselocationinfo.h`
- `src/client/engine/engine/locationsmodel/apilocationsmodel.h`
- `src/client/engine/engine/locationsmodel/customconfiglocationsmodel.h`
- `src/client/engine/engine/locationsmodel/customconfiglocationinfo.h`
- `src/client/engine/engine/locationsmodel/mutablelocationinfo.h`
- `src/client/engine/engine/apiresources/apiutils.h`
- `src/client/engine/engine/apiresources/myipmanager.h`
- `src/client/engine/engine/bridgeapi/bridgeapimanager.h`
- `src/client/engine/engine/engine.h`
- `src/client/engine/engine/engine.cpp` (lines 1235–1274, 2880–2964)
- `src/client/engine/engine/testvpntunnel.cpp`
- `src/client/engine/engine/proxy/autodetectproxy_win.cpp`
- `src/client/engine/engine/proxy/proxyservercontroller.h`
- `src/client/engine/engine/firewall/firewallcontroller_win.h`
- `src/client/client-common/ws_branding.h`
- `src/client/client-common/types/firewallsettings.h`
- `src/client/client-common/utils/hardcodedsettings.h`
- `cmake/fetch_wsnet.cmake`
- `src/installer/gui/windows/utils/applicationinfo.cpp`
- `src/installer/gui/windows/installer/installer/blocks/service.cpp`
- `src/utils/windows/install_helper/install_service_command.cpp`
FILES WRITTEN:
- `docs/agent/REPO_MAP.md` (Sections 5, 6, 7, 8)
- `docs/agent/DECISIONS.md` (`CONF-006`, `SEC-001..SEC-005` & `OPEN-001..OPEN-006` resolved/updated 2026-12-04)
- `docs/PLAYBOOK.md` (v1.2 — `P0-T01..P3-T15` validated against repo & resolved `DECISIONS.md`)
REAL SIGNATURES FOUND:
- `IConnectionAttemptStrategyFactory::createStrategy(QSharedPointer<locationsmodel::BaseLocationInfo> bli, const types::ConnectionSettings &, const api_responses::PortMap &, const types::ProxySettings &, const QString &preferredNodeHostname, bool isFirewallAlwaysOnPlusEnabled, bool hasUsableCachedWgConfig, bool isLockdownMode)` (`iconnectionattemptstrategyfactory.h:20-26`)
- `CustomConfigConnectionAttemptStrategy` (`customconfigconnectionattemptstrategy.{h,cpp}`): builds `CurrentConnectionDescr` with `CONNECTION_NODE_CUSTOM_CONFIG`, delegates `resolveHostnames()` to `CustomConfigLocationInfo`, `isFailed()` always `false`, `usesConnectTimeout() = false`, `surfacesTunnelTestFailure() = true`.
- `customconfigs::CustomConfigs::getConfigs()` → `QVector<QSharedPointer<const ICustomConfig>>` (`customconfigs.h:19`) → `LocationsModel::setCustomConfigLocations(...)` (`enginelocationsmodel.h:21`) → `Engine::doConnect(bool bEmitAuthError)` (`engine.cpp:2885-2965`) → `ConnectionManager::clickConnect(const ConnectRequest &req)`.
- `ApplicationInfo::{name, appExeName, serviceName, defaultInstallPath, guid, installerRegistryKey}()` (`src/installer/gui/windows/utils/applicationinfo.cpp`) — hardcodes `Windscribe` / `Windscribe.exe` / `WindscribeService`.
COMMANDS RUN:
- `grep -rl "apiresources\|bridgeapi" src/client/engine/ src/client/gui/` (reproduced draft PLAYBOOK failure on nonexistent `src/client/gui/`)
- `grep -rl 'apiresources\|bridgeapi' src/client/ | wc -l` → `10`
- `grep -rl 'api_responses/' src/client/ | wc -l` → `35`
- `grep -rl 'wsnet\|WSNet' src/client/ | wc -l` → `68`
- `grep -rl 'wsnet\|WSNet' src/helper/ | wc -l` → `7`
- `grep -rn "WSNet::instance()->" src/` breakdown
- Exhaustive path validation script for all paths in `PLAYBOOK.md` & `ENGINEERING_SPEC.md`
- `grep -rn "Windscribe\|windscribe" src/installer/gui/windows/ --exclude-dir=translations --exclude-dir=additional_files`
EXIT CODES:
- Draft PLAYBOOK grep (with invalid `src/client/gui/`): `2` (`grep: src/client/gui/: No such file or directory`)
- All corrected repo inspection greps: `0`
VERIFY OUTPUT:
```text
apiresources|bridgeapi files: 10
api_responses files: 35
wsnet files in src/client: 68
wsnet files in src/helper: 7
WSNet::instance()-> breakdown:
  59 apiResourcersManager
  18 dnsResolver
  15 serverAPI
  12 httpNetworkManager
   9 decoyTraffic
   6 advancedParameters
   6 bridgeAPI
   4 emergencyConnect
   4 pingManager
   1 setLanguage
   1 setConnectivityState
   1 currentPersistentSettings
   1 setIsConnectedToVpnState
   1 tunnelTest
```
ASSUMPTIONS:
- None. All findings are empirical and documented in `docs/agent/REPO_MAP.md` and `docs/agent/DECISIONS.md`.
OPEN QUESTIONS:
- **Human review gate (`P0-T05`) completed on 2026-12-04**:
  1. `OPEN-002` (RESOLVED): Phase 1 API coupling table (`REPO_MAP.md §6.2`) approved; strip all Windscribe cloud calls behind `IBackendProvider`, retain `wsnet` strictly for local utilities in Phases 1–3.
  2. `SEC-001`..`SEC-005` (ALL RESOLVED): Fail-closed non-dynamic WFP + 0..8 weights; Qt-free helper with C++17 STL + `rapidjson`; RDP-compatible hardened pipe auth; `--dev-mode` through Phase 4 + modern signing in Phase 5; hide kernel split tunneling in v1 and drop Windscribe driver packaging in Phase 5.
  3. `OPEN-001`, `OPEN-003`, `OPEN-005`, `OPEN-006` (ALL RESOLVED): Full rename deferred to coordinated Phase 5 PR; Qt signals/slots for `IBackendProvider`; `@fluid-fx-master` confirmed in CODEOWNERS; Windows 10 2004/22H2 (Build 19041+) minimum OS floor.
  4. Only remaining open item: **`OPEN-004`** (execute `P0-T01` baseline build on Windows host + Windows 10 22H2 VM).
