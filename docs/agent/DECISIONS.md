# AeroShield Decisions & Security Blockers (`docs/agent/DECISIONS.md`)

Tracks confirmed repository facts/decisions, security architecture decisions, and open operational items discovered during `P0-T01..P0-T05`. All 5 security blockers (`SEC-001`..`SEC-005`) and 5 architectural/process questions (`OPEN-001`..`OPEN-003`, `OPEN-005`, `OPEN-006`) were reviewed and approved by the human reviewer on **2026-12-04**. Only `OPEN-004` remains pending execution on a Windows build host + VM.

---

## Confirmed Decisions (Verified Against Repository)

### CONF-001 — Single Service, Single Pipe, Single WFP Engine
- **Status**: CONFIRMED
- **Evidence**: `src/helper/windows/helper.cpp`, `fwpm_wrapper.cpp`, `firewallfilter.cpp`, `src/client/engine/engine/helper/helperbackend_win.cpp`.
- **Decision**: Retain the existing single SYSTEM service (`${WS_APP_IDENTIFIER}Service`), single named pipe (`\\.\pipe\<WS_APP_IDENTIFIER>Service`), single `FwpmWrapper` engine handle, and existing `FirewallFilter` / `Ipv6Firewall` / `DnsFirewall` sublayers. No second service, pipe, firewall engine, or kill switch will be created.

### CONF-002 — Helper IPC Protocol Uses `HelperCommand` + Boost.Serialization
- **Status**: CONFIRMED
- **Evidence**: `src/helper/common/helper_commands.h:24-97, 383-409`, `src/client/engine/engine/helper/helper_base.h:29-63`, `src/helper/windows/helper.cpp:193-235`.
- **Decision**: New helper commands will extend `enum class HelperCommand` in `src/helper/common/helper_commands.h` and use the existing Boost.Serialization binary archive (`serializeResult` / `deserializePars` / `HelperBase::sendCommand` / `deserializeAnswer`) and typed methods on `Helper_win` (not `IHelperBackend`, which stays a generic `sendCmd(int, const std::string&)` transport).

### CONF-003 — Windows Helper Is Native Non-Qt (`/MT`)
- **Status**: CONFIRMED
- **Evidence**: `src/helper/windows/CMakeLists.txt:72-114` (*"a native, statically-linked (/MT) SYSTEM service with no Qt"*).
- **Decision**: Do **not** link Qt into `src/helper/windows/`. All code compiled into the helper must remain native C++17 STL / Win32 / Boost.Serialization / spdlog / RapidJSON.

### CONF-004 — Real Source Paths Supersede Draft SPEC/PLAYBOOK Paths
- **Status**: CONFIRMED
- **Evidence**: Repository directory scan (see `docs/agent/REPO_MAP.md §8`).
- **Decision**: Use actual paths: `src/client/client-common/` (not `src/client/common/`), `src/client/frontend/{gui,cli,frontend-common}/` (not `src/client/gui/`), `src/client/engine/engine/testvpntunnel.{h,cpp}`, `src/helper/common/helper_commands.h`, `src/installer/gui/windows/`, and `<install_dir>\windscribe_service.log`.

### CONF-005 — `dohdata.{h,cpp}` Is Windows 11 Auto-DoH Registry Toggle Only
- **Status**: CONFIRMED
- **Evidence**: `src/helper/windows/dohdata.{h,cpp}`.
- **Decision**: Keep `dohdata.{h,cpp}` untouched for Phase 1 domain-stripping; it contains no Windscribe hostnames or DoH server lists. Domain-stripping must instead target `wsnet` cloud-API calls, `hardcodedsettings.h`, `dnschecker.cpp`, `connectivitydiagnostic.cpp`, and GUI links.

