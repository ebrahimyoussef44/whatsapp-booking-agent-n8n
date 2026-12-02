# WhatsApp Booking Agent — n8n 🤖💬

A self-hosted **n8n** workflow that automates customer conversations on WhatsApp: it answers customers, takes bookings, checks and updates inventory in **Google Sheets**, and gives the shop admin/cashier a separate AI chat branch to update stock. Built and running on my own Docker setup.

## What it does
- **Customer branch — Booking AI Agent**
  - Receives WhatsApp messages through a webhook
  - An AI agent (LLM via OpenRouter) with conversation memory understands the customer's request
  - Reads live inventory/prices from Google Sheets before answering
  - Creates bookings and updates the sheet automatically
- **Admin / cashier branch**
  - A router node detects admin/cashier messages
  - An LLM chain lets the admin update inventory in Google Sheets by chatting
- **Replies** are sent back to WhatsApp through an HTTP node to a local gateway (host.docker.internal)

## Architecture
WhatsApp Webhook → Normalize → Is Cashier/Admin? → Customer: Booking AI Agent (LLM + Simple Memory) / Admin: Basic LLM Chain → Google Sheets (Inventory / Bookings) → HTTP Send (WhatsApp reply)

## Tech stack
- **n8n** (self-hosted, Docker)
- **OpenRouter** (LLM access)
- **Google Sheets** as the inventory/booking database
- **WhatsApp** webhook + HTTP gateway

## Status & roadmap
Working prototype in daily use. Planned improvements:
- Per-customer memory keyed by phone number
- Admin confirmation step before inventory changes are saved
- Duplicate-message protection

## Why I built it
A learning-by-doing project to move from operations work into AI automation: real customers, real data, real edge cases — not a tutorial copy.

---
*Built by Ibrahim Youssef — MIS & Operations Specialist, beginner AI automation builder.*
