# 🚀 Baljeet Singh — 6 Portfolio Project Ideas
## Full Tech Stack + Free Resources Guide

**Stack Profile:** React.js · Next.js · Node.js · TypeScript · MongoDB · MySQL · RethinkDB  
**AI Stack:** Google GenAI · Chatflow API · TTS API · Anam.ai Avatars  

---

## 📌 Quick Overview

| # | Project | Difficulty | Build Time | Wow Factor |
|---|---|---|---|---|
| 1 | AI Interview Prep Platform | Medium | 3–4 weeks | ⭐⭐⭐ |
| 2 | Freelance Services Marketplace | High | 5–6 weeks | ⭐⭐⭐ |
| 3 | SaaS Chatbot Builder | High | 4–5 weeks | ⭐⭐⭐⭐ |
| 4 | Job Board + AI Resume Scoring | Medium | 3–4 weeks | ⭐⭐⭐ |
| 5 | Real-Time Collaborative Task Manager | Medium | 3–4 weeks | ⭐⭐⭐ |
| 6 | AI Digital Human Tutor / Interview Coach | High | 5–6 weeks | ⭐⭐⭐⭐⭐ |

---

---

## PROJECT 1 — AI Interview Prep Platform

### What You Build
Users practice mock interviews (HR + coding rounds), get real-time AI feedback, track progress over time, and unlock premium sessions via subscription.

### Core Features
- Role-based mock interviews: Frontend / Backend / System Design / HR
- AI evaluates answers and gives improvement tips
- Session history with score trends
- Free tier: 3 sessions/month | Premium: unlimited (Razorpay subscription)
- Email confirmation on signup and session summary

---

### Tech Stack

#### Frontend
| Tool | Why | Free? |
|---|---|---|
| Next.js 14 | SSR + App Router | ✅ Free |
| TypeScript | Type safety | ✅ Free |
| Tailwind CSS | Styling | ✅ Free |
| Redux Toolkit | Auth & session state | ✅ Free |
| React Hook Form | Form handling | ✅ Free |

#### Backend
| Tool | Why | Free? |
|---|---|---|
| Node.js + Express.js | REST API server | ✅ Free |
| JWT + bcrypt | Authentication | ✅ Free |
| MongoDB Atlas | User data, sessions, scores | ✅ Free tier — 512MB M0 cluster |
| Mongoose | MongoDB ODM | ✅ Free |

#### AI & Services
| Service | Use | Free Tier |
|---|---|---|
| **Google Gemini API** | Evaluate interview answers | ✅ Free — 15 req/min, 1M tokens/day |
| **Razorpay** | Subscription payments | ✅ Free — test mode unlimited, 2% fee on live |
| **Resend.com** | Transactional emails | ✅ Free — 3,000 emails/month |

#### Deployment
| Platform | Use | Free? |
|---|---|---|
| Vercel | Next.js frontend | ✅ Free hobby tier |
| Render.com | Node.js backend | ✅ Free (sleeps after 15 min idle) |
| MongoDB Atlas | Database | ✅ Free M0 cluster |

---

### How to Get Everything Free

```
1. Google Gemini API
   → https://aistudio.google.com/app/apikey
   → Sign in with Google → "Create API Key" → Free tier active immediately

2. MongoDB Atlas
   → https://www.mongodb.com/cloud/atlas/register
   → Create free M0 cluster → Get connection string

3. Razorpay Test Mode
   → https://dashboard.razorpay.com/signup
   → Email signup → Dashboard → Settings → Test Mode keys (no KYC needed for test)

4. Resend Email
   → https://resend.com/signup
   → Verify domain or use resend.dev test domain → Free 3K emails/month

5. Vercel Deploy
   → https://vercel.com/signup → Connect GitHub → Auto-deploy on push

6. Render Backend
   → https://render.com → New Web Service → Connect GitHub repo → Free tier
```

---

---

## PROJECT 2 — Freelance Services Marketplace

