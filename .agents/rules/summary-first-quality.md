---
trigger: always_on
description: Enforce Summary-First workflow, strict curriculum alignment for exam questions, and quality gate before deploying RywReviewer updates.
---

# Summary-First & Curriculum Alignment Rule

1. **Summary First (เน้นทำสรุปวิชานั้นๆ ให้ดีเต็มประสิทธิภาพก่อน):**
   - Always build and refine the subject's Study Summary (`#learn-content-<subject>`) from the user's actual curriculum/PDFs/slides **before** generating quiz questions or deploying to the web.
   - Summary must be high-yield, accurate, and mobile-friendly (concise bullets, formula/key-concept cards, and `data-label` attributes on all `.learn-table` cells so they render cleanly as cards on mobile).
2. **Strict Grounding (ข้อสอบต้องตรงเนื้อหา 100%):**
   - Every question in `questions_data.js` must come strictly from the verified summary and source documents. Never pad with unrelated or off-syllabus questions.
   - Verify `answer`, `answer_letter`, `choices`, and `explanation` against the source facts.
3. **Quality Gate Before Deploy (ดีก่อนค่อยลงเว็บ):**
   - Do not push/deploy until the summary is complete & readable, all questions are verified against the summary, `node --check app.js`, `node --check questions_data.js`, and `python verify_project.py` pass, and `exam_preview_widget.html` is rebuilt.
