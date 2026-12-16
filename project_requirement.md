# Personal Mentor — Project Requirements

> Written from the client's perspective. No technical implementation details.  
> Last updated: 2026-12-16 (gaps filled after client discussion)

---

## What is this project?

I want a **Personal Mentor** — an AI-powered assistant that acts like a real mentor for people who want to learn programming and technology skills.

Many people want to learn things like Python, web development, or AI but they don't know where to start, what to learn next, or which resources are good. I want to build a tool that solves this problem by guiding learners the same way a human mentor would.

---

## Who is this for?

- People who are new to programming and don't know where to begin
- Developers who want to learn a new technology (e.g. someone who knows Python and wants to learn web development)
- Students in tech bootcamps who need extra guidance outside of class

---

## User Accounts

For now, this is a **single-user tool**. No login, no signup, no accounts. One person uses it on their machine and all their data is saved locally. User accounts and authentication may be added later.

---

## What should it do?

### 1. Answer Questions Like a Mentor

The user should be able to ask any question about a tech topic and get a clear, friendly explanation — like asking a knowledgeable friend. It should remember what was discussed earlier in the conversation so it doesn't repeat itself.

**Example:**
> User: "What is a function in Python?"
> Mentor: Explains it simply.
> User: "Can you show me an example?"
> Mentor: Gives an example, building on the previous answer.

---

### 2. Assess the User's Skill Level

Before creating a learning plan, the mentor should not just take the user's word for their skill level. Instead, it should ask **2–3 short diagnostic questions** to better understand where the user actually stands. This ensures the plan is accurate and not too easy or too hard.

**Example:**
> User: "I know basic Python."
> Mentor: "Great! A couple of quick questions — have you built any small projects with Python? And are you comfortable with things like loops and functions?"
> User: Answers → Mentor now has a clear picture of the real skill level.

---

### 3. Create a Personalized Learning Plan

After understanding the user's goal and actual skill level, the mentor should also ask **how many hours per week** the user can dedicate. It then creates a step-by-step, week-by-week learning roadmap that fits their schedule.

The user can have **multiple active plans at the same time** (e.g. learning Python and Docker simultaneously). Each plan is tracked separately.

**Example:**
> User: "I want to learn web development. I know basic Python."
> Mentor asks 2–3 skill questions, then: "How many hours per week can you dedicate?"
> User: "About 8 hours a week."
> Mentor: Creates a realistic 5-week plan tailored to 8 hrs/week.

---

### 4. Track What the User Has Learned

The user should be able to tell the mentor when they've completed a step or week in their plan. The mentor should remember this and suggest what to do next.

The user can also:
- Ask "what have I completed?" or "what's left?"
- **Un-mark a milestone** if they made a mistake (e.g. "Actually I haven't finished Week 2 yet")

Old plans are **never deleted** — they are archived. The user can always look back at previous plans and their progress history.

**Example:**
> User: "I finished Week 1."
> Mentor: "Great! You're ready for Week 2 which covers..."
> User: "Wait, I haven't actually finished it."
> Mentor: "No problem, I've marked Week 1 as incomplete again."

---

### 5. Find Learning Resources

When the user needs help finding good materials on a topic, the mentor should recommend the best up-to-date resources. It should focus on:

- **Written articles and documentation** (official docs, blog posts, written tutorials)
- **GitHub repositories** (open-source projects, example code, starter templates)

**Example:**
> User: "Where can I find good resources to learn FastAPI?"
> Mentor: Returns 3–5 relevant articles and GitHub repos with short descriptions of each.

---

## What Does Success Look Like?

- A new learner can start a conversation, go through 2–3 skill questions, and receive a realistic learning plan within a few minutes
- The mentor gives accurate, easy-to-understand answers
- The user feels like they are talking to a real mentor, not a search engine
- Progress is remembered — the user doesn't have to repeat themselves
- The mentor correctly adjusts when a user changes or un-marks progress
- Multiple plans can be managed without confusion
- Recommended resources are relevant, written, and from reliable sources

---

## What is NOT in Scope (For Now)?

- User accounts, login, or multi-user support
- Video calls or voice interaction
- A mobile app
- YouTube or video resource recommendations
- Online course platform integrations (Udemy, Coursera, etc.)
- Certificates or formal assessments
- Payments or subscriptions
- Reminder notifications or push alerts
- Support for non-tech subjects (arts, languages, etc.)
