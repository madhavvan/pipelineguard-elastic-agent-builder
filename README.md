# PipelineGuard — AI Data Pipeline Triage Agent

**Elasticsearch Agent Builder Hackathon 2026 Entry**  
**By Venu Madhav** (@madhavvan)  
**Submitted:** February 26, 2026

## 🎥 Demo Video
**3-minute full walkthrough** (highly recommended — watch in full screen):

[![PipelineGuard Demo](https://cdn.loom.com/sessions/thumbnails/d20ec2f46ff5479e8d5fa9e1e2cc1765-00001.gif)](https://www.loom.com/share/d20ec2f46ff5479e8d5fa9e1e2cc1765)

**Direct link**: https://www.loom.com/share/d20ec2f46ff5479e8d5fa9e1e2cc1765 


## 🚀 The Problem
When cloud data pipelines fail, engineers lose **hours** every week:
- Digging through messy logs
- Manually searching internal runbooks
- Writing Jira tickets

This creates delays, errors, and burnout.

## ✅ The Solution
**PipelineGuard** — a fully tool-driven agent built 100% inside Elasticsearch Agent Builder that:

1. Automatically detects HIGH-severity errors using **ES|QL** on real-time logs (time-series aware)
2. Retrieves the exact fix using **vector search (semantic_text)** on engineering runbooks (RAG)
3. Delivers a professional triage report with root cause, step-by-step fix, time saved, and execution order

**Result**: Turns hours of manual work into **seconds**.

### Live Example Output (real agent response)
```markdown
# 🚨 Pipeline Triage Report — 2026-02-26
**Service affected:** pg-sync
**HIGH severity errors found:** 2

## Issue 1: ERR-DB-001 — ConnectionTimeout
**Root Cause**: Postgres database exhausted connections  
**Recommended Fix**: Restart pgBouncer + increase max_connections in Terraform  
**Time Saved**: 45 minutes
...
