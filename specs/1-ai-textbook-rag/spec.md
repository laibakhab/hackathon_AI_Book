# Feature Specification: AI-Native Textbook Generation with Integrated RAG Chatbot

**Feature Branch**: `1-ai-textbook-rag`
**Created**: 2025-12-04
**Status**: Draft
**Input**: User description for AI-Native Textbook Generation with Integrated RAG Chatbot

## 1. System Overview

This specification details the "Physical AI & Humanoid Robotics — Essentials" project, an AI-native, lightweight, free-tier friendly learning platform. The core objective is to deliver a complete, clear, unambiguous, and production-ready technical and functional specification for an AI-native textbook with a fully integrated Retrieval-Augmented Generation (RAG) chatbot. The platform will be optimized for free-tier infrastructure and deployed via GitHub Pages with a minimal backend.

**Primary Goals**:
- Deliver a clean learning experience.
- Ensure RAG answers are strictly accurate and derived solely from textbook content.
- Achieve zero-cost deployment.
- Maintain fast performance across the platform.
- Utilize a simple and maintainable architecture.
- Minimize compute usage to adhere to free-tier constraints.

## 2. Frontend Architecture

The frontend will provide the interactive textbook interface and the user-facing chatbot.

- **Framework**: Docusaurus (Latest LTS)
- **UI Design**:
    - Clean and minimal aesthetic.
    - Distraction-free user interface.
    - Fully mobile responsive design.
- **Navigation**:
    - Auto-generated sidebar from markdown content for easy browsing.
    - Chapter-wise navigation to guide users through the curriculum.
- **Content Display**:
    - Support for code blocks with syntax highlighting.
- **Key Feature**:
    - "Select-text → Ask AI" functionality, allowing users to query the chatbot directly from selected textbook content.
- **Deployment Compatibility**:
    - Compatible with GitHub Pages for static site hosting.

## 3. Backend Architecture

The backend will power the RAG chatbot and handle any dynamic content for optional features.

- **Framework**: FastAPI for robust and efficient API development.
- **Vector Database**: Qdrant (Free-tier) for storing and querying text embeddings.
- **Relational Database**: Neon (PostgreSQL Free-tier) for storing metadata and user-specific data (e.g., progress, bookmarks).
- **Embeddings**:
    - Utilize lightweight embedding models.
    - Chosen model must be free-tier friendly and optimized for minimal computational cost.
- **Data Source**:
    - The *exclusive* data source for the RAG system is the textbook's markdown content.
    - No external web or internet data will be used to generate answers.
- **Query Flow**:
    - User initiates query from Frontend.
    - Frontend sends query to FastAPI Backend.
    - FastAPI queries Qdrant to retrieve relevant textbook context.
    - Context is passed to an LLM for answer generation.
    - LLM-generated answer is returned via FastAPI to the Frontend.
- **Hard Rule**: All RAG answers MUST be generated strictly and exclusively from the provided textbook content.

## 4. Data Flow Diagram (Text-Based)

```
[User (Web Browser)]
       ↓ HTTP Request (Textbook content, Chat queries, Optional user data)
[Frontend (Docusaurus - Static Site on GitHub Pages)]
       ↓ API Call (Chat queries, Selected text for AI, Optional user data)
[Backend (FastAPI - Deployed on Free-tier Cloud)]
       ↓ (1) User Query Embedding
       ↓ (2) Vector Search Query
[Vector Database (Qdrant - Free-tier)]
       ↑ (3) Relevant Text Chunks (Context)
[Backend (FastAPI)]
       ↓ (4) Context + User Query
[Large Language Model (LLM - Free-tier friendly model)]
       ↑ (5) Generated Answer (strictly from context)
[Backend (FastAPI)]
       ↑ (6) Optional User Data Storage/Retrieval
[Relational Database (Neon PostgreSQL - Free-tier)]
       ↓ HTTP Response (Textbook content, Chatbot answers, Optional user data)
[User (Web Browser)]
```

## 5. RAG Pipeline Specification

The RAG pipeline is central to the chatbot's functionality, ensuring accurate and context-aware responses.

