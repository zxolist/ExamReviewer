# Biology Digestive System & Fill-in-the-Blank Mode Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans (Native execution recommended) to implement this plan task-by-task after user confirmation. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Add **ชีววิทยา ม.5 (ระบบย่อยอาหารและการดูดซึมในคนและสัตว์)** as a new active subject with a verified, high-yield mobile-friendly Study Summary built **first** from all 3 curriculum PDFs (115 slides), paired with a 150-question bank featuring **both Multiple Choice (100 ข้อ) and Fill-in-the-Blank เติมคำ (50 ข้อ)** modes.

**Architecture:** Follow the workspace **Summary-First & Quality Gate** rules (`AGENTS.md`): (1) Extract 100% of curriculum facts from the 3 PDFs into `#learn-content-biology` in `index.html` using scannable Cheatsheet Cards, Formula/Comparison Grids, and `data-label` responsive tables; (2) Extend `ExamApp` in `app.js` and `style.css` to support `type: 'fill'` questions (with smart Thai/English synonym grading, keyboard-input isolation, hint-by-first-letter, and safe integration with Flashcards, Search Bank, Review List, Weak Spot Drill, and Subject Mastery); (3) Populate `SUBJECTS_DATA.biology` in `questions_data.js` using non-colliding string IDs (`bio_1`–`bio_150`) strictly grounded in the summary/PDFs; (4) Verify syntax, DOM IDs, mobile UI (390×844), and desktop interaction before committing and deploying.

**Tech Stack:** Vanilla HTML5, CSS3 (Responsive Card Tables & Mobile Bottom Nav), ES6+ JavaScript (`ExamApp`), Node.js syntax checks, Python DOM verification (`verify_project.py`), Headless Webview Browser verification.

**Source Materials (115 Slides Verified):**
1. *การดูดซึมสารอาหาร & ลำไส้ใหญ่ & การถ่ายอุจจาระ* (28 slides)
2. *การย่อยอาหารของมนุษย์* (39 slides)
3. *การย่อยอาหารของสิ่งมีชีวิตเซลล์เดียวและสัตว์* (48 slides)

---

## Global Constraints
- **Summary First (`AGENTS.md`):** Build and verify `#learn-content-biology` completeness and mobile readability **before** generating quiz items or deploying.
- **Strict Curriculum Grounding:** Zero off-syllabus padding; every fact, percentage, enzyme, cell type, and animal organ must come strictly from the 3 source PDFs.
- **No ID Collision:** Existing subjects `thurakid` and `history` use numeric IDs `1..150` in `rywreviewer_stats`, `rywreviewer_wrong_bank`, and `rywreviewer_bookmarks`. Biology MUST use `"bio_1"`..`"bio_150"`.
- **Keep Existing Tested Subjects Functional:** `thurakid` and `history` remain marked `"✓ สอบแล้ว"` with `.passed-icon` and remain 100% clickable/playable. Biology is marked as `"🔥 เตรียมสอบล่าสุด"` (active highlight).
- **Keyboard Safety:** `handleKeyboard(e)` in `app.js` MUST ignore number/letter shortcuts (`Digit1-4`, `KeyA-D`, `Enter`) when focus is inside an `<input>` or `<textarea>` (except `Enter` inside the fill-in-the-blank input which submits the typed answer).

