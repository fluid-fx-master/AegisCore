PLAYBOOK.md — AeroShield (Windscribe Fork + Xray Engine)
راهنمای اجرا برای AI Coding Agent — فازهای ۰ تا ۳

نسخه: 1.2 — ۴ دسامبر ۲۰۲۶ (همه‌ی تسک‌های P0-T01 تا P3-T15 با مخزن واقعی، REPO_MAP.md و تصمیم‌های مصوب انسانی در DECISIONS.md اعتبارسنجی و اصلاح شدند)
سند مرجع: ENGINEERING_SPEC v3 (از این پس «SPEC») + docs/agent/REPO_MAP.md + docs/agent/DECISIONS.md
مبنای fork: Windscribe/Desktop-App تگ v2.26.6 (commit پایه: 491d162)
مخاطب: agent کدنویس + مهندس ناظر انسانی

> وضعیت اعتبارسنجی: کل تسک‌های **P0-T01 تا P3-T15** بر اساس کد واقعی مخزن (`docs/agent/REPO_MAP.md`) و تصمیم‌های انسانی مصوب در `docs/agent/DECISIONS.md` (`SEC-001..SEC-005`, `OPEN-001..OPEN-006`) بازبینی و اصلاح شده‌اند. پیش‌نیاز اجرای کدنویسی از `P0-T09` به بعد، سبز شدن `P0-T01` روی میزبان Windows + VM (`OPEN-004`) است.

0. خلاصه

این سند می‌گوید SPEC را با چه ترتیبی، با چه دستوری و با چه معیار قبولی پیاده کنید. ۴۵ task اتمی در ۴ فاز (شامل ۴۲ task فعال و ۳ task موکول‌شده به فاز ۵: `P0-T06..T08`)، هر کدام با فایل‌های مجاز برای خواندن و نوشتن، دستور تأیید و تعریف «انجام شد». هیچ task بدون تأیید سبز بسته نمی‌شود. هر task یک commit است. taskهایی که به WFP، سرویس SYSTEM یا DPAPI دست می‌زنند قبل از merge بازبینی انسانی می‌خواهند.

نکته‌ی مهم: نام فایل‌ها، کلاس‌ها، امضاهای واقعی و enumهای مخزن در `docs/agent/REPO_MAP.md` استخراج شده‌اند؛ با این حال agent پیش از نوشتن کد در هر task همچنان موظف است header واقعی هر فایل فهرست «بخوان» را باز کند و امضای دقیق را تأیید نماید.

1. قوانین کار (برای agent، بدون استثنا)

1.1 قوانین سخت
1. هیچ API را بدون خواندن header واقعی صدا نزن. قبل از استفاده از هر کلاس یا تابع موجود در مخزن، فایل .h آن را بخوان و امضای دقیق را در گزارش task نقل کن.
2. هر task = یک commit. پیام commit: `[P<فاز>-T<شماره>] <خلاصه>`. مثلاً `[P2-T03] Add VlessUriParser with tests`.
3. قبل از اعلام «انجام شد» دستور تأیید را اجرا کن و خروجی واقعی آن را (نه خلاصه‌اش) در گزارش بیاور.
4. فایل‌های ممنوع (بخش ۱.۳) را تغییر نده. اگر فکر می‌کنی باید تغییر کنند، متوقف شو و بپرس.
5. kill-switch، سرویس یا pipe دوم نساز. همه‌ی الزامات امنیتی داخل `src/helper/windows/` و `src/client/engine/engine/` موجود پیاده می‌شوند.
6. هیچ رشته‌ای از پروفایل کاربر با string concatenation وارد JSON یا command line نمی‌شود. در helper و هسته‌ی مشترک Qt-free (`SEC-002`) فقط `rapidjson::Document` / `rapidjson::Writer` (و در بخش‌های Qt کلاینت در صورت نیاز `QJsonDocument` / `QJsonObject`) به همراه آرگومان‌های جداگانه مجاز است.
7. هیچ secret روی دیسک. UUID، password، publicKey فقط در حافظه یا داخل `profiles.dat` رمزشده.
8. حداکثر ۳ تلاش برای رفع خطای build در یک task. پس از سومین شکست، متوقف شو، خطای کامل را گزارش کن و بپرس.
9. تغییر در `CMakeLists.txt` فقط برای افزودن فایل جدید (یا لینک کتابخانه‌های موجود در `vcpkg.json` مانند `rapidjson` مطابق `SEC-002`). هیچ flag یا dependency جدید بدون تأیید.
10. کد macOS و Linux را دست نزن، حتی اگر warning بدهد. اگر تغییری در کد مشترک، build آن‌ها را می‌شکند، با `#ifdef Q_OS_WIN` محافظت کن.

1.2 قوانین context
• برای هر task فقط فایل‌های ستون «بخوان» را باز کن، به‌علاوه‌ی هر header که مستقیماً از آن‌ها include شده و نیاز داری.
• کل مخزن را grep نکن مگر task صراحتاً بگوید.
• اگر فایلی که باید بخوانی بیش از ۱۵۰۰ خط است، اول فقط declarationها (.h) را بخوان، بعد فقط توابع مرتبط را از .cpp.
• در ابتدای هر task این ۵ فایل همیشه در context باشند: `docs/PLAYBOOK.md` (همین سند، فقط task فعلی)، `docs/ENGINEERING_SPEC.md` بخش مرتبط، `docs/agent/REPO_MAP.md`، `docs/agent/DECISIONS.md`، `docs/agent/PROGRESS.md`.

1.3 فایل‌های ممنوع (read-only تا پایان فاز ۳ — مسیرهای واقعی اصلاح‌شده در P0)
مسیر	دلیل
src/helper/windows/fwpm_wrapper.{h,cpp}	هسته‌ی WFP؛ تغییر = ریسک نشت (نکته: session فعلی بدون FWPM_SESSION_FLAG_DYNAMIC است؛ ببینید DECISIONS.md SEC-001)
src/helper/windows/ipv6_firewall.{h,cpp}	تغییر لازم نیست؛ block کامل می‌ماند
src/helper/windows/firewallonboot.{h,cpp}	فقط پیش‌فرض خاموش می‌شود (در تنظیمات، نه کد)
src/helper/windows/win32service.{h,cpp}	کلاس پایه‌ی سرویس؛ نام سرویس اینجا نیست (در helper.cpp از WS_APP_IDENTIFIER_W می‌آید)
src/helper/windows/openvpn/, wireguard/, split_tunneling/	بدون تغییر
src/client/client-common/utils/executable_signature/	امضای کد؛ تا فاز ۵ read-only می‌ماند (`SEC-004`, `P0-T08` موکول به فاز ۵؛ مسیر قبلی `src/client/common/...` نامعتبر بود)
src/installer/	تا PR هماهنگ rename در فاز ۵ (`OPEN-001` — فایل‌های `src/installer/gui/windows/` نام `Windscribe` را hardcode دارند)
هر چیزی زیر src/client/frontend/gui/ خارج از taskهای UI فاز ۱ و ۲ (`P1-T03`, `P1-T06`, `P1-T07`, `P2-T10`, `P2-T11`)	جلوگیری از پراکندگی (مسیر قبلی `src/client/gui/` نامعتبر بود؛ مسیر واقعی `src/client/frontend/{gui,cli,frontend-common}/` است)

1.4 گزارش پایان هر task (قالب اجباری)
TASK: P<x>-T<yy> <عنوان>
STATUS: DONE | BLOCKED | NEEDS_HUMAN
FILES READ: <لیست>
FILES WRITTEN: <لیست با تعداد خطوط اضافه/حذف>
REAL SIGNATURES USED: <هر تابع موجود مخزن که صدا زدی، با امضای دقیق از header>
VERIFY COMMAND: <دستور>
VERIFY OUTPUT (last 20 lines): <خروجی خام>
ASSUMPTIONS: <هر فرضی که کردی>
OPEN QUESTIONS: <اگر هست>
این گزارش به انتهای docs/agent/PROGRESS.md اضافه می‌شود.

2. محیط و دستورات پایه (اعتبارسنجی‌شده در P0-T01..T05)

2.1 نصب (یک‌بار، توسط انسان روی ماشین Windows 10/11 x64 یا ARM64)
# پیش‌نیاز: Windows 10/11, VS2022 Community (C++ workload), Python 3 (حداقل 3.6.8؛ توصیه 3.11), CMake 3.28+, Ninja 1.10.2+, Windows 11 SDK 10.0.22000, Git
git clone https://github.com/Windscribe/ws-vcpkg-registry.git C:\dev\ws-vcpkg-registry
C:\dev\ws-vcpkg-registry\install-vcpkg\vcpkg_install.bat C:\dev\vcpkg
setx VCPKG_ROOT C:\dev\vcpkg

git clone https://github.com/fluid-fx-master/AegisCore.git C:\dev\aeroshield
cd C:\dev\aeroshield
git checkout aeroshield/main
python3 -m pip install -r tools\requirements.txt

