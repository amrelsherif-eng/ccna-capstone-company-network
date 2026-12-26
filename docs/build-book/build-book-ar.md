# مشروع CCNA - Idea 1 Company: كتاب التنفيذ

ده كتاب التنفيذ بتاع مشروع الـCCNA: Idea 1، شركة Company، بفرع رئيسي في القاهرة وفرع تاني في إسكندرية. بيمشي على البناء كله في Packet Tracer من workspace فاضي لشبكة متجرّبة، خطوة صغيرة ورا خطوة. كل خطوة ليها رقم نقدر نتكلم بيه في الشات: **3.4** معناها المرحلة 3 والخطوة 4، ومفيش خطوة تانية بنفس الرقم خالص.

**إزاي تمشي عليه.** اعمل الخطوات بالترتيب ومتسبقش: كل مرحلة بتخلص بفحص لازم يعدّي قبل ما المرحلة اللي بعدها يبقى ليها معنى. بعد كل خطوة اقرا سطر *المطلوب تشوف* وقارنه بالشاشة بتاعتك. وأي خطوة مكتوب عليها *Screenshot* خد صورة واحتفظ بيها — الصور دي هي الدليل اللي هتعرضه في الآخر.

**اللي محتاجه.** Cisco Packet Tracer إصدار 9.0.1 (النسخة اللي المشروع اتبنى واتجرّب عليها، والأسماء قريبة في 8.x) على جهاز يفتح مشروع فيه 34 جهاز، وworkspace فاضي، والكتاب ده. البناء كله تقريباً من 3 لـ4 ساعات ضغط وكتابة، موزعين على 12 مرحلة.

**قرارين متطبّقين في الكتاب كله.** الأول: واجهة إدارة الـWLC بتستخدم **Management VLAN Identifier = 0**، لأن منفذها على الـswitch untagged على native VLAN 10؛ لو حطيت 10 فرامات الإدارة هتتاج والـcontroller هيختفي. التاني: لو Packet Tracer رفض `passive-interface` جوه `ipv6 router ospf`، سيب السطر ده وكمّل — مفيش جار OSPFv3 على VLAN 10، فمفيش أي فرق على الشبكة.

**افتراضات معلنة مش مخفية.** اللابتوبات بتستخدم موديول **WPC300N**، لأن PT-LAPTOP-NM-1W القديم مش بيدعم WPA2-PSK في Packet Tracer. الـLAP-PT بتطلع من غير باور، فالمرحلة 1 بتركّب الـpower adapter. الـswitches 2960-24TT؛ ولو نسختك فيها 3560 بس، ضيف `switchport trunk encapsulation dot1q` قبل كل سطر بيحط الوضع trunk. دخول GUI الـcontroller هو **admin / Admin@123** على الاتنين، وده افتراض لأن ملف التصميم مش بيحدده. أسماء الواجهات مكتوبة قصيرة (`g0/0` و`fa0/8`)، وPacket Tracer بيقبلها.

**القيم.** كل hostname وaddress وmask وprefix وVLAN وpassword وSSID وDHCP pool وسطر access-list جايين من وصف المشروع، واتطابقوا مع خطة التنفيذ النهائية سطر بسطر: **مفيش قيمة مختلفة**. الفروق شكل بس — الخطة بتكتب أسماء الواجهات كاملة (`GigabitEthernet0/0`) وبتختم كل خطوة بـ`copy running-config startup-config`، والملف المحفوظ .pkt بيغني عن السطر ده.

> قبل ما تضغط Power Cycle Devices في أي وقت، اكتب `copy running-config startup-config` على التسع راوترات وسويتشات، واضغط **Save Configuration** في الاتنين controllers. من غير كده الإعدادات بتتمسح.

**الإجمالي: 208 خطوة مرقّمة** على 12 مرحلة، وبعدهم تلات ملاحق: الإعداد الكامل لكل جهاز، وتشيك ليست المتطلبات العشرة، وجدول الأعطال.

## المرحلة 1 - الـworkspace والأجهزة والموديولات والباور والكابلات

الهدف: تبني الشبكة الفيزيائية. تحط الـ34 جهاز، وتركّب wireless module في الست Laptops، وتشغّل الست APs، وترتّب الـworkspace بحيث كل Laptop يبقى أقرب لـAP بتاعه، وتوصّل 30 كابل نحاس. مفيش أي إعداد في المرحلة دي — هاردوير وكابلات بس.

### الخطوة 1.1 - Packet Tracer - Options

افتح Packet Tracer على workspace فاضي. من Options > Preferences > Interface علّم على **Always Show Port Labels in Logical Workspace** واضغط OK. الإعداد ده هو اللي هيخليك تقرا اسم كل port على الـcanvas لباقي الشغل كله.

**المطلوب تشوف:** الـworkspace فاضي، والـtoggle بتاع port labels معلّم في Preferences.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 1.2 - 4 Routers (2911)

من صندوق الأجهزة تحت على الشمال اختار Network Devices > Routers واسحب أربع Routers موديل **2911** على الـcanvas. اضغط على الاسم تحت كل أيقونة وغيّره بالظبط: `Cairo-R1` و `Cairo-R2` و `Alex-R1` و `ISP`.

**المطلوب تشوف:** أربع Routers موديل 2911 على الـcanvas بالأسماء الأربعة دي، بالترتيب من الشمال لليمين.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 1.3 - 5 Switches (2960-24TT)

حط خمس Switches موديل **2960-24TT** (Network Devices > Switches) وسمّيهم بالظبط: `SW-C1` و `SW-C2` و `SW-C3` و `SW-A1` و `SW-A2`.

**المطلوب تشوف:** خمس Switches بأسماء SW-C1 و SW-C2 و SW-C3 ناحية Cairo، و SW-A1 و SW-A2 ناحية Alexandria.

### الخطوة 1.4 - 2 Wireless LAN Controllers (WLC-2504)

حط اتنين Controllers موديل **WLC-2504** (Network Devices > Wireless Devices) وسمّيهم `WLC-Cairo` و `WLC-Alex`.

**المطلوب تشوف:** اتنين WLC-2504 باسم WLC-Cairo و WLC-Alex.

### الخطوة 1.5 - 6 Access Points (LAP-PT)

حط ست APs موديل **LAP-PT** (Network Devices > Wireless Devices) وسمّيهم `AP-C1` و `AP-C2` و `AP-C3` و `AP-C4` و `AP-A1` و `AP-A2`. ممنوع تستخدم Access-Point-PT في أي مكان: الموديل ده مش بيرتبط بـcontroller خالص.

**المطلوب تشوف:** ست LAP-PT بالأسماء دي. الأيقونة بتبان فيها أنتينا صغيرة، مش AP مستقل.

> لو حطيت Access-Point-PT بالغلط، امسحه دلوقتي وحط LAP-PT مكانه.

### الخطوة 1.6 - Server and 10 PCs

حط **Server-PT** واحدة وعشر **PC-PT** (End Devices > End Devices). سمّي السيرفر `Server` والـPCs بالظبط: `PC-C1` و `PC-C2` و `PC-C3` و `PC-C4` و `PC-C5` و `PC-C6` و `PC-A1` و `PC-A2` و `PC-A3` و `PC-A4`.

**المطلوب تشوف:** إحداشر end device: سيرفر وعشر PCs، كلهم مسمّيين.

### الخطوة 1.7 - 6 Laptops

حط ست **Laptop-PT** (End Devices) وسمّيهم `LAP-C1` و `LAP-C2` و `LAP-C3` و `LAP-C4` و `LAP-A1` و `LAP-A2`. الإجمالي على الـcanvas لازم يبقى 34 جهاز: 4 Routers و5 Switches و2 Controllers و6 APs وسيرفر و10 PCs و6 Laptops.

**المطلوب تشوف:** 34 جهاز على الـcanvas. عُدّهم قبل ما تكمّل.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 1.8 - Workspace layout - Cairo cluster

رتّب أجهزة Cairo في بلوك واضح على النص الشمال: Cairo-R1 و Cairo-R2 فوق، SW-C1 تحتهم، SW-C2 و SW-C3 تحت كده، وبعدهم الـServer و WLC-Cairo و AP-C1..AP-C4 و PC-C1..PC-C6. سيب مسافة 3-4 أيقونات بين كل AP والتاني (AP-C1 و AP-C2 و AP-C3 و AP-C4)، وحط كل Laptop جنب الـAP بتاعه بالظبط: LAP-C1 جنب AP-C1، و LAP-C2 جنب AP-C2، و LAP-C3 جنب AP-C3، و LAP-C4 جنب AP-C4.

**المطلوب تشوف:** كل Laptop من الأربعة بتوع Cairo أقرب لـAP بتاعه من أي AP تاني بالعين.

> Packet Tracer بيربط الـLaptop بالـAP اللي إشارته أقوى، وبيقيس المسافة في الـ**Physical** view مش على الـlogical canvas. في الـPhysical view حط كل AP جنب الـLaptop بتاعه وبعيد عن الباقي، ومن Config > Port 1 في الـAP قلّل Coverage Range من 250 متر عشان مفيش Laptop تاني يبقى جواه. الملفات المرفوعة مستخدمة 12 متر.

### الخطوة 1.9 - Workspace layout - Alexandria cluster

رتّب أجهزة Alexandria في بلوك منفصل على النص اليمين: Alex-R1 و SW-A1 و SW-A2 و WLC-Alex و AP-A1 و AP-A2 و PC-A1..PC-A4. حط LAP-A1 جنب AP-A1 و LAP-A2 جنب AP-A2، وسيب الـAPs بتوع Alexandria بعيد عن APs بتوع Cairo.

**المطلوب تشوف:** فرعين منفصلين بالعين، وكل Laptop بتاع Alexandria جنب الـAP بتاعه.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 1.10 - Laptops LAP-C1 to LAP-C4 - install the WPC300N module

اعمل كده في كل Laptop من الأربعة بتوع Cairo: اضغط على الـLaptop > تبويب **Physical** > اضغط زر الباور على الجهاز عشان اللمبة الخضرا تطفي > اسحب موديول الـEthernet اللي راكب وارجّعه لقائمة MODULES > اختار **WPC300N** من القائمة > اسحبه في الفتحة الفاضية > اضغط زر الباور تاني عشان اللمبة تنوّر > اقفل النافذة.

**المطلوب تشوف:** في كل Laptop، تبويب Config بيوري **Wireless0** تحت INTERFACE ومفيش FastEthernet0.

> الموديول القديم PT-LAPTOP-NM-1W مش بيدعم WPA2-PSK في Packet Tracer. استخدم WPC300N بس.

### الخطوة 1.11 - Laptops LAP-A1 and LAP-A2 - install the WPC300N module

كرر نفس السبعة خطوات على LAP-A1 و LAP-A2: اقفل الباور، بدّل موديول الـEthernet بـ**WPC300N**، شغّل الباور تاني.

**المطلوب تشوف:** اللابتوبين بتوع Alexandria بيوروا Wireless0 ومفيش FastEthernet0.

### الخطوة 1.12 - Access points AP-C1 to AP-C4 - connect the power adapter

في كل AP من الأربعة بتوع Cairo: اضغط على الـAP > تبويب **Physical** > اسحب **AC Power Adapter** من البانل اللي تحت على اليمين وحطه في فتحة الباور المستديرة في الجهاز > اقفل النافذة.

**المطلوب تشوف:** افتح كل AP > Config > Global > Settings: الصفحة شغالة ومش مكتوب فيها Device must be powered on.

### الخطوة 1.13 - Access points AP-A1 and AP-A2 - connect the power adapter

نفس الحركة على AP-A1 و AP-A2: تبويب Physical، اسحب الـAC Power Adapter للفتحة بتاعة الباور.

**المطلوب تشوف:** الـAPs بتوع Alexandria شغالين: صفحات الـConfig شغالة.

### الخطوة 1.14 - Cable 1 - Cairo-R1 to ISP

اختار كابل **Copper Cross-Over** (من Connections، أيقونة الصاعقة) واضغط `Cairo-R1` وبعدها `GigabitEthernet0/0`، وبعدين `ISP` وبعدها `GigabitEthernet0/0`. الوصلات بين Router وRouter بتاخد cross-over.

**المطلوب تشوف:** الوصلة بتنوّر أخضر في كام ثانية (العناوين لسه مش متظبطة، فالأخضر معناه إن الكابل صح).

### الخطوة 1.15 - Cable 2 - Cairo-R1 to Cairo-R2

Copper Cross-Over: من `Cairo-R1` `GigabitEthernet0/1` لـ`Cairo-R2` `GigabitEthernet0/1`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.16 - Cable 3 - Cairo-R2 to Alex-R1 (the Cairo-Alex WAN)

Copper Cross-Over: من `Cairo-R2` `GigabitEthernet0/2` لـ`Alex-R1` `GigabitEthernet0/1`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.17 - Cable 4 - Cairo-R2 to SW-C1

بدّل لـ**Copper Straight-Through**: من `Cairo-R2` `GigabitEthernet0/0` لـ`SW-C1` `GigabitEthernet0/1`. دي وصلة الـrouter-on-a-stick.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.18 - Cable 5 - Alex-R1 to SW-A1

Copper Straight-Through: من `Alex-R1` `GigabitEthernet0/0` لـ`SW-A1` `GigabitEthernet0/1`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.19 - Cables 6 and 7 - EtherChannel Po1 (SW-C1 to SW-C2)

كابلين **Copper Cross-Over** بين Switch وSwitch: من `SW-C1` `FastEthernet0/1` لـ`SW-C2` `FastEthernet0/1`، ومن `SW-C1` `FastEthernet0/2` لـ`SW-C2` `FastEthernet0/2`. الوصلتين دول بتوع القناة Po1.

**المطلوب تشوف:** الوصلتين خضرا. ممكن يفضلوا برتقالي لحد ما STP يستقر بعد إعداد الـSwitch.

### الخطوة 1.20 - Cables 8 and 9 - EtherChannel Po2 (SW-C1 to SW-C3)

كابلين **Copper Cross-Over**: من `SW-C1` `FastEthernet0/3` لـ`SW-C3` `FastEthernet0/1`، ومن `SW-C1` `FastEthernet0/4` لـ`SW-C3` `FastEthernet0/2`. القناة Po2.

**المطلوب تشوف:** الوصلتين خضرا.

### الخطوة 1.21 - Cables 10 and 11 - EtherChannel Po3 (SW-A1 to SW-A2)