## Review Focus (Edge Cases & Failure Modes to Verify)
1. **Fill-in-the-blank Keyboard Conflict:** Typing `"a"`, `"b"`, `"c"`, `"d"` or `"1"`, `"2"` into the fill-in-the-blank answer input must type characters, NOT trigger MCQ shortcut selection (`handleAnswerSelect`) or block `navigate`.
2. **Fill-in-the-blank Spelling Tolerance:** Thai/English variants (e.g., `"วิลลัส"` / `"villus"` / `"villi"`, `"ไคโลไมครอน"` / `"chylomicron"`, `"อีโคไล"` / `"E. coli"`, extra spaces, uppercase/lowercase) must grade accurately without false negatives, while revealing the exact canonical spelling in the explanation.
3. **Non-MCQ Crash Prevention in Secondary Views:** `startQuiz()` (choice shuffling), `renderFlashcard()`, `filterSearchBank()`, `renderReviewList()`, `triggerFiftyFifty()`, `speakQuestion()`, and `launchWeakSpotDrill()` currently assume `q.choices[q.answer]` exists. Each MUST handle `q.type === 'fill'` safely without `TypeError`.
4. **Hardcoded 2-Subject UI/Logic:** `updateSubjectMasteryUI()` currently loops `['thurakid', 'history']`; `switchSubject()` and `updateLearnTabContent()` currently use `if (subjectId === 'history') ... else ...`; `updateAvailableCounts()` must reflect lesson + question-format filters cleanly.
5. **Mobile Table & Text Readability (390×844):** Every `.learn-table` inside `#learn-content-biology` must have explicit `data-label` attributes on all `<td>` elements so they collapse into clean vertical mobile cards with zero horizontal overflow.

---

## Curriculum Coverage Blueprint (Summary-First Verification)

Before coding, the Biology Study Summary (`#learn-content-biology`) must cover these **6 core chapters** completely:

1. **บทที่ 1: การย่อยในช่องปาก คอหอย และหลอดอาหาร**
   - กระบวนการ 4 ขั้น (Ingestion → Digestion [Mechanical & Chemical/Hydrolysis] → Absorption → Defaecation)
   - ฟันแท้ 4 ชนิด & จำนวนต่อข้าง (Incisor 2, Canine 1, Premolar 2, Molar 3) + การปรับตัวในสัตว์กินเนื้อ/กินพืช/สัตว์แทะ
   - ต่อมน้ำลาย 3 คู่ (Parotid 25% ใสไม่มี mucin คางทูม/Mumps, Sublingual 5% เหนียวสุด, Submandibular 70% มากสุด)
   - การย่อยเชิงเคมีในปาก (`Salivary amylase` ย่อยแป้ง/ไกลโคเจน → เดกซ์ทริน, มอลโทส, กลูโคส)
   - รีเฟล็กซ์การกลืน (ลิ้น → ลิ้นไก่/เพดานอ่อนปิดจมูก → กล่องเสียงชน epiglottis ปิดท่อลม) + หลอดอาหาร (25 ซม., 5–10 วิ, peristalsis, esophageal sphincter)
2. **บทที่ 2: การย่อยในกระเพาะอาหารและโรคกระเพาะ**
   - โครงสร้าง (Cardia, Fundus, Body, Pylorus, หูรูด 2 ด้าน, กล้ามเนื้อ 3 ชั้น, Rugae)
   - **4 เซลล์เยื่อบุผิว:** Enteroendocrine (Gastrin → กระตุ้น HCl), Mucous cell (เมือกเคลือบ), Chief cell (Pepsinogen), Parietal cell (HCl: $H^+$ + $Cl^-$)
   - กลไก Pepsinogen $\xrightarrow{\text{HCl}}$ Pepsin (chain reaction) + ย่อยโปรตีนระหว่าง tyrosine, phenylalanine, tryptophan → พอลิเพปไทด์สายสั้น
   - โรคกระเพาะ: สร้างใหม่ 500,000 เซลล์/นาที, ผลัดทุก 3 วัน; สาเหตุ (กินไม่เป็นเวลา, แอลกอฮอล์/คาเฟอีน/รสจัด, สเตอรอยด์/NSAIDs ลดเมือก, เครียด, เชื้อ *Helicobacter pylori*)