cd tools\deps
install_openvpn_dco
install_wintun
cd ..
build_all --dev-mode
نکات واقعی از tools/build_all.bat و tools/build_all.py:
• روی ویندوز `build_all` فایل `tools\build_all.bat` را اجرا می‌کند که `python3 tools\build_all.py` را صدا می‌زند و از generator نینجا (`-G Ninja`) استفاده می‌کند.
• پوشه‌ی build: `<repo_root>\build\` (دائماً در `build_all.py:147` تنظیم می‌شود).
• خروجی نصب‌کننده: `build-exe\Windscribe_2.26.6_guinea_pig_amd64.exe` (مطابق `cmake/integrations/windscribe.cmake` و `cmake/packaging_windows.cmake`).
• ساخت با تست‌ها: `build_all --build-app --build-tests --dev-mode` (طبق `tools/base/arghelper.py:62` فلگ `--build-tests` فقط همراه با `BUILD_APP=ON` اثر دارد).
• زمان build اول: تخمین ۴۵ تا ۹۰ دقیقه روی Xeon E5-2670 v3 (بخش عمده vcpkg + FetchContent برای `wsnet` تگ `1.5.43`).

2.2 دستورات استاندارد تأیید
نام	دستور	معنی موفقیت
BUILD	cd tools && build_all --dev-mode (روی Windows CMD)	exit code 0 و نصب‌کننده جدید در build-exe\Windscribe_2.26.6_guinea_pig_amd64.exe
BUILD_FAST	cmake --build build --parallel (در ریشه‌ی مخزن، پس از اولین configure توسط build_all)	exit code 0
TEST_ENGINE	اجرای باینری‌های تست در build\ پس از build با --build-tests: connectionattemptstrategy.test, connectionmanager.test, emergencyconnectionattemptstrategy.test, ikev2connection.test, openvpnconnection.test, wireguardconnection.test (یا ctest --test-dir build)	همه‌ی تست‌ها PASS
TEST_HELPER	اجرای باینری‌های تست در build\: networkvalidation.test, ovpnmsgparse.test, wireguardconfigwriter.test, firewallincremental.test و (با دسترسی Administrator) phantomwireguarddevices.test, wfputils.test (بدون elevation با کد ۷۷ skip می‌شوند)	PASS
TEST_NEW	ctest --test-dir build -R AeroShield (تست‌های جدید ما با prefix AeroShield)	PASS
INSTALL_VM	نصب build-exe\*.exe روی VM Windows 10 22H2 و اجرای سناریو	طبق task
SMOKE	اجرای اپ روی VM، بدون crash تا ۶۰ ثانیه، لاگ بدون FATAL	طبق task

2.3 لاگ‌ها (مسیرهای واقعی تأییدشده در کد)
• کلاینت: C:\Users\<user>\AppData\Local\Windscribe\Windscribe2\ (`src/helper/windows/utils.cpp:256`: `%LOCALAPPDATA%\<WS_SETTINGS_ORG>\<WS_SETTINGS_APP>`)
• سرویس: <install_path>\windscribe_service.log (`src/helper/windows/main.cpp:16`: `<WS_PRODUCT_NAME_LOWER>_service.log` — با زیرخط، نه `windscribeservice.log`)
• نصب‌کننده: C:\ProgramData\Windscribe\installer.log (و `uninstaller.log`)

3. قالب task

هر task در بخش ۴ به این شکل است:

فیلد	توضیح
هدف	یک جمله
بخوان	فایل‌های مجاز برای خواندن (الزامی: همه را قبل از نوشتن بخوان)
بنویس	فایل‌های مجاز برای ایجاد/تغییر
گام‌ها	ترتیب دقیق
تأیید	دستور از ۲.۲ + شرط اضافه
انجام شد یعنی	معیار باینری
بازبینی انسانی	بله / خیر
وابسته به	taskهای قبلی

4. فهرست taskها

فاز ۰ — Fork، build سبز، نقشه‌برداری (هفته ۱ تا ۲)

P0-T01 — Build سبز نسخه‌ی دست‌نخورده [VERIFIED SPEC — اجرا نیازمند میزبان Windows + VM]
• هدف: اثبات اینکه محیط build ویندوز و VM سالم هستند، قبل از هر تغییر در کد.
• بخوان: README.md, tools/build_all, tools/build_all.bat, tools/build_all.py, tools/base/arghelper.py, CMakeLists.txt, cmake/packaging_windows.cmake
• بنویس: هیچ (نتیجه در docs/agent/PROGRESS.md ثبت می‌شود)
• گام‌ها: روی ماشین Windows 10/11 x64 (یا ARM64) با VS2022، Windows 11 SDK 10.0.22000، CMake ≥ 3.28، Ninja ≥ 1.10.2، Python 3 (`tools\requirements.txt`) و `VCPKG_ROOT` (از `ws-vcpkg-registry`)، مراحل ۲.۱ را اجرا کن: `tools\deps\install_openvpn_dco`, `tools\deps\install_wintun`, سپس `cd tools && build_all --dev-mode`. زمان build، exit code، مسیر خروجی (`build-exe\Windscribe_2.26.6_guinea_pig_amd64.exe`) و ۵۰ خط آخر خروجی را ثبت کن. اگر میزبان یا پیش‌نیازی موجود نیست، بدون تغییر کد منبع وضعیت را `BLOCKED` گزارش کن.
• تأیید: BUILD سپس INSTALL_VM + SMOKE
• انجام شد یعنی: نصب‌کننده بدون خطا ساخته شده و اپ Windscribe اصلی روی VM Windows 10 22H2 باز می‌شود و به صفحه‌ی login می‌رسد.
• بازبینی انسانی: خیر
• وابسته به: —

P0-T02 — ساختار docs/agent و CODEOWNERS [VERIFIED]
• بخوان: ساختار واقعی مخزن و مسیرهای حساس در CMakeLists.txt و src/
• بنویس: docs/agent/PROGRESS.md, docs/agent/REPO_MAP.md, docs/agent/DECISIONS.md, .github/CODEOWNERS (با مسیرهای واقعی مخزن: `/src/helper/windows/`, `/src/helper/common/helper_commands.h`, `/src/client/client-common/utils/executable_signature/`, `/src/client/engine/engine/helper/`, `/src/client/engine/engine/firewall/`, `/src/installer/`, `/src/utils/windows/`, `/CMakeLists.txt`, `/cmake/signing.cmake`, `/cmake/packaging_windows.cmake`, `/cmake/integrations/`, `/docs/ENGINEERING_SPEC.md`, `/docs/PLAYBOOK.md`, `/docs/agent/DECISIONS.md`)
• تأیید: git status فقط فایل‌های مجاز کشف/مستندسازی را نشان دهد و مسیرهای CODEOWNERS همگی در مخزن موجود باشند.
• انجام شد یعنی: ساختار docs/agent و .github/CODEOWNERS با مسیرهای معتبر آماده و پس از تأیید انسانی commit شود.
• وابسته به: T01 (در محیط غیر-Windows می‌تواند به‌صورت موازی در فاز discovery اجرا شود و T01 با وضعیت BLOCKED باقی بماند)

P0-T03 — نقشه‌برداری helper ویندوز [VERIFIED]
• هدف: مستند کردن APIهای واقعی سرویس، پروتکل IPC، احراز هویت pipe و چرخه‌ی WFP که در فاز ۳ استفاده می‌شوند.
• بخوان: src/helper/common/helper_commands.h, src/helper/windows/helper.{h,cpp}, process_command.{h,cpp}, fwpm_wrapper.{h,cpp}, firewallfilter.{h,cpp}, firewall_incremental.h, firewallonboot.{h,cpp}, wfp_utils.{h,cpp}, dns_firewall.{h,cpp}, ipv6_firewall.{h,cpp}, apps_ids.h, executecmd.h, utils.{h,cpp}, network_validation.h, adapters_info.h, dohdata.{h,cpp}, win32service.{h,cpp}, main.cpp, CMakeLists.txt, openvpn/openvpncontroller.h, wireguard/wireguardcontroller.h
• بنویس: docs/agent/REPO_MAP.md بخش «helper/windows» و ثبت مسائل امنیتی در docs/agent/DECISIONS.md
• گام‌ها:
  (الف) تأیید عدم لینک Qt به helper ویندوز (`src/helper/windows/CMakeLists.txt`: native `/MT` با Win32 + `wsnet::wsnet` + `Boost::serialization` + `spdlog`).
  (ب) مستندسازی enum واقعی دستورات (`enum class HelperCommand` در `src/helper/common/helper_commands.h`، نه `process_command.h`)، فرمت فریم pipe (`int cmdId` + `ulong size` + `Boost.Serialization binary_archive`) و `kMaxHelperFrameSize = 4 MiB`.
  (ج) مستندسازی احراز هویت واقعی named pipe (`Helper::createClientPipe` DACL با `AN`/`IU` و `PIPE_REJECT_REMOTE_CLIENTS`، و `Utils::verifyAppProcessPath` در build غیر `WINDSCRIBE_DEV_MODE` با `ExecutableSignature::verify`).
  (د) مستندسازی چرخه‌ی WFP (`FwpmWrapper::initialize` بدون `FWPM_SESSION_FLAG_DYNAMIC` → در crash سرویس فیلترها پاک نمی‌شوند و فایروال fail-closed می‌ماند؛ در استارت مجدد `Helper::onInit` در صورت خاموش بودن `FirewallOnBoot` فایروال را خاموش می‌کند) و وزن‌های واقعی فیلترها (۰ تا ۸).
  (هـ) نوشتن چک‌لیست ۷ مرحله‌ای «افزودن دستور جدید به helper» با نام فایل، تابع و شماره‌خط دقیق (ردگیری `executeOpenVPN` و `startWireGuard`/`configureWireGuard`).
• تأیید: بازبینی دستی REPO_MAP: شامل امضاهای واقعی، چک‌لیست ۵ تا ۸ مرحله‌ای با ارجاع شماره‌خط، و ثبت تناقض‌های امنیتی (SEC-001..SEC-003) در DECISIONS.md.
• انجام شد یعنی: چک‌لیست و تحلیل کامل در REPO_MAP.md و DECISIONS.md ثبت شده باشد.
• وابسته به: T02

P0-T04 — نقشه‌برداری سمت engine برای helper و connectors [VERIFIED]
• بخوان: src/client/engine/engine/helper/helper.h, ihelperbackend.h, helperbackend_win.{h,cpp}, helper_win.{h,cpp}, helper_base.h, helper_posix.h, installhelper_win.cpp; src/client/client-common/types/protocol.h, src/client/client-common/types/enums.h; src/client/engine/engine/connectionmanager/connectors/iconnection.h, iconnectionfactory.h, connectionfactory.{h,cpp}, connectionplatformpolicy.{h,cpp}, iconnectionplatformpolicy.h; src/client/engine/engine/connectionmanager/connectionmanager.h, connectrequest.h, classifyconnecterror.{h,cpp}
• بنویس: REPO_MAP.md بخش «engine: helper backend» و «engine: connectors»
• گام‌ها:
  (الف) جریان کامل ارسال دستور از engine به helper (`Helper` typedef → `Helper_win` → `HelperBase::sendCommand` → `IHelperBackend::sendCmd` → `HelperBackend_win::exchange` → named pipe `\\.\pipe\<WS_APP_IDENTIFIER>Service`). توجه: متدهای تایپ‌شده روی `Helper_win` هستند، نه `IHelperBackend`.
  (ب) مستندسازی `IConnection` (`ConnectorCapabilities`, `AttemptEnvironment`, `prepare`/`prepareImpl`, متدهای مجازی و ۹ signal).
  (ج) مستندسازی `ConnectionFactory::createConnection` و `types::Protocol::TYPE` (`IKEV2=0`..`WIREGUARD=5`, محدودیت range در constructor `Protocol(int)`، و اینکه `STUNNEL`/`WSTUNNEL` توسط `OpenVPNConnection` اجرا می‌شوند؛ همچنین `ConnectionPlatformPolicy` گیت پلتفرمی برای پروتکل‌ها نیست).
  (د) مستندسازی `ConnectError` (`types/enums.h`) و `classifyConnectError` (`ConnectErrorClassification`) / `classifyPrepareError` (`PrepareErrorRouting`).
  (هـ) چک‌لیست ۷ مرحله‌ای «افزودن connector جدید» با نام فایل، تابع و شماره‌خط دقیق.
• تأیید: REPO_MAP برای «افزودن connector جدید» چک‌لیست کامل با ارجاع شماره‌خط دارد.
• انجام شد یعنی: هر چهار بخش (الف تا د) و چک‌لیست در REPO_MAP.md مستند شده باشد.
• وابسته به: T03

P0-T05 — نقشه‌برداری attempt strategy، custom configs، locations، وابستگی API و installer [VERIFIED]
• بخوان: src/client/engine/engine/connectionmanager/attemptstrategy/*.h, customconfigconnectionattemptstrategy.cpp, connectionattemptstrategyfactory.cpp; src/client/engine/engine/customconfigs/*.h, customconfigs.cpp; src/client/engine/engine/locationsmodel/*.h; src/client/engine/engine/apiresources/*.h; src/client/engine/engine/bridgeapi/*.h; src/client/engine/engine/engine.{h,cpp} (بخش‌های `gotoCustomOvpnConfigModeImpl`, `doConnect`, `WSNet::instance()`); src/client/engine/engine/testvpntunnel.{h,cpp}; src/client/engine/engine/proxy/autodetectproxy_win.cpp; cmake/fetch_wsnet.cmake; cmake/integrations/{windscribe,gui}.cmake; src/client/client-common/ws_branding.h; src/installer/gui/windows/utils/applicationinfo.cpp; src/installer/gui/windows/installer/installer/blocks/service.cpp
• بنویس: REPO_MAP.md بخش‌های «attempt strategy», «custom configs», «API coupling», «installer & safe renaming», «path validation matrix» و ثبت بلاکرها در DECISIONS.md
• گام‌ها:
  (الف) مستندسازی `IConnectionAttemptStrategy`, `IConnectionAttemptStrategyFactory`, `ConnectionAttemptStrategyFactory`, و تحلیل خط‌به‌خط `CustomConfigConnectionAttemptStrategy`.
  (ب) مستندسازی مسیر `customconfigs` (`CustomConfigs` → `CustomConfigLocationsModel` → `CustomConfigLocationInfo` → `Engine::doConnect` → `ConnectRequest` → `ConnectionManager::clickConnect`).
  (ج) نقشه‌برداری کامل وابستگی API در مسیرهای واقعی مخزن (مسیر `src/client/gui/` وجود ندارد؛ مسیر واقعی `src/client/frontend/` است و بخش اصلی API در کتابخانه‌ی خارجی `wsnet::wsnet` و `src/client/client-common/api_responses/` قرار دارد):
      - `grep -rl "apiresources\|bridgeapi" src/client/`
      - `grep -rl "api_responses/" src/client/`
      - `grep -rl "wsnet\|WSNet" src/client/ src/helper/` (با تفکیک سرویس‌های ابری Windscribe از utilityهای محلی `dnsResolver`/`httpNetworkManager`/`pingManager`).
  (د) بررسی مسیرهای `src/installer/gui/windows/` و زمان ایمن برای rename کردن محصول/سرویس/pipe (ثبت در REPO_MAP و DECISIONS.md OPEN-001).
• تأیید: جدول «فایل → تعداد ارجاع به API/api_responses/wsnet (Cloud vs Util) → تصمیم اولیه (DELETE / ABSTRACT / KEEP)» در REPO_MAP.md و توقف برای بازبینی انسانی.
• بازبینی انسانی: بله (این جدول و بلاکرهای DECISIONS.md ورودی فازهای بعدی هستند)
• وابسته به: T04

P0-T06 — [DEFERRED TO PHASE 5 — per DECISIONS.md OPEN-001] تغییر نام محصول و مسیرهای داده
• دلیل تعویق: فایل‌های `src/installer/gui/windows/` نام‌های `Windscribe.exe`، `WindscribeService.exe`، `windscribe.7z` و `windscribeinstaller.7z` را hardcode دارند و طبق §1.3 پوشه‌ی `src/installer/` تا فاز ۵ read-only می‌ماند. تغییر `WS_PRODUCT_NAME` / `WS_PRODUCT_NAME_LOWER` / `WS_APP_IDENTIFIER` بدون هماهنگی با installer باعث شکست build/نصب می‌شود.
• اثر در فازهای ۰ تا ۳: نام اجرایی، سرویس، pipe و مسیر داده در فازهای ۰ تا ۳ روی مقادیر پایه‌ی مخزن (`Windscribe.exe`، `WindscribeService`، `\\.\pipe\WindscribeService`، `%LOCALAPPDATA%\Windscribe\Windscribe2\`) باقی می‌ماند و کدهای جدید باید از ماکروهای `ws_branding.h` (`WS_SETTINGS_ORG`, `WS_SETTINGS_APP`, `WS_APP_IDENTIFIER`) استفاده کنند تا تغییر نام هماهنگ فاز ۵ بدون اصطکاک انجام شود.

P0-T07 — [DEFERRED TO PHASE 5 — per DECISIONS.md OPEN-001] تغییر نام سرویس، pipe و مسیر نصب
• دلیل تعویق: همان `OPEN-001`؛ تغییر نام کامل باینری، سرویس (`WS_APP_IDENTIFIER`), pipe و `src/installer/gui/windows/` یک‌جا در یک PR هماهنگ در فاز ۵ با بازبینی انسانی انجام می‌شود.

P0-T08 — [DEFERRED TO PHASE 5 — per DECISIONS.md SEC-004] تغییر امضای کد (`executable_signature_defs.h` و `cmake/signing.cmake`)
• مسیرهای واقعی: `src/client/client-common/utils/executable_signature/executable_signature_defs.h` (نه `src/client/common/...`) و `cmake/signing.cmake:14-38` (که فعلاً `tools/signing/code_signing.der` و eToken CSP با `"Windscribe Limited"` دارد).
• تصمیم (`SEC-004`): تا پایان فاز ۴ تمام buildهای داخلی و تست VM فقط `--dev-mode` هستند و هرگز عمومی منتشر نمی‌شوند. در فاز ۵، پس از تهیه‌ی گواهی AeroShield (OV/EV PFX یا Cloud HSM)، هر دو فایل به‌طور هماهنگ به‌روزرسانی می‌شوند.

P0-T09 — اسکریپت نصب و بسته‌بندی Xray [VERIFIED]
• بخوان: `tools/deps/install_wintun.{bat,py}`, `tools/vars/wintun.yml`, `cmake/integrations/gui.cmake:45-65`, `cmake/packaging_windows.cmake`
• بنویس: `tools/deps/install_xray.bat`, `tools/deps/install_xray.py`, `tools/vars/xray.yml` (یا `tools/deps/xray_version.txt`), `cmake/integrations/gui.cmake` (فقط افزودن ۳ ورودی به لیست فایل‌های installer مشابه خط ۴۸ `wintun.dll`)
• گام‌ها: دانلود release مشخص `Xray-windows-64.zip` از `XTLS/Xray-core` (نسخه و SHA-256 را انسان در `tools/vars/xray.yml` یا `xray_version.txt` می‌گذارد؛ agent حدس نزند)، بررسی SHA-256، استخراج `xray.exe`, `geoip.dat`, `geosite.dat` به `build-libs/xray/`. افزودن ۳ خط staging در `cmake/integrations/gui.cmake` (مانند `"${WINDSCRIBE_BUILD_LIBS_PATH}/xray/xray.exe|bin/xray.exe"`) تا به `bin\` در خروجی نصب کپی شوند.
• تأیید: BUILD + INSTALL_VM: `dir "C:\Program Files\Windscribe\bin\xray.exe"` (تا پیش از rename فاز ۵) موجود و `xray.exe version` با موفقیت اجرا شود.
• وابسته به: P0-T01 (سبز روی ماشین Windows) و P0-T05

P0-T10 — بستن فاز ۰ [VERIFIED]
• بنویس: `docs/agent/PROGRESS.md`
• تأیید: `BUILD`, `TEST_ENGINE`, `TEST_HELPER`, `INSTALL_VM`, `SMOKE` همگی سبز (روی Windows 10 22H2 مطابق `OPEN-006`).
• انجام شد یعنی: tag `aeroshield-p0` روی commit.
• بازبینی انسانی: بله
• وابسته به: P0-T09

فاز ۱ — حذف وابستگی API و اجرای بدون حساب (هفته ۳ تا ۴)

P1-T01 — تعریف `IBackendProvider` [VERIFIED per OPEN-003]
• بخوان: `docs/agent/REPO_MAP.md` بخش ۶؛ `src/client/engine/engine/CMakeLists.txt`
• بنویس: `src/client/engine/engine/backendprovider/ibackendprovider.h`, `src/client/engine/engine/backendprovider/CMakeLists.txt`, `src/client/engine/engine/CMakeLists.txt` (فقط `add_subdirectory`)
• گام‌ها: تعریف interface مطابق SPEC §9.1 با **Qt signals/slots** (یا callbackهای سبک `std::function`) — **بدون `QFuture<T>` و بدون لینک `Qt6::Concurrent`** (`DECISIONS.md OPEN-003`).
• تأیید: BUILD_FAST
• وابسته به: P0-T10

P1-T02 — `LocalBackendProvider` (stub) [VERIFIED]
• بنویس: `src/client/engine/engine/backendprovider/localbackendprovider.{h,cpp}`, تست واحد `AeroShieldLocalBackendProviderTest`
• گام‌ها: `fetchProfiles` لیست خالی؛ `checkConnectivity` با ۳ URL از SPEC §8.6؛ `checkUpdate` همیشه «به‌روز»؛ `requiresAccount() == false`.
• تأیید: BUILD_FAST + `TEST_NEW` (`AeroShieldLocalBackendProviderTest`)
• وابسته به: P1-T01

P1-T03 — دور زدن جریان login و تماس‌های ابری `wsnet` در `Engine` و `Backend` [VERIFIED per OPEN-002]
• بخوان: `src/client/engine/engine/engine.{h,cpp}` (به‌ویژه `gotoCustomOvpnConfigModeImpl` در خط ۱۲۳۸ و شاخه‌ی بدون login در `doConnect` خط ۲۹۵۸)، `src/client/engine/engine/connectstatecontroller/iconnectstatecontroller.h`, `src/client/frontend/frontend-common/backend/backend.{h,cpp}`, `src/client/frontend/gui/mainwindow.{h,cpp}`
• بنویس: همان فایل‌ها (حداقل تغییر برای bypass)
• گام‌ها: وقتی `provider->requiresAccount() == false` است، مسیر startup مستقیم به حالت «آماده‌ی اتصال» برود و هیچ‌یک از تماس‌های ابری `wsnet` (`apiResourcersManager`, `serverAPI`, `bridgeAPI`, `emergencyConnect`, `decoyTraffic`) اجرا نشوند (نگه‌داشتن `wsnet` صرفاً برای utilityهای محلی `dnsResolver`/`httpNetworkManager`/`pingManager` طبق `OPEN-002`). کدهای UI login هنوز حذف نمی‌شوند (حذف در P1-T06).
• تأیید: BUILD + INSTALL_VM: اپ بدون صفحه‌ی login به صفحه‌ی اصلی برسد و هیچ درخواستی به دامنه‌های Windscribe ارسال نکند.
• بازبینی انسانی: بله
• وابسته به: P1-T02

P1-T04 — قطع `locationsmodel` از API ابری Windscribe [VERIFIED]
• بخوان: `src/client/engine/engine/locationsmodel/{enginelocationsmodel,apilocationsmodel,customconfiglocationsmodel}.{h,cpp}`, نقاط فراخوانی در `engine.cpp`
• بنویس: فایل‌های علامت‌خورده‌ی `ABSTRACT` در جدول `REPO_MAP.md §6.2` زیر `locationsmodel/` و `engine.cpp`
• گام‌ها: منبع داده‌ی مدل → `IBackendProvider::fetchProfiles`. ساختار `types::Location` برای UI حفظ شود و `wsnet::dnsResolver` در `CustomConfigLocationsModel` طبق `OPEN-002` حفظ گردد. یک آیتم dummy موقت ساخته شود تا نمایش UI تأیید گردد.
• تأیید: BUILD + INSTALL_VM: لیست با آیتم dummy نمایش داده شود.
• وابسته به: P1-T03

P1-T05 — قطع `testvpntunnel`، `autoupdater`، `connectivitydiagnostic`، `hardcodedsettings` و `dnschecker` از دامنه‌های Windscribe [VERIFIED per CONF-005]
• بخوان: `src/client/engine/engine/testvpntunnel.{h,cpp}`, `src/client/engine/engine/autoupdater/downloadhelper.{h,cpp}`, `src/client/engine/engine/connectivitydiagnostic/connectivitydiagnostic.cpp` (خط ۲۶: `https://api.windscribe.com/`), `src/client/client-common/utils/hardcodedsettings.h`, `src/client/client-common/utils/network_utils/dnschecker.cpp` (خط ۹۲: `"windscribe.com"`)
• بنویس: همان فایل‌ها (**نکته مهم طبق `CONF-005`**: فایل `src/helper/windows/dohdata.{h,cpp}` فقط کلید رجیستری `EnableAutoDoh` ویندوز ۱۱ را تغییر می‌دهد و هیچ دامنه‌ی Windscribe ندارد؛ دست نزن!)
• گام‌ها: `TestVPNTunnel` به‌جای `wsnet::tunnelTest()` به `IBackendProvider::checkConnectivity()` وصل شود؛ پروب‌های `connectivitydiagnostic` و `dnschecker` و `hardcodedsettings` از دامنه‌های Windscribe پاک شوند.
• تأیید: `grep -rn "windscribe\.com\|windscribe\.net" src/client/engine src/client/client-common src/helper/windows` → فقط در commentها، فایل‌های لایسنس، یا فایل‌های علامت‌خورده‌ی حذف در P1-T06.
• وابسته به: P1-T04

