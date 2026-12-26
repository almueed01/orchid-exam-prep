\# Agent Harness \& Guardrails — Orchid Exam Prep Web



\## Project Structure \& Stack

\- Root: `F:\\orchid-exam-prep-web`

\- Type: Static Web App / PWA (No build step, no `package.json`, no npm packages)

\- Key Files:

&#x20; - `index.html` — Student/user-facing app (exam interface, MCQs, PDFs)

&#x20; - `admin.html` — Admin panel (data management, Google Sheet sync via GET ping)

&#x20; - `manifest.json` \& `sw.js` — PWA manifest and service worker

\- Version Control: Git (`https://github.com/almueed01/orchid-exam-prep.git`, branch `main`)



\## Strict Rules (AI অবশ্যই মেনে চলবে)

1\. \*\*Do NOT add frameworks/builds:\*\* কোনো npm, Node build step, React বা নতুন ফ্রেমওয়ার্ক যোগ করা যাবে না—সবকিছু সরাসরি `index.html` ও `admin.html`-এ ভ্যানিলা HTML/CSS/JS হিসেবেই থাকবে।

2\. \*\*Do NOT touch:\*\*

&#x20;  - `admin.html`-এর Google Sheet sync GET ping লজিক আমার অনুমতি ছাড়া পরিবর্তন বা POST-এ রিভার্ট করা যাবে না।

&#x20;  - `orchid-exam-prep-web.zip` এবং `favicon.png`-এ হাত দেওয়া যাবে না।

3\. \*\*Minimal Diff:\*\* `index.html` (173KB) বা `admin.html` (100KB)-এর পুরো ফাইল নতুন করে না লিখে শুধু প্রয়োজনীয় ফাংশন বা অংশটুকু আপডেট করতে হবে।

4\. \*\*Error Handling:\*\* প্রতিটি fetch/sync কলে `try-catch` এবং ইউজার-ফ্রেন্ডলি এরর মেসেজ থাকতে হবে।



\## Verification Before Commit

\- \[ ] `index.html` ও `admin.html`-এ কোনো কনসোল/সিনট্যাক্স এরর নেই।

\- \[ ] `sw.js` ও `manifest.json` অক্ষত আছে।

\- \[ ] শুধু পরিবর্তিত ফাইলগুলো `git add` করে অর্থবহ মেসেজসহ `main`-এ push করা হয়েছে।

