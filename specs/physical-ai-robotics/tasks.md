| Task Description | Assignee Role | Priority | Est. Time | Dependencies | Status |
|---|---|---|---|---|---|
| **Content Development** | | | | | |
| - [ ] T001 Write each chapter in Markdown (docs/chapters/chapter-01.md) | Content Creator | High | | | Pending |
| - [ ] T002 Add images, diagrams, and code examples (docs/assets/images/, docs/chapters/chapter-01.md) | Content Creator | Medium | | T001 | Pending |
| - [ ] T003 Review & proofread content (docs/chapters/) | Content Creator | High | | T002 | Pending |
| - [ ] T004 Cross-check alignment with syllabus and curriculum (docs/chapters/, syllabus.md) | Content Creator | High | | T003 | Pending |
| - [ ] T005 Optional: Urdu translation integration (docs/chapters-ur/) | Content Creator | Low | | T004 | Pending |
| **Frontend Development** | | | | | |
| - [ ] T006 Docusaurus setup & folder structure (frontend/) | Frontend Dev | High | | | Pending |
| - [ ] T007 Auto-generated sidebar configuration (frontend/docusaurus.config.js) | Frontend Dev | Medium | | T006 | Pending |
| - [ ] T008 Navigation & chapter linking (frontend/src/components/Navbar.js) | Frontend Dev | Medium | | T007 | Pending |
| - [ ] T009 Code syntax highlighting (frontend/docusaurus.config.js) | Frontend Dev | Medium | | T006 | Pending |
| - [ ] T010 Optional: Personalization button integration (frontend/src/components/Personalization.js) | Frontend Dev | Low | | T008 | Pending |
| - [ ] T011 Responsive UI design (mobile & desktop) (frontend/src/css/custom.css) | Frontend Dev | High | | T008 | Pending |
| - [ ] T012 Theme setup (light/dark mode) (frontend/src/theme/ThemeConfig.js) | Frontend Dev | High | | T006 | Pending |
| **Backend Development** | | | | | |
| - [ ] T013 FastAPI project setup (backend/) | Backend Dev | High | | | Pending |
| - [ ] T014 Endpoint definitions (backend/app/main.py) | Backend Dev | High | | T013 | Pending |
| - [ ] T015 Neon (PostgreSQL) database schema & setup (backend/app/database.py) | Backend Dev | High | | T013 | Pending |
| - [ ] T016 Qdrant vector store integration (backend/app/vector_store.py) | Backend Dev | High | | T013 | Pending |
| - [ ] T017 RAG pipeline setup (backend/app/rag_pipeline.py) | Backend Dev | High | | T014, T015, T016 | Pending |
| - [ ] T018 Select-text → Ask AI feature (backend/app/main.py) | Backend Dev | High | | T017 | Pending |
| - [ ] T019 Free-tier optimization & testing (backend/app/config.py) | Backend Dev | Medium | | T018 | Pending |
| **Integration** | | | | | |
| - [ ] T020 Connect frontend to backend API (frontend/src/utils/api.js, backend/app/main.py) | Fullstack Dev | High | | T008, T014 | Pending |
| - [ ] T021 Verify RAG answers from textbook content only (integration_tests/rag_test.py) | QA Engineer | High | | T018, T020 | Pending |
| - [ ] T022 Test personalization and Urdu translation features (integration_tests/personalization_test.py) | QA Engineer | Medium | | T005, T010 | Pending |
| - [ ] T023 Cross-browser testing (docs/testing_plan.md) | QA Engineer | High | | T020 | Pending |
| - [ ] T024 Deployment prep (GitHub Pages) (frontend/docusaurus.config.js, .github/workflows/deploy.yml) | DevOps | Medium | | T020 | Pending |
| **Testing & QA** | | | | | |
| - [ ] T025 Unit testing for backend endpoints (backend/tests/unit/) | QA Engineer | High | | T014 | Pending |
| - [ ] T026 Functional testing for RAG chatbot (backend/tests/functional/rag_test.py) | QA Engineer | High | | T018 | Pending |
| - [ ] T027 UI/UX review (docs/ui_ux_review.md) | QA Engineer | High | | T011, T012 | Pending |
| - [ ] T028 Free-tier performance validation (docs/performance_report.md) | QA Engineer | Medium | | T019 | Pending |
| - [ ] T029 Bug tracking and fixing (docs/bug_log.md) | QA Engineer | High | | T021, T022, T023, T025, T026, T027, T028 | Pending |
| - [ ] T030 Demo validation (docs/demo_script.md) | QA Engineer | High | | T029 | Pending |
| **Deployment** | | | | | |
| - [ ] T031 GitHub repo final commit (.git/) | DevOps | High | | T029 | Pending |
| - [ ] T032 GitHub Pages static site deployment (.github/workflows/deploy.yml) | DevOps | High | | T024, T031 | Pending |
| - [ ] T033 Final RAG chatbot testing (deployed_site_url) | QA Engineer | High | | T032 | Pending |
| - [ ] T034 Confirm links, assets, and fonts (deployed_site_url) | QA Engineer | Medium | | T032 | Pending |
| - [ ] T035 Create backup and archive (backup/) | DevOps | Low | | T032 | Pending |
| **Documentation & Reporting** | | | | | |
| - [ ] T036 Clarification document attachment (docs/clarifications.md) | Technical Writer | Medium | | | Pending |
| - [ ] T037 README updates (README.md) | Technical Writer | High | | T004, T019, T029 | Pending |
| - [ ] T038 Optional: User guide for students (docs/user_guide.md) | Technical Writer | Low | | T037 | Pending |
| - [ ] T039 Demo video (<90 seconds) (docs/demo_video.mp4) | Content Creator | Medium | | T030 | Pending |
| - [ ] T040 Submission form preparation (docs/submission_form.md) | Project Manager | High | | T030, T037 | Pending |