P1-T06 — حذف ماژول‌های اختصاصی API ابری Windscribe [VERIFIED per REPO_MAP §6.2 & OPEN-002]
• بخوان: جدول `REPO_MAP.md §6.2`
• بنویس: حذف فایل‌های علامت‌خورده‌ی `DELETE` در جدول §6.2: `src/client/engine/engine/apiresources/apiutils.{h,cpp}`, `src/client/engine/engine/apiresources/tests/`, `src/client/engine/engine/bridgeapi/`, غیرفعال/حذف `emergencyconnectionattemptstrategy.{h,cpp}`، و صفحات `src/client/frontend/gui/{loginwindow,twofactorauth,newsfeedwindow,preferenceswindow/robertwindow,preferenceswindow/accountwindow}/` + `CMakeLists.txt`های مرتبط. (DTOهای `src/client/client-common/api_responses/` که `ConnectionManager`/`FirewallController` استفاده می‌کنند و `wsnet` محلی طبق `OPEN-002` حفظ می‌شوند.)
• گام‌ها: یکی‌یکی حذف، بعد از هر حذف `BUILD_FAST`. اگر حذفی زنجیره‌ی بیش از ۵ فایل دیگر را می‌شکند، آن را به `ABSTRACT` برگردان و در `DECISIONS.md` ثبت کن.
• تأیید: BUILD, TEST_ENGINE, INSTALL_VM, SMOKE
• بازبینی انسانی: بله
• وابسته به: P1-T05