1.  **Ingestion Phase**:
    *   **Content Parsing**: Textbook content, primarily in markdown format, will be automatically parsed and segmented into manageable chunks (e.g., paragraphs, sections).
    *   **Embedding Generation**: Each text chunk will be converted into a numerical vector embedding using a pre-selected lightweight, free-tier friendly embedding model.
    *   **Vector Storage**: These embeddings, along with their corresponding raw text chunks and rich metadata (chapter ID, section heading, original file path, line numbers), will be stored in Qdrant.
2.  **Retrieval Phase**:
    *   **Query Embedding**: Upon receiving a user query, the same embedding model used during ingestion will transform the query into a vector.
    *   **Vector Search**: The query vector will be used to perform a similarity search against the stored embeddings in Qdrant to identify the most semantically relevant textbook chunks.
    *   **Context Selection**: A configurable number of top-k (e.g., 3-5) most relevant text chunks will be retrieved and combined to form the context for the LLM.
3.  **Augmentation & Generation Phase**:
    *   **Prompt Construction**: The retrieved context and the user's original query will be combined into a structured prompt for the LLM.
    *   **LLM Instruction**: The prompt will explicitly instruct the LLM to:
        *   Generate an answer *only* based on the provided context.
        *   Refuse to answer if the required information is not explicitly present in the context.
        *   Maintain a neutral, informative tone.
    *   **Answer Generation**: The LLM will process the prompt and generate a concise, accurate answer.

## 6. Embedding Strategy

The embedding strategy is crucial for efficient and accurate RAG within free-tier constraints.

-   **Model Selection**: A small, performant, and free-tier compatible embedding model will be selected. Criteria include low inference cost, minimal memory footprint, and sufficient semantic understanding for the domain of Physical AI and Robotics. The specific model will be chosen and documented during implementation.
-   **Embedding Dimension**: The embedding dimension will be chosen to balance semantic capture with storage efficiency, prioritizing smaller dimensions that still offer good retrieval performance.
-   **Chunking Strategy**: Text chunking will be designed to capture meaningful units of information (e.g., paragraphs, sub-sections) to ensure context completeness for retrieval. Overlapping chunks may be considered to prevent context loss at chunk boundaries.
-   **Refreshing Embeddings**: An automated process will be developed to re-embed and update Qdrant whenever there are significant updates or additions to the textbook content.

## 7. Database Schema (Neon - PostgreSQL Free-tier)

The Neon PostgreSQL database will store structured data, primarily for platform management and optional personalized learning features.

**Table: `chapters`**
-   `chapter_id` (PK, INTEGER): Unique identifier for each chapter.
-   `title` (VARCHAR(255) NOT NULL): Title of the chapter.
-   `order_index` (INTEGER NOT NULL): Display order of the chapter in the textbook.
-   `slug` (VARCHAR(255) UNIQUE NOT NULL): URL-friendly identifier for the chapter.
-   `file_path` (VARCHAR(255) NOT NULL): Relative path to the chapter's markdown file.
-   `difficulty_tag` (VARCHAR(50)): Optional; stores difficulty level (e.g., 'Beginner', 'Intermediate').

**Table: `users`** (for Personalized Learning Mode)
-   `user_id` (PK, UUID): Unique identifier for each user.
-   `username` (VARCHAR(100) UNIQUE NOT NULL): User's chosen username.
-   `email` (VARCHAR(255) UNIQUE NOT NULL): User's email address (if collected, encrypted).
-   `created_at` (TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP): Timestamp of user registration.
-   `last_login_at` (TIMESTAMP WITH TIME ZONE): Timestamp of last login.
-   `consent_tracking` (BOOLEAN DEFAULT FALSE): User's consent for tracking reading progress/personalization.

**Table: `user_progress`** (for Personalized Learning Mode)
-   `progress_id` (PK, UUID): Unique identifier for progress entry.
-   `user_id` (FK to `users.user_id`, UUID NOT NULL): Associated user.
-   `chapter_id` (FK to `chapters.chapter_id`, INTEGER NOT NULL): Associated chapter.
-   `last_read_section_slug` (VARCHAR(255)): Slug of the last section read within the chapter.
-   `completed_at` (TIMESTAMP WITH TIME ZONE): Timestamp when chapter was marked complete (optional).
-   `updated_at` (TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP): Last update timestamp.