### CONF-006 — `src/client/engine/engine/proxy/` Does Not Write Windows System Proxy
- **Status**: CONFIRMED
- **Evidence**: `src/client/engine/engine/proxy/autodetectproxy_win.cpp`, `proxyservercontroller.h`.
- **Decision**: Existing `engine/proxy/` only auto-detects upstream OS proxies. Phase 3 SystemProxy transport (`P3-T13`) will require a dedicated SystemProxy registry snapshot/writer component rather than wrapping an existing writer.

---

## Security Decisions (Resolved by Human Review — 2026-12-04)

### SEC-001 — WFP Crash Behavior & Weight Interaction (`FWPM_SESSION_FLAG_DYNAMIC` Contradiction)
- **Status**: **RESOLVED (APPROVED — 2026-12-04)**
- **Evidence**:
  - `src/helper/windows/fwpm_wrapper.cpp:21`: `FwpmEngineOpen0(NULL, RPC_C_AUTHN_WINNT, NULL, NULL, &engineHandle_)` — **does NOT pass `FWPM_SESSION_FLAG_DYNAMIC`**.
  - `src/helper/windows/firewallfilter.cpp:72-77, 350-564`: `FirewallFilter` sublayer is `FWPM_SUBLAYER_FLAG_PERSISTENT` with weights **0..8** (block-all = 0, tunnel permit = 1, server/connecting/split permits = 2, LAN = 4, DHCP & reserved DNS block = 5, LAN-into-tunnel block = 6, localhost/NDP = 8).
  - `src/helper/windows/dns_firewall.cpp:57-64, 109-111`: `DnsFirewall` sublayer has `flags = 0`, block port-53 filters weight **6**, `persistent = false` (still non-dynamic session → persists across helper crash until reboot or explicit delete).
  - `src/helper/windows/helper.cpp:64-67`: On service restart, if `FirewallOnBoot` is OFF, `Helper::onInit()` calls `FirewallFilter::instance().off()`.
- **Decision**:
  1. **Keep the existing non-dynamic WFP session** so the firewall remains **fail-closed** if the helper crashes (satisfying `SPEC §12.2` zero-leak crash test; supersedes the erroneous `FWPM_SESSION_FLAG_DYNAMIC` claim in `SPEC §4.4`/`§7.1` and draft `PLAYBOOK P3-T14`).
  2. **Design Xray WFP rules inside the existing 0..8 weight hierarchy** (aligned with `vpnAppsIds_` and existing tunnel/server permits) without weakening LAN block (weight 4), reserved `10.255.255.0/24` off-tunnel block (weight 5), or LAN-into-tunnel block (weight 6).
  3. Explicitly review and document automatic SCM service-restart behavior (`Helper::onInit()` vs. `FirewallOnBoot`) when refining Phase 3 (`P3-T08`/`P3-T14`).

### SEC-002 — Trust-Boundary Validation Sharing Without Linking Qt Into SYSTEM Helper
- **Status**: **RESOLVED (APPROVED — 2026-12-04)**
- **Evidence**:
  - `src/helper/windows/CMakeLists.txt:75-76`: Helper is native `/MT` with **no Qt**.
  - `tools/vcpkg/vcpkg.json:37`: **`rapidjson`** is already present in the vcpkg manifest (zero new external dependencies).
- **Decision**:
  1. Keep `src/helper/windows/` strictly **Qt-free** (`/MT` native C++17).
  2. Author core `VpnProfile`, `ProfileValidator`, and `XrayConfigBuilder` in **pure C++17 STL** using **`rapidjson`** for structured JSON generation (satisfying Playbook Rule 6: no manual string concatenation for JSON) in a shared Qt-free module compiled into both `engine` and `helper/windows`, with thin Qt adapters in `engine` only.

