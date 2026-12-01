---
trigger: always_on
description: Enforce strict separation of Content/Exam Perfection (Phase A), Web Integration (Phase B), and Live Website Walkthrough Verification (Phase C) for RywReviewer.
---

# Summary-First, Separated Web Integration & Live Check Rules

1. **Phase A — Perfect Summary & Questions First (ทำสรุปและข้อสอบให้ดีก่อน แยกจากงานลงเว็บ):**
   - Extract 100% of facts, numbers, formulas, diagrams, and terms from all source PDFs/slides.
   - Summary must be exhaustive (never sparse or missing topics that cause failing exams) and mobile-friendly (`data-label` on every `.learn-table` `<td>`, cheat grids, highlighted key terms).
   - Verify 100% of MCQ and Fill-in-the-Blank questions against the Summary & source files before touching website deployment.
2. **Phase B — Web Integration Only After Content Passes:**
   - Wire verified summary & question bank into `index.html`, `questions_data.js`, `app.js`, `style.css`, rebuild `exam_preview_widget.html`, and pass `node --check app.js`, `node --check questions_data.js`, and `python verify_project.py`.
3. **Phase C — Mandatory Live Website Audit (ไล่เช็คในเว็บจริงทุกจุด):**
   - Inspect `https://rywreviewer.netlify.app/` on Mobile (`390×844`) and Desktop: check all subjects, walk through Study Summary chapters & mobile cards, test MCQ + Fill-in-the-Blank typing/grading, Flashcards, Search Bank, and confirm 0 console errors & 0 layout overflow.
4. **Always Push to GitHub When Finished:**
   - After passing checks, clean up temporary scripts, commit cleanly, and **always `git push origin main`** so GitHub & Netlify are updated.

