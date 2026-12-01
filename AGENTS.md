# RywReviewer Project Rules (Always Active)

## Rule 1: Separate Content Perfection from Web Integration (ทำสรุปและข้อสอบให้ดีก่อน แยกกับส่วนลงเว็บ)
Never rush straight into editing `index.html` / `app.js` / deploying while content is still rough. Always execute in **3 strict, separated phases**:

### Phase A — Content & Question Engineering First (ทำสรุป + ข้อสอบให้ดีที่สุดก่อน)
1. **100% Source Extraction:** Read every single page, diagram label, table, formula, and note from all user-provided PDFs/slides/materials. Never skip "diagram-only" slides.
2. **Comprehensive Summary First (ห้ามย่อจนขาดเนื้อหา):**
   - Write a thorough, zero-omission study summary covering EVERY sub-topic, number, percentage, legal/historical/biological mechanism, comparison point, and exam trap.
   - Highlight key exam terms (especially fill-in-the-blank vocabulary) cleanly.
   - Ensure mobile-first structure (`formula-cheat-grid`, `learn-step-flow`, `data-label` on EVERY `<td>` inside `.learn-table`).
3. **Verified Exam Bank Before Web Work:**
   - Build all questions (both MCQ and Fill-in-the-Blank where relevant) strictly from the verified Summary and source PDFs—zero off-syllabus padding.
   - Audit every item: exact `choices[answer]`, `answer_letter` (`0=ก, 1=ข, 2=ค, 3=ง`), distinct distractors, accurate `explanation`, and complete Thai/English `acceptedAnswers` for fill-in-the-blank items.

### Phase B — Web Integration (ส่วนเพิ่มลงเว็บ — ทำหลังจากเนื้อหาและข้อสอบสมบูรณ์แล้ว)
1. Integrate the verified Summary (`#learn-content-<subject>`) and Question Bank (`SUBJECTS_DATA.<subject>`) using unique non-colliding IDs (`bio_1..`, etc.).
2. Run pre-deploy code checks:
   - `node --check app.js`
   - `node --check questions_data.js`
   - `python verify_project.py`
3. Rebuild `exam_preview_widget.html` and sync artifacts & `rywreviewer_netlify_deploy.zip`.

### Phase C — Live Website End-to-End Inspection (ต้องไล่เช็คบนเว็บจริงทุกครั้ง!)
Before claiming work is done, actually inspect the live website (`https://rywreviewer.netlify.app/` or local preview if pre-push) in a real browser across **Mobile (`390×844`)** and **Desktop**:
1. Check **every subject** (pills, cards, statuses, progress bars).
2. Walk through **Study Summary (`อ่านสรุปก่อนสอบ`)** — verify all chapters, search filter, and card/table rendering with zero horizontal overflow.
3. Play through **MCQ & Fill-in-the-Blank (`เติมคำ`)** — verify input typing, hint/50:50, grading, explanation reveal, and Next unlock.
4. Check **Flashcards**, **Search Bank**, **Theme toggle**, and **Browser Console** (must have 0 JS/console errors).
5. Fix any visual, layout, or content defect found during the live site walkthrough before finishing.

## Rule 2: Always Commit & Push to GitHub When Work Is Finished
When a task is completed and verified cleanly:
1. Remove any temporary build/debug helper scripts from the workspace.
2. Run `git status`, stage all project changes, commit with a clear message, and **always run `git push origin main`** so GitHub and Netlify stay 100% up to date. Never leave finished work unpushed.

