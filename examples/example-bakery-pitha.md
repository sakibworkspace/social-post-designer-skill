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

**Concept 1 — "শীত মানেই গরম পিঠা" (Warmth in the fog)**
Metaphor scene: ঠান্ডা নীল শীতের কুয়াশায় শাল জড়ানো এক শিশু দুই
হাতে ভাপ ওঠা পিঠা ধরে হাত গরম করছে, পিঠার উষ্ণ সোনালি আলো মুখে
পড়েছে — ঠান্ডা বনাম উষ্ণতার গল্প এক ছবিতে। Headline: "শীত মানেই
গরম পিঠা", subline: "প্রতিদিন সকালে তাজা, ঘরোয়া স্বাদে"। Layout:
দৃশ্য নিচের দুই-তৃতীয়াংশে, উপরের পরিষ্কার কুয়াশায় বড় headline,
নিচে ছোট করে brand। রং: গাঢ় নীল + উষ্ণ amber; font: Baloo Da 2।
কেন scroll থামবে: আবেগ আর contrast দুটোই আছে, thumbnail-এও
headline পড়া যাবে। দুর্বলতা: ছবির মান ভালো না হলে আবেগটা আসবে না।

**Concept 2 — "দাদির হাতের স্বাদ" (Grandmother's hands)**
Metaphor scene: মাটির চুলার পাশে বয়স্ক হাতে পিঠা তুলে দেওয়া হচ্ছে,
পেছনে নস্টালজিক ঘরোয়া রান্নাঘর, উষ্ণ মাটির রং। Headline: "দাদির
হাতের স্বাদ", subline: "যেমনটা বাড়িতে খেতেন"। Layout: পুরো দৃশ্য,
headline উপরের ফাঁকা জায়গায়, brand নিচে। কেন scroll থামবে:
"ঘরের স্বাদ" বার্তা আবেগে আঘাত করে। দুর্বলতা: দৃশ্য ব্যস্ত হলে
headline-এর জায়গা কমে যাবে; negative space রাখা জরুরি।

**Concept 3 — "এক প্লেটে পুরো শীত" (A winter on one plate)**
Metaphor scene: বিশাল পিঠার প্লেট যেন শীতের প্রাকৃতিক দৃশ্য, চারপাশে
ছোট ছোট মানুষ জড়ো হয়েছে উষ্ণতা নিতে — মজার, অতিরঞ্জিত 3D দৃশ্য।
Headline: "এক প্লেটে পুরো শীত", subline: "সব পদের পিঠা একসঙ্গে"।
Layout: প্লেট মাঝখানে-নিচে, headline উপরে, brand নিচে। কেন scroll
থামবে: অস্বাভাবিক আকার চোখ টানে, share হওয়ার মতো। দুর্বলতা: 3D
মান খারাপ হলে সস্তা লাগবে।

(একটা overhead menu-style flat-lay ভেবেছিলাম, বাদ দিয়েছি — ওটা
তথ্যের poster, গল্প নেই, scroll থামাবে না।)

কোনটা নেবেন? চাইলে একটার layout আর আরেকটার রং মেশাতেও পারেন।

---

**User:** ১ নম্বরটা। বেকারির নাম "মায়ের হাত বেকারি", দাম এখনো ঠিক হয়নি।

**Skill:** ঠিক আছে — দাম ছাড়াই বানাচ্ছি, অফারের জায়গা খালি ও
চিহ্নিত থাকবে।

### ১) সরাসরি design (1080×1350) — দেখার জন্য

Code না দেখিয়ে তৈরি design-টাই সরাসরি দেখানো হলো: কুয়াশার দৃশ্যের
উপরে বড় headline "শীত মানেই গরম পিঠা" (Baloo Da 2), subline
"প্রতিদিন সকালে তাজা, ঘরোয়া স্বাদে" (Hind Siliguri), নিচে ছোট করে
"মায়ের হাত বেকারি"। কোনো placeholder box নেই — logo আর দাম দেওয়া
হয়নি বলে design-এ বসাইনি, নিচে জানিয়ে দিলাম। বাংলা লেখা layout-এ
বসানো, AI ছবি দিয়ে আঁকা নয় — তাই যুক্তাক্ষর ভাঙেনি।

### ২) HTML preview — edit করার জন্য

একই design `assets/preview-template.html` ভিত্তিতে standalone HTML
file হিসেবেও দেওয়া হলো, যাতে লেখা/রং বদলে client revision করা যায়।
চিহ্নিত খালি logo/দামের জায়গা শুধু এই editable version-এই আছে।
App-এ HTML না খুললে file-টা save করে browser-এ খুলুন।

### ৩) রং ও font

Fog/background #1D3557 → #0E1E33 · Headline #FFF8EE · Warm accent
#F2A541 · Headline font: Baloo Da 2 · Body font: Hind Siliguri

### ৪) Text-free image prompt (ChatGPT / Gemini)

```
A young Bangladeshi child in a winter shawl cupping both hands around
a steaming pitha cake on a clay plate to warm them, cold blue winter
morning fog all around, one warm golden glow from the pitha lighting
the child's face, subject in the lower two-thirds of the frame, the
top third is clean soft fog with empty space reserved for headline
text, deep blue and warm amber colours, vertical 4:5 composition
(1080x1350), photorealistic, cinematic lighting, no text, no letters,
no words, no numbers, no logo, no watermark.
```

দাম ঠিক হলে জানাবেন, design-এ বসিয়ে দেব; আসল logo পাঠালে সেটাও
বসিয়ে দেব। একই design Facebook feed
বা Story size-এও লাগলে বলবেন — আলাদা করে বানিয়ে দেব।