### SEC-003 — Named-Pipe Caller Authentication: Existing Implementation vs. `SPEC §6`
- **Status**: **RESOLVED (APPROVED — 2026-12-04)**
- **Evidence**:
  - `src/helper/windows/helper.cpp:155-169, 180-184`: Pipe DACL is `D:(D;OICI;GA;;;AN)(A;OICI;GRGWGX;;;IU)` + `PIPE_REJECT_REMOTE_CLIENTS` + max 1 instance. In non-`WINDSCRIBE_DEV_MODE`, calls `Utils::verifyAppProcessPath(hPipe)`.
  - `src/helper/windows/utils.cpp:315-369`: Checks `GetNamedPipeClientProcessId`, rejects `Session 0`, checks `GetModuleFileNameEx == <exe_dir>\<WS_PRODUCT_NAME>.exe`, and under `USE_SIGNATURE_CHECK` verifies Authenticode via `ExecutableSignature::verify()`.
- **Decision**:
  1. Harden `Utils::verifyAppProcessPath` in Phase 3 (`P3-T07`) using `PROCESS_QUERY_LIMITED_INFORMATION` + `QueryFullProcessImageNameW` + `GetFinalPathNameByHandleW` canonicalization + caller token user SID verification on an interactive session (`SessionId != 0`) + Authenticode verification in non-dev builds + per-PID rate limiting.
  2. **Do NOT enforce strict `SessionId == WTSGetActiveConsoleSessionId()`**, so RDP and Hyper-V Enhanced Session users (including test VMs) continue to work safely.
  3. In `WINDSCRIBE_DEV_MODE`, run the checks and emit warning logs rather than silently skipping them.

### SEC-004 — Code Signing Pipeline & Runtime `USE_SIGNATURE_CHECK` Mismatch
- **Status**: **RESOLVED (APPROVED — 2026-12-04)**
- **Evidence**:
  - `cmake/signing.cmake:14-38`: Windows signing currently expects `tools/signing/code_signing.der` (line 17) + hardware eToken CSP (`eToken Base Cryptographic Provider`, line 21) + env vars `WINDOWS_SIGNING_TOKEN_PASSWORD` & `CONTAINER_NAME` (lines 32–38) + `WINDOWS_CERT_SUBJECT_NAME="Windscribe Limited"` (line 19).
  - `CMakeLists.txt:84-86, 298-302`: Non-dev builds enable `USE_SIGNATURE_CHECK`.
- **Decision**:
  1. Through Phase 4 (until an AeroShield code-signing certificate is procured), all internal and VM builds remain `--dev-mode` only and are **never distributed publicly**.
  2. In Phase 5, update `cmake/signing.cmake` and `executable_signature_defs.h` to support AeroShield's OV/EV PFX or Cloud HSM / Trusted Signing pipeline.

### SEC-005 — Signed Kernel Split-Tunnel Driver (`windscribesplittunnel.sys`)
- **Status**: **RESOLVED (APPROVED — 2026-12-04)**
- **Evidence**:
  - `cmake/integrations/gui.cmake:60-62` and `src/installer/gui/windows/installer/installer/blocks/install_splittunnel.cpp:26-44` bundle and install Windscribe's WHQL-signed `windscribesplittunnel.sys` / `.cat` / `.inf` as service `WindscribeSplitTunnel`.
- **Decision**:
  1. Leave `windscribesplittunnel.sys` untouched during Phases 0–4; disable/hide kernel App-based Split Tunneling for AeroShield v1 in UI and documentation.
  2. In Phase 5, remove packaging/installation of Windscribe's split-tunnel driver from AeroShield v1 releases (re-evaluate EV+WHQL signing for a future v2 release).

---

## Architectural & Process Decisions

### OPEN-001 — Safe Timing & Scope for Product/Service/Installer Renaming (`P0-T06` / `P0-T07`)
- **Status**: **RESOLVED (APPROVED — 2026-12-04)**
- **Evidence**: `cmake/integrations/windscribe.cmake`, `cmake/packaging_windows.cmake:101-135`, `src/installer/gui/windows/utils/applicationinfo.cpp`, `src/installer/gui/windows/installer/installer/blocks/service.cpp:43,59`, `installer/installer.rc:3`, `bootstrap/installer.rc:3`.
- **Decision**: **Defer full product/binary/service/pipe/installer renaming to a single coordinated, human-reviewed PR in Phase 5** (keeping `src/installer/` read-only during Phases 0–3 so packaging and installation stay green). Draft `P0-T06` and `P0-T07` will be superseded/deferred accordingly when updating `docs/PLAYBOOK.md`.

