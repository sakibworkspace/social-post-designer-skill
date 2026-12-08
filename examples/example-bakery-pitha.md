# Example session — bakery winter pitha offer (Bengali, Instagram feed)

A worked session showing the full workflow: brief → 3 concepts → stop →
build. Note what does **not** happen: no invented price, no text inside
the image prompt, no fake logo, no extra formats.

---

**User:** পোস্ট ডিজাইন করো। একটা বেকারির শীতের পিঠার অফার, Instagram
feed, বাংলায় হবে।

**Skill:** Brief-এর দুটো জিনিস বাকি: বেকারির নাম আর অফারের দাম/ছাড়।
নামটা দিলে logo-র জায়গায় বসাতে সুবিধা হবে; দাম না দিলে ওই জায়গা
খালি রেখে design এগিয়ে নেব — নিজে থেকে দাম বানাব না। আপাতত
conceptগুলো দেখুন:

**Concept 1 — "ভাপ ওঠা ক্লোজ-আপ" (Steaming close-up)**
মাটির প্লেটে সদ্য ভাপ ওঠা পিঠার বড় ক্লোজ-আপ, ভাপের ফাঁকা জায়গায়
headline। Layout: ছবি নিচের দুই-তৃতীয়াংশে, headline উপরে, logo
উপরের ডান কোণে, অফার নিচে pill আকারে। রং: গাঢ় বাদামি + ক্রিম +
কমলা accent; font: Baloo Da 2। কেন কাজ করবে: খাবারের ছবি feed-এ
সবচেয়ে দ্রুত চোখ টানে। দুর্বলতা: অনেক বেকারিই এই ধরনের ছবি ব্যবহার
করে, তাই ছবির মান ভালো না হলে সাধারণ লাগবে।

**Concept 2 — "দাদির রান্নাঘর" (Grandmother's kitchen)**
নস্টালজিক ঘরোয়া রান্নাঘর, মাটির চুলা, উষ্ণ মাটির রং (earthy)।
Layout: পুরো background দৃশ্য, headline বাম দিকে, অফার নিচে।
কেন কাজ করবে: আবেগ বিক্রি করে — "ঘরের স্বাদ" বার্তা শক্তিশালী।
দুর্বলতা: দৃশ্য ব্যস্ত হলে headline পড়া কঠিন হতে পারে; ফাঁকা জায়গা
রাখা জরুরি।

**Concept 3 — "মেনু স্টাইল ফ্ল্যাট-লে" (Overhead menu-style)**
উপর থেকে তোলা সাজানো পিঠার flat-lay, প্রতিটির পাশে ছোট নামের
জায়গা। Layout: গ্রিড সাজানো, headline উপরে ব্যান্ডে। কেন কাজ
করবে: একসঙ্গে অনেক পদের তথ্য দেওয়া যায়। দুর্বলতা: আবেগ কম,
তথ্যবহুল — অফারের চেয়ে মেনুর জন্য ভালো।

কোনটা নেবেন? চাইলে একটার layout আর আরেকটার রং মেশাতেও পারেন।

---

**User:** ১ নম্বরটা। বেকারির নাম "মায়ের হাত বেকারি", দাম এখনো ঠিক হয়নি।

**Skill:** ঠিক আছে — দাম ছাড়াই বানাচ্ছি, অফারের জায়গা খালি ও
চিহ্নিত থাকবে।

### ১) সরাসরি design (1080×1350) — দেখার জন্য

Code না দেখিয়ে তৈরি design-টাই সরাসরি দেখানো হলো: headline "শীতের
সকালে গরম গরম পিঠা" (Baloo Da 2), subline "প্রতিদিন সকাল ৭টা থেকে —
তাজা, ঘরোয়া স্বাদে" (Hind Siliguri), উপরের ডান কোণে চিহ্নিত খালি
logo-র জায়গা ("মায়ের হাত বেকারি"-র আসল logo বসাবেন), নিচে dashed
অফার pill: "দাম / অফার — জানা নেই, জিজ্ঞেস করুন"। বাংলা লেখা layout-এ
বসানো, AI ছবি দিয়ে আঁকা নয় — তাই যুক্তাক্ষর ভাঙেনি।

### ২) HTML preview — edit করার জন্য

একই design `assets/preview-template.html` ভিত্তিতে standalone HTML
file হিসেবেও দেওয়া হলো, যাতে লেখা/রং বদলে client revision করা যায়।
App-এ HTML না খুললে file-টা save করে browser-এ খুলুন।

### ৩) রং ও font

Background #4A2C18 → #2E1A0E · Headline #FFF8EE · Accent #E8871E ·
Headline font: Baloo Da 2 · Body font: Hind Siliguri

### ৪) Text-free image prompt (ChatGPT / Gemini)

```
Close-up of freshly steamed Bangladeshi pitha cakes on a clay plate,
gentle steam rising, warm winter morning light from the left, cozy
rustic bakery mood, subject in the lower two-thirds of the frame, the
top third is clean soft warm-brown empty space reserved for headline
text, earthy brown and cream colours, vertical 4:5 composition
(1080x1350), photorealistic food photography, no text, no letters,
no words, no numbers, no logo, no watermark.
```

দাম ঠিক হলে জানাবেন, pill-এ বসিয়ে দেব। একই design Facebook feed
বা Story size-এও লাগলে বলবেন — আলাদা করে বানিয়ে দেব।