### What You Build
A two-sided marketplace: Freelancers list services (Gigs), Clients browse and hire. Escrow-style payment flow — money held until work delivered.

### Core Features
- Multi-role RBAC: Admin / Freelancer / Client
- Gig creation with pricing tiers (Basic / Standard / Premium)
- Real-time chat between client and freelancer (WebSockets)
- Escrow payment: Razorpay holds → releases on delivery confirmation
- Review and rating system after order completion
- Order management dashboard for both sides

---

### Tech Stack

#### Frontend
| Tool | Why | Free? |
|---|---|---|
| Next.js 14 | SSR for SEO on gig pages | ✅ Free |
| TypeScript | Type safety | ✅ Free |
| Tailwind CSS + shadcn/ui | UI components | ✅ Free |
| Redux Toolkit | Cart + auth state | ✅ Free |
| Socket.io Client | Real-time chat | ✅ Free |

#### Backend
| Tool | Why | Free? |
|---|---|---|
| Node.js + Express.js | REST API + WebSocket server | ✅ Free |
| Socket.io | Real-time chat server | ✅ Free |
| MySQL (via Supabase) | Relational data: orders, payments | ✅ Free — 500MB |
| MongoDB Atlas | Chats, notifications | ✅ Free — 512MB |
| JWT + bcrypt | Auth | ✅ Free |
| Multer + Cloudinary | File/image uploads | ✅ Free tier |

#### Services
| Service | Use | Free Tier |
|---|---|---|
| **Razorpay** | Escrow-style payments | ✅ Test mode free |
| **Cloudinary** | Gig images, portfolio files | ✅ Free — 25GB storage |
| **Resend** | Order notifications | ✅ Free — 3,000/month |

#### Deployment
| Platform | Use | Free? |
|---|---|---|
| Vercel | Frontend | ✅ Free |
| Render.com | Backend + Socket server | ✅ Free |
| Supabase | MySQL/PostgreSQL database | ✅ Free 500MB |
| MongoDB Atlas | Chat database | ✅ Free M0 |

---

### How to Get Everything Free

```
1. Supabase (MySQL/PostgreSQL)
   → https://supabase.com/dashboard/sign-up
   → New project → Free tier (500MB, 2 projects)
   → Use Supabase's connection string in Prisma or direct pg client

2. Cloudinary (Image uploads)
   → https://cloudinary.com/users/register_free
   → Email signup → Dashboard → API Key + Secret
   → Free: 25GB storage + 25GB bandwidth/month

3. Socket.io
   → npm install socket.io socket.io-client
   → No account needed — open source library

4. shadcn/ui components
   → https://ui.shadcn.com/
   → npx shadcn-ui@latest init → Free component library
```

---

---

## PROJECT 3 — SaaS Chatbot Builder (Multi-Tenant)

### What You Build
Businesses sign up, configure their own AI chatbot, and embed it on their website with a `<script>` tag — like Intercom or Tidio, but you built it.

### Core Features
- Multi-tenant: each company has isolated chatbot configuration
- Drag-and-drop bot setup: system prompt, tone, knowledge base (FAQ upload)
- Embeddable `<script>` widget for any website
- Live chat widget with streaming AI responses
- Usage dashboard: messages handled, peak hours, resolution rate
- Subscription tiers by message volume (Razorpay)

---

### Tech Stack

#### Frontend (Dashboard)
| Tool | Why | Free? |
|---|---|---|
| Next.js 14 | App Router + SSR | ✅ Free |
| TypeScript | Type safety | ✅ Free |
| Tailwind CSS | Styling | ✅ Free |
| Recharts | Usage analytics charts | ✅ Free |
| React Hook Form | Bot configuration forms | ✅ Free |

#### Embeddable Widget (Separate mini-app)
| Tool | Why | Free? |
|---|---|---|
| Vanilla JS / React (bundled) | Lightweight embed script | ✅ Free |
| Socket.io Client | Live chat streaming | ✅ Free |

