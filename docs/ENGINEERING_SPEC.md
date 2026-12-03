ENGINEERING_SPEC.md — AeroShield Windows Client
نسخه ۳: Fork کنترل‌شده‌ی Windscribe Desktop-App + موتور مستقل Xray

وضعیت: پیش‌نویس مهندسی برای شروع پیاده‌سازی
تاریخ: ۱۲ آذر ۱۴۰۵ (3 December 2026)
مبنای fork: Windscribe/Desktop-App تگ v2.26.6 (آخرین commit: 2 Dec 2026)، مجوز GPL-2.0
جایگزین: ENGINEERING_SPEC v2 (AegisCore از صفر با .NET 8 / WPF)

0. خلاصه‌ی اجرایی

هدف: یک کلاینت VPN ویندوزی که روی خطوط مخابرات (TCI) و سایر اپراتورهای ایران با نرخ اتصال بالا کار کند، بدون وابستگی به حساب، API یا سرورهای Windscribe.

تصمیم: به جای نوشتن از صفر، Windscribe Desktop-App را fork می‌کنیم، لایه‌های پایدار آن (سرویس SYSTEM، فایروال WFP، DNS، split tunneling، UI، نصب‌کننده) را نگه می‌داریم، وابستگی API را پشت یک interface می‌بریم، و یک موتور جدید Xray (VLESS+Reality، VMess، Trojan) به‌عنوان connector هفتم در کنار WireGuard، OpenVPN، IKEv2، Stealth و WSTunnel اضافه می‌کنیم.

اعداد کلیدی:
• زبان اصلی: C++17 / Qt 6 (مطابق مخزن)؛ کد جدید .NET نوشته نمی‌شود.
• ۶ فاز پیاده‌سازی، ۱۴ تا ۱۸ هفته با ۲ مهندس C++ ویندوز.
• معیار پذیرش اصلی: اتصال موفق در ≥ ۹۰٪ تلاش‌ها روی ۳ خط مخابرات (ADSL، FTTH، TD-LTE) در ساعات ۲۰ تا ۲۴.
• حذف کامل برند، دامنه و گواهی Windscribe پیش از هر انتشار عمومی.

1. دامنه و محیط هدف

1.1 محیط هدف
مورد	مقدار
سیستم‌عامل	Windows 10 22H2 (Build 19045) و Windows 11؛ حداقل build 17763 مطابق مخزن
معماری	x64 (اولویت)، ARM64 (فاز ۶)
TPM	فرض: ندارد. DPAPI نرم‌افزاری CurrentUser برای ذخیره‌ی پروفایل‌ها
شبکه	DPI فعال، مسدودسازی IP، throttling UDP در ساعات پیک، DNS poisoning، TCP reset روی SNI
ابزار build	Visual Studio 2022، CMake ≥ 3.28، Ninja ≥ 1.10.2، Python 3، vcpkg از ws-vcpkg-registry، Windows 11 SDK 10.0.22000

1.2 داخل دامنه (In scope)
• Fork ویندوزی؛ macOS و Linux حذف نمی‌شوند ولی build و تست نمی‌شوند تا فاز ۶.
• Connector جدید Xray با VLESS (Reality/TLS/none)، VMess، Trojan روی tcp/ws/grpc.
• Subscription import (لینک اشتراک base64 سازگار با v2rayN) و URI import.
• موتور تشخیص نوع مسدودسازی و انتخاب خودکار transport.
• ذخیره‌سازی امن پروفایل، بررسی یکپارچگی باینری، kill-switch بدون نشت، rollback fail-closed.
• حذف وابستگی به API و برند Windscribe.

1.3 خارج از دامنه (Out of scope)
• Backend، پنل مدیریت سرور، پرداخت.
• Hysteria2 / TUIC (فاز بعدی، در بخش ۱۳ به‌عنوان extension point آمده).
• اپ موبایل.

2. چه چیزی از Windscribe نگه می‌داریم، چه چیزی تغییر می‌کند

ساختار فعلی مخزن: src/client، src/helper، src/installer، src/splittunneling، src/utils، src/windscribe-cli.

