PLAYBOOK.md — AeroShield (Windscribe Fork + Xray Engine)
راهنمای اجرا برای AI Coding Agent — فازهای ۰ تا ۳

نسخه: 1.0 — ۱۲ آذر ۱۴۰۵
سند مرجع: ENGINEERING_SPEC v3 (از این پس «SPEC»)
مبنای fork: Windscribe/Desktop-App تگ v2.26.6
مخاطب: agent کدنویس (Claude Code، Codex، Cursor Agent یا مشابه) + مهندس ناظر انسانی

0. خلاصه

این سند می‌گوید SPEC را با چه ترتیبی، با چه دستوری و با چه معیار قبولی پیاده کنید. ۳۸ task اتمی در ۴ فاز، هر کدام با فایل‌های مجاز برای خواندن و نوشتن، دستور تأیید و تعریف «انجام شد». هیچ task بدون تأیید سبز بسته نمی‌شود. هر task یک commit است. taskهایی که به WFP، سرویس SYSTEM یا DPAPI دست می‌زنند قبل از merge بازبینی انسانی می‌خواهند.

نکته‌ی مهم: نام فایل‌ها و پوشه‌ها در این سند از ساختار واقعی مخزن گرفته شده، ولی نام کلاس‌ها، امضای توابع و enumها را من نمی‌دانم و حدس نزده‌ام. هر جا نوشته‌ام «از header واقعی بخوان»، یعنی دقیقاً همین: agent باید فایل را باز کند و سپس کد بنویسد.

1. قوانین کار (برای agent، بدون استثنا)

1.1 قوانین سخت
1. هیچ API را بدون خواندن header واقعی صدا نزن. قبل از استفاده از هر کلاس یا تابع موجود در مخزن، فایل .h آن را بخوان و امضای دقیق را در گزارش task نقل کن.
2. هر task = یک commit. پیام commit: [P<فاز>-T<شماره>] <خلاصه>. مثلاً [P2-T04] Add VlessUriParser with tests.
3. قبل از اعلام «انجام شد» دستور تأیید را اجرا کن و خروجی واقعی آن را (نه خلاصه‌اش) در گزارش بیاور.
4. فایل‌های ممنوع (بخش ۱.۳) را تغییر نده. اگر فکر می‌کنی باید تغییر کنند، متوقف شو و بپرس.
5. kill-switch، سرویس یا pipe دوم نساز. همه‌ی الزامات امنیتی داخل src/helper/windows/ و src/client/engine/engine/ موجود پیاده می‌شوند.
6. هیچ رشته‌ای از پروفایل کاربر با string concatenation وارد JSON یا command line نمی‌شود. فقط QJsonDocument / QJsonObject و آرگومان‌های جداگانه.
7. هیچ secret روی دیسک. UUID، password، publicKey فقط در حافظه یا داخل profiles.dat رمزشده.
8. حداکثر ۳ تلاش برای رفع خطای build در یک task. پس از سومین شکست، متوقف شو، خطای کامل را گزارش کن و بپرس.
9. تغییر در CMakeLists.txt فقط برای افزودن فایل جدید. هیچ flag یا dependency بدون تأیید.
10. کد macOS و Linux را دست نزن، حتی اگر warning بدهد. اگر تغییری در کد مشترک، build آن‌ها را می‌شکند، با #ifdef Q_OS_WIN محافظت کن.

1.2 قوانین context
• برای هر task فقط فایل‌های ستون «بخوان» را باز کن، به‌علاوه‌ی هر header که مستقیماً از آن‌ها include شده و نیاز داری.
• کل مخزن را grep نکن مگر task صراحتاً بگوید.
• اگر فایلی که باید بخوانی بیش از ۱۵۰۰ خط است، اول فقط declarationها (.h) را بخوان، بعد فقط توابع مرتبط را از .cpp.
• در ابتدای هر task این ۴ فایل همیشه در context باشند: PLAYBOOK.md (همین سند، فقط task فعلی)، SPEC.md بخش مرتبط، docs/agent/REPO_MAP.md (خروجی P0-T05)، docs/agent/PROGRESS.md.

1.3 فایل‌های ممنوع (read-only تا پایان فاز ۳)
مسیر	دلیل
src/helper/windows/fwpm_wrapper.{h,cpp}	هسته‌ی WFP؛ تغییر = ریسک نشت
src/helper/windows/ipv6_firewall.{h,cpp}	تغییر لازم نیست؛ block کامل می‌ماند
src/helper/windows/firewallonboot.{h,cpp}	فقط پیش‌فرض خاموش می‌شود (در تنظیمات، نه کد)
src/helper/windows/win32service.{h,cpp}	فقط P0-T07 با تأیید انسانی
src/helper/windows/openvpn/, wireguard/, split_tunneling/	بدون تغییر
src/client/common/utils/executable_signature/ به جز executable_signature_defs.h	امضا
src/installer/	تا فاز ۵
هر چیزی زیر src/client/gui/ خارج از taskهای UI فاز ۲	جلوگیری از پراکندگی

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

2. محیط و دستورات پایه

2.1 نصب (یک‌بار، توسط انسان یا agent با دسترسی shell)
# پیش‌نیاز: VS2022 Community (C++ workload), Python 3.11, CMake 3.28+, Ninja 1.10.2+, Windows 11 SDK 10.0.22000, Git
git clone https://github.com/Windscribe/ws-vcpkg-registry.git C:\dev\ws-vcpkg-registry
C:\dev\ws-vcpkg-registry\install-vcpkg\vcpkg_install.bat C:\dev\vcpkg
setx VCPKG_ROOT C:\dev\vcpkg

git clone https://github.com/Windscribe/Desktop-App.git C:\dev\aeroshield
cd C:\dev\aeroshield
git checkout v2.26.6
git checkout -b aeroshield/main
python3 -m pip install -r tools\requirements.txt

cd tools\deps
install_openvpn_dco
install_wintun
cd ..
build_all --dev-mode
زمان build اول: تخمین ۴۵ تا ۹۰ دقیقه روی Xeon E5-2670 v3 (vcpkg بخش عمده). buildهای بعدی incremental: ۲ تا ۱۰ دقیقه.
خروجی: نصب‌کننده در build-exe\.