#### Backend
| Tool | Why | Free? |
|---|---|---|
| Node.js + Express.js | API + multi-tenant routing | ✅ Free |
| MongoDB Atlas | Tenant config, chat history, analytics | ✅ Free 512MB |
| Socket.io | Streaming AI responses to widget | ✅ Free |
| JWT + API Keys | Tenant auth + widget auth | ✅ Free |

#### AI
| Service | Use | Free Tier |
|---|---|---|
| **Google Gemini API** | Chatbot brain — answer user questions | ✅ Free — 1M tokens/day |
| **Flowise (self-hosted)** | Visual Chatflow pipeline builder | ✅ 100% free — open source |

#### Deployment
| Platform | Use | Free? |
|---|---|---|
| Vercel | Dashboard frontend | ✅ Free |
| Render.com | Backend + Socket server | ✅ Free |
| MongoDB Atlas | Database | ✅ Free |
| Railway.app | Flowise self-hosted | ✅ $5/month free credit |

---

### How to Get Everything Free

```
1. Flowise (Open-Source Chatflow)
   → https://github.com/FlowiseAI/Flowise
   → npx flowise start
   → Runs locally on port 3000 — visual LLM flow builder
   → Deploy free on Railway: https://railway.app

2. Google Gemini API (AI brain)
   → https://aistudio.google.com/app/apikey
   → Free 15 req/min + 1M tokens/day

3. Railway.app (host Flowise free)
   → https://railway.app/new
   → Deploy from GitHub → $5 free credit/month (runs Flowise easily)

4. Embeddable Widget Build
   → Use Vite to bundle a lightweight React widget
   → npx create-vite@latest widget --template react-ts
   → Build as IIFE: vite build --mode widget
   → Host the bundle on Vercel (free CDN)
```

---

---

## PROJECT 4 — Job Board + AI Resume Scoring

### What You Build
Companies post jobs with descriptions. Candidates upload resumes. AI scores how well each resume matches the job description (0–100%) and ranks candidates.

### Core Features
- SEO-optimized job listing pages via Next.js SSR (ranks on Google)
- Resume upload → AI extracts text → scores match %
- Job alerts: email when a matching job is posted
- Company dashboard: applicants ranked by AI match score
- Job post credits system: pay-per-post or subscription (Razorpay)
- Candidate profile with skills, experience, applied jobs

---

### Tech Stack

#### Frontend
| Tool | Why | Free? |
|---|---|---|
| Next.js 14 | SSR for SEO-friendly job pages | ✅ Free |
| TypeScript | Type safety | ✅ Free |
| Tailwind CSS | Styling | ✅ Free |
| React Query | Server state management | ✅ Free |

#### Backend
| Tool | Why | Free? |
|---|---|---|
| Node.js + Express.js | REST API | ✅ Free |
| MySQL via Supabase | Jobs, companies, applications | ✅ Free 500MB |
| MongoDB Atlas | Resume data, AI scores cache | ✅ Free 512MB |
| Multer + Cloudinary | Resume PDF upload | ✅ Free |
| JWT | Auth | ✅ Free |

#### AI & Services
| Service | Use | Free Tier |
|---|---|---|
| **Google Gemini API** | Resume vs JD match scoring | ✅ Free — 1M tokens/day |
| **pdf-parse (npm)** | Extract text from uploaded PDFs | ✅ Free — open source |
| **Razorpay** | Job post credits | ✅ Test mode free |
| **Resend** | Job alert emails | ✅ Free 3,000/month |

#### Deployment
| Platform | Free? |
|---|---|
| Vercel | ✅ Free |
| Render.com | ✅ Free |
| Supabase | ✅ Free |
| MongoDB Atlas | ✅ Free |

---

### How to Get Everything Free