**Table: `bookmarks`** (for Personalized Learning Mode)
-   `bookmark_id` (PK, UUID): Unique identifier for a bookmark.
-   `user_id` (FK to `users.user_id`, UUID NOT NULL): Associated user.
-   `chapter_id` (FK to `chapters.chapter_id`, INTEGER NOT NULL): Chapter where bookmark is placed.
-   `content_identifier` (VARCHAR(255) NOT NULL): Identifier for the bookmarked content (e.g., section heading, unique paragraph ID).
-   `created_at` (TIMESTAMP WITH TIME ZONE DEFAULT CURRENT_TIMESTAMP): Timestamp of bookmark creation.

## 8. Vector Storage Strategy (Qdrant - Free-tier)

Qdrant will be used as the primary vector store for all textbook content embeddings.

-   **Collection Design**: A single, optimized Qdrant collection will be used. The collection will be configured with appropriate distance metrics (e.g., cosine similarity) and indexing (e.g., HNSW) suitable for free-tier performance.
-   **Payload Structure**: Each vector entry in Qdrant will have a payload containing essential metadata to facilitate filtered retrieval and context reconstruction:
    -   `text_content` (STRING): The original raw text chunk.
    -   `chapter_id` (INTEGER): Foreign key linking to the `chapters` table in Neon.
    -   `section_title` (STRING): Title of the section the chunk belongs to.
    -   `file_path` (STRING): Original markdown file path.
    -   `start_line` (INTEGER): Starting line number of the chunk in the original file.
    -   `end_line` (INTEGER): Ending line number of the chunk in the original file.
-   **Filtering & Searching**: Qdrant's filtering capabilities will be leveraged to enable context-aware searches (e.g., "search within Chapter 3") or to retrieve specific sections if needed.
-   **Free-tier Optimization**: To stay within Qdrant's free-tier limits, strategies will include:
    -   Efficient chunking to avoid redundant embeddings.
    -   Careful selection of embedding model dimension.
    -   Monitoring vector count and payload size.
    -   Exploring free-tier specific optimizations or data lifecycle management if necessary.

## 9. Security & Privacy Layer

The platform will implement robust security and privacy measures, adhering to ethical AI principles for education.

-   **Data Minimization**: Strict adherence to collecting only the minimum necessary user data. Personal data, especially for optional features, will be anonymized or pseudonymous where possible.
-   **No Private Chat Log Storage**: All direct chat interactions between users and the RAG chatbot will be transient and *not* persistently stored on any backend systems to protect user privacy.
-   **Consent-Based Tracking**: Any form of user activity tracking (e.g., reading progress, bookmarks for personalization) will be strictly opt-in, requiring explicit and informed user consent. Users will have clear mechanisms to review and revoke consent.
-   **Unsafe AI Output Prevention**:
    -   LLM prompts will include safety instructions to avoid generating harmful, biased, or inappropriate content.
    -   Post-processing filters and moderation layers may be considered (if free-tier feasible) to identify and mitigate potentially unsafe outputs before they reach the user.
    -   The RAG's strict adherence to textbook content minimizes hallucination risk.
-   **Compliance with AI Ethics**: Full compliance with established AI ethics guidelines, particularly those relevant to educational platforms, ensuring fairness, transparency, and accountability.
-   **Access Control & Authentication**:
    -   Publicly accessible textbook content will have no authentication requirements.
    -   Backend API endpoints for optional personalized features (e.g., saving progress) will require secure user authentication (e.g., token-based) and authorization to ensure data integrity and user-specific access.
    -   All communications between frontend and backend will use HTTPS/SSL.
-   **Data Protection**: Any collected user data (minimal, consent-based) will be protected with encryption at rest and in transit, and access will be restricted to authorized personnel/processes.

## 10. Deployment Strategy

A multi-component deployment strategy designed for free-tier and ease of maintenance.