P1-T07 — تأیید پیش‌فرض‌ها و غیرفعال‌سازی UI Split Tunneling هسته برای v1 [VERIFIED per SEC-005]
• بخوان: `src/client/client-common/types/{firewallsettings,connectionsettings,enginesettings}.h`, `src/helper/windows/firewallonboot.cpp`, `src/client/frontend/gui/preferenceswindow/splittunnelingwindow/`, `src/client/frontend/gui/preferenceswindow/preferencestab/`
• بنویس: تست پیش‌فرض‌ها + مخفی/غیرفعال کردن تب Split Tunneling هسته در UI برای AeroShield v1 (`DECISIONS.md SEC-005`) بدون دست زدن به `windscribesplittunnel.sys`
• گام‌ها: تأیید در کد/تست که `FirewallOnBoot = off` (`firewallonboot.cpp:26-46`)، `FirewallMode = FIREWALL_MODE_AUTOMATIC` (`firewallsettings.h`) و `ConnectionSettings::isAutomatic_ = true` (`connectionsettings.h:56`) هستند؛ مخفی‌کردن بخش App-based Split Tunneling در UI v1 (حذف بسته‌بندی درایور Windscribe در فاز ۵ طبق `SEC-005`).
• تأیید: INSTALL_VM: تنظیمات پیش‌فرض در UI مطابق باشد و گزینه‌ی Split Tunneling کرنل در UI نمایش داده نشود.
• وابسته به: P1-T06

P1-T08 — بستن فاز ۱ [VERIFIED]
• تأیید کامل مثل P0-T10؛ tag `aeroshield-p1`. بازبینی انسانی: بله.

فاز ۲ — مدل پروفایل، parserها، ذخیره‌سازی، UI حداقلی (هفته ۵ تا ۶)

P2-T01 — `VpnProfile` (هسته‌ی C++17 STL خالص) و ثابت‌ها [VERIFIED per SEC-002]
• بخوان: `src/client/client-common/types/` (الگوی structهای موجود)، `src/helper/common/helper_commands.h` (الگوی Boost.Serialization برای IPC)، `src/client/client-common/CMakeLists.txt`
• بنویس: `src/client/client-common/profile/vpnprofile.h`, `profileconstants.h`, `CMakeLists.txt` (نه `src/client/common/...`)
• گام‌ها: مطابق SPEC §5.1 اما **بدون هیچ هدر Qt** (فقط `std::string`, `uint16_t`, enumهای C++17 و Boost.Serialization برای IPC) تا هم در `engine` و هم در `src/helper/windows/` (بدون Qt، طبق `SEC-002`) کامپایل شود. سریال‌سازی ذخیره‌سازی با `rapidjson` (موجود در `tools/vcpkg/vcpkg.json:37`) یا آداپتور نازک Qt جداگانه در سمت کلاینت انجام شود.
• تأیید: BUILD_FAST + تست `AeroShieldVpnProfileTest` (round-trip JSON/Boost)
• وابسته به: P1-T08

