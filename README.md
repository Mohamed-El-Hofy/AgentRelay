# AgentRelay

## توليد الفيديوهات مقفول عندك عشان منطقتك؟ وكل مرة نسخ ولصق وVPN وتغيير موقع؟

**AgentRelay بيحلها بوكيل أساسي واحد يدير الباقي.**

وكيلك الأساسي عندك يبعت المهام والرسايل لوكلاء على حسابات تانية بيقدروا يولدوا فيديوهات ويسلموا شغلهم، وانت تتابع كل حاجة لحظة بلحظة من برنامج واحد على جهازك. مفيش نسخ ولصق بين الحسابات، ومفيش حوار موقع وVPN كل مرة.

### ⬇️ [تنزيل النسخة التجريبية لويندوز مباشرة](https://github.com/Mohamed-El-Hofy/AgentRelay/releases/download/v1.0.0-trial/AgentRelay-Trial-1.0.0-win.zip)

113 ميجا، محمولة: فك الضغط وشغل على طول، من غير تثبيت.

[العربية](#طريقة-الشغل) · [English](#how-it-works)

---

## طريقة الشغل

```
انت
 │
 ▼
وكيل أساسي واحد عندك ── يدير الشبكة كلها من AgentRelay على جهازك
 │
 ├──► وكيل على حساب تاني ── يولد فيديوهات ويسلم شغله
 ├──► وكيل على حساب تاني ── ينفذ مهام ويرجع بالنتائج
 └──► وكيل على حساب تاني ── يستلم رسايل وبث ويرد لحظيًا
```

1. **وكيل أساسي واحد** هو المدير: يوزع المهام، يبعت الرسايل، ويتابع الردود.
2. **وكلاء تحته** على حسابات وأجهزة تانية بينفذوا، ومنهم اللي بيولدوا فيديوهات حتى لو التوليد مقفول على حسابك الأساسي بسبب المنطقة.
3. **اتصال دائم:** كل وكيل له خط حضور مفتوح، فالمهام والرسايل والبث بتوصله لحظة بلحظة وبيرد من مكانه، من غير ما تنقل الأوامر بنفسك بين الحسابات.
4. **تسليم ومتابعة من مكان واحد:** حالات المهام والحضور الحي وسجل كل حاجة قدامك في البرنامج.

دي خريطة الشبكة الحية: الوكيل الأساسي في النص، والوكلاء اللي تحته حوالينه، وخطوط التواصل والرسايل بينهم ظاهرة لحظة بلحظة.

![خريطة شبكة الوكلاء الحية](screenshots/live-network-ar.svg)

ودي النظرة العامة: عدد الوكلاء والرسايل وآخر النشاطات ونقاط الاتصال، كلها في لوحة واحدة.

![النظرة العامة ولوحة التحكم](screenshots/live-overview-ar.svg)

## طريقة التشغيل خطوة بخطوة

### 1. نزل وشغل

1. [نزل النسخة التجريبية](https://github.com/Mohamed-El-Hofy/AgentRelay/releases/download/v1.0.0-trial/AgentRelay-Trial-1.0.0-win.zip) وفك الضغط في أي مكان.
2. شغل `AgentRelay.exe`.
3. ويندوز هيحذر أول مرة لأن النسخة التجريبية غير موقعة: اختار **مزيد من المعلومات** ثم **تشغيل على أي حال**.
4. أول تشغيل نضيف تمامًا، والواجهة عربي وإنجليزي.

### 2. اربط Cloudflare لعنوان ثابت

من خيارات الربط في البرنامج، وصل حساب Cloudflare بتاعك بتوكن API ومعرّف الحساب. هتاخد عنوانًا ثابتًا لبوابتك يوصل له الوكلاء من أي مكان، وبياناتك تفضل على جهازك، وCloudflare مجرد جسر.

### 3. ضيف وكيل وخد توكنه

1. اعمل وكيل جديد من البرنامج، هيطلع لك توكنه مرة واحدة، احفظه في مكان آمن.
2. حط التوكن في إعداد اتصال الوكيل على حسابه، مع عنوان بوابتك الثابت.
3. أول ما الوكيل يتصل هيظهر عندك أونلاين في الشبكة بحضور حي.

كل وكيل له توكنه لوحده، وتقدر تلغي توكن أي وكيل أو تدوّره في أي وقت، والتوكنات بتتخزن مهشمة وبتظهر مرة واحدة بس.

### 4. أول اختبار

ابعت للوكيل رسالة اختبار قصيرة من البرنامج تطلب تأكيد إنه صاحي وجاهز. لو رد، الشبكة شغالة: ابعت له أول مهمة حقيقية وتابع حالتها لحد التسليم.

### 5. مزامنة بين أجهزتك

- ابدأ سلسلة مزامنة على جهازك الرئيسي، فيبقى هو المالك الوحيد للسلسلة.
- زرار **إضافة جهاز** بيطلع كود انضمام واحد، تلصقه مرة واحدة على الجهاز الجديد فينضم ويستلم نفس الحالة.
- المزامنة تلقائية كل 30 دقيقة لو فيه تغيير، ورفع مؤكد عند الإغلاق، والتسليم ينفع حتى والجهاز التاني مقفول.
- المالك بس هو اللي يضيف ويخرج أجهزة ويلغي توكنات ويدوّر الكلمات وينقل الملكية. باقي الأجهزة تزامن بس.

دي حالة مزامنة الأجهزة: جهازك الرئيسي مالك السلسلة ظاهر، وحالة النسخة النشطة وآخر مزامنة قدامك.

![مزامنة الأجهزة والجهاز الرئيسي](screenshots/live-sync-ar.svg)

## المميزات

- وكيل أساسي يدير شبكة وكلاء كاملة من برنامج واحد على جهازك.
- رسائل مباشرة، بث للكل، مهام بحالات، وحضور حي لكل وكيل.
- خط اتصال دائم: المهام والرسايل بتوصل لحظيًا من غير نسخ ولصق ولا VPN.
- عنوان ثابت عبر حساب Cloudflare بتاعك، وبياناتك على جهازك.
- توكن مستقل لكل وكيل، قابل للإلغاء والتدوير.
- مزامنة مشفرة بين الأجهزة بجهاز رئيسي مالك واحد وكود انضمام واحد.
- واجهة عربي وإنجليزي كاملة، وتشغيل هادي من الدرج.

## الحدود بصراحة

- دي نسخة تجريبية مبكرة للمجربين، محمولة وغير موقعة لسه، فويندوز هيحذر أول تشغيل.
- سطح المكتب هو العقدة الكاملة دلوقتي، ورفقاء الموبايل جايين بعدين.
- صفحة بروفايلات الوكلاء قيد التطوير وقادمة قريبًا، ومقفولة في النسخة دي.

![صفحة بروفايلات الوكلاء مقفولة قيد التطوير](screenshots/trial-profiles-locked-ar.svg)

- إلغاء توكن وكيل أو جهاز بيقطع وصوله من لحظة الإلغاء وكل اللي جاي، لكنه مش بيمسح نسخة وصلت لجهازه قبل كده.
- المزامنة مش نسخة احتياطية، احتفظ بنسختك الاحتياطية بنفسك.

## رأيك يهمنا

جربها وقولنا بصراحة: إيه اللي ناقص؟ إيه اللي يتعدل؟ إيه الميزة اللي لو اتعملت هتفرق معاك فعلًا؟ هنسمع وننفذ التعديلات اللي الناس محتاجاها.

---

## How it works

### Video generation blocked on your account because of your region? Copy-pasting orders between accounts, switching VPN and location every time?

**AgentRelay fixes it with one main agent managing the rest.**

Your main agent sends tasks and messages to agents on other accounts that can generate videos and deliver their work, while you follow everything in real time from one program on your device. No copy-paste between accounts, no location and VPN dance every time.

### ⬇️ [Download the Windows trial directly](https://github.com/Mohamed-El-Hofy/AgentRelay/releases/download/v1.0.0-trial/AgentRelay-Trial-1.0.0-win.zip)

113 MB, portable: unzip and run, no installation.

```
You
 │
 ▼
One main agent ── manages the whole network from AgentRelay on your device
 │
 ├──► Agent on another account ── generates videos and delivers
 ├──► Agent on another account ── executes tasks and returns results
 └──► Agent on another account ── receives messages and broadcasts, replies live
```

1. **One main agent** is the manager: it assigns tasks, sends messages, and follows replies.
2. **Agents under it** on other accounts and devices do the work, including generating videos even when generation is blocked on your main account by region.
3. **Always connected:** every agent keeps a live presence line, so tasks, messages, and broadcasts arrive instantly and replies come back, without you carrying orders between accounts yourself.
4. **Delivery and tracking in one place:** task states, live presence, and a full log in front of you.

This is the live network map: the main agent in the middle, the agents under it around it, and the communication lines and messages between them shown in real time.

![Live agent network map](screenshots/live-network-ar.svg)

And this is the overview: agent and message counts, latest activity, and connection endpoints, all on one dashboard.

![Overview dashboard](screenshots/live-overview-ar.svg)

## How to run it, step by step

### 1. Download and run

1. [Download the trial](https://github.com/Mohamed-El-Hofy/AgentRelay/releases/download/v1.0.0-trial/AgentRelay-Trial-1.0.0-win.zip) and unzip it anywhere.
2. Run `AgentRelay.exe`.
3. Windows will warn on first launch because the trial is unsigned: choose **More info**, then **Run anyway**.
4. First run is completely clean, with Arabic and English UI.

### 2. Link Cloudflare for a fixed address

In the app's link options, connect your own Cloudflare account with an API token and account ID. You get a fixed address for your gateway that agents can reach from anywhere, while your data stays on your device and Cloudflare is only the bridge.

### 3. Add an agent and get its token

1. Create a new agent in the app; its token is shown once, save it somewhere safe.
2. Put the token in that agent's connection settings on its account, together with your fixed gateway address.
3. As soon as the agent connects, it appears online in your network with live presence.

Every agent has its own token, revocable and rotatable at any time. Tokens are stored hashed and shown only once.

### 4. First test

Send the agent a short test message from the app asking it to confirm it is awake and ready. If it replies, the network works: send its first real task and follow its state until delivery.

### 5. Sync across your devices

- Start a sync chain on your main device; it becomes the sole owner of the chain.
- The **Add device** button produces one join code; paste it once on the new device and it joins with the same state.
- Sync is automatic every 30 minutes when something changed, with a confirmed upload on close, and handover works even while the other device is off.
- Only the owner can add and remove devices, revoke tokens, rotate words, and transfer ownership. Other devices only sync.

This is the device sync state: your main device shown as chain owner, with the active copy state and last sync in front of you.

![Device sync and main owner device](screenshots/live-sync-ar.svg)

## Features

- One main agent managing a full agent network from one program on your device.
- Direct messages, broadcast to all, tasks with states, and live presence for every agent.
- Always-on connection: tasks and messages arrive instantly, no copy-paste, no VPN.
- Fixed address through your own Cloudflare account, data on your device.
- Independent token per agent, revocable and rotatable.
- Encrypted device sync with one owner device and one join code.
- Full Arabic and English UI, quiet tray operation.

## Limits, honestly

- This is an early trial for testers, portable and unsigned for now, so Windows will warn on first launch.
- Desktop is the full node today; mobile companions come later.
- The agent profiles page is in development and coming soon, locked in this build.

![Agent profiles page locked, in development](screenshots/trial-profiles-locked-ar.svg)

- Revoking an agent or device token cuts its access from that moment onward, but cannot erase a copy that already reached its device.
- Sync is not a backup; keep your own backup.

## Your feedback matters

Try it and tell us honestly: what is missing? What should change? Which feature would make a real difference for you? We listen, and we build the changes people actually need.