-   **Frontend (Docusaurus)**:
    -   **Hosting**: GitHub Pages will serve the statically generated Docusaurus site. This offers zero-cost hosting, high availability, and global CDN distribution.
    -   **Build Process**: GitHub Actions will automate the Docusaurus build process (e.g., `npm run build`) upon pushes to the main branch or specific feature branches, deploying the `build` output to the `gh-pages` branch.
-   **Backend (FastAPI)**:
    -   **Hosting**: A free-tier cloud platform such as Render (Free Web Services), Vercel (for serverless functions if adaptable), or a similar provider will host the FastAPI application. Dockerization will be utilized to ensure consistent deployment environments.
    -   **CI/CD**: GitHub Actions will trigger automated deployment of the FastAPI application to the chosen cloud platform upon successful merges to the main branch.
-   **Database (Neon PostgreSQL)**:
    -   **Hosting**: Neon will provide a managed PostgreSQL database instance under its free-tier offering.
    -   **Connection**: The FastAPI backend will connect to Neon via secure connection strings (environment variables).
-   **Vector Database (Qdrant)**:
    -   **Hosting**: Qdrant Cloud's free-tier will host the vector database.
    -   **Connection**: The FastAPI backend will connect to Qdrant Cloud via its API key and URL (environment variables).
-   **Environment Variables**: All sensitive credentials (API keys, database URLs) will be managed via environment variables on the deployment platforms, never hardcoded.

## 11. Scaling Future Plan

While optimized for free-tier, the architecture considers future scalability should the project grow.

-   **Frontend Scaling**:
    -   Docusaurus, being a static site, scales almost infinitely with CDNs (GitHub Pages inherently uses one).
    -   Further performance enhancements can involve advanced asset optimization, image CDNs, and progressive web app (PWA) features.
-   **Backend Scaling**:
    -   **FastAPI**: If free-tier limits are exceeded, FastAPI can scale vertically (upgrade instance size on cloud provider) or horizontally (deploy multiple instances behind a load balancer). Transition to serverless functions (e.g., AWS Lambda, Google Cloud Functions) with API Gateway could offer automatic and granular scaling.
    -   **LLM**: The LLM integration is abstracted, allowing for easy swapping to more powerful or custom fine-tuned models (e.g., commercial APIs, self-hosted models) if usage demands and budget permit.
-   **Database Scaling (Neon)**: Neon offers seamless upgrades from free-tier to paid plans, allowing for increased storage, compute, and connection limits as needed without significant architectural changes.
-   **Vector Database Scaling (Qdrant)**: Qdrant Cloud provides scalable solutions beyond its free-tier, with options for increased vector storage, QPS (queries per second), and advanced features. The initial free-tier setup will be designed to be compatible with an upgrade path.
-   **Content Ingestion**: For larger textbooks or frequent updates, the content ingestion (parsing, embedding, indexing) process can be parallelized or moved to dedicated background workers.

## 12. Optional Features Integration Plan

The optional features will be integrated modularly to ensure core functionality remains lightweight.

-   **Urdu Translation of Chapters**:
    -   **Strategy**: Utilize Docusaurus's built-in Internationalization (i18n) features. Markdown files for chapters will have corresponding translated versions (e.g., `docs/chapter1.md` and `i18n/ur/docusaurus-plugin-content-docs/current/chapter1.md`).
    -   **Implementation**: Frontend language switcher to toggle between English and Urdu. Content contributors will be responsible for providing accurate translations.
    -   **Impact**: Primarily frontend, with static translated content.
-   **Personalized Learning Mode (Save Reading Progress, Bookmark Chapters, Personalized Chatbot Responses)**:
    -   **User Authentication**: Implement a simple, secure user authentication system (e.g., username/password with JWT) to identify users. This will be the only part of the backend requiring user accounts.
    -   **Backend Endpoints**: FastAPI will expose dedicated API endpoints:
        -   `/progress`: To save and retrieve a user's last read section for each chapter (`user_progress` table).
        -   `/bookmarks`: To add, retrieve, and remove user-specific bookmarks (`bookmarks` table).
    -   **Personalized Chatbot**: The RAG pipeline will be extended to optionally include a user's reading history or bookmarks as additional context for the LLM during answer generation, allowing for more tailored responses. This feature will be strictly opt-in.
    -   **Impact**: Requires backend API development, database integration, and frontend UI components for user management and personalized display.