3. **บทที่ 3: การย่อยในลำไส้เล็ก ตับ และตับอ่อน**
   - 3 ส่วน & ความยาว (ท่อยาว 6–7 ม., ยึดด้วย mesentery): Duodenum (25 ซม. ย่อยมากสุดครบ 4 สาร), Jejunum (2.5 ม.), Ileum (3.5 ม.)
   - การปรับ pH (ดูโอดินัมหลั่ง Secretin → ตับอ่อนหลั่ง $\text{NaHCO}_3$ เป็นเบส/บัฟเฟอร์ pH ~ 8)
   - **เอนไซม์แยกตามสารอาหาร & แหล่งสร้าง:**
     - คาร์โบไฮเดรต: Pancreatic amylase; ผนังลำไส้ (Maltase, Sucrase, Lactase)
     - โปรตีน: Enterokinase (ผนังลำไส้) กระตุ้น Trypsinogen → Trypsin → กระตุ้น Chymotrypsinogen & Procarboxypeptidase; ความจำเพาะของ Trypsin (arginine, lysine) vs Chymotrypsin (phenylalanine, tyrosine); Exopeptidase (Carboxypeptidase, Aminopeptidase, Dipeptidase, Tripeptidase)
     - ลิพิด: ตับสร้างน้ำดี (bile) เก็บที่ถุงน้ำดี → เกลือน้ำดี (bile salt) ทำ Emulsification (ไม่ใช่เอนไซม์!) + Pancreatic lipase → กรดไขมัน + กลีเซอรอล + โมโนกลีเซอไรด์
     - กรดนิวคลิอิก: RNase, DNase (ตับอ่อน) → Nucleotidase, Nucleosidase, Phosphatase → เบส, น้ำตาล, ฟอสเฟต
4. **บทที่ 4: การดูดซึมสารอาหาร & ลำไส้ใหญ่ & ไมโครไบโอม (จุดเน้นของผู้ใช้!)**
   - **กระเพาะอาหารดูดซึมอะไรบ้าง:** ดูดซึมสารอาหารได้น้อย แต่ดูดซึม **แอลกอฮอล์, คาเฟอีน และยาบางชนิด**
   - **ลำไส้เล็กดูดซึมอะไรบ้าง & กลไก:** เกิดมากที่ **jejunum และ ileum**
     - กลูโคส & กาแล็กโทส = **แอกทีฟทรานสปอร์ต (Active transport / SGLT + $Na^+$-$K^+$ pump)** → ออก via GLUT2
     - ฟรักโทส = **การแพร่แบบฟาซิลิเทต (Facilitated diffusion)** → ออก via GLUT2
     - กรดแอมิโน = แอกทีฟทรานสปอร์ต (อาศัย $Na^+$ / $Na^+$-$K^+$ pump)
     - กลีเซอรอล & กรดไขมัน = **การแพร่แบบธรรมดา (Simple diffusion)**
   - **โครงสร้างคล้ายนิ้วมือ:** **วิลลัส (Villus)** (ผนังเซลล์บุผิวชั้นเดียว คล้ายนิ้ว 20–40 หน่วย/ตร.มม. พื้นที่ผิวรวม 200–300 ตร.ม. ภายในมีหลอดเลือดฝอย + หลอดน้ำเหลืองฝอย) และ **ไมโครวิลลัส (Microvillus / brush border)**
   - **2 เส้นทางลำเลียง:**
     - เข้าหลอดเลือดฝอย (กรดแอมิโน, มอโนแซ็กคาไรด์, วิตามินละลายน้ำ, ธาตุอาหาร) → **Hepatic portal vein → ตับ (กำจัดสารพิษ) → Hepatic vein → หัวใจ**
     - เข้าหลอดน้ำเหลืองฝอย/Lacteal (กรดไขมัน, กลีเซอรอล, วิตามินละลายไขมัน → ER สร้างไตรกลีเซอไรด์ → Golgi หุ้มเป็น **ไคโลไมครอน / chylomicron**) → หลอดน้ำเหลือง → **หลอดเลือดเวนเข้าหัวใจ โดยไม่ผ่านตับ**
   - **ลำไส้ใหญ่ (1.5 ม.) & การถ่ายอุจจาระ:** ผ่านหูรูด (ileocecal valve) → **ซีกัม (caecum + ไส้ติ่ง appendix ภูมิคุ้มกัน)** → **โคลอน (colon)** → **ไส้ตรง (rectum)** → **ทวารหนัก (anus)**; ดูดน้ำ/เกลือแร่/วิตามิน/เกลือน้ำดี + ขับเมือก + peristalsis; ***E. coli*** สังเคราะห์ **วิตามิน K, B7, B9, B12**; เวลาเดินทาง (4 ชม. ถึงลำไส้ใหญ่, 8–9 ชม. ในโคลอน, 3–4 ชม. ถึงไส้ตรง; รวม 12–24 ชม.)