مسیر در مخزن	وضعیت	توضیح
src/helper/windows/ (win32service, firewallfilter, fwpm_wrapper, ipv6_firewall, dns_firewall, hostsedit, adapters_info, executecmd, process_command)	نگه‌داری + توسعه	سرویس SYSTEM و WFP موجود. دستورات جدید برای Xray اضافه می‌شود
src/helper/windows/openvpn/, wireguard/, split_tunneling/	نگه‌داری	بدون تغییر
src/client/engine/engine/connectionmanager/ (connectors, attemptstrategy, classifyconnecterror)	توسعه	connector جدید XrayConnector و استراتژی تلاش ایرانی
src/client/engine/engine/firewall/, dns/, networkdetectionmanager/, packetsizecontroller	نگه‌داری + تنظیم	قوانین permit برای xray.exe و DNS داخلی
src/client/engine/engine/customconfigs/	توسعه	الگوی موجود برای import کانفیگ؛ پایه‌ی ProfileProvider
src/client/engine/engine/apiresources/, locationsmodel/	انتزاع + جایگزینی	پشت IBackendProvider؛ پیاده‌سازی Windscribe حذف می‌شود
src/client/engine/engine/autoupdater/	جایگزینی	به‌روزرسانی از مخزن خودمان با امضای Ed25519
src/client/engine/engine/vpnshare/, proxy/	نگه‌داری	اشتراک‌گذاری پروکسی محلی
src/client/engine/engine/connectivitydiagnostic/, testvpntunnel	توسعه	تست tunnel پس از اتصال با آدرس‌های خودمان
src/client/common/utils/executable_signature/	تغییر الزامی	WINDOWS_CERT_SUBJECT_NAME به گواهی ما
src/installer/	تغییر	نام، آیکون، مسیر نصب C:\Program Files\AeroShield\
src/windscribe-cli/	تغییر نام	aeroshield-cli
UI (src/client/gui)	تغییر برند + صفحات جدید	صفحه‌ی Profiles، Subscriptions، Diagnostics

قاعده‌ی طلایی: هیچ kill-switch یا سرویس دومی ساخته نمی‌شود. همه‌ی الزامات AegisCore داخل helper و engine موجود پیاده می‌شوند.

3. معماری هدف و مرز اعتماد

+--------------------------------------------------------------------------+
| USER ZONE (Interactive user, asInvoker)                                   |
|                                                                          |
|  AeroShield.exe (Qt GUI + Engine, C++)                                   |
|   - ProfileStore (DPAPI CurrentUser, %LocalAppData%\AeroShield\)         |
|   - ProfileProvider: URI / Subscription / Custom config                   |
|   - ConnectionManager + IranAttemptStrategy                              |
|   - Connectors: WireGuard | OpenVPN | IKEv2 | Stealth | WSTunnel | XRAY  |
|   - BlockageClassifier (DNS / RST / SNI / UDP / IP / MTU)                |
|   - IBackendProvider (Local | SelfHosted)                                 |
+----------------------------+---------------------------------------------+
                             | Existing helper IPC (named pipe, ACL)
                             | + caller PID/SID/session/path check
                             | + typed commands only (no raw JSON paths)
                             v
+--------------------------------------------------------------------------+
| SYSTEM ZONE (AeroShieldService.exe, C:\Program Files\AeroShield\)        |
|                                                                          |
|  helper/windows (existing) + new commands:                               |
|   CMD_XRAY_START   -> verify SHA-256, spawn xray.exe -c stdin:, Job Obj  |
|   CMD_XRAY_STOP    -> kill job, rollback                                 |
|   CMD_TUN_START    -> wintun adapter AegisTun + tun2socks (Job Obj)      |
|   CMD_FW_XRAY_SET  -> WFP permit xray.exe / tun LUID / loopback          |
|   CMD_INTEGRITY    -> manifest check on bin/                             |
|                                                                          |
|  firewallfilter + fwpm_wrapper + ipv6_firewall + dns_firewall (existing) |
|  wintun.dll (LoadLibraryExW, DLL_LOAD_DIR|SYSTEM32)                      |
+--------------------------------------------------------------------------+

اصول مرز اعتماد (از AegisCore v2، بدون تغییر):
1. سرویس هرگز %LocalAppData% را نمی‌خواند و DPAPI کاربر را فراخوانی نمی‌کند.
2. سرویس هیچ JSON خام یا مسیر فایل دلخواه از IPC نمی‌پذیرد؛ فقط فیلدهای تایپ‌شده‌ی VpnProfile.
3. کانفیگ Xray فقط در حافظه ساخته می‌شود و از طریق stdin: به پروسه می‌رسد.
4. هر پروسه‌ی فرزند (xray.exe، tun2socks.exe) داخل Job Object با JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE.
5. هر خطا در هر مرحله = rollback() کامل. هیچ downgrade خودکار از TUN به SystemProxy.

4. موتور Xray: Connector جدید