كابلين **Copper Cross-Over**: من `SW-A1` `FastEthernet0/1` لـ`SW-A2` `FastEthernet0/1`، ومن `SW-A1` `FastEthernet0/2` لـ`SW-A2` `FastEthernet0/2`. القناة Po3.

**المطلوب تشوف:** الوصلتين خضرا.

### الخطوة 1.22 - Cable 12 - Server to SW-C1

Copper Straight-Through: من `Server` `FastEthernet0` لـ`SW-C1` `FastEthernet0/10`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.23 - Cable 13 - WLC-Cairo to SW-C1

Copper Straight-Through: من `WLC-Cairo` الـport `GigabitEthernet1` (بيظهر Gig1 أو Port 1 حسب نسختك) لـ`SW-C1` `FastEthernet0/11`.

**المطلوب تشوف:** اللمبة خضرا. لو فضلت حمرا، بدّل الكابل بـCopper Cross-Over — بعض النسخ محتاجة كده مع الـcontroller.

### الخطوة 1.24 - Cable 14 - WLC-Alex to SW-A1

Copper Straight-Through: من `WLC-Alex` الـport `GigabitEthernet1` لـ`SW-A1` `FastEthernet0/11`.

**المطلوب تشوف:** اللمبة خضرا.

### الخطوة 1.25 - Cables 15-18 - the four Cairo access points

أربع كابلات **Copper Straight-Through**: `AP-C1` لـ`SW-C1` `FastEthernet0/21`، و`AP-C2` لـ`SW-C1` `FastEthernet0/22`، و`AP-C3` لـ`SW-C3` `FastEthernet0/21`، و`AP-C4` لـ`SW-C3` `FastEthernet0/22`. الـAP فيه port Ethernet واحد اسمه Port 1.

**المطلوب تشوف:** أربع وصلات خضرا، واحدة لكل AP.

### الخطوة 1.26 - Cables 19 and 20 - the two Alexandria access points

كابلين **Copper Straight-Through**: `AP-A1` لـ`SW-A1` `FastEthernet0/21`، و`AP-A2` لـ`SW-A2` `FastEthernet0/21`.

**المطلوب تشوف:** وصلتين خضرا.

### الخطوة 1.27 - Cable - PC-C1 to SW-C3

Copper Straight-Through: من `PC-C1` `FastEthernet0` لـ`SW-C3` `FastEthernet0/6`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.28 - Cable - PC-C2 to SW-C3

Copper Straight-Through: من `PC-C2` `FastEthernet0` لـ`SW-C3` `FastEthernet0/7`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.29 - Cable - PC-C3 to SW-C3

Copper Straight-Through: من `PC-C3` `FastEthernet0` لـ`SW-C3` `FastEthernet0/8`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.30 - Cable - PC-C4 to SW-C2

Copper Straight-Through: من `PC-C4` `FastEthernet0` لـ`SW-C2` `FastEthernet0/6`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.31 - Cable - PC-C5 to SW-C2

Copper Straight-Through: من `PC-C5` `FastEthernet0` لـ`SW-C2` `FastEthernet0/7`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.32 - Cable - PC-C6 to SW-C2

Copper Straight-Through: من `PC-C6` `FastEthernet0` لـ`SW-C2` `FastEthernet0/8`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.33 - Cable - PC-A1 to SW-A1

Copper Straight-Through: من `PC-A1` `FastEthernet0` لـ`SW-A1` `FastEthernet0/6`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.34 - Cable - PC-A2 to SW-A1

Copper Straight-Through: من `PC-A2` `FastEthernet0` لـ`SW-A1` `FastEthernet0/7`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.35 - Cable - PC-A3 to SW-A2

Copper Straight-Through: من `PC-A3` `FastEthernet0` لـ`SW-A2` `FastEthernet0/6`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.36 - Cable - PC-A4 to SW-A2

Copper Straight-Through: من `PC-A4` `FastEthernet0` لـ`SW-A2` `FastEthernet0/7`.

**المطلوب تشوف:** اللمبة خضرا على الطرفين.

### الخطوة 1.37 - Phase 1 verification gate

قبل ما تكمّل، اتأكد من البناء الفيزيائي. عُدّ 34 جهاز. وعُدّ الوصلات: 3 وصلات WAN بين Routers، و2 بين Router وSwitch، و6 كابلات EtherChannel، وكابل للسيرفر، وكابلين للـcontrollers، و6 كابلات للـAPs، و10 كابلات للـPCs — يعني 30 كابل نحاس، وكمان 6 وصلات wireless من غير كابل. بعدها قف على كل وصلة: كلها لازم تبقى خضرا ما عدا وصلات Switch-to-Switch اللي ممكن تفضل برتقالي لحد ما STP يستقر.

**المطلوب تشوف:** 34 جهاز، و30 كابل نحاس، وكل وصلة خضرا أو برتقالي مؤقت، ومفيش أي وصلة حمرا.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 1.38 - Phase 1 save point

احفظ الملف باسم `Company-Phase1.pkt` (File > Save As). استخدم نفس النظام في كل مرحلة: `Company-Phase2.pkt` و`Company-Phase3.pkt` وهكذا، عشان تقدر ترجع مرحلة لورا من غير ما تخسر الشغل.

**المطلوب تشوف:** ملف Company-Phase1.pkt موجود وبيفتح بكل الـ34 جهاز في مكانهم.

## المرحلة 2 - الإعدادات الأساسية على التسعة أجهزة

الهدف: المتطلب الأول. على الأربع Routers والخمس Switches: hostname وenable secret وconsole password مع login وbanner وuser محلي وdomain name وRSA key وVTY lines بـSSH بس. مفيش VLANs ولا عناوين لسه.

### الخطوة 2.1 - Cairo-R1

اضغط على `Cairo-R1` > تبويب **CLI**. لو ظهرت شاشة الإعداد الأولى اكتب `no` واعمل Enter. الصق البلوك كله اللي تحت. أمر `crypto key generate rsa` بيسأل على الـmodulus، والبلوك فيه `1024` في السطر اللي بعده، فالصقه كله مرة واحدة.

```
enable
configure terminal
hostname Cairo-R1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
end
```

**المطلوب تشوف:** الـprompt بيخلص بـ`Cairo-R1(config)#` وبعد `end` بيبقى `Cairo-R1#`. اكتب `show crypto key mypubkey rsa` ولازم تشوف key بـ1024 bits. أول Router في Cairo، وهو اللي عليه وصلة الإنترنت.

> لو أمر المفتاح اشتكى إن الـdomain ناقص، يبقى سطر ip domain-name ما اتنفذش: الصقه تاني وبعده أمر المفتاح.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 2.2 - Cairo-R2

اضغط على `Cairo-R2` > تبويب **CLI**. لو ظهرت شاشة الإعداد الأولى اكتب `no` واعمل Enter. الصق البلوك كله اللي تحت. أمر `crypto key generate rsa` بيسأل على الـmodulus، والبلوك فيه `1024` في السطر اللي بعده، فالصقه كله مرة واحدة.

```
enable
configure terminal
hostname Cairo-R2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
end
```

**المطلوب تشوف:** الـprompt بيخلص بـ`Cairo-R2(config)#` وبعد `end` بيبقى `Cairo-R2#`. اكتب `show crypto key mypubkey rsa` ولازم تشوف key بـ1024 bits. Router الفرع الرئيسي اللي بيعمل inter-VLAN routing.

> لو أمر المفتاح اشتكى إن الـdomain ناقص، يبقى سطر ip domain-name ما اتنفذش: الصقه تاني وبعده أمر المفتاح.

### الخطوة 2.3 - Alex-R1

اضغط على `Alex-R1` > تبويب **CLI**. لو ظهرت شاشة الإعداد الأولى اكتب `no` واعمل Enter. الصق البلوك كله اللي تحت. أمر `crypto key generate rsa` بيسأل على الـmodulus، والبلوك فيه `1024` في السطر اللي بعده، فالصقه كله مرة واحدة.

```
enable
configure terminal
hostname Alex-R1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
end
```

**المطلوب تشوف:** الـprompt بيخلص بـ`Alex-R1(config)#` وبعد `end` بيبقى `Alex-R1#`. اكتب `show crypto key mypubkey rsa` ولازم تشوف key بـ1024 bits. Router فرع Alexandria.

> لو أمر المفتاح اشتكى إن الـdomain ناقص، يبقى سطر ip domain-name ما اتنفذش: الصقه تاني وبعده أمر المفتاح.

### الخطوة 2.4 - ISP

اضغط على `ISP` > تبويب **CLI**. لو ظهرت شاشة الإعداد الأولى اكتب `no` واعمل Enter. الصق البلوك كله اللي تحت. أمر `crypto key generate rsa` بيسأل على الـmodulus، والبلوك فيه `1024` في السطر اللي بعده، فالصقه كله مرة واحدة.

```
enable
configure terminal
hostname ISP
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
end
```

**المطلوب تشوف:** الـprompt بيخلص بـ`ISP(config)#` وبعد `end` بيبقى `ISP#`. اكتب `show crypto key mypubkey rsa` ولازم تشوف key بـ1024 bits. Router محاكاة الإنترنت — بياخد نفس الإعدادات زي أي Router في المشروع.

> لو أمر المفتاح اشتكى إن الـdomain ناقص، يبقى سطر ip domain-name ما اتنفذش: الصقه تاني وبعده أمر المفتاح.

### الخطوة 2.5 - SW-C1

اضغط على `SW-C1` > تبويب **CLI**. لو ظهرت شاشة الإعداد الأولى اكتب `no` واعمل Enter. الصق البلوك كله اللي تحت. أمر `crypto key generate rsa` بيسأل على الـmodulus، والبلوك فيه `1024` في السطر اللي بعده، فالصقه كله مرة واحدة.

```
enable
configure terminal
hostname SW-C1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
end
```

**المطلوب تشوف:** الـprompt بيخلص بـ`SW-C1(config)#` وبعد `end` بيبقى `SW-C1#`. اكتب `show crypto key mypubkey rsa` ولازم تشوف key بـ1024 bits. الـswitch بتاع التوزيع في Cairo.

### الخطوة 2.6 - SW-C2

اضغط على `SW-C2` > تبويب **CLI**. لو ظهرت شاشة الإعداد الأولى اكتب `no` واعمل Enter. الصق البلوك كله اللي تحت. أمر `crypto key generate rsa` بيسأل على الـmodulus، والبلوك فيه `1024` في السطر اللي بعده، فالصقه كله مرة واحدة.

```
enable
configure terminal
hostname SW-C2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
end
```

**المطلوب تشوف:** الـprompt بيخلص بـ`SW-C2(config)#` وبعد `end` بيبقى `SW-C2#`. اكتب `show crypto key mypubkey rsa` ولازم تشوف key بـ1024 bits. الـswitch بتاع الموظفين في Cairo.

### الخطوة 2.7 - SW-C3

اضغط على `SW-C3` > تبويب **CLI**. لو ظهرت شاشة الإعداد الأولى اكتب `no` واعمل Enter. الصق البلوك كله اللي تحت. أمر `crypto key generate rsa` بيسأل على الـmodulus، والبلوك فيه `1024` في السطر اللي بعده، فالصقه كله مرة واحدة.

```
enable
configure terminal
hostname SW-C3
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
end
```

**المطلوب تشوف:** الـprompt بيخلص بـ`SW-C3(config)#` وبعد `end` بيبقى `SW-C3#`. اكتب `show crypto key mypubkey rsa` ولازم تشوف key بـ1024 bits. الـswitch بتاع الإدارة في Cairo.

### الخطوة 2.8 - SW-A1

اضغط على `SW-A1` > تبويب **CLI**. لو ظهرت شاشة الإعداد الأولى اكتب `no` واعمل Enter. الصق البلوك كله اللي تحت. أمر `crypto key generate rsa` بيسأل على الـmodulus، والبلوك فيه `1024` في السطر اللي بعده، فالصقه كله مرة واحدة.

```
enable
configure terminal
hostname SW-A1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
end
```

**المطلوب تشوف:** الـprompt بيخلص بـ`SW-A1(config)#` وبعد `end` بيبقى `SW-A1#`. اكتب `show crypto key mypubkey rsa` ولازم تشوف key بـ1024 bits. الـswitch بتاع التوزيع في Alexandria.

### الخطوة 2.9 - SW-A2

اضغط على `SW-A2` > تبويب **CLI**. لو ظهرت شاشة الإعداد الأولى اكتب `no` واعمل Enter. الصق البلوك كله اللي تحت. أمر `crypto key generate rsa` بيسأل على الـmodulus، والبلوك فيه `1024` في السطر اللي بعده، فالصقه كله مرة واحدة.

```
enable
configure terminal
hostname SW-A2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
end
```

**المطلوب تشوف:** الـprompt بيخلص بـ`SW-A2(config)#` وبعد `end` بيبقى `SW-A2#`. اكتب `show crypto key mypubkey rsa` ولازم تشوف key بـ1024 bits. الـswitch بتاع Alexandria التاني.

### الخطوة 2.10 - Phase 2 verification gate

في كل جهاز من التسعة اكتب `show run | include hostname|enable secret|domain` و`show crypto key mypubkey rsa`. بعدها، في Cairo-R1 بس، اتأكد إن Telnet مقفول: من الـCLI اكتب `telnet 192.168.250.2`. لازم يفشل، لأن الـVTY lines بتقبل SSH بس.

**المطلوب تشوف:** تسعة أجهزة بالـhostname الصح والـenable secret والـdomain؛ مفتاح 1024-bit في كل واحد؛ ومحاولة Telnet مرفوضة.

> اختبار SSH الكامل محتاج عنوان IP على الجهاز، فهيحصل في المرحلة 5 خطوة 5.12، من Cairo-R2 لعنوان إدارة switch.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 2.11 - Phase 2 save point

احفظ باسم `Company-Phase2.pkt`.

**المطلوب تشوف:** الملف اتحفظ. لما تفتحه تاني هتلاقي نفس الـhostnames في كل CLI.

## المرحلة 3 - الـVLANs والـEtherChannels والترنكات ومنافذ الوصول والـPortFast وإدارة الـswitches

الهدف: المتطلبات 2 و3 وجزء من 10. على التلات switches بتوع Cairo والاتنين بتوع Alexandria: اعمل VLAN 10 و20، وابني التلات EtherChannels بـLACP، وخلّي وصلات الـrouter والـcontrollers ترنك، وحط كل منفذ جهاز في الـVLAN بتاعه، وشغّل PortFast على منافذ الـPCs بس، وادّي كل switch عنوان إدارة وdefault gateway.