2.2 دستورات استاندارد تأیید
نام	دستور	معنی موفقیت
BUILD	cd tools && build_all --dev-mode	exit code 0 و فایل جدید در build-exe\
BUILD_FAST	build incremental با ninja روی پوشه‌ی build که build_all می‌سازد (مسیر دقیق را از خروجی اولین BUILD ثبت کن در REPO_MAP.md)	exit code 0
TEST_ENGINE	اجرای باینری تست موجود در src/client/engine/engine/connectionmanager/tests/ (نام دقیق از CMakeLists همان پوشه)	همه‌ی تست‌ها PASS
TEST_HELPER	اجرای تست‌های src/helper/windows/tests/	PASS
TEST_NEW	ctest -R AeroShield (تست‌های جدید ما با prefix AeroShield)	PASS
INSTALL_VM	نصب build-exe\*.exe روی VM Windows 10 22H2 و اجرای سناریو	طبق task
SMOKE	اجرای اپ روی VM، بدون crash تا ۶۰ ثانیه، لاگ بدون FATAL	طبق task

2.3 لاگ‌ها (برای debugging)
• کلاینت: C:\Users\<user>\AppData\Local\Windscribe\Windscribe2\ (پس از P0-T06 → ...\AeroShield\AeroShield\)
• سرویس: <install_path>\windscribeservice.log (پس از P0-T07 → aeroshieldservice.log)
• نصب‌کننده: C:\ProgramData\Windscribe\installer.log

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

P0-T01 — Build سبز نسخه‌ی دست‌نخورده
• هدف: اثبات اینکه محیط درست است، قبل از هر تغییر.
• بخوان: README.md, tools/build_all (فقط help و بخش Windows)
• بنویس: هیچ
• گام‌ها: اجرای ۲.۱ کامل. ثبت زمان build، مسیر پوشه‌ی build، نام فایل خروجی.
• تأیید: BUILD سپس INSTALL_VM + SMOKE
• انجام شد یعنی: اپ Windscribe اصلی روی VM باز می‌شود و به صفحه‌ی login می‌رسد.
• بازبینی انسانی: خیر
• وابسته به: —

P0-T02 — ساختار docs/agent
• بخوان: هیچ
• بنویس: docs/agent/PROGRESS.md, docs/agent/REPO_MAP.md (خالی با سرفصل), docs/agent/DECISIONS.md, .github/CODEOWNERS (مسیرهای حساس → reviewer انسانی)
• تأیید: git status فقط این فایل‌ها
• انجام شد یعنی: commit شده.
• وابسته به: T01

P0-T03 — نقشه‌برداری helper ویندوز
• هدف: مستند کردن APIهای واقعی سرویس که در فاز ۳ استفاده می‌شوند.
• بخوان: src/helper/windows/helper.h, process_command.h, firewallfilter.h, firewall_incremental.h, wfp_utils.h, dns_firewall.h, apps_ids.h, executecmd.h, utils.h, network_validation.h, CMakeLists.txt
• بنویس: docs/agent/REPO_MAP.md بخش «helper/windows»
• گام‌ها: برای هر header: نام کلاس‌ها، توابع عمومی با امضای کامل، enum دستورات (در process_command.h یا جایی که دستورات IPC تعریف شده‌اند)، نحوه‌ی ثبت یک دستور جدید (الگوی یک دستور موجود مثل مربوط به OpenVPN را خط به خط دنبال کن: کجا enum است، کجا serialize می‌شود، کجا dispatch می‌شود، کجا اجرا می‌شود).
• تأیید: بازبینی دستی: REPO_MAP باید برای «افزودن دستور جدید به helper» یک چک‌لیست ۵ تا ۸ مرحله‌ای با نام فایل و تابع دقیق داشته باشد.
• انجام شد یعنی: چک‌لیست موجود و هر مورد به شماره خط ارجاع می‌دهد.
• وابسته به: T02

P0-T04 — نقشه‌برداری سمت engine برای helper و connectors
• بخوان: src/client/engine/engine/helper/ihelperbackend.h, helperbackend_win.h, helper_win.h, helper_base.h; src/client/engine/engine/connectionmanager/connectors/iconnection.h, iconnectionfactory.h, connectionfactory.h, connectionplatformpolicy.h, iconnectionplatformpolicy.h; connectionmanager.h, connectrequest.h, classifyconnecterror.h
• بنویس: REPO_MAP.md بخش «engine: helper backend» و «engine: connectors»
• گام‌ها: مستند کن: (الف) چطور engine یک دستور به helper می‌فرستد (interface → backend_win → pipe)؛ (ب) interface IConnection با همه‌ی متدهای مجازی و signalها؛ (ج) ConnectionFactory چطور نوع اتصال را انتخاب می‌کند و چه enum/typeای برای protocol استفاده می‌شود؛ (د) ClassifyConnectError چه enum خروجی دارد.
• تأیید: REPO_MAP برای «افزودن connector جدید» چک‌لیست با نام فایل و تابع دقیق دارد.
• وابسته به: T03