4.1 جایگاه در کد
• src/client/engine/engine/connectionmanager/connectors/xrayconnector.{h,cpp}: پیاده‌سازی interface مشترک connectors (همان الگوی wireguardconnection و openvpnconnection).
• src/client/engine/engine/xrayconfig/xrayconfigbuilder.{h,cpp}: ساخت JSON در حافظه.
• src/client/common/profile/profilevalidator.{h,cpp}: نگاشت C++ از ProfileValidator سند v2.
• src/helper/windows/xray/xray_supervisor.{h,cpp}: اجرای پروسه، Job Object، readiness check.
• src/helper/windows/xray/binary_integrity.{h,cpp}: بررسی SHA-256.
• src/helper/windows/tun/wintun_pipeline.{h,cpp}: آداپتور AegisTun و tun2socks.

4.2 باینری‌های همراه
فایل	مسیر	منبع	شرط
xray.exe	bin\	XTLS/Xray-core (MPL-2.0)	SHA-256 در manifest.json
tun2socks.exe	bin\	xjasonlyu/tun2socks (GPL-3.0)	SHA-256 در manifest
wintun.dll	bin\	قبلاً از tools/deps/install_wintun در مخزن	SHA-256 در manifest
geoip.dat, geosite.dat	bin\	XTLS/Xray-rules-dat	SHA-256 در manifest؛ به‌روزرسانی هفتگی

نکته‌ی مجوز: tun2socks با GPL-3.0 است و به‌صورت پروسه‌ی جداگانه اجرا می‌شود (نه link). در فایل attribution ثبت شود. اگر خواستید از GPL-3 دور بمانید، جایگزین: اجرای Xray با inbound از نوع tun که خود Xray آن را پشتیبانی می‌کند و نیاز به tun2socks را حذف می‌کند (ترجیح فاز ۳).

4.3 ترتیب اتصال (XrayConnector::startConnect)
1. اعتبارسنجی: ProfileValidator::tryValidate(profile) در engine؛ بار دوم در helper. هر دو از یک منبع کد مشترک (src/client/common/profile/) build می‌شوند.
2. بررسی ساعت سیستم (ClockDriftChecker): NTP بین‌المللی (time.cloudflare.com, 2500ms) → NTP داخلی (ir.pool.ntp.org, 2500ms) → HTTPS Date header. سه حالت: InSync (≤30s)، ClockSkewExceeded (هشدار در UI، اتصال ادامه می‌یابد)، NetworkUnavailableOrTimeout (فقط اطلاع‌رسانی).
3. یکپارچگی باینری: helper فایل‌ها را با FileShare.Read باز نگه می‌دارد و SHA-256 را با manifest.json (امضاشده با Ed25519 و کلید عمومی embedded) مقایسه می‌کند. handle تا پایان اجرا باز می‌ماند (TOCTOU-safe).
4. فایروال مرحله‌ی اول: از firewallfilter موجود: permit برای bin\xray.exe (ALE_APP_ID، وزن 15)، permit loopback (وزن 14)، block catch-all (وزن 1) روی V4 و block همه‌ی V6 غیر loopback. همه داخل یک FwpmTransactionBegin0/Commit0.
5. اجرای xray.exe: xray.exe -c stdin: با XRAY_LOCATION_ASSET=bin\، Job Object، نوشتن UTF-8 config به stdin، بستن stdin. انتظار TCP روی 127.0.0.1:10808 (SOCKS)، 127.0.0.1:10809 (HTTP)، 127.0.0.1:10085 (stats API). timeout: 8 ثانیه.
6. Transport:
   • TUN (پیش‌فرض): آداپتور AegisTun با 10.255.0.2/30، route پیش‌فرض با متریک 1 روی tun، استثنا برای IP سرور و DNS داخلی روی آداپتور فیزیکی. permit WFP روی IP_LOCAL_INTERFACE == AegisTun LUID.
   • SystemProxy: از src/client/engine/engine/proxy/ موجود؛ ProxyOverride = ".ir;localhost;127.;10.;192.168.;<local>".
7. تست tunnel: testvpntunnel موجود، ولی با endpointهای خودمان (بخش ۸.۴).
8. تلمتری: polling 127.0.0.1:10085 هر 2 ثانیه برای آپلود/دانلود.

4.4 Rollback
XrayConnector::rollback() به ترتیب معکوس: توقف تلمتری → حذف route و آداپتور → بستن Job Object (کشتن xray/tun2socks) → حذف فیلترهای WFP (session dynamic، در crash خودکار) → بازگردانی proxy registry از snapshot → DnsFlushResolverCache() → انتشار Disconnected با کد خطای دقیق.