### الخطوة 3.1 - SW-C1 - create VLAN 10 and VLAN 20

في CLI بتاع `SW-C1` اعمل الـVLANs الاتنين بأسمائهم.

```
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
```

**المطلوب تشوف:** `show vlan brief` بيوري VLAN 10 Management و VLAN 20 Employees بحالة active.

### الخطوة 3.2 - SW-C1 - EtherChannel Po1 towards SW-C2

ظبّط Fa0/1 و Fa0/2 كـtrunk EtherChannel بوضع LACP active.

```
configure terminal
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 1 mode active
exit
```

**المطلوب تشوف:** `show etherchannel summary` بيوري Po1(SU) ومعاه ports مربوطة (علامة P).

> الطرف التاني (SW-C2) لسه ما اتظبطش، فممكن Po1 يبان down لحد خطوة 3.8. ده طبيعي.

### الخطوة 3.3 - SW-C1 - EtherChannel Po2 towards SW-C3

ظبّط Fa0/3 و Fa0/4 كتاني قناة trunk بـLACP.

```
configure terminal
interface range fa0/3-4
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 2 mode active
exit
```

**المطلوب تشوف:** `show etherchannel summary` بيوري Po2(SU) ومعه ports مربوطة.

### الخطوة 3.4 - SW-C1 - trunk to the router on G0/1

خلّي الوصلة لـCairo-R2 ترنك شايلة VLAN 10 و20، native VLAN 1.

```
configure terminal
interface g0/1
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
exit
```

**المطلوب تشوف:** `show interfaces trunk` بيوري GigabitEthernet0/1 وVLAN 10 و20 مسموحين وforwarding.

### الخطوة 3.5 - SW-C1 - access ports for the server and AP-C1, AP-C2

حط Fa0/10 (السيرفر) و Fa0/21 (AP-C1) و Fa0/22 (AP-C2) في VLAN 10. من غير PortFast هنا: دي منافذ infrastructure مش منافذ PCs. منفذين الـAPs بيتحولوا trunk في الخطوة 8.9.

```
configure terminal
interface range fa0/10, fa0/21-22
switchport mode access
switchport access vlan 10
exit
```

**المطلوب تشوف:** `show vlan brief` بيحط Fa0/10 و Fa0/21 و Fa0/22 تحت VLAN 10.

### الخطوة 3.6 - SW-C1 - management address and default gateway

ادّي الـswitch عنوان الإدارة بتاعه على VLAN 10 ووجّهه لـgateway بتاع Cairo.

```
configure terminal
interface vlan 10
ip address 192.168.10.11 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
end
```

**المطلوب تشوف:** `show ip interface brief` بيوري Vlan10 up/up بالعنوان 192.168.10.11.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 3.7 - SW-C2 - create VLAN 10 and VLAN 20

نفس إنشاء الـVLANs على الـswitch بتاع الموظفين في Cairo.

```
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
```

**المطلوب تشوف:** الـVLANs الاتنين active في `show vlan brief`.

### الخطوة 3.8 - SW-C2 - EtherChannel Po1 towards SW-C1

ظبّط الطرف التاني من Po1 بنفس رقم القناة ونفس وضع LACP.

```
configure terminal
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 1 mode active
exit
```

**المطلوب تشوف:** في SW-C1 و SW-C2، `show etherchannel summary` بقى بيوري Po1(SU) بعضوين مربوطين.

### الخطوة 3.9 - SW-C2 - access ports for PC-C4, PC-C5, PC-C6

حط Fa0/6 و Fa0/7 و Fa0/8 في VLAN 20 مع PortFast، لأن دي منافذ الـ3 PCs بتوع الموظفين.

```
configure terminal
interface range fa0/6-8
switchport mode access
switchport access vlan 20
spanning-tree portfast
exit
```

**المطلوب تشوف:** `show vlan brief` بيحط التلات منافذ تحت VLAN 20، و`show spanning-tree interface fa0/6 detail` بيوري PortFast enabled.

### الخطوة 3.10 - SW-C2 - management address and default gateway

عنوان الإدارة 192.168.10.12 على VLAN 10، والـgateway 192.168.10.1.

```
configure terminal
interface vlan 10
ip address 192.168.10.12 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
end
```

**المطلوب تشوف:** Vlan10 up/up بالعنوان 192.168.10.12.

### الخطوة 3.11 - SW-C3 - create VLAN 10 and VLAN 20

نفس إنشاء الـVLANs على الـswitch بتاع الإدارة في Cairo.

```
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
```

**المطلوب تشوف:** الـVLANs الاتنين active.

### الخطوة 3.12 - SW-C3 - EtherChannel Po2 towards SW-C1

رقم القناة 2، LACP active، زي الطرف التاني.

```
configure terminal
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 2 mode active
exit
```

**المطلوب تشوف:** Po2(SU) بعضوين مربوطين في SW-C1 و SW-C3.

### الخطوة 3.13 - SW-C3 - access ports for PC-C1, PC-C2, PC-C3

Fa0/6 و Fa0/7 و Fa0/8 يدخلوا VLAN 10 مع PortFast: دول الـ3 PCs بتوع الإدارة.

```
configure terminal
interface range fa0/6-8
switchport mode access
switchport access vlan 10
spanning-tree portfast
exit
```

**المطلوب تشوف:** تلات منافذ تحت VLAN 10 وPortFast enabled.

### الخطوة 3.14 - SW-C3 - access ports for AP-C3 and AP-C4

Fa0/21 و Fa0/22 في VLAN 10، من غير PortFast. بيتحولوا trunk في الخطوة 8.9.

```
configure terminal
interface range fa0/21-22
switchport mode access
switchport access vlan 10
exit
```

**المطلوب تشوف:** منفذي الـAPs في VLAN 10.

### الخطوة 3.15 - SW-C3 - management address and default gateway

عنوان الإدارة 192.168.10.13 على VLAN 10، والـgateway 192.168.10.1.

```
configure terminal
interface vlan 10
ip address 192.168.10.13 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
end
```

**المطلوب تشوف:** Vlan10 up/up بالعنوان 192.168.10.13.

### الخطوة 3.16 - SW-C1 - trunk to WLC-Cairo on Fa0/11

منفذ الـcontroller لازم يبقى ترنك بـ**native VLAN 10**، لأن ترافيك الإدارة بتاع الـcontroller بيطلع untagged، وترافيك اللاسلكي بيتاج بـVLAN 20.

```
configure terminal
interface fa0/11
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
```

**المطلوب تشوف:** `show interfaces trunk` بيوري Fa0/11 وnative VLAN 10 وVLAN 10 و20 مسموحين.

### الخطوة 3.17 - SW-A1 - create VLAN 10 and VLAN 20

نفس إنشاء الـVLANs على الـswitch بتاع التوزيع في Alexandria.

```
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
```

**المطلوب تشوف:** الـVLANs الاتنين active.

### الخطوة 3.18 - SW-A1 - EtherChannel Po3 towards SW-A2

رقم القناة 3، LACP active.

```
configure terminal
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 3 mode active
exit
```

**المطلوب تشوف:** Po3(SU) بيظهر؛ ممكن يفضل down لحد خطوة 3.24.

### الخطوة 3.19 - SW-A1 - trunk to Alex-R1 on G0/1

ترنك شايل VLAN 10 و20، native VLAN 1.

```
configure terminal
interface g0/1
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
exit
```

**المطلوب تشوف:** `show interfaces trunk` بيوري GigabitEthernet0/1 وVLAN 10 و20.

### الخطوة 3.20 - SW-A1 - trunk to WLC-Alex on Fa0/11

ترنك بـnative VLAN 10 والـVLANs الاتنين مسموحين، زي منفذ الـcontroller في Cairo بالظبط.

```
configure terminal
interface fa0/11
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
```

**المطلوب تشوف:** Fa0/11 ترنك بـnative VLAN 10.

### الخطوة 3.21 - SW-A1 - access ports for PC-A1 and PC-A2

Fa0/6 و Fa0/7 في VLAN 10 مع PortFast: الـ2 PCs بتوع الإدارة في Alexandria.

```
configure terminal
interface range fa0/6-7
switchport mode access
switchport access vlan 10
spanning-tree portfast
exit
```

**المطلوب تشوف:** المنفذين تحت VLAN 10 وPortFast enabled.

### الخطوة 3.22 - SW-A1 - access port for AP-A1 on Fa0/21

Fa0/21 في VLAN 10، من غير PortFast. بيتحول trunk في الخطوة 8.18.

```
configure terminal
interface range fa0/21
switchport mode access
switchport access vlan 10
exit
```

**المطلوب تشوف:** Fa0/21 في VLAN 10.

### الخطوة 3.23 - SW-A1 - management address and default gateway

عنوان الإدارة 192.168.110.11 على VLAN 10، والـgateway 192.168.110.1.

```
configure terminal
interface vlan 10
ip address 192.168.110.11 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.110.1
end
```

**المطلوب تشوف:** Vlan10 up/up بالعنوان 192.168.110.11.

### الخطوة 3.24 - SW-A2 - create VLANs and EtherChannel Po3

اعمل الـVLANs الاتنين على SW-A2، وبعدها ظبّط الطرف التاني من القناة Po3 على Fa0/1-2.

```
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 3 mode active
exit
```

**المطلوب تشوف:** Po3(SU) بعضوين مربوطين في SW-A1 و SW-A2.

### الخطوة 3.25 - SW-A2 - access ports for PC-A3 and PC-A4

Fa0/6 و Fa0/7 في VLAN 20 مع PortFast: الـ2 PCs بتوع الموظفين في Alexandria.

```
configure terminal
interface range fa0/6-7
switchport mode access
switchport access vlan 20
spanning-tree portfast
exit
```

**المطلوب تشوف:** المنفذين تحت VLAN 20 وPortFast enabled.

### الخطوة 3.26 - SW-A2 - access port for AP-A2 on Fa0/21

Fa0/21 في VLAN 10، من غير PortFast. بيتحول trunk في الخطوة 8.18.

```
configure terminal
interface range fa0/21
switchport mode access
switchport access vlan 10
exit
```

**المطلوب تشوف:** Fa0/21 في VLAN 10.

### الخطوة 3.27 - SW-A2 - management address and default gateway

عنوان الإدارة 192.168.110.12 على VLAN 10، والـgateway 192.168.110.1.

```
configure terminal
interface vlan 10
ip address 192.168.110.12 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.110.1
end
```

**المطلوب تشوف:** Vlan10 up/up بالعنوان 192.168.110.12.

### الخطوة 3.28 - Phase 3 verification gate

اكتب الخمس أوامر دول في كل switch: `show vlan brief` و`show etherchannel summary` و`show interfaces trunk` و`show ip interface brief`، و`show spanning-tree interface fa0/6 detail` في الـswitches اللي فيها PCs. بعدها اضغط Fast Forward Time (زرار >> أو Alt+D) مرتين تلاتة عشان STP و LACP يستقروا قبل ما تحكم على حاجة.

**المطلوب تشوف:** VLAN 10 و20 على الخمس switches؛ وPo1 و Po2 و Po3 كلهم SU بعضوين؛ والترنكات بتوري VLAN 10 و20 (و Fa0/11 بـnative 10 على منافذ الـcontrollers)؛ والخمس SVIs شغالين بعنوان الإدارة؛ وPortFast على منافذ الـPCs بس.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 3.29 - Phase 3 save point

احفظ باسم `Company-Phase3.pkt`.

**المطلوب تشوف:** اتحفظ. مفيش حاجة اتغيرت على الـcanvas — إعدادات الـswitches بس.

## المرحلة 4 - الـinter-VLAN routing على Cairo-R2 و Alex-R1 (router-on-a-stick)

الهدف: المتطلب 2. حوّل الـrouterين بتوع الفروع لـgateways بـdot1q، سابإنترفيس لكل VLAN، عشان VLAN 10 و VLAN 20 يوصلوا لبعض جوه الفرع ويوصلوا للrouter.

### الخطوة 4.1 - Cairo-R2 - bring up the trunk interface G0/0

الواجهة الفيزيائية لازم تبقى up قبل ما السابإنترفيسس تفرق. وهي نفسها مش بتاخد IP.

```
configure terminal
interface g0/0
no ip address
no shutdown
exit
```

**المطلوب تشوف:** `show ip interface brief` بيوري GigabitEthernet0/0 بـup/up ومن غير IP (unassigned).

### الخطوة 4.2 - Cairo-R2 - VLAN 10 gateway on G0/0.10

اعمل سابإنترفيس dot1q للـVLAN 10 بعنوان الـgateway بتاع الإدارة في Cairo.

```
configure terminal
interface g0/0.10
encapsulation dot1q 10
ip address 192.168.10.1 255.255.255.0
no shutdown
exit
```

**المطلوب تشوف:** `show ip interface brief` بيوري GigabitEthernet0/0.10 بـup/up والعنوان 192.168.10.1.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 4.3 - Cairo-R2 - VLAN 20 gateway on G0/0.20

السابإنترفيس التانية شايلة VLAN الموظفين.

```
configure terminal
interface g0/0.20
encapsulation dot1q 20
ip address 192.168.20.1 255.255.255.0
no shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/0.20 بـup/up والعنوان 192.168.20.1، و`show ip route` بقى بيوري 192.168.10.0/24 و192.168.20.0/24 كـconnected.

### الخطوة 4.4 - Alex-R1 - bring up the trunk interface G0/0

نفس الطريقة على Router إسكندرية.

```
configure terminal
interface g0/0
no ip address
no shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/0 بـup/up ومن غير عنوان.

### الخطوة 4.5 - Alex-R1 - VLAN 10 gateway on G0/0.10

الـgateway بتاع الإدارة في Alexandria.

```
configure terminal
interface g0/0.10
encapsulation dot1q 10
ip address 192.168.110.1 255.255.255.0
no shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/0.10 بـup/up والعنوان 192.168.110.1.

### الخطوة 4.6 - Alex-R1 - VLAN 20 gateway on G0/0.20

الـgateway بتاع الموظفين في Alexandria.

```
configure terminal
interface g0/0.20
encapsulation dot1q 20
ip address 192.168.120.1 255.255.255.0
no shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/0.20 بـup/up والعنوان 192.168.120.1.

### الخطوة 4.7 - Phase 4 verification gate

