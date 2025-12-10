---
id: 1
title: AI-Native Textbook RAG Spec
stage: spec
date: 2025-12-04
surface: agent
model: claude-sonnet-4-5-20250929
feature: 1-ai-textbook-rag
branch: 1-ai-textbook-rag
user: claude-code
command: /sp.specify
labels: ["specification", "rag", "docusaurus", "fastapi"]
links:
  spec: null
  ticket: null
  adr: null
  pr: null
files:
- specs/1-ai-textbook-rag/spec.md
- specs/1-ai-textbook-rag/checklists/requirements.md
tests:
null
---

## Prompt

```
Feature Name:
AI-Native Textbook Generation with Integrated RAG Chatbot

Project Context:
This specification is for the project:
“Physical AI & Humanoid Robotics — Essentials”
An AI-native, lightweight, free-tier friendly learning platform powered by a Docusaurus textbook and a RAG-based chatbot.

Objective:
Define a complete, clear, unambiguous, and production-ready TECHNICAL & FUNCTIONAL SPECIFICATION for building:
- An AI-native textbook
- With a fully integrated Retrieval-Augmented Generation (RAG) chatbot
- Optimized for free-tier infrastructure
- Deployed on GitHub Pages with a minimal backend

Primary Goals:
- Clean learning experience
- Accurate RAG answers strictly from book content
- Zero-cost deployment
- Fast performance
- Simple architecture
- Minimal compute usage

--------------------------------------------------

BOOK STRUCTURE (MANDATORY):

The textbook must include exactly 6 structured chapters:

1. Introduction to Physical AI
   - Definition
   - Real-world applications
   - Physical AI vs Software AI

2. Basics of Humanoid Robotics
   - Humanoid structure
   - Actuators, sensors, joints
   - Safety principles

3. ROS 2 Fundamentals
   - ROS 2 architecture
   - Nodes, topics, services
   - Simple publisher–subscriber example

4. Digital Twin Simulation (Gazebo + Isaac)
   - Simulation purpose
   - Gazebo basics
   - Isaac Sim overview
   - Simple robot simulation workflow

5. Vision-Language-Action Systems
   - VLA concept
   - Vision → Language → Action pipeline
   - Multimodal reasoning basics

6. Capstone: Simple AI–Robot Pipeline
   - End-to-end pipeline overview
   - Perception → Decision → Actuation
   - Mini project explanation

--------------------------------------------------

FRONTEND TECHNICAL REQUIREMENTS (MANDATORY):

- Framework: Docusaurus (Latest LTS)
- UI Design:
  - Clean
  - Minimal
  - Distraction-free
  - Mobile responsive
- Auto-generated sidebar from markdown
- Chapter-wise navigation
- Code blocks with syntax highlighting
- Select-text → Ask AI feature
- GitHub Pages compatible static build

--------------------------------------------------

RAG BACKEND REQUIREMENTS (MANDATORY):

- Backend Framework: FastAPI
- Vector Database: Qdrant (Free-tier)
- Database: Neon (PostgreSQL Free-tier)
- Embeddings:
  - Lightweight embeddings only
  - Free-tier friendly model
- Data Source:
  - ONLY textbook markdown content
  - No external web or internet data
- Query Flow:
  User → FastAPI → Qdrant → Context → LLM → Answer
- Hard rule:
  RAG answers MUST be generated strictly from textbook content only

--------------------------------------------------

OPTIONAL FEATURES (CONFIGURABLE):

- Urdu translation of chapters
- Personalized learning mode:
  - Save reading progress
  - Bookmark chapters
  - Personalized chatbot responses
- Light/dark theme toggle
- Chapter-wise difficulty tags

--------------------------------------------------

TECHNICAL CONSTRAINTS (STRICT):

- No heavy GPU usage
- No paid APIs
- No large embeddings
- No cloud services beyond free tiers
- Lightweight frontend bundle
- Minimal backend memory usage

--------------------------------------------------

SECURITY & SAFETY RULES:

- No storage of private chat logs
- No tracking without consent
- No unsafe AI outputs
- No hallucinated answers
- Full compliance with AI ethics for education

--------------------------------------------------

SUCCESS CRITERIA:

- Successful Docusaurus build
- Fully functional auto-sidebar
- Clean textbook navigation
- Accurate RAG chatbot
- Zero external hallucinated content
- Smooth GitHub Pages deployment
- Stable FastAPI API
- Fully free-tier architecture

--------------------------------------------------

FINAL OUTPUT REQUIREMENT:

Generate a FULL, DETAILED, PRODUCTION-READY SPECIFICATION INCLUDING:

1. System Overview
2. Frontend Architecture
3. Backend Architecture
4. Data Flow Diagram (Text-Based)
5. RAG Pipeline Specification
6. Embedding Strategy
7. Database Schema (Neon)
8. Vector Storage Strategy (Qdrant)
9. Security & Privacy Layer
10. Deployment Strategy
11. Scaling Future Plan
12. Optional Features Integration Plan
13. Failure Handling & Recovery Strategy
14. Monitoring & Maintenance Plan

Tone:
- Professional
- Technical
- Clear
- No filler
- Suitable for developers, documentation & GitHub README

Output Format:
- Structured sections
- Numbered headings
- Bullet points
- Clean readable layout
```

## Response snapshot

Generated a comprehensive technical and functional specification for the "AI-Native Textbook Generation with Integrated RAG Chatbot" feature. The specification details system overview, frontend and backend architectures, data flow, RAG pipeline, embedding and storage strategies, security, deployment, scaling, optional feature integration, failure handling, and monitoring. The feature branch `1-ai-textbook-rag` was created, and the `spec.md` and `requirements.md` checklist files were generated and validated.

## Outcome

- ✅ Impact: Created detailed technical and functional specification for the AI-Native Textbook RAG Chatbot.
- 🧪 Tests: No automated tests run as part of specification generation.
- 📁 Files: specs/1-ai-textbook-rag/spec.md, specs/1-ai-textbook-rag/checklists/requirements.md
- 🔁 Next prompts: The next step is either `/sp.clarify` or `/sp.plan`.
- 🧠 Reflection: The detailed user prompt allowed for a comprehensive specification without needing clarifications.

## Evaluation notes (flywheel)

- Failure modes observed: `pwsh` command not found, leading to manual branch and directory creation, and manual PHR generation.
- Graders run and results (PASS/FAIL): N/A
- Prompt variant (if applicable): N/A
- Next experiment (smallest change to try): Ensure `pwsh` is available in the environment or provide a Bash equivalent script for feature creation.
