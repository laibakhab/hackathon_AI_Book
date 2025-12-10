# Project Clarification: Physical AI & Humanoid Robotics — Essentials

This clarification document locks the final scope and prevents any future ambiguity unless officially amended.

## 1. Resolved Assumptions List

*   **RAG Data Source:** Confirmed that the RAG chatbot will *only* use content from the textbook's markdown files. No external web or internet data will be accessed or used for answer generation.
*   **Chatbot Privacy:** Confirmed that no private chat logs will be stored persistently. All chatbot interactions are transient.
*   **User Data Minimization:** Confirmed that user data collection for personalization features will be minimal and strictly opt-in with explicit consent.
*   **Personalization for Logged-in Users:** Assumed and confirmed that personalized learning features (reading progress, bookmarks, tailored chatbot responses) are exclusively available to logged-in users who have provided explicit consent for tracking. Guest users will not have access to these features and no data will be tracked for them.
*   **AI Output Safety:** Assumed and confirmed that LLM prompts include safety instructions, and the RAG's strict adherence to textbook content inherently minimizes hallucination risk.
*   **Urdu Translation Method:** Assumed and confirmed that Urdu translation will be primarily manual, provided by contributors, rather than automated AI translation.
*   **Open-Source Scope:** Assumed and confirmed that all core source code, textbook content, and documentation will be open-source, governed by the project's designated open-source license.

## 2. Explicit In-Scope Features

*   AI-Native Textbook with 6 structured chapters as defined in the specification.
*   Docusaurus-based frontend with clean, minimal, distraction-free, and mobile-responsive UI.
*   Auto-generated sidebar and chapter-wise navigation.
*   Code blocks with syntax highlighting.
*   "Select-text → Ask AI" feature for direct chatbot interaction from textbook content.
*   Fully integrated RAG chatbot powered by FastAPI, Qdrant (free-tier), Neon (PostgreSQL free-tier), and lightweight, free-tier friendly embeddings.
*   Strict adherence to generating RAG answers *only* from textbook content.
*   Optional Urdu translation of *all* chapters, integrated via Docusaurus i18n.
*   Optional Personalized Learning Mode, including user authentication, saving reading progress, bookmarking chapters, and contextually personalized chatbot responses (opt-in).
*   Optional Light/Dark theme toggle.
*   Optional Chapter-wise difficulty tags embedded in markdown frontmatter.
*   Deployment to GitHub Pages for the frontend.
*   Deployment of FastAPI backend to a free-tier cloud platform.

## 3. Explicit Out-of-Scope Features

*   Complex, heavy GPU-dependent simulations or real-time robotics control beyond simple examples.
*   Integration with paid APIs or any cloud services requiring paid tiers.
*   Usage of large or computationally expensive embedding models.
*   RAG chatbot accessing any external internet content or data outside the textbook.
*   Persistent storage or logging of user chat conversations with the RAG chatbot.
*   Automated AI translation for Urdu or any other language (manual contribution is in scope).
*   Advanced user analytics or tracking beyond explicit consent-based personalized learning features.
*   Complex multi-user collaboration tools beyond GitHub's native features.
*   Monetary transactions or e-commerce functionality.
*   Formal certification or accreditation for course completion.

## 4. Confirmed Technical Boundaries

*   **Frontend Framework:** Docusaurus (Latest LTS).
*   **Backend Framework:** FastAPI.
*   **Vector Database:** Qdrant (Free-tier).
*   **Relational Database:** Neon (PostgreSQL Free-tier).
*   **Embeddings:** Lightweight, free-tier friendly models only.
*   **Deployment:** GitHub Pages for frontend, free-tier cloud platform (e.g., Render, Vercel for serverless) for backend.
*   **Compute:** Strictly no heavy GPU usage; minimal backend memory and CPU usage.
*   **Costs:** Zero reliance on paid APIs or paid cloud services.

## 5. Confirmed Academic Boundaries