في Cairo-R2 و Alex-R1 اكتب `show ip interface brief` و`show ip route`. لازم تلاقي أربع سابإنترفيسس up/up على الـrouterين، وكل Router بيوري شبكتين الـVLANs بتوعه كـconnected routes.

**المطلوب تشوف:** أربع سابإنترفيسس شغالين بعناوين الـgateways، وأربع connected routes /24، ومفيش IP على G0/0 الفيزيائي في الـrouterين.

> الـping بين الـVLANs محتاج الـPCs يبقى عندها عناوين، فهيجي بعد الـDHCP في المرحلة 7.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 4.8 - Phase 4 save point

احفظ باسم `Company-Phase4.pkt`.

**المطلوب تشوف:** اتحفظ.

## المرحلة 5 - وصلات الـWAN بين الـrouters والـloopback interfaces

الهدف: تدّي الوصلات التلاتة بين الـrouters ووصلة الإنترنت عناوين /30، وتحط loopback /32 في كل Router للـOSPF router-id، وتثبت إن كل وصلة بترد. المتطلب 8 معتمد على المرحلة دي.

### الخطوة 5.1 - Cairo-R1 - Internet-facing interface G0/0

ادّي عنوان للوصلة الناحية الـrouter بتاع الـISP. الواجهة دي هتبقى كمان NAT outside في المرحلة 6.

```
configure terminal
interface g0/0
ip address 192.168.250.9 255.255.255.252
no shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/0 بـup/up والعنوان 192.168.250.9/30.

### الخطوة 5.2 - Cairo-R1 - link to Cairo-R2 on G0/1

وصلة التراسل الداخلية مع Router الفرع.

```
configure terminal
interface g0/1
ip address 192.168.250.1 255.255.255.252
no shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/1 بـup/up والعنوان 192.168.250.1/30.

### الخطوة 5.3 - Cairo-R1 - loopback 0

الـloopback هي الـrouter-id بتاع OSPF. لازم تكون /32 وتكون موجودة قبل إعداد OSPF.

```
configure terminal
interface loopback 0
ip address 192.168.255.1 255.255.255.255
exit
```

**المطلوب تشوف:** `show ip interface brief` بيوري Loopback0 بـup/up والعنوان 192.168.255.1.

### الخطوة 5.4 - Cairo-R2 - link to Cairo-R1 on G0/1

الطرف التاني من وصلة التراسل الداخلية.

```
configure terminal
interface g0/1
ip address 192.168.250.2 255.255.255.252
no shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/1 بـup/up والعنوان 192.168.250.2/30.

### الخطوة 5.5 - Cairo-R2 - Cairo-Alex WAN on G0/2

الوصلة اللي بتربط الفرع الرئيسي بإسكندرية.

```
configure terminal
interface g0/2
ip address 192.168.250.5 255.255.255.252
no shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/2 بـup/up والعنوان 192.168.250.5/30.

### الخطوة 5.6 - Cairo-R2 - loopback 0

تاني router-id، نفس الطريقة.

```
configure terminal
interface loopback 0
ip address 192.168.255.2 255.255.255.255
exit
```

**المطلوب تشوف:** Loopback0 بـup/up والعنوان 192.168.255.2.

### الخطوة 5.7 - Alex-R1 - Cairo-Alex WAN on G0/1

طرف إسكندرية من وصلة الـWAN.

```
configure terminal
interface g0/1
ip address 192.168.250.6 255.255.255.252
no shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/1 بـup/up والعنوان 192.168.250.6/30.

### الخطوة 5.8 - Alex-R1 - loopback 0

التالت router-id.

```
configure terminal
interface loopback 0
ip address 192.168.255.3 255.255.255.255
exit
```

**المطلوب تشوف:** Loopback0 بـup/up والعنوان 192.168.255.3.

### الخطوة 5.9 - ISP - interface G0/0

الـRouter اللي بيحاكي الإنترنت بياخد الطرف التاني من وصلة Cairo-R1.

```
configure terminal
interface g0/0
ip address 192.168.250.10 255.255.255.252
no shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/0 بـup/up والعنوان 192.168.250.10/30.

### الخطوة 5.10 - ISP - loopback 0 as 8.8.8.8

الـloopback دي بتمثل سيرفر على الإنترنت. هي اللي هنعمل لها ping في اختبار الإنترنت بعدين.

```
configure terminal
interface loopback 0
ip address 8.8.8.8 255.255.255.255
exit
```

**المطلوب تشوف:** Loopback0 بـup/up والعنوان 8.8.8.8/32.

### الخطوة 5.11 - Phase 5 verification gate - the links answer each other

اكتب الـpings دي من CLI الـrouters، بالترتيب ده: في Cairo-R1 `ping 192.168.250.2` و`ping 192.168.250.10`؛ وفي Cairo-R2 `ping 192.168.250.1` و`ping 192.168.250.6`؛ وفي Alex-R1 `ping 192.168.250.5`.

**المطلوب تشوف:** الخمس pings بينجحوا 5/5. أي فشل هنا معناه عنوان غلط أو واجهة لسه مقفولة، ولازم يتصلح قبل OSPF.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 5.12 - SSH login test from Cairo-R2 to SW-C1

من CLI بتاع Cairo-R2، جرّب `ssh -l admin 192.168.10.11` واكتب `Admin@123`. وبعدها جرّب `telnet 192.168.10.11` وشوفه بيفشل.

**المطلوب تشوف:** SSH بيطلب الـpassword ويدخلك على `SW-C1#`، ومحاولة Telnet مرفوضة. ده بيثبت شرط SSH بس في المتطلب 1، ويثبت إن عناوين إدارة الـswitches من المرحلة 3 شغالة.

> لو SSH مرفوض، يبقى الـswitch معندوش طريق رجوع لـ192.168.250.2: راجع `ip default-gateway` على SW-C1 وعناوين السابإنترفيسس على Cairo-R2.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 5.13 - Phase 5 save point

احفظ باسم `Company-Phase5.pkt`.

**المطلوب تشوف:** اتحفظ.

## المرحلة 6 - OSPF area 0 والـdefault route والـNAT overload

الهدف: المتطلبين 8 و9. اعمل OSPF process واحد في area 0 على التلات routers بالـloopbacks كـrouter-ids، وحط static default route على Cairo-R1، وأعلنها في OSPF، وترجم عناوين الشركة بـNAT overload وهي خارجة.

### الخطوة 6.1 - Cairo-R1 - the static default route

وجّه الـedge Router لعنوان الـISP. من غير السطر ده مفيش طريق للإنترنت خالص.

```
configure terminal
ip route 0.0.0.0 0.0.0.0 192.168.250.10
end
```

**المطلوب تشوف:** `show ip route` بيوري `S* 0.0.0.0/0 [1/0] via 192.168.250.10`.

### الخطوة 6.2 - Cairo-R1 - mark G0/1 as NAT inside

واجهة inside هي اللي ناحية شبكة الشركة.

```
configure terminal
interface g0/1
ip nat inside
exit
```

**المطلوب تشوف:** `show run interface g0/1` فيه `ip nat inside`.

### الخطوة 6.3 - Cairo-R1 - mark G0/0 as NAT outside

واجهة outside هي اللي ناحية الـISP.

```
configure terminal
interface g0/0
ip nat outside
exit
```

**المطلوب تشوف:** `show run interface g0/0` فيه `ip nat outside`.

### الخطوة 6.4 - Cairo-R1 - the access list that defines what gets translated

سطر واحد بيسمح بكل بلوك الشركة 192.168.0.0/16.

```
configure terminal
access-list 1 permit 192.168.0.0 0.0.255.255
exit
```

**المطلوب تشوف:** `show access-lists` بيوري `permit 192.168.0.0, wildcard bits 0.0.255.255`.

### الخطوة 6.5 - Cairo-R1 - NAT overload on the outside interface

حوّل كل مصدر مسموح لعنوان الخروج الوحيد 192.168.250.9.

```
configure terminal
ip nat inside source list 1 interface g0/0 overload
end
```

**المطلوب تشوف:** `show ip nat translations` فاضية لحد ما يعدّي ترافيك — ده طبيعي. المهم إن الأمر اتقبل من غير خطأ.

### الخطوة 6.6 - Cairo-R1 - the OSPF process

الـrouter-id من الـloopback، وشبكة التراسل، وشبكة الـloopback، والـloopback تبقى passive.

```
configure terminal
router ospf 1
router-id 192.168.255.1
network 192.168.250.0 0.0.0.3 area 0
network 192.168.255.1 0.0.0.0 area 0
passive-interface loopback 0
exit
```

**المطلوب تشوف:** `show ip protocols` بيوري Router ID 192.168.255.1 والـprocess رقم 1.

### الخطوة 6.7 - Cairo-R1 - advertise the default route into OSPF

ده اللي بيحط الـdefault route جوه الـrouterين التانيين. من غير كلمة `always`، لأن الـstatic route موجودة أصلاً.

```
configure terminal
router ospf 1
default-information originate
exit
```

**المطلوب تشوف:** مفيش خطأ. وفي Cairo-R2 بعدين، `show ip route ospf` هيوري `O*E2 0.0.0.0/0`.

### الخطوة 6.8 - Cairo-R2 - the OSPF process

وصلة التراسل، وشبكتين الـVLANs، والـloopback، وpassive على ناحية الـLAN.

```
configure terminal
router ospf 1
router-id 192.168.255.2
network 192.168.250.0 0.0.0.3 area 0
network 192.168.250.4 0.0.0.3 area 0
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
network 192.168.255.2 0.0.0.0 area 0
passive-interface g0/0.10
passive-interface g0/0.20
passive-interface loopback 0
exit
```

**المطلوب تشوف:** `show ip ospf neighbor` بيوري Cairo-R1 (192.168.255.1) و Alex-R1 (192.168.255.3) بحالة FULL.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 6.9 - Alex-R1 - the OSPF process

نفس الطريقة للفرع التاني.

```
configure terminal
router ospf 1
router-id 192.168.255.3
network 192.168.250.4 0.0.0.3 area 0
network 192.168.110.0 0.0.0.255 area 0
network 192.168.120.0 0.0.0.255 area 0
network 192.168.255.3 0.0.0.0 area 0
passive-interface g0/0.10
passive-interface g0/0.20
passive-interface loopback 0
exit
```

**المطلوب تشوف:** `show ip ospf neighbor` في Alex-R1 بيوري Cairo-R2 (192.168.255.2) بحالة FULL.

### الخطوة 6.10 - Phase 6 verification gate

اتأكد من الـrouting وطريق الإنترنت: في Cairo-R2 اكتب `show ip ospf neighbor` و`show ip route ospf` و`show ip route 0.0.0.0`؛ وفي Alex-R1 نفس التلاتة؛ وبعدها من Cairo-R1 اكتب `ping 8.8.8.8`.

**المطلوب تشوف:** جارين FULL على Cairo-R2 وواحد على Alex-R1؛ وO routes للفرع البعيد؛ وسطر `O*E2 0.0.0.0/0` في الاتنين؛ والـping لـ8.8.8.8 بيرد 5/5.

> الـping من Cairo-R1 نفسه مش بيثبت الـNAT. الـNAT بيتثبت بعدين من PC، لأن الترافيك اللي بيعدّي على الـrouter بس هو اللي بيترجم.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 6.11 - Phase 6 save point

احفظ باسم `Company-Phase6.pkt`.

**المطلوب تشوف:** اتحفظ.

## المرحلة 7 - السيرفر المركزي: DHCP و DNS و HTTP والـrelays والـPCs السلكية

الهدف: المتطلبين 4 و5، وأول إثبات end-to-end للمتطلبات 1 و2 و9. ظبّط عنوان السيرفر، واعمل الأربع DHCP scopes، وضيف الـDNS records الاتنين، وانشر صفحة الويب، واعمل relay للـDHCP من التلات سابإنترفيسس البعيدة، وحوّل العشر PCs السلكية للـDHCP.

### الخطوة 7.1 - Server - static IPv4 settings

اضغط على `Server` > **Desktop** > **IP Configuration** > اختار **Static** واملا الأربع خانات.

```
IPv4 Address:     192.168.10.10
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.10.1
DNS Server:       192.168.10.10
```

**المطلوب تشوف:** نافذة IP Configuration بتوري العنوان وكلمة Static؛ ومفيش حاجة على DHCP.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 7.2 - Server - switch the DHCP service on and neutralise the default pool

اضغط `Server` > **Services** > **DHCP**. خلّي الخدمة **On**، وبعدها افتح الـpool الجاهز اسمه serverPool، خلّي Maximum Number of Users = 0 واضغط Save. كده منعنا pool مش متظبط إنه يوزّع عناوين مش في خطتنا.

**المطلوب تشوف:** خدمة DHCP بتوري On، وserverPool بيوري 0 users.

### الخطوة 7.3 - Server - DHCP scope Cairo-VLAN10

وأنت لسه في Services > DHCP، املا فورم الـpool واضغط **Add**.

```
Pool Name: Cairo-VLAN10
Default Gateway: 192.168.10.1
DNS Server: 192.168.10.10
Start IP Address: 192.168.10.101
Subnet Mask: 255.255.255.0
Maximum Number of Users: 100
then click Add
```

**المطلوب تشوف:** Cairo-VLAN10 بيظهر في ليستة الـpools بعنوان بداية 192.168.10.101.

### الخطوة 7.4 - Server - DHCP scope Cairo-VLAN20

تاني pool لـVLAN الموظفين في Cairo.

```
Pool Name: Cairo-VLAN20
Default Gateway: 192.168.20.1
DNS Server: 192.168.10.10
Start IP Address: 192.168.20.101
Subnet Mask: 255.255.255.0
Maximum Number of Users: 100
then click Add
```

**المطلوب تشوف:** Cairo-VLAN20 في الليستة.

### الخطوة 7.5 - Server - DHCP scope Alex-VLAN10

pool الإدارة في Alexandria.

```
Pool Name: Alex-VLAN10
Default Gateway: 192.168.110.1
DNS Server: 192.168.10.10
Start IP Address: 192.168.110.101
Subnet Mask: 255.255.255.0
Maximum Number of Users: 100
then click Add
```

**المطلوب تشوف:** Alex-VLAN10 في الليستة.

### الخطوة 7.6 - Server - DHCP scope Alex-VLAN20

pool الموظفين في Alexandria.

```
Pool Name: Alex-VLAN20
Default Gateway: 192.168.120.1
DNS Server: 192.168.10.10
Start IP Address: 192.168.120.101
Subnet Mask: 255.255.255.0
Maximum Number of Users: 100
then click Add
```