4.5 قالب کانفیگ Xray (IranBypass)
{
  "log": { "loglevel": "warning" },
  "inbounds": [
    { "tag": "socks", "listen": "127.0.0.1", "port": 10808, "protocol": "socks",
      "settings": { "udp": true }, "sniffing": { "enabled": true, "destOverride": ["http", "tls", "quic"] } },
    { "tag": "http", "listen": "127.0.0.1", "port": 10809, "protocol": "http" },
    { "tag": "api", "listen": "127.0.0.1", "port": 10085, "protocol": "dokodemo-door", "settings": { "address": "127.0.0.1" } }
  ],
  "outbounds": [
    { "tag": "proxy", "protocol": "<vless|vmess|trojan>", "settings": { }, "streamSettings": { } },
    { "tag": "direct", "protocol": "freedom", "settings": { "domainStrategy": "UseIPv4" } },
    { "tag": "block", "protocol": "blackhole" }
  ],
  "dns": {
    "servers": [
      { "address": "178.22.122.100", "domains": ["geosite:ir", "regexp:\\.ir$"], "expectIPs": ["geoip:ir"] },
      { "address": "https://1.1.1.1/dns-query", "skipFallback": true }
    ],
    "queryStrategy": "UseIPv4"
  },
  "routing": {
    "domainStrategy": "IPIfNonMatch",
    "rules": [
      { "type": "field", "inboundTag": ["api"], "outboundTag": "api" },
      { "type": "field", "ip": ["geoip:private"], "outboundTag": "direct" },
      { "type": "field", "domain": ["geosite:ir", "regexp:\\.ir$"], "outboundTag": "direct" },
      { "type": "field", "ip": ["geoip:ir"], "outboundTag": "direct" },
      { "type": "field", "protocol": ["bittorrent"], "outboundTag": "block" },
      { "type": "field", "network": "tcp,udp", "outboundTag": "proxy" }
    ]
  },
  "stats": {}, "api": { "tag": "api", "services": ["StatsService"] },
  "policy": { "system": { "statsOutboundUplink": true, "statsOutboundDownlink": true } }
}
settings و streamSettings توسط XrayConfigBuilder از VpnProfile پر می‌شود. در GlobalProxy قوانین geosite:ir و geoip:ir حذف می‌شوند. هیچ رشته‌ای از پروفایل بدون escape وارد JSON نمی‌شود (از QJsonDocument استفاده شود، نه string concatenation).

5. مدل پروفایل و اعتبارسنجی (نگاشت C++ از سند v2)

5.1 ساختار VpnProfile
// src/client/common/profile/vpnprofile.h
struct VpnProfile {
    QString id, name;
    QString protocol;        // "vless" | "vmess" | "trojan"
    QString serverAddress;   // IPv4, IPv6 بدون براکت، یا FQDN
    int     port = 0;        // 1..65535
    QString idOrPassword;    // UUID یا password
    QString security;        // "reality" | "tls" | "none"
    QString network;         // "tcp" | "ws" | "grpc"
    QString fingerprint;     // chrome|firefox|safari|edge|randomized
    QString sni;
    std::optional<QString> publicKey, shortId, path, authority, flow;
    int     alterId = 0;     // 0..64
    QString vmessCipher = "auto";
    QString sourceTag;       // "manual" | "subscription:<id>"
};

5.2 قوانین اعتبارسنجی (بدون تغییر نسبت به v2)
قانون	خطا
protocol ∉ {vless, vmess, trojan}	Unsupported protocol
serverAddress شامل ://, /, ?, #, @, کاراکتر کنترلی، یا localhost	Invalid server address
port خارج از 1..65535	Port out of range
trojan با security ≠ tls	Trojan requires TLS
vmess با security = reality	VMess does not support Reality
vless/vmess با credential غیر UUID	Credential must be UUID
trojan password خالی، >256 یا کنترلی	Invalid password
reality بدون sni یا publicKey	Reality requires sni and publicKey
shortId غیر hex یا >16	Invalid shortId
flow ≠ xtls-rprx-vision یا با network ≠ tcp	Invalid flow
tls بدون sni	sni = serverAddress (auto)
reality + tcp بدون flow	flow = xtls-rprx-vision (auto)

اعتبارسنجی هم در engine (پیش از ارسال) و هم در helper (پس از دریافت) اجرا می‌شود.

5.3 Parserها
• VlessUriParser, VmessUriParser (base64 JSON v2rayN)، TrojanUriParser.
• SubscriptionParser: دریافت از URL با timeout 10s از طریق tunnel فعال یا direct، decode base64، یک خط = یک URI، حداکثر 500 پروفایل، رد کردن هر خط نامعتبر با لاگ.
• subscription URL فقط https://؛ گواهی باید معتبر باشد مگر کاربر صراحتاً Allow insecure subscription را فعال کند.

5.4 ذخیره‌سازی
• %LocalAppData%\AeroShield\profiles.dat: CryptProtectData با CRYPTPROTECT_UI_FORBIDDEN، entropy ثابت اپ + نسخه‌ی schema.
• ساختار: header (magic, version, count) + آرایه‌ی پروفایل‌ها به‌صورت CBOR؛ بدون متن خام.
• backup قبل از هر write (profiles.dat.bak)؛ atomic replace با ReplaceFileW.
• حذف ایمن: overwrite با صفر قبل از delete.