-   **Light/Dark Theme Toggle**:
    -   **Strategy**: Leverage Docusaurus's native theme configuration and UI components.
    -   **Implementation**: A toggle switch in the frontend UI, typically in the header or settings.
    -   **Impact**: Purely frontend, controlled by user preference stored locally.
-   **Chapter-wise Difficulty Tags**:
    -   **Strategy**: Embed difficulty metadata within the markdown frontmatter of each chapter (e.g., `difficulty: 'Beginner'`).
    -   **Implementation**: Docusaurus can be extended with a plugin or custom React components to display these tags prominently on chapter pages or in the sidebar.
    -   **Impact**: Frontend only, content-driven.

## 13. Failure Handling & Recovery Strategy

Robust strategies to minimize downtime and data loss.

-   **Frontend Resilience**:
    -   As a static site on GitHub Pages, the frontend is highly resilient. Any content issues (e.g., broken links, typos) are resolved by pushing updates to the GitHub repository.
    -   Client-side error boundaries for React components will prevent entire page crashes.
-   **Backend API Error Handling**:
    -   FastAPI will implement comprehensive exception handling, returning meaningful HTTP status codes (e.g., 400 Bad Request, 404 Not Found, 500 Internal Server Error) and clear, concise error messages (without exposing sensitive internal details).
    -   Global exception handlers will catch unhandled errors.
-   **Dependency Failures**:
    -   **Qdrant/Neon Downtime**: If the vector database or relational database are temporarily unavailable, the FastAPI backend will attempt graceful degradation. For instance, basic textbook content might still be served (if cached), but chatbot functionality or personalized features would display an informative error message to the user rather than crashing the application.
    -   **LLM Service Unavailability**: Retry mechanisms with exponential backoff will be implemented for external LLM API calls. If repeated failures occur, the chatbot will inform the user of temporary unavailability.
-   **Data Recovery**:
    -   **Neon PostgreSQL**: As a managed service, Neon provides automated backups and point-in-time recovery, minimizing data loss for relational data.
    -   **Qdrant**: Qdrant Cloud offers snapshotting and replication features; free-tier capabilities for these will be utilized if available to protect vector data.
-   **Deployment Rollback**: CI/CD pipelines will support fast rollback to previous stable deployments in case of critical deployment failures.

## 14. Monitoring & Maintenance Plan

Ensuring the long-term health, performance, and security of the platform.

-   **Uptime Monitoring**:
    -   **Frontend**: External monitoring services (e.g., UptimeRobot, Checkly - free tiers) will track the availability of the GitHub Pages frontend.
    -   **Backend API**: Similar external services will monitor the health and responsiveness of the FastAPI backend endpoints.
-   **Backend Logging**:
    -   FastAPI will be configured to log essential information (request details, response times, errors, warnings) to standard output.
    -   The chosen free-tier cloud deployment platform will be responsible for collecting and retaining these logs.
-   **Metrics**:
    -   Basic application metrics (e.g., request count, error rates per endpoint, average response times for RAG queries) will be collected and exposed if the free-tier deployment platform provides such capabilities (e.g., basic dashboard).
    -   Specific metrics for Qdrant (vector count, search latency) and Neon (database connections, query times) will be monitored if available via their respective free-tier dashboards.
-   **Dependency Health Checks**: Automated health checks for Qdrant and Neon services from the FastAPI backend to quickly detect and respond to outages.
-   **Content Management & Updates**:
    -   A well-defined workflow for textbook content updates, including markdown editing, review, and a process to trigger re-embedding and Qdrant refresh.
-   **Security Audits & Vulnerability Management**:
    -   Regular (e.g., quarterly) manual or automated (if free-tier tools available) security scans of the codebase for common vulnerabilities (e.g., OWASP Top 10).
    -   Keeping all dependencies (FastAPI, Docusaurus, Python libraries) up-to-date to patch known security flaws.
-   **Maintenance Schedule**: Define a regular schedule for reviewing logs, addressing reported issues, updating project dependencies, and performing content quality checks.

## User Scenarios & Testing *(mandatory)*

### User Story 1 - Read Textbook Content (Priority: P1)