P0-T05 — نقشه‌برداری attempt strategy، locations و وابستگی API
• بخوان: src/client/engine/engine/connectionmanager/attemptstrategy/*.h, src/client/engine/engine/customconfigs/ (فقط headers), src/client/engine/engine/locationsmodel/ (headers), src/client/engine/engine/apiresources/ (headers), src/client/engine/engine/bridgeapi/ (headers), src/client/engine/engine/engine.h
• بنویس: REPO_MAP.md بخش «attempt strategy», «custom configs», «API coupling»
• گام‌ها: (الف) IConnectionAttemptStrategy و ConnectionAttemptStrategyFactory: چطور یک استراتژی جدید ثبت می‌شود؛ CustomConfigConnectionAttemptStrategy را به‌عنوان الگوی نزدیک‌ترین مورد خط به خط بخوان. (ب) customconfigs: چطور کانفیگ کاربر به ConnectRequest تبدیل می‌شود؛ این الگوی اصلی ما برای پروفایل‌های Xray است. (ج) لیست همه‌ی فایل‌هایی در engine/ که از apiresources یا bridgeapi include می‌کنند: grep -rl "apiresources\|bridgeapi" src/client/engine/ src/client/gui/ | wc -l و لیست کامل.
• تأیید: جدول «فایل → تعداد ارجاع به API» در REPO_MAP؛ تصمیم اولیه برای هر فایل: حذف / انتزاع / نگه‌داری.
• بازبینی انسانی: بله (این جدول نقشه‌ی فاز ۱ است)
• وابسته به: T04

P0-T06 — تغییر نام محصول و مسیرهای داده
• بخوان: src/client/CMakeLists.txt, src/helper/windows/version.rc.in, هر فایلی که grep -rn "Windscribe2\|AppData" src/client/common/ src/client/engine/ --include=.h --include=.cpp برمی‌گرداند (فقط برای یافتن ثابت نام پوشه‌ی داده)
• بنویس: ثابت‌های نام محصول و پوشه‌ی داده (معمولاً یک یا دو فایل)؛ version.rc.in
• گام‌ها: نام نمایشی → AeroShield؛ پوشه‌ی داده → %LocalAppData%\AeroShield\AeroShield. نام سرویس و pipe را در این task عوض نکن (T07).
• تأیید: BUILD + INSTALL_VM: لاگ کلاینت در مسیر جدید ایجاد شود.
• وابسته به: T05

P0-T07 — تغییر نام سرویس، pipe و مسیر نصب
• بخوان: src/helper/windows/win32service.{h,cpp}, src/helper/windows/main.cpp, src/client/engine/engine/helper/helperbackend_win.cpp, src/client/engine/engine/helper/installhelper_win.cpp, src/installer/ (فقط grep برای نام سرویس و مسیر نصب، بدون تغییر در installer)
• بنویس: win32service.cpp (فقط نام سرویس و نام نمایشی), helperbackend_win.cpp (فقط نام pipe), installhelper_win.cpp
• گام‌ها: نام سرویس → AeroShieldService؛ نام pipe → \\.\pipe\AeroShieldService؛ مسیر نصب پیش‌فرض → C:\Program Files\AeroShield (اگر در installer hardcode است، فقط در DECISIONS.md ثبت کن و installer را دست نزن؛ در فاز ۵ انجام می‌شود).
• تأیید: BUILD + INSTALL_VM: sc query AeroShieldService → RUNNING؛ اپ به سرویس متصل شود (لاگ کلاینت بدون خطای helper).
• بازبینی انسانی: بله
• وابسته به: T06

P0-T08 — غیرفعال کردن Windscribe برای سازگاری: executable_signature در dev-mode
• بخوان: src/client/common/utils/executable_signature/executable_signature_defs.h
• بنویس: همان فایل
• گام‌ها: WINDOWS_CERT_SUBJECT_NAME → "AeroShield" (placeholder تا خرید گواهی). در DECISIONS.md ثبت کن که تا فاز ۵ فقط --dev-mode معتبر است.
• تأیید: BUILD
• وابسته به: T07

P0-T09 — اسکریپت نصب Xray
• بخوان: tools/deps/install_wintun* (به‌عنوان الگو), tools/build_all (بخشی که build-libs را به installer کپی می‌کند)
• بنویس: tools/deps/install_xray.py (یا همان پسوند install_wintun), tools/deps/xray_version.txt
• گام‌ها: دانلود release مشخص Xray-windows-64.zip از XTLS/Xray-core (نسخه و SHA-256 را انسان در xray_version.txt می‌گذارد؛ agent حدس نزند)، بررسی SHA-256، استخراج xray.exe, geoip.dat, geosite.dat به build-libs/xray/. سپس build_all را طوری تغییر بده که این سه فایل به bin\ در خروجی نصب کپی شوند (به همان روشی که wintun کپی می‌شود).
• تأیید: BUILD + INSTALL_VM: dir "C:\Program Files\AeroShield\bin\xray.exe" موجود؛ xray.exe version اجرا شود.
• وابسته به: T08

P0-T10 — بستن فاز ۰
• بنویس: PROGRESS.md
• تأیید: BUILD, TEST_ENGINE, TEST_HELPER, INSTALL_VM, SMOKE همگی سبز.
• انجام شد یعنی: tag aeroshield-p0 روی commit.
• بازبینی انسانی: بله

فاز ۱ — حذف وابستگی API و اجرای بدون حساب (هفته ۳ تا ۴)

P1-T01 — تعریف IBackendProvider
• بخوان: REPO_MAP.md بخش API coupling؛ headerهای apiresources/ که در T05 «انتزاع» علامت خورده‌اند
• بنویس: src/client/engine/engine/backendprovider/ibackendprovider.h, CMakeLists.txt همان سطح (فقط add)
• گام‌ها: interface مطابق SPEC بخش ۹.۱، با انواع Qt موجود (اگر QFuture در مخزن استفاده نمی‌شود، از signal/slot استفاده کن و در DECISIONS ثبت کن).
• تأیید: BUILD_FAST
• وابسته به: P0-T10

P1-T02 — LocalBackendProvider (stub)
• بنویس: backendprovider/localbackendprovider.{h,cpp}
• گام‌ها: fetchProfiles لیست خالی؛ checkConnectivity سه URL از SPEC ۸.۶ (دو placeholder + cloudflare trace)؛ checkUpdate همیشه «به‌روز»؛ requiresAccount = false.
• تأیید: BUILD_FAST + تست واحد AeroShieldLocalBackendProviderTest
• وابسته به: T01

P1-T03 — حذف جریان login از Engine
• بخوان: engine.{h,cpp} (فقط توابع مربوط به login/session/account که T05 لیست کرده), connectstatecontroller/ headers
• بنویس: engine.cpp, engine.h
• گام‌ها: مسیر startup را طوری تغییر بده که وقتی provider->requiresAccount() == false است، مستقیم به حالت «آماده‌ی اتصال» برود. کد login را حذف نکن؛ فقط bypass کن (حذف در T06).
• تأیید: BUILD + INSTALL_VM: اپ بدون صفحه‌ی login به صفحه‌ی اصلی برسد (حتی اگر لیست خالی است).
• بازبینی انسانی: بله
• وابسته به: T02

P1-T04 — قطع locationsmodel از API
• بخوان: locationsmodel/ headers, نقاط فراخوانی در engine.cpp
• بنویس: locationsmodel/ فقط فایل‌هایی که T05 «انتزاع» زده؛ engine.cpp
• گام‌ها: منبع داده‌ی مدل → IBackendProvider::fetchProfiles. ساختار داخلی مدل را حفظ کن (UI به آن وابسته است). یک آیتم dummy بساز تا UI چیزی نشان دهد.
• تأیید: BUILD + INSTALL_VM: لیست با آیتم dummy نمایش داده شود.
• وابسته به: T03

P1-T05 — قطع testvpntunnel, autoupdater, dohdata از دامنه‌های Windscribe
• بخوان: testvpntunnel.{h,cpp}, autoupdater/ headers, src/helper/windows/dohdata.{h,cpp}
• بنویس: همان‌ها
• گام‌ها: URLها → provider یا ثابت‌های ما؛ dohdata → 1.1.1.1 و dns.google (فقط داده، نه منطق).
• تأیید: grep -rn "windscribe\.com\|windscribe\.net" src/client/engine src/helper/windows → فقط در comment یا فایل‌های علامت‌خورده‌ی «حذف در T06».
• وابسته به: T04

P1-T06 — حذف ماژول‌های وابسته به API
• بخوان: جدول T05
• بنویس: حذف apiresources/, bridgeapi/, بخش‌های R.O.B.E.R.T.، صفحات login/signup در src/client/gui/ (فقط فایل‌هایی که جدول «حذف» زده)؛ CMakeLists.txtها
• گام‌ها: یکی‌یکی حذف، بعد از هر حذف BUILD_FAST. اگر حذفی زنجیره‌ی بیش از ۵ فایل دیگر را می‌شکند، آن را به «انتزاع» برگردان و ثبت کن.
• تأیید: BUILD, TEST_ENGINE, INSTALL_VM, SMOKE
• بازبینی انسانی: بله
• وابسته به: T05

P1-T07 — تنظیم پیش‌فرض‌ها
• بخوان: فایل تنظیمات پیش‌فرض engine/gui (از REPO_MAP؛ grep firewall در src/client/common/types/)
• بنویس: همان
• گام‌ها: Firewall on boot = off؛ Firewall mode = Automatic؛ Connection mode = Auto.
• تأیید: INSTALL_VM: تنظیمات پیش‌فرض در UI مطابق باشد.
• وابسته به: T06

P1-T08 — بستن فاز ۱
• تأیید کامل مثل P0-T10؛ tag aeroshield-p1. بازبینی انسانی: بله.

فاز ۲ — مدل پروفایل، parserها، ذخیره‌سازی، UI حداقلی (هفته ۵ تا ۶)

P2-T01 — VpnProfile و ثابت‌ها
• بخوان: src/client/common/types/ (الگوی structهای موجود، مثلاً نوع کانفیگ custom)
• بنویس: src/client/common/profile/vpnprofile.h, profileconstants.h, CMakeLists.txt
• گام‌ها: مطابق SPEC ۵.۱. فقط داده، بدون منطق. operator== و serialize به/از QCborMap.
• تأیید: BUILD_FAST + تست AeroShieldVpnProfileTest (round-trip CBOR)
• وابسته به: P1-T08

P2-T02 — ProfileValidator
• بنویس: src/client/common/profile/profilevalidator.{h,cpp}, tests/profilevalidator_test.cpp
• گام‌ها: نگاشت یک‌به‌یک از جدول SPEC ۵.۲. امضا: static bool tryValidate(const VpnProfile& in, VpnProfile& normalized, QString& error). ۴۰ تست حداقل: ۱۲ مثبت (هر protocol × security معتبر)، ۲۸ منفی (یکی برای هر سطر جدول + injection در sni, path, serverAddress با ", \, \n, ://, @).
• تأیید: TEST_NEW → ۴۰+ PASS
• بازبینی انسانی: بله (مرز اعتماد)
• وابسته به: T01

P2-T03 — VlessUriParser
• بنویس: src/client/common/profile/parsers/iprofileuriparser.h, vlessuriparser.{h,cpp}, تست
• گام‌ها: فرمت vless://<uuid>@<host>:<port>?<query>#<name>. query keys: security, sni, pbk, sid, fp, type, path, host, serviceName, flow, encryption. خروجی را از ProfileValidator عبور بده؛ parser خودش validate نمی‌کند. از QUrl + QUrlQuery استفاده کن.
• تأیید: TEST_NEW: ۱۵ تست شامل IPv6 براکت‌دار، percent-encoded name فارسی، query تکراری، query خالی.
• وابسته به: T02

P2-T04 — VmessUriParser
• بنویس: vmessuriparser.{h,cpp}, تست
• گام‌ها: vmess://<base64 JSON> با کلیدهای v2rayN: v, ps, add, port, id, aid, scy, net, type, host, path, tls, sni, fp. port و aid ممکن است string یا number باشند. base64 خراب → خطا، نه crash.
• تأیید: ۱۲ تست.
• وابسته به: T03

P2-T05 — TrojanUriParser
• بنویس: trojanuriparser.{h,cpp}, تست
• گام‌ها: trojan://<password>@<host>:<port>?<query>#<name>. password percent-decoded.
• تأیید: ۱۰ تست.
• وابسته به: T04

P2-T06 — UniversalProfileParser + SubscriptionParser
• بنویس: universalprofileparser.{h,cpp}, subscriptionparser.{h,cpp}, تست
• گام‌ها: Universal: dispatch بر اساس scheme. Subscription: ورودی QByteArray؛ base64 decode (با و بدون padding، URL-safe)؛ split روی \n و \r\n؛ حداکثر ۵۰۰ خط؛ هر خط نامعتبر → لاگ warning و ادامه؛ خروجی QList<VpnProfile> + QStringList errors. دانلود در این task نیست (T08).
• تأیید: ۱۰ تست شامل ۵۰۱ خط، خط خالی، mixed line endings.
• وابسته به: T05

P2-T07 — ProfileStore (DPAPI)
• بخوان: src/client/engine/engine/customconfigs/ (نحوه‌ی ذخیره‌ی فعلی، فقط برای الگو)؛ src/helper/windows/simple_xor_crypt.h (فقط برای اینکه بدانی چه چیزی را نباید استفاده کنی)
• بنویس: src/client/engine/engine/profilestore/profilestore.{h,cpp}, تست
• گام‌ها: مطابق SPEC ۵.۴. CryptProtectData با CRYPTPROTECT_UI_FORBIDDEN و entropy = "AeroShield.ProfileStore.v1". فایل: %LocalAppData%\AeroShield\AeroShield\profiles.dat. write: به profiles.dat.tmp → ReplaceFileW با backup profiles.dat.bak. تست: round-trip، فایل خراب → لیست خالی + خطا (نه crash)، تأیید اینکه UUID به‌صورت plaintext در فایل نیست (QFile::readAll().contains(uuid) == false).
• تأیید: TEST_NEW
• بازبینی انسانی: بله
• وابسته به: T06

P2-T08 — دانلود subscription
• بخوان: src/client/engine/engine/ هر کلاسی که QNetworkAccessManager یا curl را wrap می‌کند (از REPO_MAP؛ احتمالاً در networkdetectionmanager یا utils)
• بنویس: profilestore/subscriptionfetcher.{h,cpp}
• گام‌ها: فقط https://؛ timeout ۱۰ ثانیه؛ گواهی معتبر الزامی مگر flag allowInsecure؛ نتیجه → SubscriptionParser → merge در ProfileStore با sourceTag = "subscription:<sha1(url)[:8]>"؛ پروفایل‌های قدیمی همان subscription حذف می‌شوند.
• تأیید: BUILD_FAST + تست با سرور HTTP محلی (python http.server با base64 نمونه).
• وابسته به: T07

P2-T09 — اتصال ProfileStore به IBackendProvider
• بنویس: localbackendprovider.cpp, locationsmodel/ (همان فایل‌های P1-T04)
• گام‌ها: fetchProfiles → ProfileStore::load()؛ هر VpnProfile → آیتم مدل با نام، سرور، protocol، sourceTag. آیتم dummy حذف.
• تأیید: INSTALL_VM: پس از قرار دادن یک profiles.dat تستی (ساخته‌شده با تست T07)، لیست پروفایل‌ها در UI دیده شود.
• وابسته به: T08

P2-T10 — UI: صفحه‌ی Profiles (حداقلی)
• بخوان: src/client/gui/ فقط پوشه‌ی تنظیمات که صفحه‌ی «Custom config» یا نزدیک‌ترین صفحه را دارد (از REPO_MAP)
• بنویس: src/client/gui/<preferences>/profiles/ (جدید)؛ ثبت صفحه در منوی تنظیمات
• گام‌ها: سه عمل: Paste URI (از clipboard → Universal parser → validator → store)، Import file (.txt با چند URI)، Delete. بدون QR در این فاز. خطاها با پیام validator نمایش داده شوند.
• تأیید: INSTALL_VM: paste یک vless:// معتبر → در لیست ظاهر شود؛ paste نامعتبر → پیام خطا، بدون crash.
• وابسته به: T09

P2-T11 — UI: صفحه‌ی Subscriptions (حداقلی)
• بنویس: src/client/gui/<preferences>/subscriptions/
• گام‌ها: Add URL، Update now، Delete، نمایش آخرین وضعیت و زمان. Auto-update هر ۶ ساعت با QTimer در engine.
• تأیید: INSTALL_VM با سرور محلی.
• وابسته به: T10

P2-T12 — بستن فاز ۲
• تأیید کامل؛ tag aeroshield-p2. بازبینی انسانی: بله.

فاز ۳ — XrayConnector، دستورات helper، WFP، rollback (هفته ۷ تا ۱۰)

هشدار: از این فاز هر task که src/helper/windows/ را تغییر می‌دهد، قبل از merge بازبینی انسانی الزامی دارد. agent پس از هر یک از این taskها متوقف می‌شود و منتظر تأیید می‌ماند.

P3-T01 — PoC تصمیم: tun2socks یا inbound tun داخلی Xray
• بخوان: مستندات Xray برای inbound tun (نسخه‌ی ثبت‌شده در xray_version.txt)
• بنویس: docs/agent/DECISIONS.md, docs/agent/poc/ (کانفیگ و اسکریپت تست)
• گام‌ها: روی VM، دستی (بدون کد اپ): (الف) xray.exe با inbound tun + wintun؛ (ب) xray.exe socks + tun2socks.exe. برای هر کدام: آیا ترافیک عبور می‌کند، MTU، مصرف CPU، سادگی teardown. اگر (الف) کار می‌کند، انتخاب (الف) است (یک پروسه کمتر، بدون GPL-3).
• تأیید: گزارش در DECISIONS با نتیجه‌ی هر دو.
• بازبینی انسانی: بله (تصمیم معماری)
• وابسته به: P2-T12

P3-T02 — XrayConfigBuilder
• بنویس: src/client/engine/engine/xrayconfig/xrayconfigbuilder.{h,cpp}, تست
• گام‌ها: ورودی: VpnProfile (نرمال‌شده), RoutingMode, TransportMode, تصمیم T01. خروجی: QByteArray JSON مطابق SPEC ۴.۵. فقط QJsonObject. snapshot test برای ۱۲ ترکیب protocol×security×network؛ تست injection: پروفایل با sni = "a\",\"evil\":\"x" → JSON معتبر و evil کلید نشود.
• تأیید: TEST_NEW؛ به‌علاوه هر snapshot با xray.exe -test -c <file> (فقط در تست، فایل موقت، سپس حذف) معتبر باشد.
• بازبینی انسانی: بله
• وابسته به: T01

P3-T03 — manifest یکپارچگی و BinaryIntegrity در helper
• بخوان: src/helper/windows/utils.h, executecmd.h; REPO_MAP چک‌لیست «افزودن دستور»
• بنویس: src/helper/windows/xray/binary_integrity.{h,cpp}, tools/gen_manifest.py, CMakeLists.txt helper
• گام‌ها: gen_manifest.py در build: SHA-256 هر فایل bin\ → bin\manifest.json. (امضای Ed25519 در فاز ۵؛ الان فقط hash.) BinaryIntegrity::openAndVerify(path, expectedSha) فایل را با CreateFileW(..., FILE_SHARE_READ, ...) باز می‌کند، hash می‌گیرد، handle را برمی‌گرداند (باز می‌ماند تا پایان اتصال).
• تأیید: TEST_HELPER + تست جدید: پس از open، تلاش برای نوشتن روی فایل از پروسه‌ی دیگر → ERROR_SHARING_VIOLATION.
• بازبینی انسانی: بله
• وابسته به: T02

P3-T04 — دستور helper: IntegrityCheck
• بخوان: چک‌لیست REPO_MAP «افزودن دستور»؛ process_command.{h,cpp}؛ ihelperbackend.h, helperbackend_win.{h,cpp}, helper_win.{h,cpp}
• بنویس: همان فایل‌ها (فقط افزودن)؛ enum جدید با مقادیر 0x1007
• گام‌ها: دقیقاً الگوی یک دستور موجود. payload: هیچ. پاسخ: ok | failedFile. سمت engine: متد در IHelperBackend + پیاده‌سازی win + stub خالی در mac/linux backend (return false).
• تأیید: BUILD + INSTALL_VM + یک دکمه‌ی موقت debug یا CLI (aeroshield-cli integrity اگر CLI موجود قابل توسعه است) → لاگ سرویس IntegrityCheck ok.
• بازبینی انسانی: بله
• وابسته به: T03

P3-T05 — ProcessJob (Job Object) و XraySupervisor در helper
• بخوان: src/helper/windows/executecmd.{h,cpp} (الگوی اجرای پروسه‌ی فعلی)، openvpn/ (فقط برای دیدن نحوه‌ی supervise؛ بدون تغییر)
• بنویس: src/helper/windows/xray/process_job.{h,cpp}, xray_supervisor.{h,cpp}
• گام‌ها: CreateJobObjectW + JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE + JOB_OBJECT_LIMIT_BREAKAWAY_OK = 0. start(configBytes): CreateProcessW با CREATE_SUSPENDED | CREATE_NO_WINDOW، pipe برای stdin، AssignProcessToJobObject، ResumeThread، نوشتن config، بستن stdin. env: XRAY_LOCATION_ASSET=<bin>. readiness: connect TCP به 127.0.0.1:10808 و 10085 تا ۸ ثانیه. stop(): CloseHandle(job) → پروسه می‌میرد. stdout/stderr → لاگ سرویس با prefix [xray].
• تأیید: TEST_HELPER + تست: start با کانفیگ معتبر → پورت باز؛ stop → tasklist | findstr xray خالی؛ kill شدن پروسه‌ی تست (شبیه‌سازی crash helper) → xray می‌میرد.
• بازبینی انسانی: بله
• وابسته به: T04

P3-T06 — دستور helper: XrayStart / XrayStop / XrayStatus
• بخوان: مثل T04
• بنویس: process_command.{h,cpp}, helper.cpp (dispatch), ihelperbackend.h, helperbackend_win.{h,cpp}, backend mac/linux (stub)
• گام‌ها: payload XrayStart: فیلدهای VpnProfile به‌صورت تایپ‌شده (همان serializer مخزن، نه JSON خام) + routingMode + transportMode. در helper: بار دوم ProfileValidator::tryValidate (کد مشترک از src/client/common/profile/؛ اگر helper به common لینک نمی‌شود، در CMake اضافه کن و ثبت کن) → XrayConfigBuilder (در helper ساخته می‌شود، نه در engine، تا engine هیچ JSON نفرستد) → IntegrityCheck → XraySupervisor::start. هر رشته > ۱۰۲۴ بایت → رد. پاسخ: ok | errorClass + message.
• تأیید: BUILD + INSTALL_VM: از CLI یا debug، XrayStart با پروفایل تست → netstat -an | findstr 10808 LISTENING؛ XrayStop → بسته. curl -x socks5://127.0.0.1:10808 https://www.cloudflare.com/cdn-cgi/trace از VM → IP سرور VPS.
• بازبینی انسانی: بله
• وابسته به: T05

P3-T07 — احراز هویت caller در pipe
• بخوان: src/helper/windows/helper.cpp (بخش accept و خواندن از pipe), win32service.cpp (فقط خواندن), utils.h
• بنویس: src/helper/windows/ipc_auth.{h,cpp}, helper.cpp (فقط یک فراخوانی بعد از accept)
• گام‌ها: مطابق SPEC بخش ۶: GetNamedPipeClientProcessId → OpenProcess(PROCESS_QUERY_LIMITED_INFORMATION) → OpenProcessToken → SID کاربر == SID کاربر session کنسول فعال (WTSQueryUserToken) → ProcessIdToSessionId == WTSGetActiveConsoleSessionId → QueryFullProcessImageNameW == <install_dir>\AeroShield.exe (مقایسه case-insensitive پس از canonicalize با GetFinalPathNameByHandleW). در dev-mode فقط لاگ warning، نه رد، تا debugger و test runner کار کنند؛ در build غیر dev-mode رد کامل. اگر pipe فعلی قبلاً بخشی از این را انجام می‌دهد (در T03 نقشه‌برداری شده)، تکرار نکن، تکمیل کن.
• تأیید: INSTALL_VM: اتصال با یک کلاینت pipe ساختگی (اسکریپت پایتون) در build غیر dev-mode → رد و لاگ؛ اپ اصلی → قبول.
• بازبینی انسانی: بله (الزامی)
• وابسته به: T06

P3-T08 — قوانین WFP برای Xray در firewallfilter
• بخوان: firewallfilter.{h,cpp}, firewall_incremental.h, wfp_utils.{h,cpp}, apps_ids.{h,cpp}, dns_firewall.{h,cpp}; src/client/engine/engine/firewall/ headers
• بنویس: firewallfilter.cpp (فقط افزودن متد/قوانین جدید؛ هیچ قانون موجود حذف یا تغییر وزن داده نشود), process_command برای FirewallXraySet (0x1006)
• گام‌ها: داخل sublayer و transaction موجود: permit ALE_APP_ID = bin\xray.exe وزن ۱۵ روی V4 (از apps_ids برای ساخت app-id)؛ permit remote = 178.22.122.100 port 53 فقط برای همان app-id وزن ۱۳؛ loopback و block catch-all اگر قبلاً هست استفاده کن، نساز. permit روی IP_LOCAL_INTERFACE == tunLuid وزن ۱۴ (LUID از payload). dns_firewall: استثنای app-id xray اضافه شود.
• تأیید: INSTALL_VM + Wireshark روی host Hyper-V: با فایروال فعال و xray در حال اجرا، curl مستقیم از VM بلاک، curl -x socks5://127.0.0.1:10808 عبور؛ nslookup مستقیم بلاک. netsh wfp show filters → قوانین جدید در sublayer موجود، نه sublayer جدید.
• بازبینی انسانی: بله (الزامی)
• وابسته به: T07

P3-T09 — WintunPipeline یا XrayTunInbound (بر اساس T01)
• بخوان: src/helper/windows/wireguard/ (فقط برای دیدن نحوه‌ی ساخت آداپتور wintun و route؛ بدون تغییر), adapters_info.h, src/client/engine/engine/adapterutils_win.h, adaptermetricscontroller_win.h, ikev2route.h
• بنویس: src/helper/windows/tun/tun_pipeline.{h,cpp}, process_command برای TunStart/TunStop
• گام‌ها: LoadLibraryExW(wintun.dll, NULL, LOAD_LIBRARY_SEARCH_DLL_LOAD_DIR | LOAD_LIBRARY_SEARCH_SYSTEM32) با مسیر مطلق bin\. آداپتور AegisTun, 10.255.0.2/30. route: 0.0.0.0/1 و 128.0.0.0/1 روی tun با متریک ۱ (الگوی wireguard مخزن)؛ route استثنا برای IP سرور و 178.22.122.100 روی gateway فیزیکی. اگر T01 = tun2socks: اجرای آن داخل همان Job Object T05. برگرداندن LUID به engine.
• تأیید: INSTALL_VM: پس از XrayStart + TunStart + FirewallXraySet(luid): مرورگر VM به https://www.cloudflare.com/cdn-cgi/trace → IP سرور؛ https://test-ipv6.com → بدون IPv6؛ TunStop → آداپتور حذف، route برگشته (route print مقایسه با snapshot قبل).
• بازبینی انسانی: بله (الزامی)
• وابسته به: T08

P3-T10 — XrayConnection (connector سمت engine)
• بخوان: connectors/iconnection.h, connectionfactory.{h,cpp}, connectionplatformpolicy.{h,cpp}, connectors/wireguard/ (فقط header و متدهای lifecycle به‌عنوان الگو), connectrequest.h
• بنویس: connectors/xray/xrayconnection.{h,cpp}, connectionfactory.cpp (یک case جدید), connectionplatformpolicy.cpp (xray فقط Windows), connectrequest.h (افزودن VpnProfile اختیاری), CMakeLists.txt
• گام‌ها: پیاده‌سازی IConnection با همان signalهایی که wireguard emit می‌کند (نام دقیق از header). startConnect: ترتیب SPEC ۴.۳ با فراخوانی دستورات helper از T04، T06، T08، T09. startDisconnect: rollback() ترتیب معکوس SPEC ۴.۴. هر شکست در هر مرحله → rollback() → signal خطا با ConnectErrorClass موقت (Unknown تا فاز ۴). ClockDriftChecker در این task نیست (T12).
• تأیید: BUILD, TEST_ENGINE (تست‌های قدیمی نشکنند), تست واحد AeroShieldXrayConnectionTest با helper backend mock: ترتیب فراخوانی دستورات دقیقاً Integrity → XrayStart → TunStart → FirewallXraySet؛ شکست در TunStart → XrayStop صدا زده شود و هیچ FirewallXraySet نه.
• بازبینی انسانی: بله
• وابسته به: T09

P3-T11 — اتصال UI: Connect روی پروفایل Xray
• بخوان: connectionmanager.{h,cpp} (مسیر connect تا ConnectionFactory), attemptstrategy/customconfigconnectionattemptstrategy.{h,cpp}, connectionattemptstrategyfactory.cpp
• بنویس: attemptstrategy/xrayprofileattemptstrategy.{h,cpp} (ساده: یک تلاش روی پروفایل انتخاب‌شده، بدون صف؛ صف در فاز ۴), connectionattemptstrategyfactory.cpp, connectionmanager.cpp (حداقل تغییر برای تشخیص پروفایل Xray)
• گام‌ها: وقتی آیتم انتخاب‌شده در locations model یک VpnProfile است → XrayProfileAttemptStrategy → ConnectRequest با پروفایل → ConnectionFactory → XrayConnection. حالت‌های UI (Connecting/Connected/Disconnected) از signalهای موجود.
• تأیید: INSTALL_VM: انتخاب پروفایل VLESS+Reality تست → Connect → وضعیت Connected، IP ماسک‌شده در UI (اگر UI آن را از testvpntunnel می‌گیرد)، مرورگر از tunnel عبور می‌کند؛ Disconnect → همه‌چیز پاک.
• وابسته به: T10

P3-T12 — ClockDriftChecker
• بخوان: هیچ از مخزن (مستقل)
• بنویس: src/helper/windows/xray/clock_drift.{h,cpp}, process_command برای ClockDriftCheck (0x1008), xrayconnection.cpp (فراخوانی قبل از XrayStart؛ نتیجه فقط signal به UI، اتصال ادامه می‌یابد)
• گام‌ها: SNTP ساده (UDP 123، بسته‌ی ۴۸ بایتی، timeout ۲۵۰۰ms) به time.cloudflare.com → ir.pool.ntp.org → HTTPS HEAD Date از https://www.cloudflare.com/cdn-cgi/trace (WinHTTP). سه خروجی SPEC ۴.۳ مرحله‌ی ۲. نکته: در زمان این چک، فایروال هنوز قوانین Xray را ندارد؛ اگر فایروال حالت Always-on است، چک ممکن است timeout شود؛ آن را NetworkUnavailableOrTimeout گزارش کن، نه skew.
• تأیید: تست واحد با mock زمان: drift ۴۵s → ClockSkewExceeded؛ همه timeout → NetworkUnavailableOrTimeout. INSTALL_VM: ساعت VM را ۲ دقیقه جلو ببر → banner هشدار در UI.
• وابسته به: T11

P3-T13 — SystemProxy transport
• بخوان: src/client/engine/engine/proxy/ headers, src/helper/windows/ هر فایلی که registry proxy را می‌نویسد (از REPO_MAP؛ ممکن است در engine باشد نه helper)
• بنویس: xrayconnection.cpp (شاخه‌ی TransportMode::SystemProxy), و در صورت نیاز wrapper کوچک روی کد proxy موجود
• گام‌ها: snapshot کلیدهای Internet Settings کاربر فعال → ProxyEnable=1, ProxyServer="http=127.0.0.1:10809;socks=127.0.0.1:10808", ProxyOverride=".ir;localhost;127.;10.;192.168.;<local>" → InternetSetOptionW 39 و 37. rollback → بازگردانی snapshot. هیچ downgrade خودکار از TUN به SystemProxy؛ فقط انتخاب صریح کاربر.
• تأیید: INSTALL_VM: حالت SystemProxy → Edge از tunnel عبور کند؛ Disconnect → reg query برابر snapshot.
• وابسته به: T12

P3-T14 — تست‌های یکپارچه‌ی امنیتی (SPEC ۱۲.۲، زیرمجموعه‌ی فاز ۳)
• بنویس: docs/agent/p3_integration_results.md, اسکریپت‌های کمکی در tools/vmtest/
• گام‌ها: روی VM، هر کدام ۳ بار:
  1. Kill-switch در crash: taskkill /f /im AeroShieldService.exe حین اتصال → Wireshark روی host: صفر بسته از VM به اینترنت تا راه‌اندازی مجدد سرویس. (انتظار: FWPM_SESSION_FLAG_DYNAMIC فیلترها را پاک می‌کند؛ این یعنی بعد از crash، فایروال باز می‌شود، نه بسته. اگر الزام «fail-closed پس از crash» است، باید از قوانین persistent یا firewallonboot استفاده شود. نتیجه را گزارش کن و تصمیم را به انسان بسپار.)
  2. نشت DNS: حین اتصال، nslookup example.com 8.8.8.8 از cmd → شکست؛ Wireshark: هیچ بسته‌ی پورت 53 از VM به جز از xray.exe.
  3. IPv6: test-ipv6.com → 0/10.
  4. TOCTOU: حین اتصال copy /y other.exe "C:\Program Files\AeroShield\bin\xray.exe" → access denied / sharing violation.
  5. Rollback: در کانفیگ تست پورت tun2socks/tun را عمداً اشغال کن → اتصال شکست، netsh wfp show filters بدون قوانین Xray، route print اولیه، tasklist بدون xray.
  6. Secret on disk: findstr /s /m "<uuid>" C:\* (به جز profiles.dat) → خالی.
• تأیید: جدول نتایج با PASS/FAIL برای ۶ × ۳.
• بازبینی انسانی: بله (الزامی)
• وابسته به: T13

P3-T15 — بستن فاز ۳
• BUILD, TEST_ENGINE, TEST_HELPER, TEST_NEW, INSTALL_VM, SMOKE, T14 همه سبز. tag aeroshield-p3. به‌روزرسانی SPEC با هر انحرافی که در DECISIONS ثبت شده. بازبینی انسانی: بله.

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
1	هیچ قانون WFP موجود حذف یا تغییر وزن نشده؟ git diff firewallfilter.cpp فقط افزودن است؟	P3-T08
2	هیچ sublayer یا session WFP جدید ساخته نشده؟	P3-T08
3	رشته‌های پروفایل در helper دوباره validate می‌شوند؟ (grep tryValidate در helper)	P3-T06
4	هیچ QString::arg / + برای ساخت JSON یا command line از داده‌ی پروفایل؟	P3-T02, T05, T06
5	Job Object قبل از ResumeThread assign شده؟	P3-T05
6	handle فایل integrity تا XrayStop باز می‌ماند؟	P3-T03, T06
7	در build غیر dev-mode، caller با مسیر اشتباه رد می‌شود؟ (لاگ تست T07)	P3-T07
8	simple_xor_crypt برای هیچ داده‌ی جدیدی استفاده نشده؟	P2-T07
9	profiles.dat هیچ plaintext ندارد؟ (تست T07)	P2-T07
10	هیچ downgrade خودکار TUN → SystemProxy در کد؟ (grep SystemProxy در xrayconnection.cpp فقط در شاخه‌ی انتخاب کاربر)	P3-T10, T13
11	rollback() idempotent است (دو بار صدا زدن crash نمی‌کند)؟	P3-T10
12	هیچ دامنه یا نام Windscribe در کد جدید؟	همه
13	تصمیم crash-behaviour (fail-open پس از crash سرویس به دلیل DYNAMIC session) آگاهانه گرفته و ثبت شده؟	P3-T14

7. قالب prompt برای هر task

به agent این را بده (جای {...} را پر کن):

You are implementing task {TASK_ID} of PLAYBOOK.md for the AeroShield fork of Windscribe Desktop-App (tag v2.26.6, branch aeroshield/main).

Context files to load now, in this order:
1. PLAYBOOK.md — section 1 (rules) and the block for {TASK_ID} only
2. SPEC.md — section(s) {SPEC_SECTIONS}
3. docs/agent/REPO_MAP.md
4. docs/agent/PROGRESS.md — last 2 entries only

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

9. گام‌های بعدی (همین هفته)

1. انسان: محیط ۲.۱ را روی یک ماشین build آماده کند و xray_version.txt را با نسخه و SHA-256 رسمی پر کند.
2. انسان: VM Windows 10 22H2 روی Hyper-V با Wireshark روی host.
3. agent: P0-T01 تا P0-T05. پس از T05 توقف برای بازبینی جدول API coupling.
4. انسان: بازبینی T05؛ در صورت نیاز لیست «حذف / انتزاع / نگه‌داری» را اصلاح کند. این جدول تنها ورودی فاز ۱ است.
5. agent: ادامه تا P0-T10.
6. انسان: سه سرور تست را تا پایان فاز ۲ آماده کند.