5. **บทที่ 5: การย่อยของจุลินทรีย์ สิ่งมีชีวิตเซลล์เดียว และสัตว์ไม่มีกระดูกสันหลัง**
   - เหตุผลในการกิน + Essential nutrients 4 กลุ่ม
   - แบคทีเรีย & เห็ดรา (ย่อยนอกเซลล์; ยีสต์ใช้ **invertase** ย่อยซูโครส → ฟรักโทส + กลูโคส)
   - **อะมีบา:** Phagocytosis ด้วย **pseudopodium** → food vacuole + lysosome → ขับกากทะลุเยื่อหุ้มเซลล์ (**egestion**)
   - **พารามีเซียม:** **cilia** โบกเข้า **oral groove** → **cytostome** → food vacuole + lysosome → ขับกากออก **anal pore**
   - **ไม่มีทางเดินอาหาร:** **ฟองน้ำ (Sponge)** — **choanocyte (collar cell)** จับอาหาร + **amoebocyte** ส่งต่อ (ย่อยในเซลล์ 100%)
   - **ทางเดินอาหารไม่สมบูรณ์ (1 ช่องเปิด):** **ไฮดรา** (gastrovascular cavity, tentacle, nematocyte, gland cell ย่อยนอกเซลล์ + nutritive cell ย่อยในเซลล์), **พลานาเรีย** (pharynx ยื่นดูด, ย่อยนอกตัว/นอกเซลล์/ในเซลล์), **พยาธิใบไม้** (oral sucker, ย่อยนอก+ในเซลล์), **พยาธิตัวตืด** (ไม่มีทางเดินอาหาร ใช้ sucker เกาะดูดซึมจากโฮสต์)
6. **บทที่ 6: สัตว์ทางเดินอาหารสมบูรณ์ & สัตว์เคี้ยวเอื้อง (2 ช่องเปิด)**
   - **หนอนตัวกลม (Nematode):** พวกแรกที่มีทางเดินอาหารสมบูรณ์
   - **ไส้เดือนดิน:** ปาก → คอหอย → crop → gizzard → ลำไส้มี **ไทโฟลโซล (typhlosole)** เพิ่มพื้นที่ผิว → ทวารหนัก
   - **แมลง:** ปาก → คอหอย → หลอดอาหาร → crop → **proventiculus** (บด) → **gastric ceca** (สร้างน้ำย่อย) → โคลอน → ไส้ตรง → ทวารหนัก (+ Malpighian tubules)
   - **ปลา vs นก:** ปลา (มี **pyloric ceca**, ปลากินพืชลำไส้ยาวกว่าปลากินเนื้อ); นก (crop, proventriculus กระเพาะจริง, gizzard กึ๋น, **cloaca** ทวารร่วม)
   - **สัตว์เคี้ยวเอื้อง (วัว ควาย แพะ แกะ) กระเพาะ 4 ห้อง:** **1) Rumen (ผ้าขี้ริ้ว)** หมักเซลลูโลส/สังเคราะห์กรดอะมิโนจากยูเรีย-แอมโมเนีย, B12, กรดไขมัน, เกิด **cud**; **2) Reticulum (รังผึ้ง)** ย่อยเซลลูโลส + **สำรอก cud กลับไปเคี้ยวใหม่**; **3) Omasum (สามสิบกลีบ)** ดูดซึมน้ำ + บดผสม; **4) Abomasum (กระเพาะแท้จริง)** หลั่งเอนไซม์ย่อยโปรตีน (3 ห้องแรกคือส่วนขยายของหลอดอาหาร!) + แหล่งที่มาสารอาหาร 3 ชนิดจากหญ้า (หน้า 48)