P2-T02 — `ProfileValidator` (C++17 STL خالص — مشترک بین engine و helper) [VERIFIED per SEC-002]
• بنویس: `src/client/client-common/profile/profilevalidator.{h,cpp}`, `src/client/client-common/tests/profilevalidator.test.cpp` (و قابل کامپایل در تست‌های helper بدون Qt)
• گام‌ها: نگاشت یک‌به‌یک از جدول SPEC §5.2 با C++17 STL خالص (بدون Qt). امضا: `static bool tryValidate(const VpnProfile& in, VpnProfile& normalized, std::string& error)`. حداقل ۴۰ تست: ۱۲ مثبت (هر protocol × security معتبر)، ۲۸ منفی (یکی برای هر سطر جدول + injection در `sni`, `path`, `serverAddress` با `"`, `\`, `\n`, `://`, `@`).
• تأیید: `TEST_NEW` → ۴۰+ PASS
• بازبینی انسانی: بله (مرز اعتماد)
• وابسته به: P2-T01

P2-T03 — `VlessUriParser` [VERIFIED]
• بنویس: `src/client/client-common/profile/parsers/iprofileuriparser.h`, `vlessuriparser.{h,cpp}`, تست
• گام‌ها: فرمت `vless://<uuid>@<host>:<port>?<query>#<name>`. کلیدهای query: `security, sni, pbk, sid, fp, type, path, host, serviceName, flow, encryption`. خروجی حتماً از `ProfileValidator::tryValidate` عبور کند؛ parser خودش validate نمی‌کند. از `QUrl`/`QUrlQuery` یا `skyr-url` (موجود در `vcpkg.json`) استفاده شود.
• تأیید: `TEST_NEW`: ۱۵ تست شامل IPv6 براکت‌دار، نام فارسی percent-encoded، query تکراری، query خالی.
• وابسته به: P2-T02

P2-T04 — `VmessUriParser` [VERIFIED]
• بنویس: `src/client/client-common/profile/parsers/vmessuriparser.{h,cpp}`, تست
• گام‌ها: `vmess://<base64 JSON>` با کلیدهای v2rayN: `v, ps, add, port, id, aid, scy, net, type, host, path, tls, sni, fp` (با `rapidjson` و `cpp-base64` موجود در `vcpkg.json` یا `QJsonDocument`). `port` و `aid` ممکن است string یا number باشند. base64 خراب → خطا، نه crash.
• تأیید: `TEST_NEW`: ۱۲ تست.
• وابسته به: P2-T03

P2-T05 — `TrojanUriParser` [VERIFIED]
• بنویس: `src/client/client-common/profile/parsers/trojanuriparser.{h,cpp}`, تست
• گام‌ها: `trojan://<password>@<host>:<port>?<query>#<name>`. `password` به‌صورت percent-decoded خوانده و از `ProfileValidator::tryValidate` عبور داده شود.
• تأیید: `TEST_NEW`: ۱۰ تست.
• وابسته به: P2-T04

P2-T06 — `UniversalProfileParser` + `SubscriptionParser` [VERIFIED]
• بنویس: `src/client/client-common/profile/parsers/universalprofileparser.{h,cpp}`, `subscriptionparser.{h,cpp}`, تست
• گام‌ها: Universal: dispatch بر اساس scheme. Subscription: ورودی بافر بایت؛ base64 decode (با و بدون padding، URL-safe)؛ split روی `\n` و `\r\n`؛ حداکثر ۵۰۰ خط؛ هر خط نامعتبر → لاگ warning و ادامه؛ خروجی لیست `VpnProfile` + لیست خطاها. دانلود شبکه در این task نیست (P2-T08).
• تأیید: `TEST_NEW`: ۱۰ تست شامل ۵۰۱ خط، خط خالی، mixed line endings.
• وابسته به: P2-T05

P2-T07 — `ProfileStore` (DPAPI) [VERIFIED per OPEN-001]
• بخوان: `src/client/engine/engine/customconfigs/` (فقط الگو)؛ `src/helper/windows/simple_xor_crypt.h` (فقط برای اطمینان از عدم استفاده از آن)؛ `src/client/client-common/ws_branding.h`
• بنویس: `src/client/engine/engine/profilestore/profilestore.{h,cpp}`, تست
• گام‌ها: مطابق SPEC §5.4. `CryptProtectData` با `CRYPTPROTECT_UI_FORBIDDEN` و entropy = `"AeroShield.ProfileStore.v1"`. مسیر فایل از پوشه‌ی داده‌ی استاندارد (`%LOCALAPPDATA%\<WS_SETTINGS_ORG>\<WS_SETTINGS_APP>\profiles.dat` — تا پیش از rename فاز ۵ برابر `Windscribe\Windscribe2\profiles.dat`). نوشتن اتمیک: `profiles.dat.tmp` → `ReplaceFileW` با backup `profiles.dat.bak`. سریال‌سازی داخلی با `rapidjson` (یا CBOR). تست: round-trip، فایل خراب → لیست خالی + خطا (نه crash)، تأیید نبود UUID به شکل plaintext در فایل.
• تأیید: `TEST_NEW`
• بازبینی انسانی: بله
• وابسته به: P2-T06

P2-T08 — دانلود subscription (`SubscriptionFetcher`) [VERIFIED per OPEN-002]
• بخوان: `src/client/engine/engine/autoupdater/downloadhelper.{h,cpp}` (استفاده از `wsnet::httpNetworkManager` محلی) یا `QNetworkAccessManager`
• بنویس: `src/client/engine/engine/profilestore/subscriptionfetcher.{h,cpp}`
• گام‌ها: فقط `https://`؛ timeout ۱۰ ثانیه؛ گواهی TLS معتبر الزامی مگر flag صریح `allowInsecure`؛ نتیجه → `SubscriptionParser` → merge در `ProfileStore` با `sourceTag = "subscription:<sha1(url)[:8]>"`؛ پروفایل‌های قدیمی همان subscription حذف می‌شوند.
• تأیید: BUILD_FAST + تست با سرور HTTPS/HTTP محلی تست.
• وابسته به: P2-T07

P2-T09 — اتصال `ProfileStore` به `IBackendProvider` [VERIFIED]
• بنویس: `src/client/engine/engine/backendprovider/localbackendprovider.cpp`, `src/client/engine/engine/locationsmodel/` (همان فایل‌های P1-T04)
• گام‌ها: `fetchProfiles` → `ProfileStore::load()`؛ هر `VpnProfile` → آیتم مدل با نام، سرور، protocol، `sourceTag`. آیتم dummy فاز ۱ حذف شود.
• تأیید: INSTALL_VM: پس از قرار دادن یک `profiles.dat` تستی (ساخته‌شده با تست T07)، لیست پروفایل‌ها در UI دیده شود.
• وابسته به: P2-T08

P2-T10 — UI: صفحه‌ی Profiles (حداقلی) [VERIFIED]
• بخوان: `src/client/frontend/gui/externalconfig/`, `src/client/frontend/gui/preferenceswindow/preferencestab/`, `src/client/frontend/gui/preferenceswindow/connectionwindow/` (مسیر واقعی `src/client/frontend/gui/` است، نه `src/client/gui/`)
• بنویس: `src/client/frontend/gui/preferenceswindow/profileswindow/` (جدید)؛ ثبت صفحه در منوی تنظیمات
• گام‌ها: سه عمل: Paste URI (از clipboard → Universal parser → validator → store)، Import file (`.txt` با چند URI)، Delete. بدون QR در این فاز. خطاها با پیام validator نمایش داده شوند.
• تأیید: INSTALL_VM: paste یک `vless://` معتبر → در لیست ظاهر شود؛ paste نامعتبر → پیام خطا، بدون crash.
• وابسته به: P2-T09

P2-T11 — UI: صفحه‌ی Subscriptions (حداقلی) [VERIFIED]
• بنویس: `src/client/frontend/gui/preferenceswindow/subscriptionswindow/`
• گام‌ها: Add URL، Update now، Delete، نمایش آخرین وضعیت و زمان. Auto-update هر ۶ ساعت با `QTimer` در engine.
• تأیید: INSTALL_VM با سرور محلی.
• وابسته به: P2-T10

P2-T12 — بستن فاز ۲ [VERIFIED]
• تأیید کامل؛ tag `aeroshield-p2`. بازبینی انسانی: بله.

فاز ۳ — XrayConnector، دستورات helper، WFP، rollback (هفته ۷ تا ۱۰)

هشدار: از این فاز هر task که `src/helper/windows/` یا `src/helper/common/helper_commands.h` را تغییر می‌دهد، قبل از merge بازبینی انسانی الزامی دارد. agent پس از هر یک از این taskها متوقف می‌شود و منتظر تأیید می‌ماند.

P3-T01 — PoC تصمیم: `tun2socks` یا inbound `tun` داخلی Xray [VERIFIED]
• بخوان: مستندات Xray برای inbound `tun` (نسخه‌ی ثبت‌شده در `tools/vars/xray.yml` یا `xray_version.txt`)
• بنویس: `docs/agent/DECISIONS.md`, `docs/agent/poc/` (کانفیگ و اسکریپت تست)
• گام‌ها: روی VM، دستی (بدون کد اپ): (الف) `xray.exe` با inbound `tun` + `wintun`؛ (ب) `xray.exe` socks + `tun2socks.exe`. برای هر کدام: عبور ترافیک، MTU، مصرف CPU، سادگی teardown. اگر (الف) کار می‌کند، انتخاب (الف) است (یک پروسه کمتر، بدون GPL-3).
• تأیید: گزارش در `DECISIONS.md` با نتیجه‌ی هر دو.
• بازبینی انسانی: بله (تصمیم معماری)
• وابسته به: P2-T12

P3-T02 — `XrayConfigBuilder` (C++17 STL خالص + `rapidjson` — برای اجرا در helper بدون Qt) [VERIFIED per SEC-002]
• بخوان: `src/client/client-common/profile/vpnprofile.h`, `src/helper/linux/CMakeLists.txt:5,76` (الگوی `find_package(RapidJSON CONFIG REQUIRED)` و لینک `rapidjson`)
• بنویس: `src/client/client-common/profile/xrayconfigbuilder.{h,cpp}`, تست واحد (قابل اجرا در `TEST_HELPER` و `TEST_NEW` بدون Qt)
• گام‌ها: ورودی: `VpnProfile` (نرمال‌شده، C++17 STL)، `RoutingMode`, `TransportMode`, تصمیم P3-T01. خروجی: `std::string` JSON مطابق SPEC §4.5 با **`rapidjson::Document` / `rapidjson::Writer`** (**بدون `QJsonObject` و بدون هرگونه string concatenation دستی** طبق `SEC-002` و قانون ۶). snapshot test برای ۱۲ ترکیب protocol×security×network؛ تست injection: پروفایل با `sni = "a\",\"evil\":\"x"` → JSON معتبر و `evil` کلید نشود.
• تأیید: `TEST_NEW` / `TEST_HELPER`؛ به‌علاوه هر snapshot با `xray.exe -test -c <file>` (فایل موقت در تست، سپس حذف) معتبر باشد.
• بازبینی انسانی: بله
• وابسته به: P3-T01

P3-T03 — manifest یکپارچگی و `BinaryIntegrity` در helper [VERIFIED]
• بخوان: `src/helper/windows/utils.h`, `executecmd.h`, `src/helper/windows/CMakeLists.txt`; `REPO_MAP.md §2.6`
• بنویس: `src/helper/windows/xray/binary_integrity.{h,cpp}`, `tools/gen_manifest.py`, `src/helper/windows/CMakeLists.txt`
• گام‌ها: `gen_manifest.py` در build: SHA-256 هر فایل `bin\` → `bin\manifest.json` (امضای Ed25519 در فاز ۵؛ فعلاً hash). `BinaryIntegrity::openAndVerify(path, expectedSha)` فایل را با `CreateFileW(..., FILE_SHARE_READ, ...)` باز می‌کند، hash می‌گیرد و handle را باز نگه می‌دارد تا پایان اتصال (جلوگیری از TOCTOU).
• تأیید: `TEST_HELPER` + تست جدید: پس از open، تلاش برای نوشتن روی فایل از پروسه‌ی دیگر → `ERROR_SHARING_VIOLATION`.
• بازبینی انسانی: بله
• وابسته به: P3-T02

P3-T04 — دستور helper: `IntegrityCheck` [VERIFIED per CONF-002]
• بخوان: چک‌لیست ۷ مرحله‌ای `REPO_MAP.md §2.6`؛ `src/helper/common/helper_commands.h`؛ `src/helper/windows/process_command.{h,cpp}`؛ `src/client/engine/engine/helper/{helper_win,helper_base,helper}.{h,cpp}`
• بنویس: `src/helper/common/helper_commands.h` (افزودن به `enum class HelperCommand` به‌صورت ترتیبی — نه `0x1007`), `src/helper/windows/process_command.{h,cpp}`, `src/client/engine/engine/helper/helper_win.{h,cpp}` (**نه `IHelperBackend`** که فقط transport عمومی `sendCmd(int, const std::string&)` است)
• گام‌ها: دقیقاً طبق چک‌لیست `REPO_MAP.md §2.6` و الگوی Boost.Serialization (`serializeResult` / `deserializePars` / `HelperBase::sendCommand` / `deserializeAnswer`). payload: هیچ. پاسخ: `(bool ok, std::string failedFile)`.
• تأیید: BUILD + INSTALL_VM + فراخوانی از تست/debug → لاگ سرویس `windscribe_service.log` شامل `IntegrityCheck ok`.
• بازبینی انسانی: بله
• وابسته به: P3-T03

P3-T05 — `ProcessJob` (Job Object) و `XraySupervisor` در helper [VERIFIED]
• بخوان: `src/helper/windows/executecmd.{h,cpp}`, `src/helper/windows/openvpn/openvpncontroller.h` (فقط الگو؛ بدون تغییر)
• بنویس: `src/helper/windows/xray/process_job.{h,cpp}`, `xray_supervisor.{h,cpp}`, `src/helper/windows/CMakeLists.txt` (همگی Qt-free `/MT`)
• گام‌ها: `CreateJobObjectW` + `JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE` و `JOB_OBJECT_LIMIT_BREAKAWAY_OK = 0`. `start(configBytes)`: `CreateProcessW` با `CREATE_SUSPENDED | CREATE_NO_WINDOW`، pipe برای stdin، `AssignProcessToJobObject`، `ResumeThread`، نوشتن config، بستن stdin. env: `XRAY_LOCATION_ASSET=<bin>`. readiness: اتصال TCP به `127.0.0.1:10808` و `10085` تا ۸ ثانیه. `stop()`: `CloseHandle(job)` → پروسه می‌میرد. stdout/stderr → لاگ سرویس با prefix `[xray]`. پاک‌سازی در `Helper::runService()` (`src/helper/windows/helper.cpp:86-110`).
• تأیید: `TEST_HELPER` + تست: start با کانفیگ معتبر → پورت باز؛ stop → `tasklist | findstr xray` خالی؛ kill شدن پروسه‌ی تست → xray می‌میرد.
• بازبینی انسانی: بله
• وابسته به: P3-T04

P3-T06 — دستورات helper: `XrayStart` / `XrayStop` / `XrayStatus` [VERIFIED per CONF-002 & SEC-002]
• بخوان: چک‌لیست `REPO_MAP.md §2.6`, `src/helper/common/helper_commands.h`, `src/helper/windows/process_command.{h,cpp}`, `src/client/engine/engine/helper/helper_win.{h,cpp}`
• بنویس: `src/helper/common/helper_commands.h` (enumها و struct تایپ‌شده با Boost.Serialization), `src/helper/windows/process_command.{h,cpp}`, `src/helper/windows/CMakeLists.txt` (کامپایل مستقیم فایل‌های Qt-free `profilevalidator.cpp` + `xrayconfigbuilder.cpp` و لینک `rapidjson` طبق `SEC-002`), `src/client/engine/engine/helper/helper_win.{h,cpp}`
• گام‌ها: payload `XrayStart`: فیلدهای `VpnProfile` به‌صورت تایپ‌شده از طریق Boost.Serialization (هرگز JSON خام از engine نپذیر) + `routingMode` + `transportMode`. در helper: اعتبارسنجی مجدد با `ProfileValidator::tryValidate` (C++17 STL) → ساخت JSON با `XrayConfigBuilder` (`rapidjson`) → `BinaryIntegrity` → `XraySupervisor::start`. هر رشته > ۱۰۲۴ بایت → رد. پاسخ: `(bool ok, int errorClass, std::string message)`.
• تأیید: BUILD + INSTALL_VM: `XrayStart` با پروفایل تست → `netstat -an | findstr 10808` در حالت `LISTENING`؛ `XrayStop` → بسته. `curl -x socks5://127.0.0.1:10808 https://www.cloudflare.com/cdn-cgi/trace` از VM → IP سرور VPS.
• بازبینی انسانی: بله
• وابسته به: P3-T05

P3-T07 — سخت‌سازی احراز هویت caller در named pipe [VERIFIED per SEC-003]
• بخوان: `src/helper/windows/helper.cpp:146-185`, `src/helper/windows/utils.{h,cpp}` (`Utils::verifyAppProcessPath` در خطوط ۳۱۵–۳۶۹ و `Utils::getPipeClientPrimaryToken` در خطوط ۲۶۰–۳۰۶)
• بنویس: `src/helper/windows/utils.{h,cpp}` (یا استخراج به `src/helper/windows/ipc_auth.{h,cpp}`), `src/helper/windows/helper.cpp:180-184`
• گام‌ها: ارتقای `Utils::verifyAppProcessPath` موجود (بدون تکرار DACL/pipe موجود در `createClientPipe`) مطابق **`DECISIONS.md SEC-003`**:
  1. `GetNamedPipeClientProcessId` → `OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION)` → `ProcessIdToSessionId` با رد `Session 0` (**بدون** الزام سخت `WTSGetActiveConsoleSessionId` تا کاربران RDP و Hyper-V Enhanced Session مسدود نشوند).
  2. تطبیق SID کاربر کلاینت روی نشست interactive (`OpenProcessToken` + بررسی `TokenUser` و interactive logon).
  3. تطبیق مسیر اجرایی با `QueryFullProcessImageNameW` + canonicalize با `GetFinalPathNameByHandleW` در برابر `<exe_dir>\<WS_PRODUCT_NAME>.exe`.
  4. تأیید امضای Authenticode در build غیر-`WINDSCRIBE_DEV_MODE` (`USE_SIGNATURE_CHECK`) + rate-limit بر اساس PID.
  5. در `WINDSCRIBE_DEV_MODE`: اجرای بررسی‌ها و ثبت لاگ `warning` به‌جای حذف بی‌صدا.
• تأیید: INSTALL_VM: اتصال با کلاینت pipe ساختگی (اسکریپت پایتون) در build غیر dev-mode → رد و لاگ؛ در dev-mode → لاگ warning؛ اپ اصلی → قبول.
• بازبینی انسانی: بله (الزامی)
• وابسته به: P3-T06

P3-T08 — قوانین WFP برای Xray در `FirewallFilter` و `DnsFirewall` [VERIFIED per SEC-001]
• بخوان: `src/helper/windows/firewallfilter.{h,cpp}`, `firewall_incremental.h`, `wfp_utils.{h,cpp}`, `apps_ids.{h,cpp}`, `dns_firewall.{h,cpp}`, `helper.cpp:64-67`, `src/client/engine/engine/firewall/firewallcontroller_win.h`
• بنویس: `src/helper/windows/firewallfilter.{h,cpp}` (فقط افزودن متد/قوانین جدید؛ هیچ قانون موجود حذف یا تغییر وزن داده نشود), `src/helper/windows/dns_firewall.{h,cpp}`, `src/helper/common/helper_commands.h`, `src/helper/windows/process_command.{h,cpp}`, `src/client/engine/engine/helper/helper_win.{h,cpp}`
• گام‌ها: مطابق **`DECISIONS.md SEC-001`**، داخل sublayer و transaction موجود و **در چارچوب مقیاس وزن ۰ تا ۸ فعلی** (نه وزن‌های ۱۲–۱۵ که block-LAN وزن ۴، block-DNS رزرو وزن ۵ و block-LAN-in-tunnel وزن ۶ را دور می‌زنند):
  - permit برای `ALE_APP_ID = bin\xray.exe` (از `AppsIds`) روی IP سرور/connecting IP در وزن **۲** (هم‌تراز با `vpnAppsIds_` در `firewallfilter.cpp:571-585`) و permit پورت ۵۳ به DNS مجاز فقط برای همین `xray.exe` app-id بدون دور زدن بلاک‌های LAN/رزرو؛
  - permit روی `IP_LOCAL_INTERFACE == tunLuid` در وزن **۱** (هم‌تراز با tunnel permit فعلی در `firewallfilter.cpp:418-427`)؛
  - استثنای app-id `xray.exe` در `DnsFirewall` (`dns_firewall.cpp:109-111`, وزن ۶) تا سایر پروسه‌ها روی پورت ۵۳ مسدود بمانند؛
  - بررسی و مستندسازی رفتار `Helper::onInit()` (`helper.cpp:64-67`) در صورت ری‌استارت خودکار سرویس پس از crash.
• تأیید: INSTALL_VM + Wireshark روی host Hyper-V: با فایروال فعال و xray در حال اجرا، `curl` مستقیم از VM بلاک، `curl -x socks5://127.0.0.1:10808` عبور؛ `nslookup` مستقیم بلاک؛ LAN و `10.255.255.0/24` off-tunnel همچنان مسدود. `netsh wfp show filters` → قوانین جدید فقط در sublayer موجود.
• بازبینی انسانی: بله (الزامی)
• وابسته به: P3-T07

P3-T09 — `WintunPipeline` یا `XrayTunInbound` (بر اساس P3-T01) [VERIFIED]
• بخوان: `src/helper/windows/wireguard/` (الگوی ساخت آداپتور و route؛ بدون تغییر), `adapters_info.h`, `ikev2route.h`, `src/client/engine/engine/adapterutils_win.h`, `adaptermetricscontroller_win.h`
• بنویس: `src/helper/windows/tun/tun_pipeline.{h,cpp}`, `src/helper/common/helper_commands.h`, `src/helper/windows/process_command.{h,cpp}`, `src/client/engine/engine/helper/helper_win.{h,cpp}`, `src/helper/windows/CMakeLists.txt`
• گام‌ها: `LoadLibraryExW(wintun.dll, NULL, LOAD_LIBRARY_SEARCH_DLL_LOAD_DIR | LOAD_LIBRARY_SEARCH_SYSTEM32)` با مسیر مطلق نصب. آداپتور `AegisTun`, `10.255.0.2/30`. routeها: `0.0.0.0/1` و `128.0.0.0/1` روی tun با متریک ۱؛ route استثنا برای IP سرور و DNS مجاز روی gateway فیزیکی. اگر P3-T01 = `tun2socks`: اجرا داخل همان Job Object P3-T05. برگرداندن LUID به engine.
• تأیید: INSTALL_VM: پس از `XrayStart` + `TunStart` + `FirewallXraySet(luid)`: مرورگر VM به `https://www.cloudflare.com/cdn-cgi/trace` → IP سرور؛ `https://test-ipv6.com` → بدون IPv6؛ `TunStop` → آداپتور حذف، route برگشته (`route print` برابر snapshot قبل).
• بازبینی انسانی: بله (الزامی)
• وابسته به: P3-T08

P3-T10 — `XrayConnection` (connector سمت engine) [VERIFIED per REPO_MAP §4.2]
• بخوان: چک‌لیست ۷ مرحله‌ای `REPO_MAP.md §4.2`؛ `src/client/client-common/types/protocol.{h,cpp}`, `src/helper/common/helper_commands.h` (`CmdProtocolType`), `src/client/engine/engine/connectionmanager/connectors/{iconnection,connectionfactory}.{h,cpp}`, `connectors/wireguard/` (الگو), `connectrequest.h`
• بنویس: `src/client/client-common/types/protocol.{h,cpp}` (افزودن `Protocol::XRAY = 6` و به‌روزرسانی بازه‌ی `Protocol(int)` در `protocol.h:21-27`), `src/helper/common/helper_commands.h` (`CmdProtocolType`), `src/client/engine/engine/helper/helper_win.cpp` (`sendConnectStatus`), `src/client/engine/engine/connectionmanager/connectors/xray/{xrayconnection,xraysessionparams}.{h,cpp}`, `connectionfactory.cpp` (`createConnection` + `finishActiveConnections`), `connectrequest.h`, `CMakeLists.txt` (**نکته**: `connectionplatformpolicy.cpp` پروتکل‌ها را گیت نمی‌کند؛ نیاز به تغییر آن نیست و محدودسازی Windows در `Protocol::supportedProtocols()` انجام می‌شود).
• گام‌ها: پیاده‌سازی `IConnection` با signalهای واقعی `iconnection.h:110-120`. `startConnect`: ترتیب SPEC §4.3 با فراخوانی متدهای `Helper_win` از T04، T06، T08، T09. `startDisconnect`: `rollback()` idempotent با ترتیب معکوس SPEC §4.4. هر شکست در هر مرحله → `rollback()` → emit `error(ConnectError)`. `ClockDriftChecker` در این task نیست (T12).
• تأیید: BUILD, `TEST_ENGINE`, تست واحد `AeroShieldXrayConnectionTest` با mock `IHelperBackend`: ترتیب فراخوانی دستورات دقیقاً `IntegrityCheck` → `XrayStart` → `TunStart` → `FirewallXraySet`؛ شکست در `TunStart` → `XrayStop` صدا زده شود و هیچ `FirewallXraySet` اجرا نشود.
• بازبینی انسانی: بله
• وابسته به: P3-T09

P3-T11 — اتصال UI: Connect روی پروفایل Xray [VERIFIED]
• بخوان: `src/client/engine/engine/connectionmanager/{connectionmanager,connectrequest}.{h,cpp}`, `attemptstrategy/{customconfigconnectionattemptstrategy,connectionattemptstrategyfactory}.{h,cpp}`
• بنویس: `src/client/engine/engine/connectionmanager/attemptstrategy/xrayprofileattemptstrategy.{h,cpp}`, `connectionattemptstrategyfactory.cpp`, `connectionmanager.cpp` (حداقل تغییر)
• گام‌ها: وقتی آیتم انتخاب‌شده در locations model یک `VpnProfile` است → `XrayProfileAttemptStrategy` → `ConnectRequest` با پروفایل → `ConnectionFactory` → `XrayConnection`. حالت‌های UI (Connecting/Connected/Disconnected) از signalهای موجود.
• تأیید: INSTALL_VM: انتخاب پروفایل VLESS+Reality تست → Connect → وضعیت Connected، مرورگر از tunnel عبور می‌کند؛ Disconnect → همه‌چیز پاک.
• وابسته به: P3-T10

P3-T12 — `ClockDriftChecker` [VERIFIED]
• بخوان: `REPO_MAP.md §2.6`
• بنویس: `src/helper/windows/xray/clock_drift.{h,cpp}`, `src/helper/common/helper_commands.h`, `src/helper/windows/process_command.{h,cpp}`, `src/client/engine/engine/helper/helper_win.{h,cpp}`, `xrayconnection.cpp`
• گام‌ها: SNTP ساده (UDP 123، بسته‌ی ۴۸ بایتی، timeout ۲۵۰۰ms) به `time.cloudflare.com` → `ir.pool.ntp.org` → HTTPS HEAD Date از `https://www.cloudflare.com/cdn-cgi/trace` (WinHTTP). سه خروجی SPEC §4.3 مرحله‌ی ۲. اگر فایروال Always-on فعال باشد و چک timeout شود، `NetworkUnavailableOrTimeout` گزارش شود نه skew.
• تأیید: تست واحد با mock زمان: drift ۴۵s → `ClockSkewExceeded`؛ همه timeout → `NetworkUnavailableOrTimeout`. INSTALL_VM: ساعت VM را ۲ دقیقه جلو ببر → banner هشدار در UI.
• وابسته به: P3-T11

P3-T13 — `SystemProxy` transport [VERIFIED per CONF-006]
• بخوان: `src/client/engine/engine/proxy/{autodetectproxy_win,proxyservercontroller}.{h,cpp}` (**توجه طبق `CONF-006`**: کد فعلی فقط auto-detect خواندنی است و نویسنده‌ی رجیستری SystemProxy وجود ندارد)
• بنویس: `src/client/engine/engine/proxy/systemproxy_win.{h,cpp}` (جدید، با `HKCU\Software\Microsoft\Windows\CurrentVersion\Internet Settings` snapshot و `InternetSetOptionW(39/37)`), `xrayconnection.cpp` (شاخه‌ی انتخاب صریح `TransportMode::SystemProxy`), `CMakeLists.txt`
• گام‌ها: snapshot کلیدهای `Internet Settings` کاربر فعال → تنظیم `ProxyEnable=1`, `ProxyServer="http=127.0.0.1:10809;socks=127.0.0.1:10808"`, `ProxyOverride=".ir;localhost;127.;10.;192.168.;<local>"` → `InternetSetOptionW` 39 و 37. rollback → بازگردانی دقیق snapshot. هیچ downgrade خودکار از TUN به SystemProxy؛ فقط انتخاب صریح کاربر.
• تأیید: INSTALL_VM: حالت SystemProxy → Edge از tunnel عبور کند؛ Disconnect → `reg query` برابر snapshot.
• وابسته به: P3-T12

P3-T14 — تست‌های یکپارچه‌ی امنیتی (SPEC §12.2، زیرمجموعه‌ی فاز ۳) [VERIFIED per SEC-001 & OPEN-001]
• بنویس: `docs/agent/p3_integration_results.md`, اسکریپت‌های کمکی در `tools/vmtest/`
• گام‌ها: روی VM Windows 10 22H2، هر کدام ۳ بار (تا پیش از rename فاز ۵ نام سرویس `WindscribeService.exe` و مسیر نصب `C:\Program Files\Windscribe\` است):
  1. **Kill-switch در crash (`SEC-001`)**: `taskkill /f /im WindscribeService.exe` حین اتصال → Wireshark روی host: **صفر بسته** از VM به اینترنت (چون `FwpmEngineOpen0` بدون `FWPM_SESSION_FLAG_DYNAMIC` است و فایروال باید **fail-closed** بماند). همچنین بررسی رفتار در صورت ری‌استارت خودکار سرویس توسط SCM (`Helper::onInit()`).
  2. **نشت DNS**: حین اتصال، `nslookup example.com 8.8.8.8` از cmd → شکست؛ Wireshark: هیچ بسته‌ی پورت 53 از VM به جز از `xray.exe`.
  3. **IPv6**: `test-ipv6.com` → `0/10`.
  4. **TOCTOU**: حین اتصال `copy /y other.exe "C:\Program Files\Windscribe\bin\xray.exe"` → `access denied` / `sharing violation`.
  5. **Rollback**: در کانفیگ تست پورت tun را عمداً اشغال کن → اتصال شکست، `netsh wfp show filters` بدون قوانین Xray، `route print` برابر حالت اولیه، `tasklist` بدون xray.
  6. **Secret on disk**: جست‌وجوی UUID روی دیسک (به جز `profiles.dat`) → خالی.
• تأیید: جدول نتایج با PASS/FAIL برای ۶ × ۳.
• بازبینی انسانی: بله (الزامی)
• وابسته به: P3-T13

P3-T15 — بستن فاز ۳ [VERIFIED]
• `BUILD`, `TEST_ENGINE`, `TEST_HELPER`, `TEST_NEW`, `INSTALL_VM`, `SMOKE`, `P3-T14` همه سبز. tag `aeroshield-p3`. به‌روزرسانی `docs/ENGINEERING_SPEC.md` با همه‌ی انحراف‌های ثبت‌شده در `docs/agent/DECISIONS.md`. بازبینی انسانی: بله.

5. چرخه‌ی اصلاح خطا

build/test شکست خورد
  │
  ├─ خطای کامل را بخوان (نه فقط خط آخر). فایل و شماره خط را پیدا کن.
  ├─ اگر «undeclared identifier / no member named»: header واقعی را دوباره باز کن. ۸۰٪ خطاها اینجاست.
  ├─ اگر linker error: CMakeLists همان target را بخوان؛ فایل جدید را add کرده‌ای؟
  ├─ اگر تست قدیمی مخزن شکست: تغییر خودت را revert کن و ببین سبز می‌شود. اگر بله، تغییرت رفتار موجود را عوض کرده → NEEDS_HUMAN.
  ├─ یک تغییر، یک build. دو چیز را همزمان عوض نکن.
  ├─ تلاش ۱ → تلاش ۲ → تلاش ۳
  └─ پس از ۳: STATUS: BLOCKED، خروجی کامل خطا، سه چیزی که امتحان کردی، فرضیه‌ات. متوقف شو.

ممنوع در حین اصلاح: غیرفعال کردن تست، #if 0، کامنت کردن static_assert، اضافه کردن -fpermissive یا معادل MSVC، حذف const.

6. چک‌لیست بازبینی انسانی

برای هر task با «بازبینی انسانی: بله» ناظر این موارد را چک می‌کند:

پرسش	taskهای مرتبط
1	هیچ قانون WFP موجود حذف یا تغییر وزن نشده و قوانین جدید Xray در مقیاس ۰ تا ۸ (`SEC-001`) بدون تضعیف بلاک‌های LAN/DNS/in-tunnel هستند؟	P3-T08
2	هیچ sublayer یا session WFP جدید ساخته نشده و `FwpmEngineOpen0` غیر-dynamic (fail-closed) باقی مانده؟	P3-T08
3	رشته‌های پروفایل در helper با `ProfileValidator::tryValidate` (C++17 STL بدون Qt، `SEC-002`) دوباره validate می‌شوند؟	P3-T06
4	هیچ `QString::arg` / `+` یا الحاق رشته‌ی دستی برای ساخت JSON (باید `rapidjson::Document`/`Writer` باشد) یا command line از داده‌ی پروفایل وجود ندارد؟	P3-T02, T05, T06
5	Job Object قبل از `ResumeThread` assign شده؟	P3-T05
6	handle فایل integrity تا `XrayStop` باز می‌ماند؟	P3-T03, T06
7	در build غیر dev-mode، caller با مسیر اشتباه/SID نامعتبر/Session 0 رد می‌شود (با `QueryFullProcessImageNameW` + `GetFinalPathNameByHandleW` بدون الزام سخت Active Console، `SEC-003`)؟	P3-T07
8	`simple_xor_crypt` برای هیچ داده‌ی جدیدی استفاده نشده؟	P2-T07
9	`profiles.dat` هیچ plaintext ندارد؟ (تست T07)	P2-T07
10	هیچ downgrade خودکار TUN → SystemProxy در کد؟ (grep SystemProxy در `xrayconnection.cpp` فقط در شاخه‌ی انتخاب کاربر)	P3-T10, T13
11	`rollback()` idempotent است (دو بار صدا زدن crash نمی‌کند)؟	P3-T10
12	هیچ دامنه‌ی Windscribe یا تماس ابری `wsnet` در کد جدید باقی نمانده؟ (`OPEN-002`)	همه
13	تست crash-behaviour (`SEC-001`: fail-closed پس از `taskkill /f` به دلیل non-dynamic WFP session) و رفتار ری‌استارت SCM (`Helper::onInit()`) در P3-T14 تأیید و ثبت شده؟	P3-T14

7. قالب prompt برای هر task

به agent این را بده (جای {...} را پر کن):

You are implementing task {TASK_ID} of PLAYBOOK.md for the AeroShield fork of Windscribe Desktop-App (tag v2.26.6, branch aeroshield/main).

Context files to load now, in this order:
1. docs/PLAYBOOK.md — section 1 (rules) and the block for {TASK_ID} only
2. docs/ENGINEERING_SPEC.md — section(s) {SPEC_SECTIONS}
3. docs/agent/REPO_MAP.md
4. docs/agent/DECISIONS.md
5. docs/agent/PROGRESS.md — last 2 entries only

Hard rules for this task:
- Read every file in the task's "بخوان" list BEFORE writing any code. Quote the exact signatures you will call.
- Write only to files in the "بنویس" list.
- Do not touch any file listed in PLAYBOOK section 1.3.
- One commit. Message: "[{TASK_ID}] {short summary}".
- Run the verify command exactly as written. Paste the raw last 20 lines of its output.
- Maximum 3 build-fix attempts. After the third failure, stop and report BLOCKED.
- If the task is marked "بازبینی انسانی: بله", end with STATUS: NEEDS_HUMAN and do not proceed to the next task.

Deliver the report in the exact format of PLAYBOOK section 1.4 and append it to docs/agent/PROGRESS.md.

8. چیزهایی که این PLAYBOOK عمداً پوشش نمی‌دهد

• فاز ۴ (IranAttemptStrategy، classifier، صف یادگیرنده) و فاز ۵ (code signing، updater امضاشده، تست میدانی): پس از بستن فاز ۳ و به‌روزرسانی REPO_MAP نوشته می‌شود، چون بخش عمده‌ی فرض‌ها درباره‌ی classifyconnecterror و attemptstrategy باید با کد واقعی تطبیق داده شود.
• ساخت سرورهای تست (VLESS+Reality، ws+TLS پشت CDN، Trojan+grpc): کار انسانی خارج از مخزن؛ قبل از P3-T06 باید آماده باشند.
• خرید گواهی code signing: قبل از فاز ۵.

9. گام‌های بعدی

1. **انجام‌شده**: `P0-T02` تا `P0-T05` (`REPO_MAP.md`, `PROGRESS.md`, `DECISIONS.md`, `.github/CODEOWNERS`) و تصمیم‌گیری انسانی همه‌ی موارد امنیتی/معماری (`SEC-001..SEC-005`, `OPEN-001..OPEN-003`, `OPEN-005`, `OPEN-006`).
2. **انسان (`OPEN-004`)**: آماده‌سازی ماشین Windows 10/11 + VM Windows 10 22H2 (با Wireshark روی host)، اجرای `P0-T01` (`install_openvpn_dco`, `install_wintun`, `build_all --dev-mode`, `INSTALL_VM`, `SMOKE`) و ارسال خروجی برای ثبت در `PROGRESS.md`؛ همچنین قرار دادن نسخه و SHA-256 رسمی Xray برای `P0-T09`.
3. **agent (پس از سبز شدن `P0-T01`)**: اجرای `P0-T09` و `P0-T10` (`P0-T06`..`P0-T08` طبق `OPEN-001` و `SEC-004` به فاز ۵ موکول شده‌اند)، سپس شروع فاز ۱ از `P1-T01`.
4. **انسان**: آماده‌سازی سه سرور تست (VLESS+Reality، ws+TLS پشت CDN، Trojan+gRPC) تا پیش از `P3-T06`.
