# Safar-e-Aakhirat · Part 1

A silent-first cinematic reflection for **Mohd Sohail Baig**, Fikr_e_Akhirat_77.

Live: https://mohdsohailbaig786-lab.github.io/safar-e-akhirat/

## Chapters
1. Duniya — duniya ki zindagi
2. Maut — aakhri saans aur rooh ka jism se juda hona
3. Qabar — pehli raat, teen sawal, rahat aur azaab
4. Barzakh — shaheedon ki hayaat, dua aur isal-e-sawab
5. Reflection — tauba, namaz, dua. Part 2: Qayamat — jald aa raha hai.

## Narration: apni recordings kaise lagayein
**Koi audio generate, record ya download nahi ki gayi. Koi music nahi hai.**

Per-chapter MP3s zyada robust hain: har chapter independently replace ho sakta hai, koi global timeline drift nahi hoti aur ek waqt mein ek hi audio load hoti hai.

GitHub par is repo mein assets/audio kholein, Add file → Upload files:
- assets/audio/01-duniya.mp3
- assets/audio/02-maut.mp3
- assets/audio/03-qabar.mp3
- assets/audio/04-barzakh.mp3

Sirf Urdu voice recordings rakhein, music nahi. File names lower-case aur bilkul yahi hon. Phir assets/audio/config.js edit karke enabled: false ko enabled: true karein; commit main par karein. Pages deploy ka green check aane par hard refresh karein. MP3s public repo mein public honge.

Config mein har chapter ka start seconds mein hai (default 0); end: null ka matlab file ke aakhir tak. Misal: start: 1.5, end: 42.0 se shuru ki 1.5 sec khamoshi aur 42 sec ke baad ka hissa skip hoga. Edit timings per chapter, index.html ki animations se alag. Chapter sections ke order ke mutabiq 4 config entries rakhein.

Narration chapter enter hone par chalti hai, scroll position par har frame seek nahi hoti. Chapter chhorne par pause, agle chapter ki file switch; pichle chapter par lautne par us ka start dobara. Entry button / Sound on user gesture hai. Agar browser autoplay roke to Sound on tap karein. Sound off, Pause/Play aur Replay diye gaye hain. Progress audio.currentTime ko requestAnimationFrame se sample karta hai; tab pause ho to audio loop ruk jata hai. Scroll se aage nikalne par narration bhi chapter badalti hai — audio poori sunne ke liye scrolling rok dein.

Default enabled:false: zero audio requests, UI hidden. Enabled:true par HEAD se sirf maujood files verify hoti hain; jo file absent ho us chapter ka UI hide rehta hai. Network/playback error par bhi UI hide, matn aur journey available. preload=none; ek hi native audio element. File absent while enabled may appear as an expected 404 in developer Network; no broken player is displayed. Pehle files upload, phir enable karna behtar hai.

## Motion, accessibility and performance
- Semantic HTML, Urdu lang=ur + dir=rtl; text remains HTML, never canvas lettering.
- Locally vendored variable Noto Nastaliq Urdu WOFF2 (SIL OFL in assets/fonts/OFL.txt). No letter spacing or per-character animation.
- SVG faceless symbolic figure; no portraits, angels or unseen-world literal depiction. Four lightweight procedural vector scenes; no heavy image/video downloads, so per-chapter raster loading is unnecessary. All scene art is inline and tiny.
- Sticky scenes, distance-driven gait and a deliberate pause between 39–57% of each chapter; death scene fades the symbolic figure. GSAP 3.12.5 + ScrollTrigger are local; ScrollTrigger scrubs the moon. A native passive scroll/rAF loop drives text fades and walking, so journey remains usable if the library fails.
- Only visible scenes update. No canvas or WebGL: devicePixelRatio cap not applicable, vector rendering remains resolution independent. No runtime CDN requests, analytics, cookies, accounts or forms.
- prefers-reduced-motion defaults to stills. Stills mode button also available; all late text becomes static and readable. With JS disabled, stills and all text remain. Not every device has been physically benchmarked; 60fps is a goal, not a guarantee.
- Keyboard-visible focus, skip link, native anchors, audio controls, no autoplay music. Timeline is decorative, chapter names remain accessible.

## Content review before wide sharing
Please have a qualified, trusted Sunni aalim review the Roman Urdu wording, especially the three questions, barzakh and isal-e-sawab. This is a brief reminder, not a fatwa or scholarly certification. Qur’an/hadith lines are paraphrases, not literal translations. The landscapes are symbolic and do not claim to depict ghaib.

References: Qur’an 3:185, 39:42, 63:11, 23:99–100, 3:169, 39:53; Sunan Abi Dawud 4753; Sahih al-Bukhari 1338; Sahih Muslim 1631 and 1004a. Charity and dua benefit the deceased; broader isal-e-sawab follows the stated Ahle Sunnat framing, not a claim that Muslim 1631 alone proves every form of it.

## Maintenance / deployment
GitHub Pages: main branch, / (root). Edit index.html for text/art/style; audio timings are separate in assets/audio/config.js. No npm or build required for normal updates. Local preview needs any static HTTP server, not file:// if audio availability checks are enabled.

.github/workflows/bootstrap.yml is a one-time reproducible bootstrap, not a normal build. Do NOT rerun it after editing site files: it recreates the initial design and config. It does not run for normal site or audio edits; only workflow-file changes or manual dispatch trigger it. It vendors GSAP/ScrollTrigger 3.12.5 and converts the official Google Fonts Noto Nastaliq Urdu to WOFF2; source URL and font SHA are in THIRD_PARTY.md. Remote downloads occur only in that bootstrap, never in visitors' browsers. Existing repositories are not involved.