*   **Target Audience:** Primarily **Beginner** to **Intermediate** students with a foundational understanding of programming concepts (e.g., Python basics). No advanced mathematical background beyond basic algebra is assumed or required.
*   **Content Depth:** Each chapter will cover essential concepts with a balanced approach: approximately 60% theory and 40% hands-on examples/code snippets. Content will be sufficiently deep to provide a solid understanding of fundamentals but will avoid advanced research topics or highly specialized mathematical derivations.
*   **Math Level:** Basic algebra and introductory linear algebra concepts (e.g., vectors, matrices as they apply to robotics transforms) are allowed, but advanced calculus or differential equations will be out of scope for the core content.
*   **Capstone Definition:** The "Capstone: Simple AI–Robot Pipeline" will be a theoretical overview and explanation of an end-to-end perception-decision-actuation workflow, accompanied by conceptual diagrams and pseudo-code/simple Python examples. It is designed to integrate concepts from previous chapters into a cohesive understanding, *not* to be a fully implementable, deployable, or evaluable mini-project requiring submission or grading. The required output is conceptual understanding, and evaluation is through self-assessment via the RAG chatbot.

## 6. RAG System Hard Limits

*   **Answer Source:** RAG answers are *strictly* generated *only* from the text content of the "Physical AI & Humanoid Robotics — Essentials" textbook. No other data sources (internet, external documents) are permitted.
*   **Refusal to Answer:** The chatbot *will* explicitly state when it cannot find a relevant answer within the provided textbook content. It is programmed to avoid any form of hallucination or speculative responses.
*   **Query Scope:** The chatbot is designed to answer questions directly related to the textbook's subject matter. Queries outside this domain will result in a polite refusal to answer.
*   **Response Length:** Responses will be concise and direct, aiming to provide clear information without excessive verbosity.

## 7. User Data Handling Clarification

*   **Stored Data (Personalized Learning - Opt-in):**
    *   `user_id`, `username`, `email` (encrypted).
    *   `chapter_id`, `last_read_section_slug` (for reading progress).
    *   `bookmark_id`, `chapter_id`, `content_identifier` (for bookmarks).
*   **NOT Stored Data:**
    *   Private chat logs/transcripts with the RAG chatbot.
    *   Any personally identifiable information not directly required for personalized learning functionality.
    *   Sensitive financial or health data.
*   **Guest vs. Logged-in Users:**
    *   **Guest Users:** Have full access to textbook content and basic RAG chatbot functionality (querying content without personalization). No data is stored or tracked for guest users.
    *   **Logged-in Users:** Have access to all guest features plus optional personalized learning features (progress tracking, bookmarks, personalized chatbot responses) upon explicit consent for data storage and tracking.

## 8. Translation & Localization Clarification

*   **Urdu Translation Scope:** All 6 core textbook chapters are in scope for Urdu translation. UI elements and key navigation text will also be translated.
*   **Translation Method:** All Urdu translation will be **manual**, provided by human contributors. There will be no reliance on automated AI translation for content accuracy.
*   **Future Localization:** The Docusaurus i18n framework is in place to support additional languages in the future, but only Urdu is planned for initial implementation.

## 9. Contribution & Ownership Clarification

*   **Open-Source Parts:** All developed source code for the Docusaurus frontend, FastAPI backend, and associated scripts, along with the entire textbook content (markdown files) and documentation, will be released under a permissive open-source license (e.g., MIT or Apache 2.0, to be specified). This ensures maximum transparency and community engagement.
*   **Restricted Parts:** While the project emphasizes open-source, any specific instances of third-party free-tier cloud service accounts (e.g., Qdrant Cloud API keys, Neon credentials) and user-specific sensitive data (e.g., encrypted user emails in Neon) are inherently private and restricted for security purposes. The selection of the LLM for RAG is also restricted to ensure compliance with free-tier and ethical AI guidelines.
*   **Contribution Acceptance Rules:** All code and content contributions will be subject to the Code of Conduct outlined in the project's Constitution, as well as a defined pull request and peer review process on GitHub. Contributions must align with the project's core principles (Simplicity, Accuracy, Minimalism, etc.) and adhere to established coding and documentation standards.

## 10. Final Locked Project Definition

The "Physical AI & Humanoid Robotics — Essentials" project is defined as an AI-native educational platform providing a 6-chapter Docusaurus textbook on Physical AI and Humanoid Robotics. It includes a free-tier RAG chatbot that exclusively answers questions from the textbook content. The platform targets beginner to intermediate students with basic programming knowledge. Optional features include full Urdu translation (manual), opt-in personalized learning (progress, bookmarks, tailored RAG), light/dark theme, and difficulty tags. All technical components adhere to strict free-tier, minimal compute, and security/privacy guidelines, deployed on GitHub Pages and a free-tier cloud backend. The capstone is a theoretical pipeline overview, not an implementable project. Project sustainability relies on community contributions and a defined maintenance schedule.

This clarification document locks the final scope and prevents any future ambiguity unless officially amended.