```
1. pdf-parse (Resume text extraction)
   → npm install pdf-parse
   → No API key needed — runs on your server
   → Extracts all text from PDF resume files

2. Gemini AI Scoring Prompt (example)
   → Send: Job Description + Resume Text
   → Ask: "Score this resume 0-100 for this job. Return JSON: {score, matched_skills[], missing_skills[], summary}"
   → Free 1M tokens/day covers thousands of comparisons

3. Supabase (MySQL/PostgreSQL)
   → https://supabase.com → Free 500MB
   → Perfect for relational: jobs, companies, applications tables

4. Vercel + Next.js SEO
   → Each job page: /jobs/[slug] → getServerSideProps fetches job data
   → Vercel serves SSR pages on free CDN → Google indexes them
```

---

---

## PROJECT 5 — Real-Time Collaborative Task Manager

### What You Build
Team workspace for managing projects — Kanban boards, task cards, real-time sync. Changes appear instantly for all team members (like Trello but with live collaboration).

### Core Features
- Multiple workspaces and boards per workspace
- Kanban columns: To Do / In Progress / Review / Done
- Drag-and-drop cards with live sync to all online users
- RBAC: Owner / Admin / Member / Viewer per workspace
- Task comments, file attachments, due dates, priority labels
- Activity feed — who did what and when
- **RethinkDB changefeeds + WebSockets** = zero-latency sync

---

### Tech Stack

#### Frontend
| Tool | Why | Free? |
|---|---|---|
| React.js + Vite | Fast SPA build | ✅ Free |
| TypeScript | Type safety | ✅ Free |
| Tailwind CSS | Styling | ✅ Free |
| dnd-kit | Drag-and-drop Kanban | ✅ Free |
| Socket.io Client | Live board updates | ✅ Free |
| Zustand | Lightweight state management | ✅ Free |

#### Backend
| Tool | Why | Free? |
|---|---|---|
| Node.js + Express.js | REST API | ✅ Free |
| **RethinkDB** | Real-time changefeeds → push DB changes live | ✅ Free — open source |
| Socket.io | Broadcast RethinkDB changes to clients | ✅ Free |
| MongoDB Atlas | User accounts, workspace metadata | ✅ Free |
| JWT | Auth | ✅ Free |
| Cloudinary | File attachments on tasks | ✅ Free |

#### Deployment
| Platform | Use | Free? |
|---|---|---|
| Netlify or Vercel | React frontend | ✅ Free |
| Render.com | Node.js + Socket server | ✅ Free |
| **RethinkDB** | Self-host on Render or Railway | ✅ Free tier |
| MongoDB Atlas | User/workspace DB | ✅ Free |

---

### How to Get Everything Free

```
1. RethinkDB (The key differentiator)
   → https://rethinkdb.com/docs/install/
   → Windows: Download installer from rethinkdb.com/docs/install/windows/
   → Local: rethinkdb (starts on http://localhost:8080 admin UI)
   → npm install rethinkdb  ← Node.js driver
   
   → How changefeeds work:
     r.table('tasks').changes().run(conn, (err, cursor) => {
       cursor.each((err, change) => {
         io.emit('task-update', change.new_val)  // push to all clients
       })
     })

2. dnd-kit (Drag and drop)
   → npm install @dnd-kit/core @dnd-kit/sortable
   → Free, modern, works perfectly with React

3. Zustand (State management — simpler than Redux)
   → npm install zustand
   → Free open source — lighter than Redux for this use case

4. Host RethinkDB on Railway free
   → Railway doesn't have official RethinkDB template
   → Use Docker image: rethinkdb:latest on Railway
   → $5/month free credit — easily covers it
```

---

---

## PROJECT 6 — AI Digital Human Tutor / Interview Coach ⭐ MOST UNIQUE

### What You Build
An AI avatar that *speaks, listens, and responds* — conducts real mock interviews or teaches topics. Users see a realistic AI face, hear a natural voice, and get intelligent feedback.

### Core Features
- Lifelike Anam.ai avatar on screen — lip-synced to voice
- TTS converts AI text responses → natural speech → Anam avatar speaks
- Multiple personas: Friendly Tutor / Strict Interviewer / HR Mode
- Role-based interview: Frontend / Backend / System Design
- AI evaluates answers in real-time and gives improvement tips
- Session recording + playback
- Subscription tiers: 3 free sessions/month → unlimited premium (Razorpay)
- Progress dashboard: scores over time, weak areas