6. IPC و سخت‌سازی سرویس

سرویس موجود (win32service.cpp, helper.cpp, process_command.cpp) نگه داشته می‌شود و این موارد به آن افزوده می‌شود:

الزام	پیاده‌سازی
ACL pipe	فقط SYSTEM (FullControl) و SID کاربر کنسول فعال (ReadWrite)
احراز هویت caller	GetNamedPipeClientProcessId → OpenProcess(QUERY_LIMITED_INFORMATION) → مقایسه SID، SessionId با WTSGetActiveConsoleSessionId، و QueryFullProcessImageNameW == C:\Program Files\AeroShield\AeroShield.exe
امضای caller	در build غیر dev-mode: بررسی امضای Authenticode caller با executable_signature موجود
schema	فقط دستورات با شناسه‌ی عددی و payload تایپ‌شده؛ هر رشته حداکثر 1024 بایت؛ رد JSON خام و مسیر دلخواه
rate limit	حداکثر 10 دستور Connect در دقیقه از یک PID
لاگ	هر دستور رد شده با PID، مسیر و دلیل در AeroShieldService.log

دستورات جدید در process_command.h:
enum class AeroCmd : uint32_t {
    XrayStart      = 0x1001,  // VpnProfile + RoutingMode + TransportMode
    XrayStop       = 0x1002,
    XrayStatus     = 0x1003,
    TunStart       = 0x1004,
    TunStop        = 0x1005,
    FirewallXraySet= 0x1006,  // permit xray app-id + tun LUID
    IntegrityCheck = 0x1007,
    ClockDriftCheck= 0x1008
};

7. فایروال، DNS و جلوگیری از نشت

7.1 قوانین WFP (داخل firewallfilter.cpp، sublayer موجود)
وزن	عمل	شرط	لایه
15	PERMIT	ALE_APP_ID == bin\xray.exe	ALE_AUTH_CONNECT_V4
15	PERMIT	ALE_APP_ID == bin\tun2socks.exe (فقط loopback)	V4
14	PERMIT	remote = 127.0.0.0/8 یا ::1	V4, V6
14	PERMIT	IP_LOCAL_INTERFACE == AegisTun LUID	V4
13	PERMIT	remote = 178.22.122.100:53 فقط برای xray.exe	V4
12	PERMIT (اختیاری)	شبکه‌ی محلی 192.168.0.0/16, 10.0.0.0/8 اگر Allow LAN روشن	V4
1	BLOCK	همه‌ی باقی‌مانده	V4
1	BLOCK	همه‌ی غیر loopback	V6

Session از نوع FWPM_SESSION_FLAG_DYNAMIC (در crash سرویس پاک می‌شود). گزینه‌ی Firewall on boot موجود (firewallonboot.cpp) حفظ می‌شود ولی به‌صورت پیش‌فرض خاموش است چون قبل از اتصال، دسترسی به subscription را می‌بندد.

7.2 DNS
• dns_firewall.cpp موجود: block همه‌ی پورت 53 خروجی مگر از xray.exe.
• DoH در حالت متصل از طریق tunnel: https://1.1.1.1/dns-query و https://dns.google/dns-query (fallback).
• دامنه‌های .ir و geosite:ir: resolver داخلی 178.22.122.100 (شکن) یا 10.202.10.202؛ قابل تنظیم.
• hostsedit.cpp موجود برای pin کردن دامنه‌ی سرور (اختیاری، وقتی DNS poisoning تشخیص داده شد).

7.3 IPv6
ipv6_firewall.cpp موجود: block کامل. هیچ IPv6 از tunnel عبور نمی‌کند (Xray با queryStrategy: UseIPv4).

8. استراتژی تلاش و تشخیص مسدودسازی (IranAttemptStrategy)

8.1 جایگاه
src/client/engine/engine/connectionmanager/attemptstrategy/iranattemptstrategy.{h,cpp} در کنار استراتژی‌های موجود. classifyconnecterror.cpp با کلاس‌های جدید توسعه می‌یابد.

8.2 مراحل اتصال و signal هر مرحله
مرحله	timeout	نشانه‌ی شکست
1	دریافت پروفایل/subscription	10s	HTTP error / TLS fail / timeout
2	DNS resolve سرور	3s	NXDOMAIN، پاسخ IP داخلی (poisoning)، timeout
3	TCP connect به IP:port	5s	RST فوری (IP block)، timeout (drop)
4	TLS/Reality handshake	6s	RST بعد از ClientHello (SNI block)، alert
5	ایجاد tunnel و readiness	8s	xray exit code، پورت باز نشد
6	عبور داده	6s	TCP ok ولی HTTP test شکست (MTU / DPI throttling)
7	پایداری	60s پس از اتصال	قطع مکرر، نرخ UDP صفر