**المطلوب تشوف:** أربع pools بقوا موجودين: Cairo-VLAN10 و Cairo-VLAN20 و Alex-VLAN10 و Alex-VLAN20، كلهم DNS 192.168.10.10 و100 users.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 7.7 - Server - DNS service and the www record

اضغط `Server` > **Services** > **DNS**. خلّي DNS Service **On**، وبعدها ضيف أول A record بالاسم الكامل.

```
Name:     www.company.com
Type:     A Record
Address:  192.168.10.10
then click Add
```

**المطلوب تشوف:** ليستة الـrecords بتوري www.company.com رايح لـ192.168.10.10.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 7.8 - Server - DNS record for the bare domain

ضيف الـrecord التاني عشان اللي يكتب الدومين لوحده يوصل للصفحة كمان.

```
Name:     company.com
Type:     A Record
Address:  192.168.10.10
then click Add
```

**المطلوب تشوف:** اتنين A records: www.company.com و company.com، الاتنين على 192.168.10.10.

### الخطوة 7.9 - Server - the website itself

اضغط `Server` > **Services** > **HTTP**. سيب HTTP **On**، اضغط **(edit)** جنب index.html، امسح كل اللي في المحرر والصق الصفحة دي، وبعدها Save.

```
<html><body>
<h1>Company</h1>
<p>Cairo branch - main office</p>
<p>Alexandria branch - second office</p>
<p>www.company.com</p>
</body></html>
```

**المطلوب تشوف:** الـfile manager بيوري index.html بالنص بتاعك، ومن أي PC المتصفح بيفتح الصفحة دي على http://192.168.10.10.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 7.10 - Cairo-R2 - DHCP relay for the employee VLAN

السيرفر في VLAN 10، فالسابإنترفيس بتاعة VLAN 20 بس هي اللي محتاجة relay جوه Cairo.

```
configure terminal
interface g0/0.20
ip helper-address 192.168.10.10
exit
```

**المطلوب تشوف:** `show run interface g0/0.20` فيه سطر الـhelper.

### الخطوة 7.11 - Alex-R1 - DHCP relay for the Alexandria management VLAN

إسكندرية شبكة مختلفة عن السيرفر، فالاتنين بيعملوا relay.

```
configure terminal
interface g0/0.10
ip helper-address 192.168.10.10
exit
```

**المطلوب تشوف:** الـhelper موجود على g0/0.10.

### الخطوة 7.12 - Alex-R1 - DHCP relay for the Alexandria employee VLAN

تاني helper على نفس الـrouter.

```
configure terminal
interface g0/0.20
ip helper-address 192.168.10.10
exit
```

**المطلوب تشوف:** السابإنترفيسس الاتنين في إسكندرية عليهم الـhelper؛ و`show ip route` بيوري route لـ192.168.10.0/24 اتعلمت من OSPF.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 7.13 - Cairo PCs - switch the six PCs to DHCP

في كل واحد من `PC-C1` و`PC-C2` و`PC-C3` و`PC-C4` و`PC-C5` و`PC-C6`: افتح Desktop > IP Configuration واختار **DHCP**. استنى العنوان وبعدها اتأكد منه.

**المطلوب تشوف:** PC-C1..PC-C3 بياخدوا 192.168.10.x، وPC-C4..PC-C6 بياخدوا 192.168.20.x، وكلهم عليهم gateway بتاع الـVLAN بتاعهم وDNS 192.168.10.10.

> لو PC واخد 169.254.x.x، يبقى الـVLAN بتاعه مفيهاش relay شغال: راجع خطوات 7.10 لـ7.12 وإن OSPF شغال.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 7.14 - Alexandria PCs - switch the four PCs to DHCP

في كل واحد من `PC-A1` و`PC-A2` و`PC-A3` و`PC-A4`: Desktop > IP Configuration > **DHCP**.

**المطلوب تشوف:** PC-A1 و PC-A2 بياخدوا 192.168.110.x، و PC-A3 و PC-A4 بياخدوا 192.168.120.x.

### الخطوة 7.15 - Phase 7 verification gate - the first real end-to-end tests

من `PC-C1` (VLAN 10 في Cairo) اكتب أربع أوامر: `ping 192.168.20.101` (VLAN الموظفين في نفس الفرع)، و`ping 192.168.10.10` (السيرفر)، و`ping 8.8.8.8` (الإنترنت عن طريق NAT)، وبعدها افتح المتصفح على `http://www.company.com`. وبعدها من `PC-A3` اكتب `ping 192.168.10.10` وافتح نفس العنوان في المتصفح.

**المطلوب تشوف:** كل الـpings بترد، والصفحة بتفتح بالاسم من الفرعين، و`show ip nat translations` على Cairo-R1 بيوري الترجمات وقت الـping.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 7.16 - Phase 7 save point

احفظ باسم `Company-Phase7.pkt`.

**المطلوب تشوف:** اتحفظ.

## المرحلة 8 - الـcontrollers الاتنين والست APs والست Laptops

الهدف: المتطلب 6. شغّل الـcontrollers الاتنين بعنوان إدارة، واعمل واجهة employees الديناميكية على VLAN 20 في كل واحد، وانشر Company-WiFi بـWPA2-PSK، وسجّل الست APs، ووصّل الست Laptops بحيث كل واحد يبقى على الـAP بتاعه وياخد عنوان من pool الـVLAN 20.

### الخطوة 8.1 - WLC-Cairo - bootstrap management address

اضغط `WLC-Cairo` > تبويب **Config** > **INTERFACE** > **Management** واملا الأربع خانات. الـcontroller محتاج عنوان قبل ما تفتح الـGUI بتاعه.

```
IP Address:       192.168.10.20
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.10.1
DNS Server:       192.168.10.10
```

**المطلوب تشوف:** من PC-C1: Desktop > Command Prompt، و`ping 192.168.10.20` بيرد.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 8.2 - WLC-Cairo - first web login and admin account

على `PC-C1`: Desktop > **Web Browser**، وافتح `https://192.168.10.20` (لو مش فاتح، جرّب `http://192.168.10.20`). أول زيارة بتطلب منك تعمل حساب admin.

```
Username:          admin
Password:          Admin@123
Confirm Password:  Admin@123
then click Start
```

**المطلوب تشوف:** الـsetup wizard بيفتح وأول صفحة فيه System Info.

> ملف التصميم مش بيحدد password الـWLC GUI، فده افتراض معلن: admin / Admin@123 على الاتنين.

### الخطوة 8.3 - WLC-Cairo - wizard page 1, system name

اكتب اسم الـcontroller واضغط Next.

```
System Name: WLC-Cairo
```

**المطلوب تشوف:** الصفحة اللي بعدها بتطلب بيانات واجهة الإدارة.

### الخطوة 8.4 - WLC-Cairo - wizard page 2, management interface

سيب عنوان الإدارة وحط **Management VLAN ID = 0**. الصفر معناه إن الـcontroller بيبعت ترافيك الإدارة untagged، وده مطابق لمنفذ الـswitch اللي عملناه native VLAN 10.

```
IP Address:            192.168.10.20
Subnet Mask:           255.255.255.0
Default Gateway:       192.168.10.1
Management VLAN ID:    0
then click Next
```

**المطلوب تشوف:** الـwizard بينتقل لصفحة الشبكة اللاسلكية.

> لو حطيت 10 هنا، فرامات الإدارة هتتاج والـcontroller هيبقى مش متاح. سيبها 0.

### الخطوة 8.5 - WLC-Cairo - wizard page 3, the SSID and WPA2

اعمل الشبكة اللاسلكية بالاسم والـpassword بتاع WPA2 من التصميم.

```
Network Name (SSID):  Company-WiFi
Security:             WPA2 Personal
Passphrase:           Company@12345
Confirm Passphrase:   Company@12345
then Next > Next > Apply > OK
```

**المطلوب تشوف:** الـcontroller بيطبّق الإعدادات ويعمل restart.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 8.6 - WLC-Cairo - log back in and open the advanced view

اضغط Fast Forward Time (>>) مرتين، وبعدها في متصفح PC-C1 افتح `https://192.168.10.20` تاني، وسجّل الدخول، واضغط **Advanced** فوق على اليمين عشان تظهر القائمة الكاملة.

```
Username: admin
Password: Admin@123
then click Login, then Advanced
```

**المطلوب تشوف:** شريط القوائم الكامل بيظهر: MONITOR و WLANs و CONTROLLER و WIRELESS و MANAGEMENT و COMMANDS.

### الخطوة 8.7 - WLC-Cairo - create the dynamic interface employees

في GUI الـcontroller افتح **CONTROLLER > Interfaces > New** واعمل الواجهة اللي هتشيل العملاء اللاسلكيين على VLAN 20.

```
Interface Name:     employees
VLAN Identifier:    20
then click Apply
```

**المطلوب تشوف:** صفحة تعديل employees بتفتح وبتطلب port وaddress وmask وgateway وDHCP server.

### الخطوة 8.8 - WLC-Cairo - address the employees interface

املا خانات الواجهة الديناميكية بالظبط زي اللي تحت، وبعدها Apply و OK على التحذير.

```
Port Number:           1
IP Address:            192.168.20.2
Netmask:               255.255.255.0
Gateway:               192.168.20.1
Primary DHCP Server:   192.168.10.10
then Apply, then OK
```

**المطلوب تشوف:** CONTROLLER > Interfaces بيوري management (192.168.10.20) و employees (192.168.20.2، VLAN 20).

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 8.9 - WLC-Cairo - bind the WLAN to the employees interface

افتح **WLANs**، اضغط على WLAN ID بتاع Company-WiFi، وفي تبويب **General** اتأكد إنه enabled ومربوط بـemployees. وبعدها في تبويب **Advanced** علّم على FlexConnect Local Switching و Local Auth، وحوّل منافذ الـAPs على الـswitches لـtrunk.

```
Profile Name:                  Company-WiFi
SSID:                          Company-WiFi
Status:                        Enabled (ticked)
Interface/Interface Group(G):  employees
then open the Advanced tab:
FlexConnect Local Switching:   Enabled (ticked)
FlexConnect Local Auth:        Enabled (ticked)
then click Apply

On SW-C1 and again on SW-C3:
configure terminal
interface range fa0/21-22
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
```

**المطلوب تشوف:** صفحة الـWLAN بتتحفظ من غير شريط خطأ أحمر، و`show interfaces trunk` على SW-C1 و SW-C3 بيوري Fa0/21 و Fa0/22 على native VLAN 10.

> السبب: مع الـcentral switching، Packet Tracer بيطلّع ترافيك العملاء من الـWLC-2504 من غير tag، فبيقع في native VLAN 10 واللابتوبات بتاخد عناوين 192.168.10.x. مع الـlocal switching الـAP نفسه هو اللي بيحط العملاء في VLAN 20، وعشان كده منفذه لازم يبقى trunk. الـAPs لسه مسجّلة على الـcontroller وبتاخد إعداداتها منه.

### الخطوة 8.10 - WLC-Cairo - WPA2-PSK security on the WLAN

على نفس الـWLAN افتح تبويب **Security** > **Layer 2** وظبّط WPA2 بمفتاح مشترك.

```
Layer 2 Security:   WPA+WPA2
WPA2 Policy:        ticked
AES:                ticked
Auth Key Mgmt:      PSK ticked
PSK Format:         ASCII
PSK:                Company@12345
then click Apply
```

**المطلوب تشوف:** ليستة الـWLANs بتوري سياسة الأمان [WPA2][Auth(PSK)].

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 8.11 - WLC-Cairo - save the configuration

اضغط **Save Configuration** فوق على يمين GUI الـcontroller وأكّد OK. من غير كده الإعدادات بتضيع مع أول restart.

**المطلوب تشوف:** رسالة تأكيد بتظهر والصفحة بتعمل reload والإعدادات محفوظة.

### الخطوة 8.12 - WLC-Alex - bootstrap management address

زي controller القاهرة، بأرقام إسكندرية.

```
IP Address:       192.168.110.20
Subnet Mask:      255.255.255.0
Default Gateway:  192.168.110.1
DNS Server:       192.168.10.10
```

**المطلوب تشوف:** من PC-A1: `ping 192.168.110.20` بيرد.

### الخطوة 8.13 - WLC-Alex - first login, admin account and system name

على `PC-A1` افتح المتصفح على `https://192.168.110.20`، واعمل حساب الـadmin، وحط اسم النظام.

```
Username: admin
Password: Admin@123
Confirm:  Admin@123
then Start
System Name: WLC-Alex
then Next
```

**المطلوب تشوف:** الـwizard بيوصل لصفحة واجهة الإدارة.

### الخطوة 8.14 - WLC-Alex - management interface with VLAN ID 0

نفس القاعدة زي القاهرة: VLAN ID = 0 لأن المنفذ untagged على native VLAN 10.

```
IP Address:            192.168.110.20
Subnet Mask:           255.255.255.0
Default Gateway:       192.168.110.1
Management VLAN ID:    0
then Next
```

**المطلوب تشوف:** الـwizard بينتقل لصفحة الـSSID.

### الخطوة 8.15 - WLC-Alex - SSID and WPA2 in the wizard

نفس الـSSID ونفس الـpassword بتاع القاهرة، عشان أي Laptop ينتقل بين الفرعين يتصل من غير أي تغيير.

```
Network Name (SSID):  Company-WiFi
Security:             WPA2 Personal
Passphrase:           Company@12345
Confirm Passphrase:   Company@12345
then Next > Next > Apply > OK
```

**المطلوب تشوف:** الـcontroller بيعمل restart.

### الخطوة 8.16 - WLC-Alex - log back in

Fast Forward Time مرتين، وافتح المتصفح تاني، وسجّل الدخول، واضغط Advanced.

```
Username: admin
Password: Admin@123
```

**المطلوب تشوف:** قائمة الـcontroller الكاملة بتظهر.

### الخطوة 8.17 - WLC-Alex - the employees dynamic interface

CONTROLLER > Interfaces > New، وبعدها املا الخانات بأرقام VLAN 20 بتاعة إسكندرية.

```
Interface Name:        employees
VLAN Identifier:       20
then Apply
Port Number:           1
IP Address:            192.168.120.2
Netmask:               255.255.255.0
Gateway:               192.168.120.1
Primary DHCP Server:   192.168.10.10
then Apply, then OK
```

