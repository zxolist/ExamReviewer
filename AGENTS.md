# RywReviewer Project Rules (Always Active)

## 1. Summary First, Website Second (ทำสรุปให้ดีเต็มประสิทธิภาพก่อน ค่อยทำข้อสอบและลงเว็บ)
When adding or updating ANY subject or lesson:
1. **Extract 100% from Source Materials First:** Read all provided PDFs, slides, handouts, and notes thoroughly before writing any code or questions.
2. **Build & Perfect the Summary (สรุปก่อนสอบ) First:**
   - Create a complete, accurate, high-yield summary for the subject before generating exam questions or deploying to the website.
   - Include exact definitions, key facts, formulas, legal/historical criteria, comparison points, and common exam traps (จุดหลอกในข้อสอบ).
   - Format for maximum readability on both **Mobile** (scannable cards, `formula-cheat-grid`, `data-label` on every `<td>` inside `.learn-table`, concise bullets) and **Desktop**.
3. **Verify Summary Quality Before Proceeding:** Ensure the summary covers 100% of the tested scope and is clear, accurate, and easy to read before moving to question generation or web deployment.

## 2. Strict Exam-to-Curriculum Alignment (ข้อสอบต้องตรงเนื้อหา 100% ห้ามมั่ว/ห้ามหลุดกรอบ)
- **Zero Off-Curriculum Padding:** Never invent out-of-scope trivia just to hit a question count. Every single question in `questions_data.js` MUST be grounded in the verified Summary and original curriculum materials.
- **Accuracy Check:**
  - `choices[answer]` must be unambiguously the single best answer.
  - `answer_letter` must match `answer` (`0=ก, 1=ข, 2=ค, 3=ง`).
  - `explanation` must clearly explain *why* the answer is right based on the Summary/source material.
- **Anti-Memorization:** Keep question stems clear and distinct; choices must work properly when shuffled by the Anti-Repetition Engine.

## 3. Quality Gate Before Deploy (ดีก่อนค่อยลงเว็บ)
Before committing, pushing to `origin/main`, or packaging `rywreviewer_netlify_deploy.zip`:
1. Confirm the Summary is complete and readable on Mobile (`<= 640px` / `<= 768px` card view).
2. Confirm all questions match the Summary & curriculum 100%.
3. Run syntax & integrity checks:
   - `node --check app.js`
   - `node --check questions_data.js`
   - `python verify_project.py`
4. Rebuild `exam_preview_widget.html` and sync artifacts before pushing.