8.3 کلاس‌های خطا (ConnectErrorClass)
DnsPoisoned, DnsTimeout, TcpReset, TcpTimeout, TlsSniReset, TlsAlert, UdpBlocked, UdpThrottled, IpBlocked, MtuBlackhole, TunnelUpNoData, AuthFailed, ClockSkew, Unknown.

8.4 ماتریس تصمیم
کلاس خطا	اقدام بعدی
DnsPoisoned	resolve از DoH داخل tunnel قبلی یا hosts pin؛ تلاش مجدد
TcpReset / IpBlocked	پروفایل بعدی (endpoint دیگر)؛ علامت‌گذاری IP به مدت 30 دقیقه
TlsSniReset	پروفایل Reality با SNI متفاوت؛ fingerprint = randomized
TcpTimeout	پورت 443 → 8443 → 2053 همان سرور (اگر در subscription هست)
UdpBlocked / UdpThrottled	حذف WireGuard/OpenVPN-UDP از صف؛ فقط TCP-based (VLESS tcp، Trojan، WSTunnel، Stealth)
MtuBlackhole	packetsizecontroller موجود: MTU 1280، تلاش مجدد یک‌بار
TunnelUpNoData	تعویض transport (TUN → SystemProxy فقط با تأیید کاربر) یا پروفایل بعدی
ClockSkew	هشدار در UI؛ ادامه
AuthFailed	پروفایل بعدی؛ بدون retry روی همان

8.5 ترتیب پیش‌فرض صف (قابل یادگیری)
1. VLESS + Reality + tcp + vision روی 443
2. VLESS + TLS + ws روی 443 (پشت CDN)
3. Trojan + TLS + grpc
4. VMess + TLS + ws
5. Stealth (Windscribe connector موجود؛ نیاز به سرور سازگار)
6. WSTunnel
7. WireGuard (فقط اگر UDP باز تشخیص داده شد)

یادگیری: نتیجه‌ی هر تلاش با (ISP fingerprint, ساعت، پروفایل، کلاس خطا) در %LocalAppData%\AeroShield\attempts.db (SQLite) ذخیره می‌شود. صف بر اساس نرخ موفقیت ۷ روز اخیر در همان ساعت مرتب می‌شود. ISP fingerprint = hash(gateway MAC + نام آداپتور + /24 IP عمومی قبل از اتصال)؛ IP کامل ذخیره نمی‌شود.

8.6 تست اتصال پس از tunnel
testvpntunnel موجود، با سه endpoint خودمان (نه Windscribe): https://<our-check-1>/ok, https://<our-check-2>/ok, و https://www.cloudflare.com/cdn-cgi/trace به‌عنوان fallback. موفقیت = حداقل ۱ از ۳ در 6 ثانیه.

9. انتزاع backend و حذف وابستگی Windscribe

9.1 IBackendProvider
class IBackendProvider {
public:
    virtual ~IBackendProvider() = default;
    virtual QFuture<ProfileList>  fetchProfiles() = 0;      // جایگزین locationsmodel
    virtual QFuture<CheckResult>  checkConnectivity() = 0;  // جایگزین testvpntunnel URLs
    virtual QFuture<UpdateInfo>   checkUpdate() = 0;        // جایگزین autoupdater
    virtual bool requiresAccount() const = 0;
};
پیاده‌سازی‌ها:
• LocalBackendProvider: فقط پروفایل‌های محلی و subscription؛ بدون حساب. پیش‌فرض.
• SelfHostedBackendProvider: اختیاری؛ یک JSON امضاشده از دامنه‌ی خودتان.

9.2 موارد حذف الزامی قبل از انتشار
مورد	محل	اقدام
دامنه‌های API	apiresources/, bridgeapi/	حذف یا جایگزینی با provider
hardcoded hostnames و DoH data	dohdata.cpp	جایگزینی با لیست خودمان
نام و لوگو	src/client/gui, installer/, version.rc.in	AeroShield
مسیر نصب و نام سرویس	installer, win32service.cpp	AeroShieldService
WINDOWS_CERT_SUBJECT_NAME	executable_signature_defs.h	گواهی ما
لاگین / ثبت‌نام / خرید	GUI	حذف صفحات
R.O.B.E.R.T. (content filter)	engine	غیرفعال؛ وابسته به API است
simple_xor_crypt	helper	جایگزینی با DPAPI برای هر چیز حساس