---

### Task 1: Build High-Yield Biology Study Summary (`#learn-content-biology`) First

**Files:**
- Modify: `index.html` (Inside `#learn-content-container` right after `#learn-content-history`)
- Modify: `index.html` (Add Biology subject pill in `#subject-pills-list` + Subject Card in Section 1 of `#screen-setup`, and add Quiz Format filter selector `#format-pills-container` in Setup Screen)
- Modify: `style.css` (Add Biology emerald/teal accent theme `[data-subject-theme="biology"]`, `.badge-active-exam`, and Fill-in-the-blank input/feedback styles)

**Interfaces:**
- Produces: `#learn-content-biology` with `data-ch="bio_ch1"` .. `bio_ch6`, `#subject-pill-biology`, `.subject-card[data-subject="biology"]`, `#subject-progress-text-biology`, `#subject-progress-bar-biology`, `.format-pill[data-format="all|mcq|fill"]`.

- [ ] **Step 1: Add Biology CSS theme & Fill-in-the-blank styles in `style.css`**
  - Add `[data-subject-theme="biology"]` accent variables (`#10b981` / `#059669`), `.status-badge-upcoming` (`🔥 เตรียมสอบล่าสุด`), `.fill-blank-box`, `.fill-blank-input` (`.is-correct`, `.is-wrong`), `.fill-blank-hint-row`, `.fill-answer-reveal` optimized for both Light and Dark mode and `<= 640px` mobile touch targets (`min-height: 50px`, `font-size: 1rem` to prevent iOS auto-zoom on focus!).
- [ ] **Step 2: Author `#learn-content-biology` in `index.html`**
  - Write all 6 chapters strictly from the 115 PDF slides using:
    - Quick Cheatsheet Grid cards (`formula-cheat-grid`) for **การดูดซึมกระเพาะ vs ลำไส้เล็ก**, **วิลลัส vs ไมโครวิลลัส**, **2 เส้นทางลำเลียง (ตับ vs น้ำเหลือง)**, **กระเพาะวัว 4 ห้อง**
    - Highlighted fill-in-the-blank key terms (`<mark class="bio-keyterm">...</mark>`) so reading the summary directly prepares students for the fill-in-the-blank exam questions
    - `<table class="learn-table">` with `data-label` on EVERY `<td>` (ฟัน 4 ชนิด, ต่อมน้ำลาย 3 คู่, เซลล์กระเพาะ 4 ชนิด, เอนไซม์ลำไส้เล็ก, กลไกดูดซึม, เปรียบเทียบสัตว์ทุกกลุ่ม, กระเพาะวัว 4 ห้อง & ตารางสารอาหารจากหญ้า)
- [ ] **Step 3: Wire Biology subject UI & Format selector in `index.html`**
  - Add `<button class="subject-pill-btn" data-subject="biology" id="subject-pill-biology">` with `🧬 ชีววิทยา ม.5 (ย่อยอาหาร)` and badge `🔥 เตรียมสอบ` + `150 ข้อ`.
  - Add `.subject-card[data-subject="biology"]` in Section 1 Setup grid.
  - Add Question Type / Format pills (`.format-pill`: `🌟 ทั้งหมด (ปรนัย + เติมคำ)`, `🔘 ปรนัย (100 ข้อ)`, `✍️ เติมคำ (50 ข้อ)`) cleanly in `#screen-setup` (hidden or contextualized nicely for `thurakid`/`history` which only have MCQ).
- [ ] **Step 4: Verify summary markup & mobile card table labels**
  - Run a Python check verifying every `<td>` inside `#learn-content-biology` has `data-label="..."` and all expected `data-ch` chapters exist.

---

### Task 2: Extend `ExamApp` in `app.js` for Multi-Subject (Biology) + Fill-in-the-Blank Mode

**Files:**
- Modify: `app.js`

