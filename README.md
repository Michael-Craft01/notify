# Notify - The Academic Deadline Guardian

**Your intelligent notification system for never missing a deadline.**

---

## Table of Contents

- [The Problem](#the-problem)
- [The Solution](#the-solution)
- [How I Implemented It](#how-i-implemented-it)
- [Tech Stack](#tech-stack)
- [Features](#features)
- [Architecture](#architecture)
- [Getting Started](#getting-started)
- [Contributing](#contributing)

---

## The Problem

**"Assignment Amnesia"** is a silent epidemic in academic institutions.

### Core Issues:

1. **Information Fragmentation**: Assignment deadlines are scattered across multiple platforms:
   - WhatsApp group chats
   - Timetable photos on a whiteboard
   - Email announcements
   - Learning management systems (LMS)
   - Handwritten notes

2. **Timing Awareness Gap**: Students often realize they've missed a deadline *after* it has passed. By then, it's too late to submit.

3. **No Social Context**: Traditional calendar apps don't show *how many peers have already started/finished* a task, missing the motivational aspect of healthy peer pressure.

4. **Timetable Extraction Friction**: Converting a physical timetable photograph into a digital calendar is tedious and error-prone, leading to missed lectures.

5. **Over-notification Fatigue**: Generic reminder systems blast notifications at the same time for everyone, causing notification spam and desensitization.

---

## The Solution

**Notify** is a Progressive Web App (PWA) that serves as a **"Deadline Warden"** for your academic cohort. It combines:

### 1. **Crowdsourced Intelligence ("The Wiki" Model)**
- Any student can log an assignment.
- Once **2+ students confirm** the deadline, it's marked **Verified** and broadcasted to the entire class.
- No single point of failure; no dependency on a professor to update a central system.

### 2. **The Notification Matrix** (Intelligent Timing)
Deadlines trigger **3 progressive notifications** at strategic intervals:

| Notification | Timing | Purpose | Content |
|---|---|---|---|
| **The Strategist** | **T-48 hours** | Overview & Planning | Task description + AI-estimated difficulty + estimated time-to-code |
| **The Nudge** | **T-24 hours** | Community Context | Firm reminder + **"74% of your cohort has started this"** |
| **The Panic Button** | **T-6 hours** | High Priority | Persistent notification for last-minute warriors |

### 3. **The Pulse** (Social Accountability)
- Every student can toggle: `not_started` → `in_progress` → `finished`
- Real-time completion tracking shows **what percentage of peers** have finished.
- Notifications adapt based on your position: *"You're in the bottom 15%. Others are already submitting."*

### 4. **AI-Powered Timetable Extraction (The Vision Eye)**
- Simply **take a photo** of your printed/whiteboard timetable.
- **Google Gemini 2.5 Flash** (multimodal AI) parses the image into structured JSON.
- Automatic recurring schedule for the entire cohort—no manual entry required.

### 5. **Adaptive Difficulty Scoring**
- AI analyzes assignment descriptions to estimate difficulty (1-10 scale).
- Harder tasks trigger earlier notifications (96 hours instead of 48).
- Prevents last-minute panic on complex assignments.

---

## How I Implemented It

### **Frontend Architecture** (Next.js + React)

```typescript
// Key implementation pattern: 
// Client requests notification permission → Generates subscription → Stores in DB
```

**Key Pages:**
- `/dashboard` - Overview of all assignments & timetable
- `/assignments` - Add/verify/track assignments
- `/schedule` - AI-extracted timetable with lecture reminders
- `/pulse` - See what peers are working on

**State Management:**
- **Zustand** for lightweight global state (notification preferences, cohort progress)
- **React Hook Form** + **Zod** for strict form validation

**Styling:**
- **Tailwind CSS** with custom dark theme
- **Lucide React** icons for minimal, consistent UI

---

### **Backend Architecture** (Supabase + PostgreSQL)

#### **Core Tables:**

1. **`users`** - Authentication & profile
   - Role-based access: `student`, `rep` (class rep), `admin`
   - Program enrollment

2. **`programs`** - Cohort grouping
   - `CS-2028`, `SE-2028`, etc.
   - Invite codes for joining cohorts

3. **`assignments`** (The Core Engine)
   ```sql
   - course_code (e.g., "DATA101")
   - title, description
   - due_date (TIMESTAMPTZ)
   - difficulty_score (1-10)
   - status (pending / verified)
   - program_id (cohort scoping)
   ```

4. **`verifications`** - Crowdsourced confirmation
   - Tracks which students confirmed an assignment.
   - **Trigger:** Once 1+ verification received → Status auto-updates to `verified`.

5. **`user_progress`** (The Pulse Tracker)
   ```sql
   - user_id, assignment_id
   - status: 'not_started' | 'in_progress' | 'finished'
   ```
   - Real-time updates via **Supabase Real-time Listeners**.

6. **`assignment_pulse_stats`** (PostgreSQL VIEW)
   ```sql
   SELECT
     a.id,
     COUNT(...) FILTER (WHERE status = 'finished') AS finished_count,
     ROUND((...) * 100) AS finished_percentage,
     ...
   ```
   - Aggregates cohort progress for instant statistics.

7. **`schedules`** (Timetable Storage)
   - AI-extracted from images.
   - Stored by program, day, time, venue.

8. **`user_subscriptions`** (Web Push VAPID)
   - Stores browser push subscription tokens.
   - Linked to user ID + device type.

---

### **Notification Engine** (Web Push API + Trigger.dev)

#### **How Notifications Fire:**

1. **Client Registration:**
   ```typescript
   // Browser requests notification permission
   const permission = await Notification.requestPermission();
   
   // Service Worker registers with Web Push API
   const subscription = await serviceWorkerReg.pushManager.subscribe({
     userVisibleOnly: true,
     applicationServerKey: publicVAPIDKey
   });
   
   // Send subscription to backend
   await fetch('/api/subscribe', { method: 'POST', body: subscription });
   ```

2. **Server-Side Scheduling (Trigger.dev):**
   ```typescript
   // When assignment created: schedule 3 notifications
   
   trigger.once(
     { id: `notify-48h-${assignmentId}` },
     cron.after(dueDate - 48 * 60 * 60 * 1000),
     async (payload) => {
       // Send "Strategist" notification to all subscribed users
       await sendWebPushNotification(users, {
         title: "Task Overview",
         body: `${assignment.title} due in 48 hours.`
       });
     }
   );
   ```

3. **Service Worker Delivery:**
   ```typescript
   // sw.js - Runs even when browser is closed
   self.addEventListener('push', (event) => {
     const data = event.data.json();
     self.registration.showNotification(data.title, {
       body: data.body,
       icon: '/logo.png',
       badge: '/badge.png'
     });
   });
   ```

---

### **AI Integration** (Google Gemini 2.5 Flash)

**Image → JSON Extraction Pipeline:**

```typescript
// pages/api/extract-timetable.ts
export async function POST(req: Request) {
  const formData = await req.formData();
  const imageFile = formData.get('image') as File;
  
  // Convert to Base64
  const base64 = await fileToBase64(imageFile);
  
  // Send to Gemini with prompt
  const response = await gemini.generateContent({
    contents: [{
      role: 'user',
      parts: [
        { inlineData: { mimeType: 'image/jpeg', data: base64 } },
        { text: `Extract timetable. Return JSON: 
          [{ "module": "string", "day": "Mon-Sun", 
             "start": "HH:MM", "end": "HH:MM", "venue": "string" }]`
        }
      ]
    }]
  });
  
  // Parse & store in DB
  const schedule = JSON.parse(response.text());
  
  for (const entry of schedule) {
    await supabase.from('schedules').insert({
      program_id: user.program_id,
      module_name: entry.module,
      day_of_week: dayNameToNumber(entry.day),
      start_time: entry.start,
      end_time: entry.end,
      venue: entry.venue
    });
  }
}
```

---

### **Row-Level Security (RLS)** - Data Isolation by Cohort

All tables enforce **RLS policies** to ensure:
- Students only see assignments in their program.
- Users only modify their own progress.
- Reps can manage schedules.

Example:
```sql
-- Users can only read assignments in their program
CREATE POLICY "scope_by_program" ON assignments FOR SELECT 
  TO authenticated 
  USING (program_id = (SELECT program_id FROM users WHERE id = auth.uid()));
```

---

## Tech Stack

| **Layer** | **Technology** | **Why?** |
|---|---|---|
| **Frontend** | Next.js 16 (App Router) | Server Components, PWA manifest, API routes |
| **Styling** | Tailwind CSS 4 | Rapid theme implementation, dark mode |
| **State** | Zustand | Lightweight, no boilerplate |
| **Forms** | React Hook Form + Zod | Type-safe, validated input |
| **Icons** | Lucide React | Minimal, consistent |
| **Database** | Supabase (PostgreSQL) | Real-time listeners, RLS, Auth |
| **Push API** | Web Push (VAPID) + Trigger.dev | Cross-platform notifications (iOS/Android/Web) |
| **AI** | Google Gemini 2.5 Flash | Multimodal (image → JSON), fast |
| **Deployment** | Vercel | Edge Functions, zero cold-start, PWA support |
| **Package Manager** | pnpm | Faster, disk-efficient |

---

## Features

### 1. AI Vision Timetable
- Upload a photo of your lecture schedule.
- Gemini extracts module, day, time, venue.
- Automatic recurring reminders 10 minutes before each class.

### 2. Crowdsourced Assignments
- Log assignments from any source.
- Verify with peers (2+ confirmations → broadcasts to cohort).
- No manual data entry required from professors.

### 3. Three-Tier Notification System
- **48h**: Strategic overview.
- **24h**: Community context + peer completion stats.
- **6h**: Final panic alert.

### 4. The Pulse
- Real-time progress tracking: Who's started? Who's finished?
- Healthy peer pressure: *"74% of your cohort is done. You're at 26%."*

### 5. Progressive Web App (PWA)
- **Offline access**: View deadlines without internet.
- **Home screen icon**: Native-like experience.
- **Background sync**: Notifications fire even if browser is closed.

### 6. Adaptive Difficulty
- AI-scored assignments (1-10 difficulty).
- Harder tasks trigger earlier notifications.
- Estimated time-to-code included in first reminder.

---

## Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      Browser / Device                    │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  React (Next.js)                                    │ │
│  │  ├─ Dashboard (assignments & schedule view)         │ │
│  │  ├─ Pulse (cohort progress)                         │ │
│  │  └─ Subscription (notification opt-in)              │ │
│  └─────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Service Worker (sw.js)                             │ │
│  │  └─ Handles push events (even when closed)          │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
                           ↕ (VAPID key)
┌─────────────────────────────────────────────────────────┐
│              Web Push Service (FCM, APNs)                │
└─────────────────────────────────────────────────────────┘
                           ↕
┌─────────────────────────────────────────────────────────┐
│                  Vercel (Backend)                        │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Next.js API Routes                                 │ │
│  │  ├─ /api/subscribe (store subscription)             │ │
│  │  ├─ /api/extract-timetable (Gemini AI)              │ │
│  │  ├─ /api/assignments (CRUD)                         │ │
│  │  └─ /api/push-notification (send)                   │ │
│  └─────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Trigger.dev (Cron Job Scheduler)                   │ │
│  │  └─ Every 1h: check if any assignment hits T-48/24/6h│ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
                           ↕
┌─────────────────────────────────────────────────────────┐
│              Supabase (Backend + DB)                     │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  PostgreSQL                                         │ │
│  │  ├─ users (auth)                                    │ │
│  │  ├─ assignments (core data)                         │ │
│  │  ├─ user_progress (pulse tracker)                   │ │
│  │  ├─ schedules (timetable)                           │ │
│  │  ├─ user_subscriptions (push tokens)                │ │
│  │  └─ assignment_pulse_stats (SQL view)               │ │
│  └─────────────────────────────────────────────────────┘ │
│  ┌─────────────────────────────────────────────────────┐ │
│  │  Real-time Listeners                                │ │
│  │  └─ Emit changes to connected clients               │ │
│  └─────────────────────────────────────────────────────┘ │
└─────────────────────────────────────────────────────────┘
                           ↕
┌─────────────────────────────────────────────────────────┐
│          Google Gemini 2.5 Flash (AI)                    │
│  └─ Image → Timetable JSON extraction                   │
└─────────────────────────────────────────────────────────┘
```

---

## Getting Started

### Prerequisites
- **Node.js** v20+
- **pnpm** (or npm)
- **Supabase** account (free tier OK)
- **Google AI Studio** API key (Gemini)
- **Vercel** account (for deployment & edge functions)
- **Trigger.dev** account (for scheduled notifications)

### Installation

1. **Clone the repository:**
   ```bash
   git clone https://github.com/Michael-Craft01/notify.git
   cd notify
   ```

2. **Install dependencies:**
   ```bash
   pnpm install
   ```

3. **Set up environment variables:**
   Create a `.env.local` file in the root directory:
   ```env
   # Supabase
   NEXT_PUBLIC_SUPABASE_URL=https://your-project.supabase.co
   NEXT_PUBLIC_SUPABASE_ANON_KEY=your-anon-key
   SUPABASE_SERVICE_ROLE_KEY=your-service-role-key

   # Google Gemini AI
   GEMINI_API_KEY=your-gemini-api-key

   # Web Push VAPID Keys (generate with web-push CLI)
   NEXT_PUBLIC_VAPID_PUBLIC_KEY=your-public-key
   VAPID_PRIVATE_KEY=your-private-key

   # Trigger.dev
   TRIGGER_API_KEY=your-trigger-api-key
   TRIGGER_API_URL=https://api.trigger.dev

   # Optional: Email notifications (Resend)
   RESEND_API_KEY=your-resend-api-key
   ```

4. **Generate VAPID Keys for Web Push:**
   ```bash
   npm install -g web-push
   web-push generate-vapid-keys
   ```
   Copy the generated keys to `.env.local`.

5. **Set up Supabase:**
   - Create a new Supabase project.
   - Run the SQL migrations in `supabase_schema.sql`:
     ```
     Supabase Dashboard → SQL Editor → Paste & Run
     ```

6. **Run the development server:**
   ```bash
   pnpm dev
   ```
   Open [http://localhost:3000](http://localhost:3000) in your browser.

7. **Test notifications locally:**
   - Enable notifications in the app.
   - Use the Trigger.dev UI to manually trigger test notifications.
   - Check browser console (`F12 → Console`) for push event logs.

---

## Project Structure

```
notify/
├── src/
│   ├── app/
│   │   ├── (auth)/          # Login/signup pages
│   │   ├── dashboard/       # Main dashboard
│   │   ├── assignments/     # Assignment management
│   │   ├── schedule/        # Timetable view
│   │   ├── api/             # Next.js API routes
│   │   │   ├── extract-timetable.ts
│   │   │   ├── subscribe.ts
│   │   │   └── push-notification.ts
│   │   └── layout.tsx
│   ├── components/          # Reusable React components
│   ├── lib/
│   │   ├── supabase.ts      # Supabase client
│   │   ├── gemini.ts        # Gemini API wrapper
│   │   └── web-push.ts      # Web Push helper
│   └── store/
│       └── useStore.ts      # Zustand global state
├── public/
│   ├── manifest.json        # PWA manifest
│   └── sw.js                # Service Worker
├── supabase_schema.sql      # Database migrations
├── package.json
├── next.config.ts
├── tsconfig.json
└── tailwind.config.ts
```

---

## Key Implementation Details

### 1. **Supabase Real-time Subscriptions**
```typescript
// Listen to progress changes in real-time
const subscription = supabase
  .on(
    'postgres_changes',
    { event: '*', schema: 'public', table: 'user_progress' },
    (payload) => {
      // Update UI instantly when peers toggle progress
      setUserProgress(payload.new);
    }
  )
  .subscribe();
```

### 2. **Service Worker Registration**
```typescript
// Register PWA service worker & get subscription
if ('serviceWorker' in navigator) {
  const registration = await navigator.serviceWorker.register('/sw.js');
  const subscription = await registration.pushManager.subscribe({
    userVisibleOnly: true,
    applicationServerKey: urlBase64ToUint8Array(publicKey)
  });
  
  // Send subscription to backend
  await fetch('/api/subscribe', { method: 'POST', body: JSON.stringify(subscription) });
}
```

### 3. **Notification Scheduling with Trigger.dev**
```typescript
// pages/api/assignments/create.ts
import { client } from '@trigger.dev/sdk/v3';

export async function POST(req) {
  const assignment = req.body;
  const dueDate = new Date(assignment.due_date);
  
  // Schedule 3 notifications
  await client.sendEvent({
    name: 'assignment.notify.strategist',
    data: { assignmentId: assignment.id },
    ts: new Date(dueDate.getTime() - 48 * 60 * 60 * 1000)
  });
}
```

---

## Security Features

- **Row-Level Security (RLS)**: All database queries scoped to user's cohort.
- **VAPID Key Authentication**: Web Push requests signed with private key.
- **Supabase Auth**: OAuth + Email verification.
- **No Plaintext Secrets**: All keys in environment variables.

---

## Contributing

Contributions are welcome! Please follow these steps:

1. **Fork the repository.**
2. **Create a feature branch:** `git checkout -b feature/your-feature`
3. **Commit changes:** `git commit -m "Add your feature"`
4. **Push to branch:** `git push origin feature/your-feature`
5. **Open a Pull Request.**

---

## License

This project is private. Contact the author for licensing inquiries.

---

## Author

**Michael Craft**  
GitHub: [@Michael-Craft01](https://github.com/Michael-Craft01)

---

## Acknowledgments

- **Google Gemini Team** - For the powerful AI vision API.
- **Supabase Team** - For the seamless PostgreSQL + Auth backend.
- **Vercel** - For the deployment infrastructure.
- **Trigger.dev** - For reliable, long-running cron job scheduling.

---

**"I shall not let a student miss a lab. I shall not remain silent while a deadline approaches. I am the guardian of your GPA."**