9.3 الزامات GPL-2.0
• کل fork با همان مجوز GPL-2.0 منتشر می‌شود؛ سورس کامل متناظر هر باینری توزیع‌شده در دسترس عمومی.
• فایل NOTICE با ذکر Windscribe Limited، Xray-core (MPL-2.0)، tun2socks (GPL-3.0 در صورت استفاده)، wintun (GPL-2.0/MIT dual)، Qt (LGPL-3.0).
• هیچ‌کدام از علائم تجاری Windscribe یا WireGuard در نام محصول یا تبلیغ استفاده نمی‌شود.
• کد جدید ما با header مجوز GPL-2.0-or-later.

10. UI (تغییرات حداقلی روی Qt موجود)

صفحه	وضعیت	محتوا
Login	حذف	—
Locations	جایگزین	لیست پروفایل‌ها با latency، نرخ موفقیت ۷ روز، منبع (manual/subscription)
Profiles	جدید	Add URI، Paste from clipboard، Import file، QR از تصویر
Subscriptions	جدید	URL، به‌روزرسانی خودکار (6h)، آخرین وضعیت
Connection	توسعه	Protocol: Auto (Iran) / Manual؛ Transport: TUN / System Proxy؛ Routing: Iran Bypass / Global
Anti-Censorship	توسعه	Strategy: Auto / Aggressive؛ Fingerprint؛ Custom SNI؛ Allow insecure subscription
Diagnostics	جدید	مراحل ۱ تا ۷ با وضعیت رنگی، کلاس خطای آخر، دکمه‌ی Export log
Preferences > Advanced	حفظ	Ignore SSL، Packet Size، Firewall on boot

هشدار ClockSkew به‌صورت banner غیرمسدودکننده در بالای صفحه‌ی اصلی.

11. به‌روزرسانی، build و انتشار

11.1 Build
• مطابق README مخزن: VS2022، CMake 3.28+، Ninja، vcpkg از ws-vcpkg-registry، tools/deps/install_openvpn_dco و install_wintun، سپس tools/build_all --dev-mode برای توسعه.
• Release: build_all --sign-app --sign-installer --sign-bootstrap با PFX خودمان در installer/windows/signing/code_signing.pfx؛ بدون --dev-mode بررسی امضای runtime فعال است و با گواهی ما match می‌شود.
• اسکریپت جدید tools/deps/install_xray: دانلود release مشخص Xray-core، بررسی SHA-256 ثابت در اسکریپت، قرار دادن در build-libs/xray/.

11.2 به‌روزرسانی
• autoupdater موجود به IBackendProvider::checkUpdate متصل می‌شود.
• فایل update.json با امضای Ed25519 (کلید خصوصی offline، کلید عمومی embedded).
• نصب‌کننده‌ی جدید باید با همان گواهی امضا شده باشد وگرنه رد می‌شود.
• دانلود از ۳ mirror؛ حداقل یکی داخل کشور (برای زمان قطع بین‌الملل).
• به‌روزرسانی geoip.dat / geosite.dat هفتگی، جداگانه، با manifest امضاشده.

11.3 نصب‌کننده
• مسیر C:\Program Files\AeroShield\؛ ACL: SYSTEM و Administrators فقط write.
• bin\ با همان ACL؛ manifest.json و manifest.sig کنار باینری‌ها.
• نصب سرویس AeroShieldService با start type Automatic؛ وابستگی به BFE (Base Filtering Engine).

12. تست و معیارهای پذیرش

12.1 تست‌های واحد (در connectionmanager/tests و helper/windows/tests موجود)
• ProfileValidatorTests: ۴۰+ مورد مثبت/منفی از جدول ۵.۲.
• UriParserTests: vless/vmess/trojan با فیلدهای ناقص، encoded، و مخرب (injection در sni/path).
• XrayConfigBuilderTests: خروجی JSON معتبر؛ هیچ رشته‌ی پروفایل بدون escape؛ snapshot test برای هر protocol × security × network.
• SubscriptionParserTests: base64 خراب، 501 خط، خطوط خالی.
• ClassifyConnectErrorTests: نگاشت signal → class.
• IranAttemptStrategyTests: ترتیب صف با attempts.db ساختگی.
• IpcAuthTests: caller با مسیر اشتباه، session اشتباه، payload بزرگ → همه رد.

12.2 تست یکپارچه (VM Windows 10 22H2، Hyper-V)
تست	معیار
Kill-switch در crash سرویس	taskkill /f روی سرویس: هیچ بسته‌ای از آداپتور فیزیکی خارج نشود (Wireshark روی host)
نشت DNS	در حالت متصل هیچ query روی پورت 53 به جز از xray.exe
نشت IPv6	test-ipv6.com بدون آدرس
TOCTOU	تعویض xray.exe حین اجرا → خطای share violation؛ اتصال بعدی رد شود
Rollback	شکست عمدی tun2socks → وضعیت Disconnected، proxy registry دست‌نخورده، صفر فیلتر WFP باقی‌مانده
Secret on disk	جستجوی UUID پروفایل در کل دیسک و pagefile پس از اتصال → یافت نشود (به جز profiles.dat رمزشده)