**المطلوب تشوف:** Interfaces بيوري management 192.168.110.20 و employees 192.168.120.2.

### الخطوة 8.18 - WLC-Alex - bind the WLAN and set WPA2

افتح WLANs > الـWLAN بتاع Company-WiFi وحط الواجهة employees، وبعدها أمان الطبقة التانية.

```
General tab:  Interface = employees, Status = Enabled
Advanced tab: FlexConnect Local Switching and FlexConnect Local Auth ticked
Security > Layer 2:
  Layer 2 Security: WPA+WPA2
  WPA2 Policy and AES: ticked
  PSK: ticked, ASCII, Company@12345
then Apply

On SW-A1 and again on SW-A2:
configure terminal
interface fa0/21
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
```

**المطلوب تشوف:** الـWLAN بيوري [WPA2][Auth(PSK)] ومربوط بـemployees.

### الخطوة 8.19 - WLC-Alex - save the configuration

Save Configuration فوق على اليمين، وأكّد OK.

**المطلوب تشوف:** الإعدادات بتفضل بعد الـrestart.

### الخطوة 8.20 - Both controllers - the access points must register

الـAPs اتشغّلوا في المرحلة 1 قبل ما يبقى فيه DHCP، فصحّحهم: اضغط Fast Forward Time تلات مرات. وبعدها قف بالماوس على `AP-C1` و`AP-C2` و`AP-C3` و`AP-C4` واتأكد إن الـtooltip بيوري عنوان في 192.168.10.101-200 واتصال CAPWAP بـ192.168.10.20.

**المطلوب تشوف:** في GUI بتاع WLC-Cairo، WIRELESS > Access Points > All APs بيسرد أربع APs بحالة Registered وعناوين في 192.168.10.x.

> لو AP من غير عنوان، اشيل الـpower adapter من تبويب Physical ورجّعه، وبعدها Fast Forward مرتين.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 8.21 - Both controllers - the Alexandria APs

نفس الفحص لـ`AP-A1` و`AP-A2`: عنوان في الـtooltip في 192.168.110.101-200، وCAPWAP على 192.168.110.20.

**المطلوب تشوف:** WLC-Alex WIRELESS > Access Points بيوري اتنين APs بحالة Registered.

### الخطوة 8.22 - LAP-C1 - join Company-WiFi

على `LAP-C1`: Desktop > **PC Wireless** > تبويب **Connect** > Refresh، اختار **Company-WiFi**، اضغط Connect، واكتب الـpassword. لازم يرتبط بـ`AP-C1`، فخليهم جنب بعض في الـPhysical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**المطلوب تشوف:** PC Wireless بيوري Connected to Company-WiFi، وDesktop > IP Configuration بيوري عنوان في 192.168.20.101-200 والـgateway 192.168.20.1.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 8.23 - LAP-C2 - join Company-WiFi

على `LAP-C2`: Desktop > **PC Wireless** > تبويب **Connect** > Refresh، اختار **Company-WiFi**، اضغط Connect، واكتب الـpassword. لازم يرتبط بـ`AP-C2`، فخليهم جنب بعض في الـPhysical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**المطلوب تشوف:** PC Wireless بيوري Connected to Company-WiFi، وDesktop > IP Configuration بيوري عنوان في 192.168.20.101-200 والـgateway 192.168.20.1.

### الخطوة 8.24 - LAP-C3 - join Company-WiFi

على `LAP-C3`: Desktop > **PC Wireless** > تبويب **Connect** > Refresh، اختار **Company-WiFi**، اضغط Connect، واكتب الـpassword. لازم يرتبط بـ`AP-C3`، فخليهم جنب بعض في الـPhysical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**المطلوب تشوف:** PC Wireless بيوري Connected to Company-WiFi، وDesktop > IP Configuration بيوري عنوان في 192.168.20.101-200 والـgateway 192.168.20.1.

### الخطوة 8.25 - LAP-C4 - join Company-WiFi

على `LAP-C4`: Desktop > **PC Wireless** > تبويب **Connect** > Refresh، اختار **Company-WiFi**، اضغط Connect، واكتب الـpassword. لازم يرتبط بـ`AP-C4`، فخليهم جنب بعض في الـPhysical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**المطلوب تشوف:** PC Wireless بيوري Connected to Company-WiFi، وDesktop > IP Configuration بيوري عنوان في 192.168.20.101-200 والـgateway 192.168.20.1.

### الخطوة 8.26 - LAP-A1 - join Company-WiFi

على `LAP-A1`: Desktop > **PC Wireless** > تبويب **Connect** > Refresh، اختار **Company-WiFi**، اضغط Connect، واكتب الـpassword. لازم يرتبط بـ`AP-A1`، فخليهم جنب بعض في الـPhysical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**المطلوب تشوف:** PC Wireless بيوري Connected to Company-WiFi، وDesktop > IP Configuration بيوري عنوان في 192.168.120.101-200 والـgateway 192.168.120.1.

### الخطوة 8.27 - LAP-A2 - join Company-WiFi

على `LAP-A2`: Desktop > **PC Wireless** > تبويب **Connect** > Refresh، اختار **Company-WiFi**، اضغط Connect، واكتب الـpassword. لازم يرتبط بـ`AP-A2`، فخليهم جنب بعض في الـPhysical view.

```
SSID:        Company-WiFi
WPA2-PSK:    Company@12345
then Connect
```

**المطلوب تشوف:** PC Wireless بيوري Connected to Company-WiFi، وDesktop > IP Configuration بيوري عنوان في 192.168.120.101-200 والـgateway 192.168.120.1.

### الخطوة 8.28 - Both controllers - prove each laptop is on its own AP

Packet Tracer مش بيدعم صفحة MONITOR > Clients، فالإثبات من مكانين: وصلة الوايرلس المرسومة على الـlogical canvas من كل Laptop للـAP بتاعه، و WIRELESS > All APs على الاتنين controllers: أربعة APs على WLC-Cairo واتنين على WLC-Alex.

**المطلوب تشوف:** Cairo: LAP-C1 تحت AP-C1، و LAP-C2 تحت AP-C2، و LAP-C3 تحت AP-C3، و LAP-C4 تحت AP-C4. Alexandria: LAP-A1 تحت AP-A1، و LAP-A2 تحت AP-A2.

> لو Laptop ارتبط بـAP غلط، قرّبه من الـAP بتاعه في الـ**Physical** view، واعمل Disconnect ثم Connect من PC Wireless. مكانه على الـlogical canvas مش بيأثر على الإشارة.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 8.29 - Phase 8 save point

احفظ باسم `Company-Phase8.pkt`.

**المطلوب تشوف:** اتحفظ.

## المرحلة 9 - IPv6 على VLAN 10 والـOSPFv3 والـSLAAC

الهدف: المتطلب 7، وكمان وصول IPv6 بين الفرعين. شغّل IPv6 routing، وادّي عناوين لسابإنترفيسس VLAN 10 ولوصلات الـWAN التلاتة، وشغّل OSPFv3 بين الـrouters، وسيب الـPCs بتوع VLAN 10 يبنوا عناوينهم بـSLAAC.

### الخطوة 9.1 - Cairo-R1 - turn the router into an IPv6 router

أمر واحد بيشغّل IPv6 routing و Router Advertisements على كل واجهة عندها عنوان IPv6.

```
configure terminal
ipv6 unicast-routing
exit
```

**المطلوب تشوف:** مفيش خطأ، و`show ipv6 interface brief` لسه بيوري واجهات من غير عناوين في اللحظة دي.

### الخطوة 9.2 - Cairo-R1 - IPv6 on the ISP-facing link

ادّي عنوان للوصلة الناحية الـISP. مفيش routing protocol هنا، عنوان بس.

```
configure terminal
interface g0/0
ipv6 address 2001:db8:250:3::1/64
exit
```

**المطلوب تشوف:** `show ipv6 interface g0/0` بيوري 2001:db8:250:3::1/64.

### الخطوة 9.3 - Cairo-R1 - IPv6 on the link to Cairo-R2, with OSPFv3

ادّي عنوان لوصلة التراسل وشغّل OSPFv3 عليها.

```
configure terminal
interface g0/1
ipv6 address 2001:db8:250:1::1/64
ipv6 ospf 1 area 0
exit
```

**المطلوب تشوف:** `show ipv6 interface brief` بيوري 2001:db8:250:1::1/64 على GigabitEthernet0/1.

### الخطوة 9.4 - Cairo-R1 - the OSPFv3 process

اعمل process الـOSPFv3 وادّيها نفس الـrouter-id بتاع الـIPv4.

```
configure terminal
ipv6 router ospf 1
router-id 192.168.255.1
exit
```

**المطلوب تشوف:** `show ipv6 protocols` بيسرد OSPFv3 process 1 بـRouter ID 192.168.255.1.

### الخطوة 9.5 - Cairo-R2 - enable IPv6 routing

نفس الأمر الأول على Router الفرع.

```
configure terminal
ipv6 unicast-routing
exit
```

**المطلوب تشوف:** مفيش خطأ.

### الخطوة 9.6 - Cairo-R2 - IPv6 on the VLAN 10 subinterface, with OSPFv3

دي الواجهة اللي الـPCs بتوع VLAN 10 هياخدوا منها عنوان SLAAC.

```
configure terminal
interface g0/0.10
ipv6 address 2001:db8:10::1/64
ipv6 ospf 1 area 0
exit
```

**المطلوب تشوف:** `show ipv6 interface g0/0.10` بيوري 2001:db8:10::1/64 والواجهة up.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 9.7 - Cairo-R2 - IPv6 on the link to Cairo-R1

الطرف التاني من وصلة التراسل الأولى.

```
configure terminal
interface g0/1
ipv6 address 2001:db8:250:1::2/64
ipv6 ospf 1 area 0
exit
```

**المطلوب تشوف:** 2001:db8:250:1::2/64 على GigabitEthernet0/1.

### الخطوة 9.8 - Cairo-R2 - IPv6 on the Cairo-Alex WAN

الوصلة الناحية إسكندرية بتاخد /64 خاصة بيها.

```
configure terminal
interface g0/2
ipv6 address 2001:db8:250:2::1/64
ipv6 ospf 1 area 0
exit
```

**المطلوب تشوف:** 2001:db8:250:2::1/64 على GigabitEthernet0/2.

### الخطوة 9.9 - Cairo-R2 - OSPFv3 process and the passive VLAN 10 subinterface

الـrouter-id، وبعدها خلّي سابإنترفيس VLAN 10 passive عشان مفيش hellos تروح للـPCs.

```
configure terminal
ipv6 router ospf 1
router-id 192.168.255.2
passive-interface g0/0.10
exit
```

**المطلوب تشوف:** `show ipv6 ospf neighbor` لسه فاضي في اللحظة دي؛ هيتما ببعد ما Alex-R1 يتظبط.

> لو Packet Tracer رفض سطر passive-interface جوه ipv6 router ospf، سيبه وكمّل: مفيش جار OSPFv3 على VLAN 10 أصلاً، فمفيش أي فرق على الشبكة.

### الخطوة 9.10 - Alex-R1 - enable IPv6 routing

نفس الأمر على Router إسكندرية.

```
configure terminal
ipv6 unicast-routing
exit
```

**المطلوب تشوف:** مفيش خطأ.

### الخطوة 9.11 - Alex-R1 - IPv6 on the VLAN 10 subinterface, with OSPFv3

برفكس SLAAC بتاع VLAN 10 في إسكندرية.

```
configure terminal
interface g0/0.10
ipv6 address 2001:db8:110::1/64
ipv6 ospf 1 area 0
exit
```

**المطلوب تشوف:** 2001:db8:110::1/64 على GigabitEthernet0/0.10.

### الخطوة 9.12 - Alex-R1 - IPv6 on the Cairo-Alex WAN

طرف إسكندرية من /64 بتاع الـWAN.

```
configure terminal
interface g0/1
ipv6 address 2001:db8:250:2::2/64
ipv6 ospf 1 area 0
exit
```

**المطلوب تشوف:** 2001:db8:250:2::2/64 على GigabitEthernet0/1، و`show ipv6 ospf neighbor` بقى بيوري Cairo-R2.

### الخطوة 9.13 - Alex-R1 - OSPFv3 process

الـrouter-id والسابإنترفيس passive بتاع VLAN 10.

```
configure terminal
ipv6 router ospf 1
router-id 192.168.255.3
passive-interface g0/0.10
exit
```

**المطلوب تشوف:** `show ipv6 route ospf` على Alex-R1 بيسرد برفكس VLAN 10 بتاع Cairo وهو 2001:db8:10::/64.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 9.14 - ISP - IPv6 address only, no routing

الإنترنت المحاكى بياخد عنوان على الوصلة من باب الاكتمال، ومفيش أي حاجة تانية.

```
configure terminal
interface g0/0
ipv6 address 2001:db8:250:3::2/64
exit
```

**المطلوب تشوف:** 2001:db8:250:3::2/64 على واجهة الـISP، والـISP مفيهوش OSPFv3 خالص.

### الخطوة 9.15 - Cairo VLAN 10 PCs - switch IPv6 to automatic (SLAAC)

في `PC-C1` و`PC-C2` و`PC-C3`: Desktop > IP Configuration > قسم IPv6، اختار **Automatic** (مش DHCP ولا Static)، وبعدها شوف العنوان اللي اتبنى.

**المطلوب تشوف:** كل PC بيوري عنوان IPv6 جوه 2001:db8:10::/64 مبني من الـMAC بتاعه.

> العنوان بييجي مع الـRouter Advertisement الجاي من الـrouter، وده ممكن ياخد لحد عشر دقايق simulation. اضغط Fast Forward Time كذا مرة قبل ما تحكم إنها فشلت. اللابتوبات ممكن هي كمان توري عنوان من نفس الـprefix: الـAP بيمرّر إعلان الـnative VLAN 10 لعملائه. VLAN 20 نفسها مفيهاش أي إعداد IPv6.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 9.16 - Alexandria VLAN 10 PCs - switch IPv6 to automatic

نفس الحاجة في `PC-A1` و`PC-A2`، والمفروض يقعوا جوه 2001:db8:110::/64.

**المطلوب تشوف:** الاتنين بتوع الإدارة في إسكندرية بيوروا عنوان جوه 2001:db8:110::/64.

### الخطوة 9.17 - Phase 9 verification gate - three IPv6 pings

