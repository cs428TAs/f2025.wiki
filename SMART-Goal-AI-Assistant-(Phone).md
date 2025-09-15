# SMART Goal AI assistant

An AI assistant that helps you track progress on goals by calling your phone and following up on concrete steps you set.

## Overview

Accomplishing goals is sometimes tricky. Life gets in the way, you forget to do things, general lack of motivation becomes discouraging. An AI assistant that regularly calls you and follows up on your progress, helps you break down large goals into attainable chunks, and offers encouragement will help you be accountable and accomplish your goals faster.

## Call flow example (MVP)
1. “Hey Alex, quick 3-minute check-in. Yesterday you planned 25 minutes of writing. How did it go—0%, 50%, or 100%?”
2. If partial: “Nice—progress beats perfection. One blocker you noticed?”
3. “Great. For tomorrow, pick one concrete next step and a time window.”
4. “Locking that in: 500 words between 7–7:30am. I’ll call at 7:35 to confirm. Deal?”
5. “I’ll text you a summary. Want a pep quote or skip?” → “Saved. Talk then!”

## Possible tech stack
 - Backend: Node/TypeScript or Python (FastAPI), job queue (BullMQ/RQ), Postgres for state, Redis for scheduling locks.
 - Telephony: Twilio Voice (Programmable Voice + webhooks), TwiML/Media Streams if you want live STT.
 - Speech: Cloud STT (streaming) + TTS.
 - AI: Hosted LLM with function calling; RAG over the user’s history for personalized check-ins.
 - Frontend: React + Tailwind; simple dashboard + weekly report email.