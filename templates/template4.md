Generate a portfolio template for a **Virtual Assistant** with a layout focused on **trust, clarity, and efficiency**.

VISUAL STYLE:

- Background: warm off‑white (#fefcf3) with soft sage green (#7d9e81) accents
- Secondary accent: terracotta (#e07a5f) only for CTAs and urgency cues
- Typography: "Work Sans" (headings, clean and professional) + "Inter" (body)
- Rounded corners on cards (border‑radius: 20px)
- Soft shadows, no harsh edges
- Overall feeling: calm, organized, reliable

STRUCTURE (VA‑specific sections):

1. HERO SECTION
   - Headline: "Your Right Hand. Remote. Reliable."
   - Subheadline: "I handle the chaos so you can focus on growth."
   - CTA: "Book a Discovery Call" (terracotta button)
   - Trust badge row: "5+ years experience" • "24h response" • "NDA ready"

2. SERVICES (as a clean, checkmark list, not cards)
   - Email & calendar management
   - Customer support (email + chat)
   - Data entry & CRM cleanup
   - Travel & expense reporting
   - Social media scheduling
   - File organization (Google Drive, Dropbox)
   - (Add a note: "Custom packages available")

3. PROCESS SECTION (3 simple steps, visual timeline)
   - Step 1: 15‑min discovery call (understand your systems)
   - Step 2: 1‑week trial (no commitment)
   - Step 3: Ongoing support (weekly check‑ins + Slack)

4. AVAILABILITY METER (unique to VA template)
   - A simple visual bar showing current capacity:
     "🟢 Accepting new clients • 3 spots left this month"
   - Updates dynamically based on time of month (JS logic)

5. TECH STACK BADGES (show competence)
   - Row of icons/badges: Gmail, Outlook, Calendly, Asana, Trello, Slack, Zoom, Google Drive, Notion, HubSpot (light)
   - Hover over any badge shows "Years of experience" tooltip

6. TESTIMONIALS (highlight time saved, not just praise)
   - Format: "[Client name] saved 12+ hours per week"
   - Each testimonial includes hours saved or tasks delegated
   - Headshot + name + company

7. FAQ (VA‑specific questions)
   - What time zone are you in?
   - Do you sign NDAs?
   - What's your average response time?
   - Can I scale up/down hours month to month?
   - Do you use my tools or your own?

8. FINAL CTA
   - "Let's start with a free 30‑min systems audit"
   - Button: "Claim Your Audit"
   - Fine print: "No obligation. Just a conversation."

QUESTIONNAIRE ADAPTATION (VA‑specific logic):

If user selects:

- "Executive Assistant" → add a "confidentiality pledge" section + references from past execs
- "Customer support VA" → add a "response time guarantee" (e.g., <2 hours)
- "Real estate VA" → add MLS + ShowingTime + DocuSign badges
- "E‑commerce VA" → add Shopify, Amazon Seller Central, Returns processing badges
- "Just starting" → add a "starter package" (10 hours/week, fixed price) and remove advanced CRM badges

VISUAL MICRO‑INTERACTIONS:

- On hover over any service: a subtle checkmark animates in next to the text
- Availability meter pulses gently when capacity is low (<3 spots)
- Testimonial cards expand slightly on hover to reveal "hours saved" in large green text

PERFORMANCE FOCUS:

- No heavy animations (VAs need fast load times – potential clients are busy)
- All content above fold on desktop
- Mobile: services stack vertically, availability meter stays prominent

DELIVERABLE:
Complete HTML/CSS/JS file. Include a mock availability meter that shows "🟢 3 spots left" from days 1–25 of month, and "🔴 At capacity — join waitlist" from days 26–31 (JavaScript date logic). All code self‑contained.