A student wants to access and read the "Physical AI & Humanoid Robotics — Essentials" textbook online to learn about specific topics.

**Why this priority**: This is the core functionality of the platform; without it, there is no textbook or learning experience.

**Independent Test**: Can be fully tested by navigating to any chapter and verifying content display and navigation, delivering fundamental educational value.

**Acceptance Scenarios**:
1.  **Given** a user navigates to the platform URL, **When** they select a chapter from the sidebar, **Then** the chapter content is displayed in a clean, distraction-free UI.
2.  **Given** a user is viewing a chapter, **When** they scroll through the content, **Then** code blocks are rendered with correct syntax highlighting and text is readable on various screen sizes (mobile responsive).
3.  **Given** a user is viewing a chapter, **When** they use the chapter-wise navigation, **Then** they can seamlessly move to the previous or next chapter.

---

### User Story 2 - Ask RAG Chatbot a Question (Priority: P1)

A student encounters a concept in the textbook they need further clarification on and wants to ask the integrated RAG chatbot for an explanation.

**Why this priority**: This is the core AI-native feature and a primary value proposition, providing interactive, context-specific assistance.

**Independent Test**: Can be fully tested by asking questions about various textbook topics and verifying the chatbot provides accurate answers strictly from the book, delivering interactive learning support.

**Acceptance Scenarios**:
1.  **Given** a user is on any textbook page, **When** they open the RAG chatbot interface and type a question related to the textbook content, **Then** the chatbot returns an accurate answer derived *only* from the textbook.
2.  **Given** a user is viewing a chapter, **When** they select a piece of text and use the "Ask AI" feature, **Then** the chatbot provides a relevant explanation or answer based on the selected text and textbook content.
3.  **Given** a user asks a question whose answer is *not* present in the textbook content, **When** the chatbot processes the query, **Then** the chatbot politely states that it cannot find the answer in the provided textbook content and refrains from hallucinating.

---

### User Story 3 - Utilize Optional Personalized Learning (Priority: P2)

A student wants to track their reading progress, bookmark important sections, and receive chatbot responses tailored to their learning history.

**Why this priority**: Enhances the core learning experience by providing personalized features, increasing engagement and retention, but is not critical for initial textbook access.

**Independent Test**: Can be fully tested by creating a user account, marking progress, setting bookmarks, and observing personalized chatbot interactions, delivering enhanced user engagement.

**Acceptance Scenarios**:
1.  **Given** a logged-in user reads a chapter, **When** they close the browser and reopen it later, **Then** their reading progress is saved and they can resume from where they left off.
2.  **Given** a logged-in user is viewing a section, **When** they bookmark that section, **Then** the bookmark is saved and accessible from their profile or a dedicated bookmarks section.
3.  **Given** a logged-in user with enabled personalization asks the chatbot a question, **When** their reading history or bookmarks are relevant to the query, **Then** the chatbot's response incorporates this personalized context to provide a more tailored answer.

---

### User Story 4 - Access Urdu Translation (Priority: P3)

An Urdu-speaking student wants to read the textbook content in Urdu.

**Why this priority**: Adds significant accessibility for a specific demographic, aligning with open learning principles, but is not required for the primary English-speaking audience.

**Independent Test**: Can be fully tested by switching the language to Urdu and verifying that chapter content and UI elements are translated, delivering language inclusivity.

**Acceptance Scenarios**:
1.  **Given** a user is on the platform, **When** they select Urdu from a language switcher, **Then** the textbook content for available chapters and key UI elements switch to Urdu translation.
2.  **Given** a user is viewing an Urdu translated chapter, **When** they navigate through the book, **Then** subsequent chapters also display in Urdu if available.

---

### Edge Cases

-   What happens when the RAG backend API is unreachable or returns an error?
-   How does the system handle extremely long user queries to the RAG chatbot?
-   What is the behavior if a user attempts to search for content not covered in the textbook via the RAG chatbot?
-   How does the system handle simultaneous updates to content that require re-embedding?
-   What are the failure modes for third-party free-tier services (Qdrant, Neon, LLM) and how do they impact user experience?
-   How is user data protected if an unauthorized attempt is made to access personalized learning features?