**Interfaces:**
- Consumes: `SUBJECTS_DATA.biology` from `questions_data.js`, `#learn-content-biology` & `.format-pill` from `index.html`.
- Produces: `ExamApp.normalizeAnswer(str)`, `ExamApp.handleFillBlankSubmit(q, rawValue)`, updated `renderQuestion()`, `startQuiz()`, `renderFlashcard()`, `filterSearchBank()`, `renderReviewList()`, `updateSubjectMasteryUI()`, `updateLearnTabContent()`, `switchSubject()`, `updateAvailableCounts()`, `handleKeyboard()`.

- [ ] **Step 1: Generalize Subject Switching, Mastery, Banner, and Learn Filters (`app.js`)**
  - Update `switchSubject(subjectId)` to support `'biology'` banner text + lesson pills + format filter visibility.
  - Update `updateLearnTabContent()` to toggle `#learn-content-thurakid`, `#learn-content-history`, and `#learn-content-biology` cleanly, and render the 6 Biology chapter filter pills (`bio_ch1`..`bio_ch6`) + Biology search placeholder (`เช่น วิลลัส, ไคโลไมครอน, Parietal cell, Rumen...`).
  - Update `updateSubjectMasteryUI()` from hardcoded `['thurakid', 'history']` to iterate `Object.keys(this.subjectsData)` dynamically (handling `biology` progress bar & text!).
  - Update `updateAvailableCounts()` to respect `this.currentLesson` AND `this.config.questionFormat` (`'all' | 'mcq' | 'fill'`).
- [ ] **Step 2: Add Fill-in-the-Blank (`type === 'fill'`) Support to Quiz Pipeline (`app.js`)**
  - Add `this.config.questionFormat = 'all'` and wire `.format-pill` click handlers.
  - In `startQuiz()`: filter pool by `questionFormat` when not `'all'`; skip choice shuffling when `q.type === 'fill'` (shuffle only MCQ items!).
  - In `renderQuestion()`:
    - When `q.type === 'fill'`: hide 50:50 button (or transform it into `💡 คำใบ้ (ตัวอักษรแรก)` hint button!), render `#fill-blank-container` with an input box + `"ตรวจคำตอบ"` button (and Enter-to-submit / Enter-after-answer-for-next), show canonical answer + accepted aliases + explanation on reveal.
  - Implement `normalizeAnswer(str)` and `isFillAnswerMatch(userInput, q)`:
    - Trim, lowercase, collapse spaces/hyphens, strip optional trailing parenthetical hints, compare against `q.acceptedAnswers` (supporting exact match and minor English typo tolerance of Levenshtein `<= 1` for terms length `>= 6`, while requiring clean match on short words/Thai terms).
  - Fix `handleKeyboard(e)`:
    - Early return at top if `e.target && (e.target.tagName === 'INPUT' || e.target.tagName === 'TEXTAREA')` so typing in fill-in-the-blank (or search/nickname) never triggers `codeToChoice`!
    - Also fix the `Digit2`/`Digit3`/`Digit4` mapping typo (`1`, `2`, `3` instead of `0`, `0`, `0`) while touching that switch block.
- [ ] **Step 3: Harden Secondary Views for Fill-in-the-Blank (`app.js`)**
  - `renderFlashcard()`: if `q.type === 'fill'`, show `q.answerText` as the answer instead of `q.choices[q.answer]`.
  - `filterSearchBank()`: search `q.acceptedAnswers` / `q.answerText` when `q.type === 'fill'`, and display `✓ คำตอบเติมคำ: ${q.answerText}`.
  - `renderReviewList()`: render `"คำตอบของคุณ: ..."` vs `"เฉลย: ..."` when `q.type === 'fill'`.
  - `speakQuestion()`: read only `q.question` without looping `q.choices` if `q.type === 'fill'`.
  - `launchWeakSpotDrill()` & `restartQuiz(true)`: preserve `type`, `answerText`, `acceptedAnswers` on drill questions (do not assume `q.choices` exists).
- [ ] **Step 4: Run `node --check app.js` and `python verify_project.py`**
  - Expected: Exit code 0, zero missing IDs.

---