على `PC-C1` اكتب `ping 2001:db8:10::1` (الـgateway). وبعدها خد عنوان PC تاني من VLAN 10 في Cairo من `ipconfig` بتاعه واعمل له ping. وبعدها خد عنوان PC من VLAN 10 في إسكندرية من `ipconfig` بتاعه واعمل له ping عبر الـWAN.

**المطلوب تشوف:** التلات pings بيردوا. متفترضش عنوان زي ::2 — SLAAC بيبني الجزء الأخير من الـMAC، فاقراه من ipconfig.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 9.18 - Phase 9 save point

احفظ باسم `Company-Phase9.pkt`.

**المطلوب تشوف:** اتحفظ.

## المرحلة 10 - الـport security على منفذ PC واحد وإقفال كل المنافذ غير المستخدمة

الهدف: المتطلب 10. أمّن SW-C2 Fa0/8 بـsticky learning وshutdown عند المخالفة، وبعدها اقفل administratively كل منفذ في الأربع Routers والخمس Switches مش عليه كابل.

### الخطوة 10.1 - SW-C2 - port security on Fa0/8, the port of PC-C6

اقفل المنفذ على أول MAC address يتعلمه، وخلّي أي جهاز تاني يقفل المنفذ.

```
configure terminal
interface fa0/8
switchport mode access
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit
```

**المطلوب تشوف:** `show port-security interface fa0/8` بيوري Port Status Secure-up و Maximum 1 و Violation Shutdown، وعنوان sticky واحد بعد ما PC-C6 يبعت ترافيك.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 10.2 - SW-C2 - prove the sticky address was learned

اكتب التلات أوامر دي واتأكد إن الـMAC اللي اتعلم هو بتاع PC-C6.

```
show port-security interface fa0/8
show port-security address
show mac address-table interface fa0/8
```

**المطلوب تشوف:** MAC واحد secure على Fa0/8، معلّم sticky، ومطابق لعنوان PC-C6.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 10.3 - SW-C1 - shut the unused ports

كل منفذ مفيهوش كابل بيتقفل. مفيش أي حاجة تانية بتتغير.

```
configure terminal
interface range fa0/5-9, fa0/12-20, fa0/23-24, g0/2
shutdown
exit
```

**المطلوب تشوف:** `show interfaces status` بيوري المنافذ دي disabled؛ والمنافذ اللي عليها كابلات لسه connected.

### الخطوة 10.4 - SW-C2 - shut the unused ports

نفس الحاجة على الـswitch بتاع الموظفين في Cairo.

```
configure terminal
interface range fa0/3-5, fa0/9-24, g0/1-2
shutdown
exit
```

**المطلوب تشوف:** المنافذ دي disabled، والـEtherChannel والـ3 منافذ بتوع الـPCs لسه up.

### الخطوة 10.5 - SW-C3 - shut the unused ports

الـswitch بتاع الإدارة في Cairo.

```
configure terminal
interface range fa0/3-5, fa0/9-20, fa0/23-24, g0/1-2
shutdown
exit
```

**المطلوب تشوف:** المنافذ دي disabled.

### الخطوة 10.6 - SW-A1 - shut the unused ports

الـswitch بتاع التوزيع في إسكندرية.

```
configure terminal
interface range fa0/3-5, fa0/8-10, fa0/12-20, fa0/22-24, g0/2
shutdown
exit
```

**المطلوب تشوف:** المنافذ دي disabled، و Fa0/11 (الـcontroller) و Fa0/21 (الـAP) لسه up.

### الخطوة 10.7 - SW-A2 - shut the unused ports

الـswitch بتاع Alexandria التاني.

```
configure terminal
interface range fa0/3-5, fa0/8-20, fa0/22-24, g0/1-2
shutdown
exit
```

**المطلوب تشوف:** المنافذ دي disabled.

### الخطوة 10.8 - Cairo-R1 - shut the unused router port

G0/2 على الـedge Router مش شايل حاجة.

```
configure terminal
interface range g0/2
shutdown
exit
```

**المطلوب تشوف:** `show ip interface brief` بيوري GigabitEthernet0/2 administratively down.

### الخطوة 10.9 - Alex-R1 - shut the unused router port

نفس الحاجة على Router إسكندرية.