## Requirements *(mandatory)*

### Functional Requirements

-   **FR-001**: The platform MUST display textbook content organized into 6 chapters as specified.
-   **FR-002**: The frontend MUST dynamically generate a sidebar navigation from markdown files.
-   **FR-003**: The frontend MUST render code blocks with syntax highlighting.
-   **FR-004**: The frontend MUST provide a "Select-text → Ask AI" feature.
-   **FR-005**: The RAG chatbot MUST accept natural language queries.
-   **FR-006**: The RAG chatbot MUST retrieve relevant information *only* from the textbook content stored in Qdrant.
-   **FR-007**: The RAG chatbot MUST generate answers *strictly* based on the retrieved textbook content using a free-tier friendly LLM.
-   **FR-008**: The RAG chatbot MUST explicitly state if an answer cannot be found within the textbook content.
-   **FR-009**: The backend MUST use FastAPI for API services.
-   **FR-010**: The backend MUST integrate with Qdrant (free-tier) for vector storage.
-   **FR-011**: The backend MUST integrate with Neon (free-tier PostgreSQL) for relational data storage.
-   **FR-012**: The system MUST use lightweight, free-tier friendly embedding models for content ingestion and query embedding.
-   **FR-013**: The platform MUST support optional Urdu translation of chapters.
-   **FR-014**: The platform MUST support an optional personalized learning mode including reading progress, bookmarks, and personalized chatbot responses.
-   **FR-015**: The platform MUST include a light/dark theme toggle.
-   **FR-016**: The platform MUST support chapter-wise difficulty tags.
-   **FR-017**: The system MUST ensure no heavy GPU usage across all components.
-   **FR-018**: The system MUST NOT utilize any paid APIs or cloud services beyond free tiers.
-   **FR-019**: The frontend bundle MUST be lightweight for fast loading.
-   **FR-020**: The backend MUST minimize memory usage.
-   **FR-021**: The system MUST NOT store private chat logs.
-   **FR-022**: The system MUST NOT track user activity without explicit consent.
-   **FR-023**: The RAG chatbot MUST NOT produce unsafe or hallucinated AI outputs.
-   **FR-024**: The platform MUST comply with AI ethics for education.

### Key Entities *(include if feature involves data)*

-   **Chapter**: Represents a distinct section of the textbook content. Key attributes include title, order, file path, slug, and optional difficulty tag.
-   **User**: An individual interacting with the platform, primarily for personalized learning features. Key attributes include a unique ID, username, email (if collected), and consent for tracking.
-   **UserProgress**: Records a user's progress within a chapter, specifically the last section read. Links to a user and a chapter.
-   **Bookmark**: A user-defined marker for a specific piece of content within a chapter. Links to a user, a chapter, and an identifier for the content.
-   **TextChunk**: A segment of textbook content used for RAG. Attributes include raw text, embedding vector, and metadata like chapter ID, section title, and line numbers.

## Success Criteria *(mandatory)*

### Measurable Outcomes

-   **SC-001**: Docusaurus frontend builds successfully without errors.
-   **SC-002**: Auto-generated sidebar is fully functional and accurately reflects chapter structure.
-   **SC-003**: Textbook navigation (sidebar, previous/next buttons) allows seamless movement between all 6 chapters.
-   **SC-004**: RAG chatbot provides answers with 95% accuracy strictly based on textbook content, as verified by human review.
-   **SC-005**: RAG chatbot demonstrates zero instances of external hallucinated content in its responses.
-   **SC-006**: Frontend static site deploys smoothly to GitHub Pages within standard deployment times.
-   **SC-007**: FastAPI API maintains a stable uptime of 99.9% and average response times under 500ms for RAG queries under typical load.
-   **SC-008**: The entire platform operates entirely within the free-tier limits of all utilized cloud services (Qdrant, Neon, chosen LLM, deployment platform).
-   **SC-009**: The core textbook content loads fully on common desktop and mobile browsers within 3 seconds on a standard broadband connection.
-   **SC-010**: User satisfaction with the clarity and conciseness of chatbot answers is rated at 4.5/5 or higher in feedback surveys (if implemented).
