# **PandocAI** — Platform-Grounded Healthcare Assistant  
_RAG • GPT-4 class LLM • Tool Calling • Safety and Compliance_

[![LLM](https://img.shields.io/badge/LLM-GPT--4%20class-412991?logo=openai&logoColor=white)](#)
[![RAG](https://img.shields.io/badge/Retrieval-Hybrid%20RAG-8A2BE2)](#)
[![Security](https://img.shields.io/badge/Safety-Non--diagnostic%20%7C%20PII%20redaction-0ea5e9)](#)
[![Streaming](https://img.shields.io/badge/UX-Streaming%20SSE-10b981)](#)
[![License](https://img.shields.io/badge/License-MIT%20or%20Private-999999)](#)

> ⚕️ **Non-diagnostic assistant.** PandocAI guides patients on the platform and recommends suitable doctors. It **does not** diagnose, prescribe, or book on a user’s behalf.

---

## 🔥 What is PandocAI?

PandocAI is the **AI layer** for the Pandoc Health Management System. It turns policy docs, doctor profiles, and availability summaries into **grounded, safe answers** with **prefilled booking links**. Built for **production**: retrieval you can trust, output contracts you can validate, and guardrails that won’t let you drift into clinical advice.

---

## 📌 Table of Contents

1. [Capabilities](#-capabilities)  
2. [Architecture](#-architecture)  
3. [Data and Indexing](#-data-and-indexing)  
4. [Prompts and Tools](#-prompts-and-tools)  
5. [Safety and Guardrails](#-safety-and-guardrails)  
6. [Latency and Cost](#-latency-and-cost)  
7. [Evaluation and QA](#-evaluation-and-qa)  
8. [Observability](#-observability)  
9. [Configuration](#-configuration)  
10. [API Surface](#-api-surface)  
11. [Quick Start](#-quick-start)  
12. [Extensibility](#-extensibility)  
13. [Roadmap](#-roadmap)  
14. [License](#-license)  
15. [TLDR](#tldr)

---

## 🚀 Capabilities

- **Intent classification:** symptom triage vs policy vs account help  
- **Doctor finder:** symptom or specialty → recommended doctors (language, location aware)  
- **Slot peek:** read-only next available windows  
- **Policy answers:** refund windows, telehealth rules, clinic addresses (with citations)  
- **Handoff:** generate **prefilled** scheduler links; bot never books  
- **Streaming:** token streaming for low time-to-first-token  
- **Bilingual ready:** corpus tagging supports Urdu and English (if indexed)

---

## 🧭 Architecture

flowchart LR
  UA[User App] -->|SSE Chat| AI[AI Service]
  AI --> RET[Retriever]
  AI --> LLM[LLM Engine]
  RET --> VDB[Vector Store]
  AI --> API[Platform API]
  API --> DB[MongoDB]