```
configure terminal
interface range g0/2
shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/2 administratively down.

### الخطوة 10.10 - ISP - shut its two unused ports

الـrouter بتاع الإنترنت المحاكى بيسيب G0/0 بس.

```
configure terminal
interface range g0/1-2
shutdown
exit
```

**المطلوب تشوف:** GigabitEthernet0/0 بس هو اللي up على الـISP.

### الخطوة 10.11 - Phase 10 verification gate

على الخمس switches اكتب `show interfaces status` و`show ip interface brief`؛ وعلى الأربع Routers اكتب `show ip interface brief`. وبعدها أعد ping واحد من المرحلة 7 تثبت بيه إن مفيش حاجة محتاجة اتقفلت.

**المطلوب تشوف:** المنافذ اللي عليها كابلات بس هي اللي up؛ والباقي disabled أو administratively down؛ والـping لسه بيرد؛ والـport security لسه Secure-up على Fa0/8.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 10.12 - Phase 10 save point

احفظ باسم `Company-Phase10.pkt`.

**المطلوب تشوف:** اتحفظ.

## المرحلة 11 - الاختبار النهائي للقبول

الهدف: تثبت المتطلبات العشرة كلها في مرة واحدة، بالترتيب اللي المدرب هيسأل بيه. كل خطوة هنا screenshot هتحتفظ بيه.

### الخطوة 11.1 - Requirement 2 - VLAN 10 and VLAN 20 talk to each other in Cairo

من `PC-C1` (VLAN 10) اعمل ping لـPC في VLAN 20 في نفس الفرع. استخدم العنوان اللي الـPC ده واخده فعلاً في ipconfig بتاعه.

```
On PC-C1: Desktop > Command Prompt
ping <the VLAN 20 PC address from its ipconfig>
```

**المطلوب تشوف:** ردود بتوصل. ده بيثبت إن السابإنترفيسس والترنك مظبوطين.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.2 - Branch to branch - Cairo to Alexandria

من PC في Cairo اعمل ping لـPC في إسكندرية. خد عنوان إسكندرية من ipconfig بتاعه الأول.

```
On a Cairo PC: ping <the Alexandria PC address>
```

**المطلوب تشوف:** ردود بتوصل عبر وصلة الـWAN بين القاهرة وإسكندرية.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.3 - Branch to branch - Alexandria to Cairo, the other direction

دلوقتي من PC في إسكندرية اعمل ping لـPC في Cairo، وضيف traceroute عشان يبان المسار.

```
On an Alexandria PC:
ping <the Cairo PC address>
tracert <the Cairo PC address>
```

**المطلوب تشوف:** ردود، والـtraceroute بيوري Alex-R1 وبعده Cairo-R2 وبعده جهاز القاهرة.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.4 - Requirement 9 - the Internet path and NAT

من PC في Cairo اعمل ping لـ8.8.8.8، وبعدها على طول على Cairo-R1 اكتب أمر جدول الترجمة.

```
On a PC:        ping 8.8.8.8
On Cairo-R1:    show ip nat translations
```

**المطلوب تشوف:** الـping بيرد والجدول بيوري عنوان inside local مترجم لـ192.168.250.9.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.5 - Requirement 5 - the website by name, from both branches

افتح المتصفح على PC في Cairo وعلى PC في إسكندرية وروح بالاسم مش بالعنوان. وبعدها اعمل ping للاسم.

```
Browser:  http://www.company.com
Then:     ping www.company.com
```

**المطلوب تشوف:** صفحة الشركة بتفتح في الفرعين والـping بيتحول لـ192.168.10.10.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.6 - Requirement 6 - a wireless laptop reaches the server

من `LAP-C1` ومن `LAP-A1`، افتح Command Prompt واعمل ping للسيرفر واسم الموقع.

```
ping 192.168.10.10
ping www.company.com
```

**المطلوب تشوف:** اللابتوبين بيردوا، وعنوانهم من pool الـVLAN 20 بتاع فرعهم.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.7 - Requirement 8 - the three routers are fully adjacent

في كل واحد من التلات routers اكتب أوامر الجيران والـrouting.

```
show ip ospf neighbor
show ip protocols
show ip route ospf
```

**المطلوب تشوف:** Cairo-R2 عنده جارين FULL، و Cairo-R1 و Alex-R1 واحد لكل واحد؛ وRouter ID 192.168.255.x في كل واحد؛ وO routes للبرفكسات البعيدة.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.8 - Requirement 3 - EtherChannels up and PortFast on PC ports only

على SW-C1 و SW-A1 وswitch access واحد، اتأكد من ملخص القنوات، وبعدها اتأكد من PortFast على منفذ PC وعلى منفذ السيرفر.

```
show etherchannel summary
show spanning-tree interface fa0/6 detail
show spanning-tree interface fa0/10 detail
```

**المطلوب تشوف:** Po1 و Po2 و Po3 كلهم SU بعضوين؛ وPortFast موجود على منفذ الـPC ومش موجود على منفذ السيرفر.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.9 - Requirement 10 - port security and the shut ports

اتأكد من المنفذ المؤمّن وحالة المنافذ.

```
On SW-C2:  show port-security interface fa0/8
On a switch: show interfaces status
On a router: show ip interface brief
```

**المطلوب تشوف:** Fa0/8 Secure-up بـsticky MAC واحد؛ والمنافذ غير المستخدمة disabled على الـswitches وadministratively down على الـrouters.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.10 - Requirement 7 - IPv6 across the branches

خد عنوان IPv6 بتاع PC من VLAN 10 في إسكندرية من ipconfig بتاعه، واعمل له ping من PC في VLAN 10 في Cairo.

```
ping <the Alexandria VLAN 10 PC IPv6 address>
```

**المطلوب تشوف:** ردود عبر OSPFv3 على الـWAN.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.11 - Requirement 1 - SSH works and Telnet does not

من PC في Cairo جرّب SSH على switch وبعدها على router، وجرّب Telnet على نفس الاتنين.

```
ssh -l admin 192.168.10.11     (password Admin@123)
ssh -l admin 192.168.255.2
telnet 192.168.10.11
telnet 192.168.255.2
```

**المطلوب تشوف:** دخول SSH ناجح في الاتنين؛ ومحاولتي Telnet مرفوضتين.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 11.12 - The final clean save

احفظ الملف النهائي باسم `Company-CCNA-Final.pkt`. ده الملف اللي هتعرضه؛ وتدريب الأعطال في المرحلة 12 بيشتغل على نسخة منه.

**المطلوب تشوف:** الاثناشر فحص اللي فوق بينجحوا على الملف المحفوظ ده.

## المرحلة 12 - تدريب الأعطال الاختياري على نسخة

الهدف: الطبقة الزيادة على المتطلبات العشرة. حقن تلات أعطال على نسخة من الشبكة النهائية، وتثبت كل عطل بأمر، وتصلحه، وتثبت الرجوع. اعملها بس بعد ما المرحلة 11 تنجح.

### الخطوة 12.1 - Make a working copy before touching anything

احفظ الملف النهائي تاني باسم `Company-FaultDrill.pkt` واشتغل في النسخة دي بس. الملف النضيف `Company-CCNA-Final.pkt` يفضل زي ما هو.

**المطلوب تشوف:** فيه ملفين: النهائي النضيف ونسخة التدريب.

### الخطوة 12.2 - Fault 1 - inject: shut both members of Po1

على `SW-C2` اقفل Fa0/1 و Fa0/2، العضوين في القناة الناحية SW-C1.

```
configure terminal
interface range fa0/1-2
shutdown
exit
```

**المطلوب تشوف:** التلات PCs بتوع الموظفين على SW-C2 بيفقدوا الشبكة؛ والـPCs على SW-C3 مش متأثرين.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 12.3 - Fault 1 - prove it with commands

أمرين بيفرقوا بين عضو مقفول وprotocol متضارب: ملخص القناة وحالة الواجهة.

```
On SW-C2:  show etherchannel summary
On SW-C2:  show interfaces fa0/1
On SW-C2:  show interfaces fa0/2
```

**المطلوب تشوف:** Po1 بيوري SD (down) والعضوين عليهم علامة D؛ والواجهات بتقول administratively down. الدلالات: P مربوط، I مستقل، D مقفول، s معلّق.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 12.4 - Fault 1 - fix and prove the recovery

رجّع المنفذين واتأكد إن القناة والمستخدمين رجعوا.

```
On SW-C2:
configure terminal
interface range fa0/1-2
no shutdown
exit
then: show etherchannel summary
then from PC-C4: ping 192.168.20.1
```

**المطلوب تشوف:** Po1 رجع SU بعضوين مربوطين، والـping للـgateway بتاع VLAN 20 بيرد.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 12.5 - Fault 2 - inject: remove one OSPF network statement

على `Alex-R1` امسح السطر اللي بيعلن VLAN الإدارة في إسكندرية.

```
configure terminal
router ospf 1
no network 192.168.110.0 0.0.0.255 area 0
exit
```

**المطلوب تشوف:** القاهرة بتفقد الـroute لـ192.168.110.0/24، وVLAN الموظفين في إسكندرية لسه شغالة.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 12.6 - Fault 2 - prove it

اتأكد من الـroute على الجهة التانية ومن سطر الـrouter في قاعدة بيانات OSPF.

```
On Cairo-R2: show ip route 192.168.110.0
On Cairo-R2: show ip ospf database router 192.168.255.3
```

**المطلوب تشوف:** مفيش O route لـ192.168.110.0/24، وسطر Alex-R1 في قاعدة البيانات مش بيسرد الوصلة دي.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 12.7 - Fault 2 - fix and prove the recovery

رجّع السطر واتأكد من الـroute والوصول.

```
On Alex-R1:
configure terminal
router ospf 1
network 192.168.110.0 0.0.0.255 area 0
exit
then on Cairo-R2: show ip route ospf
then from a Cairo PC: ping 192.168.110.20
```

**المطلوب تشوف:** الـO route رجع والـping لـcontroller إسكندرية بيرد.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 12.8 - Fault 3 - inject: remove the DHCP relay on one subinterface

على `Alex-R1` امسح الـhelper من سابإنترفيس VLAN الموظفين.

```
configure terminal
interface g0/0.20
no ip helper-address 192.168.10.10
exit
```

**المطلوب تشوف:** الـ2 PCs بتوع الموظفين في إسكندرية بيقعوا على 169.254.x.x في أول lease جديد. الـPCs بتوع الإدارة واللابتوبات مش متأثرين.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 12.9 - Fault 3 - prove it

تلات أماكن بيقولوا نفس الحكاية: إعداد الـrouter، وعنوان الـPC، وجدول الـleases على السيرفر.

```
On Alex-R1:  show running-config interface g0/0.20
On PC-A3:     ipconfig
On Server:    Services > DHCP > Address Table
```

**المطلوب تشوف:** مفيش سطر helper، والـPC واخد APIPA، ومفيش lease في نطاق 192.168.120.x.

> لابتوبات إسكندرية كمان مش هتاخد DHCP: مع الـFlexConnect local switching طلبهم بيوصل للـrouter في VLAN 20 زي أي PC سلكي، فمحتاج نفس الـhelper. اللابتوب اللي معاه lease بيفضل بيه لحد ما يجدّده.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 12.10 - Fault 3 - fix and prove the recovery

رجّع الـhelper وجدّد العنوان على الـPC.

```
On Alex-R1:
configure terminal
interface g0/0.20
ip helper-address 192.168.10.10
exit
then on PC-A3: ipconfig /renew
then on PC-A3: ping www.company.com
```

**المطلوب تشوف:** الـPC بياخد عنوان في 192.168.120.101-200، والـlease بيظهر على السيرفر، واسم الموقع بيرد.

**Screenshot:** خد صورة هنا واحتفظ بيها.

### الخطوة 12.11 - Save the drill file

احفظ باسم `Company-FaultDrill-Done.pkt`. بقى عندك الملف النهائي النضيف، وملف التدريب فيه التلات أعطال وإصلاحاتهم موثقة.

**المطلوب تشوف:** تلات أعطال، وكل واحد معاه screenshot للحالة المكسورة وأمر الإثبات والإصلاح والحالة الشغالة.

## ملحق A - الإعداد الكامل لكل جهاز (بلوكات copy-paste)

كل بلوك هو الحالة النهائية الكاملة للجهاز، بنفس ترتيب البناء في المراحل. الصق البلوك في جهاز لسه على إعداداته الافتراضية؛ ولو الجهاز متظبط جزئياً، الصق الناقص بس.

### Cairo-R1 (router, edge)

```
enable
configure terminal
hostname Cairo-R1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
configure terminal
interface g0/0
ip address 192.168.250.9 255.255.255.252
ip nat outside
ipv6 address 2001:db8:250:3::1/64
no shutdown
exit
interface g0/1
ip address 192.168.250.1 255.255.255.252
ip nat inside
ipv6 address 2001:db8:250:1::1/64
ipv6 ospf 1 area 0
no shutdown
exit
interface loopback 0
ip address 192.168.255.1 255.255.255.255
exit
interface g0/2
shutdown
exit
ip route 0.0.0.0 0.0.0.0 192.168.250.10
access-list 1 permit 192.168.0.0 0.0.255.255
ip nat inside source list 1 interface g0/0 overload
router ospf 1
router-id 192.168.255.1
network 192.168.250.0 0.0.0.3 area 0
network 192.168.255.1 0.0.0.0 area 0
passive-interface loopback 0
default-information originate
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 192.168.255.1
exit
end
```

### Cairo-R2 (router, branch)

```
enable
configure terminal
hostname Cairo-R2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
configure terminal
interface g0/0
no ip address
no shutdown
exit
interface g0/0.10
encapsulation dot1q 10
ip address 192.168.10.1 255.255.255.0
ipv6 address 2001:db8:10::1/64
ipv6 ospf 1 area 0
no shutdown
exit
interface g0/0.20
encapsulation dot1q 20
ip address 192.168.20.1 255.255.255.0
ip helper-address 192.168.10.10
no shutdown
exit
interface g0/1
ip address 192.168.250.2 255.255.255.252
ipv6 address 2001:db8:250:1::2/64
ipv6 ospf 1 area 0
no shutdown
exit
interface g0/2
ip address 192.168.250.5 255.255.255.252
ipv6 address 2001:db8:250:2::1/64
ipv6 ospf 1 area 0
no shutdown
exit
interface loopback 0
ip address 192.168.255.2 255.255.255.255
exit
router ospf 1
router-id 192.168.255.2
network 192.168.250.0 0.0.0.3 area 0
network 192.168.250.4 0.0.0.3 area 0
network 192.168.10.0 0.0.0.255 area 0
network 192.168.20.0 0.0.0.255 area 0
network 192.168.255.2 0.0.0.0 area 0
passive-interface g0/0.10
passive-interface g0/0.20
passive-interface loopback 0
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 192.168.255.2
passive-interface g0/0.10
exit
end
```

### Alex-R1 (router, second branch)

```
enable
configure terminal
hostname Alex-R1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
configure terminal
interface g0/0
no ip address
no shutdown
exit
interface g0/0.10
encapsulation dot1q 10
ip address 192.168.110.1 255.255.255.0
ipv6 address 2001:db8:110::1/64
ipv6 ospf 1 area 0
ip helper-address 192.168.10.10
no shutdown
exit
interface g0/0.20
encapsulation dot1q 20
ip address 192.168.120.1 255.255.255.0
ip helper-address 192.168.10.10
no shutdown
exit
interface g0/1
ip address 192.168.250.6 255.255.255.252
ipv6 address 2001:db8:250:2::2/64
ipv6 ospf 1 area 0
no shutdown
exit
interface loopback 0
ip address 192.168.255.3 255.255.255.255
exit
interface g0/2
shutdown
exit
router ospf 1
router-id 192.168.255.3
network 192.168.250.4 0.0.0.3 area 0
network 192.168.110.0 0.0.0.255 area 0
network 192.168.120.0 0.0.0.255 area 0
network 192.168.255.3 0.0.0.0 area 0
passive-interface g0/0.10
passive-interface g0/0.20
passive-interface loopback 0
exit
ipv6 unicast-routing
ipv6 router ospf 1
router-id 192.168.255.3
passive-interface g0/0.10
exit
end
```

### ISP (router, simulated Internet)

```
enable
configure terminal
hostname ISP
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 4
login local
transport input ssh
exit
configure terminal
interface g0/0
ip address 192.168.250.10 255.255.255.252
ipv6 address 2001:db8:250:3::2/64
no shutdown
exit
interface loopback 0
ip address 8.8.8.8 255.255.255.255
exit
interface range g0/1-2
shutdown
exit
end
```

### SW-C1 (switch, Cairo distribution)

```
enable
configure terminal
hostname SW-C1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 1 mode active
exit
interface range fa0/3-4
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 2 mode active
exit
interface g0/1
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
exit
interface fa0/11
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface fa0/10
switchport mode access
switchport access vlan 10
exit
interface range fa0/21-22
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface vlan 10
ip address 192.168.10.11 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
interface range fa0/5-9, fa0/12-20, fa0/23-24, g0/2
shutdown
exit
end
```

### SW-C2 (switch, Cairo access)

```
enable
configure terminal
hostname SW-C2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 1 mode active
exit
interface range fa0/6-8
switchport mode access
switchport access vlan 20
spanning-tree portfast
exit
interface fa0/8
switchport port-security
switchport port-security maximum 1
switchport port-security mac-address sticky
switchport port-security violation shutdown
exit
interface vlan 10
ip address 192.168.10.12 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
interface range fa0/3-5, fa0/9-24, g0/1-2
shutdown
exit
end
```

### SW-C3 (switch, Cairo access)

```
enable
configure terminal
hostname SW-C3
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 2 mode active
exit
interface range fa0/6-8
switchport mode access
switchport access vlan 10
spanning-tree portfast
exit
interface range fa0/21-22
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface vlan 10
ip address 192.168.10.13 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.10.1
interface range fa0/3-5, fa0/9-20, fa0/23-24, g0/1-2
shutdown
exit
end
```

### SW-A1 (switch, Alexandria distribution)

```
enable
configure terminal
hostname SW-A1
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 3 mode active
exit
interface g0/1
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
exit
interface fa0/11
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface range fa0/6-7
switchport mode access
switchport access vlan 10
spanning-tree portfast
exit
interface fa0/21
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface vlan 10
ip address 192.168.110.11 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.110.1
interface range fa0/3-5, fa0/8-10, fa0/12-20, fa0/22-24, g0/2
shutdown
exit
end
```

### SW-A2 (switch, Alexandria access)

```
enable
configure terminal
hostname SW-A2
enable secret Class@123
service password-encryption
banner motd # Authorized access only. Company network. #
username admin privilege 15 secret Admin@123
ip domain-name company.com
crypto key generate rsa
1024
ip ssh version 2
line console 0
password Console@123
login
logging synchronous
exit
line vty 0 15
login local
transport input ssh
exit
configure terminal
vlan 10
name Management
vlan 20
name Employees
exit
interface range fa0/1-2
switchport mode trunk
switchport trunk native vlan 1
switchport trunk allowed vlan 10,20
channel-group 3 mode active
exit
interface range fa0/6-7
switchport mode access
switchport access vlan 20
spanning-tree portfast
exit
interface fa0/21
switchport mode trunk
switchport trunk native vlan 10
switchport trunk allowed vlan 10,20
exit
interface vlan 10
ip address 192.168.110.12 255.255.255.0
no shutdown
exit
ip default-gateway 192.168.110.1
interface range fa0/3-5, fa0/8-20, fa0/22-24, g0/1-2
shutdown
exit
end
```

## ملحق B - تشيك ليست المتطلبات العشرة

| المتطلب | الخطوات اللي بتبنيه | إثبات إنه شغال |
|---|---|---|
| 1 الإعدادات الأساسية | من 2.1 لـ2.9، وبعدها 5.12 و11.11 | دخول SSH شغال على switch وrouter، والتلنت مرفوض، والمفتاح موجود على التسعة |
| 2 الـVLANs والـinter-VLAN routing | من 3.1 لـ3.29، ومن 4.1 لـ4.8، و11.1 | VLAN 10 و20 مليانين صح، وأربع سابإنترفيسس up، والـping بين الـVLANs بيرد |
| 3 الـEtherChannel والـPortFast | 3.2 و3.3 و3.8 و3.12 و3.18 و3.24 و11.8 | Po1 و Po2 و Po3 SU بعضوين، والـPortFast على منافذ الـPCs بس |
| 4 الـDHCP | من 7.1 لـ7.14، و11.6 | كل PC وLaptop وAP واخد عنوان من الـpool بتاعه |
| 5 الـDNS والـHTTP | من 7.7 لـ7.9، و11.5 | الصفحة بتفتح بالاسم من الفرعين |
| 6 الواي فاي | من 8.1 لـ8.28، و11.6 | 4 APs مسجلين في Cairo و2 في Alexandria، وكل Laptop على الـAP بتاعه |
| 7 الـIPv6 على VLAN 10 | من 9.1 لـ9.17، و11.10 | عنوان SLAAC على PCs الـVLAN 10، والـgateway والـping بين الفرعين بيردوا |
| 8 الـOSPF | من 6.6 لـ6.9، و11.7 | جارين FULL على Cairo-R2 وواحد على كل edge، وRouter ID 192.168.255.x |
| 9 الـdefault route والإنترنت | من 6.1 لـ6.5، و6.7، و11.4 | O*E2 على الـrouters الداخليين، وping 8.8.8.8 بيرد، وجدول NAT بيوري الترجمة |
| 10 الـport security وإقفال المنافذ | من 10.1 لـ10.11، و11.9 | Fa0/8 Secure-up بـsticky MAC واحد، وكل المنافذ غير المستخدمة مقفولة |

## ملحق C - جدول الأعطال

| العَرَض | السبب الأرجح | الأمر اللي يثبته | الإصلاح |
|---|---|---|---|
| PC واخد 169.254.x.x | مفيش رد DHCP واصل للـVLAN بتاعه | `show run interface g0/0.20` على router الفرع | ضيف `ip helper-address 192.168.10.10` الناقص، وبعدها `ipconfig /renew` |
| AP مش بيسجّل على الـcontroller | الـnative VLAN على port الـAP مش 10، أو الـcontroller مش متاح في VLAN 10 | tooltip بتاع الـAP، وبعدها `show interfaces trunk` على الـswitch بتاعه | خلّي native VLAN = 10 على trunk الـAP؛ وريستارت الـAP بفصل الـpower adapter ورجوعه |
| Laptop واقف على AP غلط | أقرب لـAP تاني في الـPhysical view | وصلة الوايرلس على الـlogical canvas | قرّب الـLaptop من الـAP بتاعه في الـPhysical view، واعمل Disconnect ثم Connect من PC Wireless |
| Laptop واخد 192.168.10.x بدل VLAN 20 | الـWLAN شغال central switching، وده بيطلع من الـWLC-2504 من غير tag في Packet Tracer | `ipconfig` على الـLaptop، وبعدها تبويب Advanced في الـWLAN | علّم على FlexConnect Local Switching و Local Auth، وخلّي port الـAP يبقى trunk على native VLAN 10 (الخطوتين 8.9 و 8.18) |
| PC في VLAN 10 من غير عنوان IPv6 | الـRouter Advertisement لسه ما وصلش | `ipv6config` على الـPC | اضغط Fast Forward كذا مرة؛ ولو فضل فاضي اكتب `no ipv6 unicast-routing` وبعدها `ipv6 unicast-routing` على router الفرع ورجّع سطور OSPFv3 |
| عضو EtherChannel مش مربوط | وضع متضارب أو port مقفول على طرف | `show etherchannel summary` | خلّي LACP active على الطرفين، و`no shutdown` على العضو، وبعدها Fast Forward |
| VLAN مش واصلة للـrouter | الـport في VLAN غلط، أو الترنك مش مسموح فيه | `show vlan brief` و`show interfaces trunk` | ظبّط access VLAN أو ضيف الـVLAN لقائمة المسموح في الترنك |
| جار OSPF ناقص | سطر network ناقص أو عنوان مش متطابق | `show ip ospf neighbor` و`show ip ospf interface brief` | رجّع سطر الـnetwork؛ واتأكد إن الطرفين في area 0 |
| الموقع بيفشل بالاسم وبيشتغل بالعنوان | record الـDNS ناقص أو الـPC على DNS غلط | `ping www.company.com` و`ipconfig /all` | رجّع الـA record؛ واتأكد إن DNS في الـpool = 192.168.10.10 |
| port بقى err-disabled | مخالفة port security | `show interfaces status` و`show port-security interface fa0/8` | اشيل الجهاز الغريب، وبعدها `shutdown` ثم `no shutdown` على الـport |