12.3 تست میدانی (معیار پذیرش محصول)
خط	زمان	هدف
مخابرات ADSL	۲۰ تا ۲۴	≥ 90% اتصال موفق در ≤ 25s
مخابرات FTTH	۲۰ تا ۲۴	≥ 90%
TD-LTE / همراه اول	۲۰ تا ۲۴	≥ 85%
همه	قطع بین‌الملل شبیه‌سازی‌شده	سایت‌های .ir باز بمانند؛ اپ fail-closed نشود روی ترافیک داخلی

۳۰ تلاش در هر سلول؛ لاگ کلاس خطا برای هر شکست.

13. نقشه‌ی راه پیاده‌سازی

فاز	هفته	خروجی	وابستگی
0. Fork و build سبز	۱ تا ۲	build dev-mode موفق روی VM؛ rename سرویس و مسیر نصب	—
1. حذف وابستگی API	۳ تا ۴	IBackendProvider + LocalBackendProvider؛ حذف login؛ اپ بدون حساب اجرا شود	فاز ۰
2. ProfileStore و Parserها	۵ تا ۶	DPAPI store، URI/subscription import، صفحات Profiles/Subscriptions	فاز ۱
3. XrayConnector + helper commands	۷ تا ۱۰	اتصال VLESS/Reality با TUN و SystemProxy؛ WFP؛ rollback؛ integrity	فاز ۲
4. IranAttemptStrategy + Diagnostics	۱۱ تا ۱۳	classifier، صف یادگیرنده، صفحه‌ی Diagnostics	فاز ۳
5. سخت‌سازی و تست میدانی	۱۴ تا ۱۶	تست‌های ۱۲.۲ و ۱۲.۳؛ code signing؛ updater امضاشده	فاز ۴
6. ARM64، Hysteria2 (اختیاری)، macOS/Linux	۱۷+	HysteriaConnector با همان الگوی XrayConnector	فاز ۵

Extension point برای Hysteria2/TUIC: connector جدید src/.../connectors/hysteriaconnector، باینری hysteria.exe در manifest، parser hysteria2://. چون UDP-based است، فقط وقتی UdpBlocked تشخیص داده نشده در صف قرار می‌گیرد.

14. ریسک‌ها و پاسخ

ریسک	احتمال	اثر	پاسخ
پیچیدگی کد Windscribe و coupling پنهان با API	بالا	تأخیر فاز ۱	فاز ۰ شامل ۲ روز نقشه‌برداری dependency با include-what-you-use
تغییر الگوی فیلترینگ مخابرات پس از انتشار	بالا	افت نرخ اتصال	صف یادگیرنده + به‌روزرسانی subscription + geo-data هفتگی
بلاک شدن IP سرورهای subscription	متوسط	عدم دریافت پروفایل	cache آخرین subscription؛ mirror داخلی برای update
تداخل WFP با آنتی‌ویروس‌ها	متوسط	kill-switch شکسته	تست با ۳ AV رایج؛ sublayer با GUID اختصاصی و وزن بالا
GPL compliance	کم	حقوقی	انتشار سورس همزمان با باینری؛ NOTICE کامل
tun2socks GPL-3	کم	مجوز	ترجیح inbound tun خود Xray از فاز ۳
نبود گواهی code signing	متوسط	SmartScreen و رد امضا	خرید گواهی OV پیش از فاز ۵؛ تا آن زمان --dev-mode فقط برای تست

15. گام‌های بعدی (هفته‌ی اول)

1. Clone تگ v2.26.6 و ws-vcpkg-registry؛ build --dev-mode روی VM Windows 10 22H2؛ ثبت زمان build و خطاها.
2. نقشه‌برداری فایل‌هایی که به apiresources/ و bridgeapi/ وابسته‌اند؛ خروجی: لیست فایل‌ها با تعداد ارجاع.
3. تصمیم نهایی بین tun2socks و inbound tun داخلی Xray (یک روز PoC هر کدام روی VM).
4. نوشتن profilevalidator.{h,cpp} و تست‌هایش (مستقل از بقیه؛ می‌تواند موازی شروع شود).
5. تهیه‌ی ۳ سرور تست: VLESS+Reality روی 443، VLESS+ws+TLS پشت CDN، Trojan+grpc.
6. سفارش گواهی code signing.