---

### Tech Stack

#### Frontend
| Tool | Why | Free? |
|---|---|---|
| Next.js 14 | SSR + App Router | ✅ Free |
| TypeScript | Type safety | ✅ Free |
| Tailwind CSS | Styling | ✅ Free |
| **@anam-ai/js-sdk** | Render and control Anam avatar | ✅ Free dev tier |
| Redux Toolkit | Session + auth state | ✅ Free |
| Recharts | Progress/score charts | ✅ Free |

#### Backend
| Tool | Why | Free? |
|---|---|---|
| Node.js + Express.js | REST API | ✅ Free |
| MongoDB Atlas | Users, sessions, scores, history | ✅ Free 512MB |
| JWT + bcrypt | Authentication | ✅ Free |
| Socket.io | Stream AI responses in real-time | ✅ Free |

#### AI Pipeline (The Core)
| Service | Role in Pipeline | Free Tier |
|---|---|---|
| **Google Gemini API** | Brain — generates interview questions and evaluates answers | ✅ Free — 1M tokens/day |
| **TTS API (Web Speech API)** | Converts AI text → speech audio | ✅ 100% Free — browser built-in |
| **TTS API (ElevenLabs)** | Higher quality voice (optional upgrade) | ✅ Free — 10,000 chars/month |
| **Anam.ai SDK** | Renders avatar + lip-sync to voice | ✅ Free developer tier |
| **Web Speech API (SpeechRecognition)** | User speaks → text transcription | ✅ 100% Free — browser built-in |

#### Deployment
| Platform | Use | Free? |
|---|---|---|
| Vercel | Next.js frontend | ✅ Free |
| Render.com | Node.js backend | ✅ Free |
| MongoDB Atlas | Database | ✅ Free |

---

### How to Get Everything Free

```
1. Anam.ai SDK (AI Avatar)
   → https://www.anam.ai/ → Sign up for developer account
   → Free developer tier: limited sessions/month for testing
   → npm install @anam-ai/js-sdk
   → Docs: https://docs.anam.ai/

   Basic usage:
   import { createClient } from '@anam-ai/js-sdk'
   const client = createClient('YOUR_API_KEY', { personaId: 'YOUR_PERSONA_ID' })
   await client.streamToVideoAndAudioElements(videoEl, audioEl)
   await client.talk('Hello! I am your AI interview coach today.')

2. Web Speech API — TTS (Free, built into browser)
   → No install, no API key needed
   → Works in Chrome, Edge, Safari
   
   const utterance = new SpeechSynthesisUtterance(text)
   utterance.voice = speechSynthesis.getVoices().find(v => v.name.includes('Google'))
   utterance.rate = 1.0
   utterance.pitch = 1.0
   speechSynthesis.speak(utterance)

3. Web Speech API — STT (Free, built into browser)
   → User speaks → browser transcribes to text → send to Gemini
   
   const recognition = new window.webkitSpeechRecognition()
   recognition.continuous = false
   recognition.lang = 'en-US'
   recognition.onresult = (event) => {
     const transcript = event.results[0][0].transcript
     sendToGemini(transcript)  // evaluate the answer
   }
   recognition.start()

4. ElevenLabs TTS (Optional — higher quality voice)
   → https://elevenlabs.io/sign-up
   → Free tier: 10,000 characters/month
   → API: POST https://api.elevenlabs.io/v1/text-to-speech/{voice_id}
   → Returns audio buffer → pipe to Anam avatar

5. Google Gemini API (Interview brain)
   → https://aistudio.google.com/app/apikey
   → Free 15 req/min + 1M tokens/day
   → System prompt example:
     "You are a strict but fair technical interviewer for a Senior Frontend Engineer role.
      Ask one question at a time. When the candidate answers, evaluate 0-100 and explain
      what was good and what was missing. Keep responses under 100 words."

6. Full AI Pipeline Flow:
   User speaks → Web Speech API (STT) → text
   Text → Gemini API → AI response text
   AI text → ElevenLabs or Web Speech API (TTS) → audio
   Audio → Anam.ai SDK → avatar lip-syncs and plays audio
```