### OPEN-002 — Phase 1 `wsnet` Boundary: Cloud API Removal vs. Utility Retention
- **Status**: **RESOLVED (APPROVED — 2026-12-04)**
- **Evidence**: `docs/agent/REPO_MAP.md §6` (`wsnet` used in 68 `src/client/` files + 7 `src/helper/` files; `engine.cpp` has 127 matching lines / 136 token hits).
- **Decision**: In Phases 1–3, eliminate/disable **all Windscribe cloud-API calls** (`apiResourcersManager`, `serverAPI`, `bridgeAPI`, `emergencyConnect`, `tunnelTest`, `decoyTraffic`) behind `IBackendProvider`, while retaining `wsnet::wsnet` strictly for local network utilities (`dnsResolver`, `httpNetworkManager`, `pingManager`). Full `wsnet` removal (direct `c-ares`/`curl` replacement) is deferred to Phase 4/5 if needed.

### OPEN-003 — `IBackendProvider` Async Pattern (`QFuture` vs. Signals/Slots)
- **Status**: **RESOLVED (APPROVED — 2026-12-04)**
- **Evidence**: `cmake/integrations/gui.cmake:13` does not link `Qt6::Concurrent`; `QFuture` is unused on Windows across `src/client/engine/`.
- **Decision**: Use **Qt signals/slots** (or lightweight `std::function` callbacks matching existing engine conventions) for `IBackendProvider` async methods — do **not** add `Qt6::Concurrent` or use `QFuture<T>` (supersedes draft `SPEC §9.1`).

### OPEN-004 — Baseline Windows Build Host & VM Provisioning (`P0-T01` Blocker)
- **Status**: **OPEN (PLAN APPROVED — EXECUTION PENDING ON WINDOWS HOST)**
- **Evidence**: Current agent sandbox is `Linux 6.1.158+ x86_64 GNU/Linux` with no Windows OS, Visual Studio 2022, Windows 11 SDK 10.0.22000, CMake, Ninja, `VCPKG_ROOT`, Python build deps (`colorama`), or Windows 10 22H2 Hyper-V VM.
- **Decision / Action Plan (2026-12-04)**: Human operator will run `P0-T01` manually on a Windows 10/11 x64 build machine + Windows 10 22H2 VM (`install_openvpn_dco`, `install_wintun`, `build_all --dev-mode`, `INSTALL_VM`, `SMOKE`) and share the build log/output to update `docs/agent/PROGRESS.md` and unblock `P0-T01` (optional GitHub Actions Windows CI may be added later).

### OPEN-005 — `.github/CODEOWNERS` Reviewer Handles
- **Status**: **RESOLVED (APPROVED — 2026-12-04)**
- **Evidence**: `.github/CODEOWNERS` uses `@fluid-fx-master`.
- **Decision**: `@fluid-fx-master` confirmed as reviewer handle for all sensitive paths in `.github/CODEOWNERS`.

### OPEN-006 — Windows Minimum Supported OS Version Discrepancy
- **Status**: **RESOLVED (APPROVED — 2026-12-04)**
- **Evidence**: `CMakeLists.txt:59-64` (line 63) pins `NTDDI_VERSION=0x0A000008` (Windows 10 2004 / Build 19041), while `README.md:23` and `ENGINEERING_SPEC.md §1.1` cite minimum Build 17763.
- **Decision**: Align AeroShield's minimum officially supported Windows version to **Windows 10 2004 / 22H2 (Build 19041 / 19045)** matching `CMakeLists.txt:63` and the Windows 10 22H2 test VM (Build 17763 / 1809 support is not required).