### Task 3: Author 150 Curriculum-Grounded Biology Questions (`questions_data.js`)

**Files:**
- Modify: `questions_data.js` (Add `SUBJECTS_DATA.biology` with 6 lessons and 150 questions: `bio_1`..`bio_150`)

**Interfaces:**
- Produces: `SUBJECTS_DATA.biology` (`id: "biology"`, `totalQuestions: 150`, `lessons` array matching `#learn-content-biology` chapters `bio_ch1`..`bio_ch6`, and `questions` array with 100 MCQ + 50 Fill-in-the-Blank items).

- [ ] **Step 1: Distribute 150 Questions Proportionally Across All 6 Chapters (Strict PDF Grounding)**
  - `bio_ch1` (Mouth, Teeth, Salivary glands, Swallowing, Esophagus): 22 items (15 MCQ + 7 Fill)
  - `bio_ch2` (Stomach, 4 Epithelial Cells, Pepsinogen/Pepsin, Ulcers/*H. pylori*): 22 items (15 MCQ + 7 Fill)
  - `bio_ch3` (Small Intestine, Bile/Emulsification, Secretin/$\text{NaHCO}_3$, All Enzymes): 30 items (20 MCQ + 10 Fill)
  - `bio_ch4` (Absorption Stomach vs Small Intestine, **Villus/Microvillus**, Portal Vein vs Chylomicron/Lacteal, Large Intestine, *E. coli* Vitamins): 30 items (18 MCQ + 12 Fill)
  - `bio_ch5` (Yeast Invertase, Amoeba, Paramecium, Sponge, Hydra, Planaria, Fluke, Tapeworm): 23 items (16 MCQ + 7 Fill)
  - `bio_ch6` (Nematode, Earthworm Typhlosole, Insect, Fish, Bird, Herbivore vs Carnivore Teeth/Cecum, **Ruminants 4 Chambers**): 23 items (16 MCQ + 7 Fill)
  - **Total = 150 items** (IDs `"bio_1"`..`"bio_150"`), mixed difficulty (`easy`, `medium`, `hard`), covering every single user-requested question ("กระเพาะดูดซึมอะไร", "ลำไส้เล็กดูดซึมอะไร", "โครงสร้างคล้ายนิ้วมือเรียกว่าวิลลัส", การย่อยในปาก, คน, สัตว์).
- [ ] **Step 2: Validate Data Integrity with Node Script**
  - Verify `SUBJECTS_DATA.biology.questions.length === 150`, zero duplicate IDs across all 3 subjects, every MCQ has 4 distinct choices with `0 <= answer <= 3` and matching `answer_letter`, every `fill` item has non-empty `answerText` and non-empty `acceptedAnswers` array, and `node --check questions_data.js` exits 0.

---

### Task 4: Rebuild Offline Widget, Sync Artifacts, Browser Verify & Deploy

**Files:**
- Modify: `exam_preview_widget.html`
- Sync: Artifact folder + `rywreviewer_netlify_deploy.zip`

- [ ] **Step 1: Rebuild `exam_preview_widget.html`, artifacts, and Netlify zip**
- [ ] **Step 2: Run full quality gate checks**
  - `node --check app.js`
  - `node --check questions_data.js`
  - `python verify_project.py`
- [ ] **Step 3: Live Local Verification via Headless Browser (Mobile 390×844 & Desktop)**
  - Start local static server (`python -m http.server`), open via `browser` subagent at `390x844`:
    - Verify Biology Study Summary (`#learn-content-biology`) renders cleanly as vertical cards with zero horizontal overflow (`body.width <= 390`).
    - Verify Fill-in-the-Blank mode (`✍️ เติมคำ`) accepts typed Thai (`"วิลลัส"`) and English (`"villus"`), does not trigger keyboard MCQ shortcuts, grades accurately, and reveals explanation.
    - Verify MCQ mode, Flashcards, and Search Bank work cleanly for Biology, and `thurakid`/`history` still work cleanly.
- [ ] **Step 4: Commit & Push to `origin/main` for Netlify auto-deploy**