---

### AI Pipeline Diagram

```
┌─────────────────────────────────────────────────────────┐
│                    USER'S BROWSER                        │
│                                                          │
│  User speaks         AI thinks          Avatar speaks    │
│  ──────────         ──────────          ─────────────    │
│  Microphone    →    Gemini API    →     Anam Avatar      │
│       ↓                  ↑                   ↑           │
│  Web Speech            Node.js          TTS API          │
│  API (STT)            Backend      (ElevenLabs/WebSpeech)│
│       ↓                  ↑                   ↑           │
│  transcript ──────────► AI evaluates ──────► audio       │
│                          answer                           │
└─────────────────────────────────────────────────────────┘
```

---

---

## 🛠️ Common Free Tools for ALL Projects

### Development
| Tool | Use | Get It |
|---|---|---|
| VS Code | Editor | https://code.visualstudio.com/ |
| Postman | API testing | https://www.postman.com/ (free) |
| Git + GitHub | Version control | https://github.com/ (free) |
| Node.js v20+ | Runtime | https://nodejs.org/ |
| npm / pnpm | Package manager | Included with Node.js |

### UI Components (Free)
| Library | Use | Link |
|---|---|---|
| shadcn/ui | Beautiful React components | https://ui.shadcn.com/ |
| Lucide React | Icons | https://lucide.dev/ |
| Framer Motion | Animations | https://www.framer.com/motion/ |
| React Hot Toast | Notifications | https://react-hot-toast.com/ |

### Free Deployment Stack (Recommended)
```
Frontend  → Vercel       (https://vercel.com)        ← best for Next.js
Backend   → Render.com   (https://render.com)        ← free Node.js hosting
Database  → MongoDB Atlas (https://www.mongodb.com)  ← free 512MB M0
Database  → Supabase     (https://supabase.com)      ← free 500MB PostgreSQL
Files     → Cloudinary   (https://cloudinary.com)    ← free 25GB images/files
Email     → Resend       (https://resend.com)        ← free 3,000 emails/month
```

---

## 📅 Recommended Build Order

```
Start with #4 (Job Board)   → Medium complexity, strong ATS keyword value
Then #1 (Interview Prep)    → Adds Gemini AI experience
Then #3 (SaaS Chatbot)      → Multi-tenant, most complex backend
Then #5 (Task Manager)      → Showcases RethinkDB (unique skill)
Then #2 (Marketplace)       → Escrow payments, hardest flow
Then #6 (AI Avatar Tutor)   → Your magnum opus — build this last when confident
```

---

## 🔑 Accounts to Create Now (All Free)

1. ☐ **Google AI Studio** → https://aistudio.google.com → Get Gemini API key
2. ☐ **MongoDB Atlas** → https://mongodb.com/atlas → Create free M0 cluster
3. ☐ **Supabase** → https://supabase.com → Create free project (PostgreSQL)
4. ☐ **Cloudinary** → https://cloudinary.com → Get API key for file uploads
5. ☐ **Razorpay** → https://razorpay.com → Test mode keys (no KYC needed)
6. ☐ **Resend** → https://resend.com → Email API key
7. ☐ **Vercel** → https://vercel.com → Connect GitHub
8. ☐ **Render.com** → https://render.com → Backend hosting
9. ☐ **Railway.app** → https://railway.app → $5 free credit (for RethinkDB/Flowise)
10. ☐ **Anam.ai** → https://anam.ai → Developer account for avatar SDK
11. ☐ **ElevenLabs** → https://elevenlabs.io → Free TTS (10K chars/month)

---

*Last updated: November 2026*
*Stack: React.js · Next.js · Node.js · TypeScript · MongoDB · MySQL · RethinkDB · Google GenAI · TTS API · Anam.ai*
