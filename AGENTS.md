# AGENTS.md — Rules for working on this site

Personal site for Veda Donthireddy (GitHub: https://github.com/vsd2113). Static HTML/CSS, hosted on GitHub Pages.

## What never to publish
- **Phone number** (it appears in the CV). Never put it in any page, meta tag, or comment.
- **Home address** or any other personal contact detail not already deliberately public.
- **Veda_Donthireddy_Resume.pdf** — it contains the phone number. Do not link to it, copy it into a published folder, or push it. Keep it out of the repo (use .gitignore) unless a redacted version is made.
- Confidential client information beyond what the CV already states (no client names, unreleased data, internal documents).
- Anything invented: no made-up metrics, titles, dates, links, testimonials, or credentials. Content must come from the CV or from Veda directly.
- API keys, tokens, passwords, analytics IDs, or any secrets.

## When to ask Veda first
- Before any `git push`, commit to a remote, or deploy. Nothing goes to GitHub without an explicit go-ahead.
- Before adding any email address, social link, or contact form (the LinkedIn URL is still missing).
- Before adding third-party scripts, trackers, fonts loaded from external hosts, or embeds.
- Before adding new claims or rewording CV content in a way that changes meaning (numbers, scope, titles).
- Before deleting or overwriting existing files.
- Before adding new sections or pages beyond the CV content.

## Style
- Tone: professional, confident, concise. Match CV wording; do not exaggerate.
- Colors: **Columbia blue** (#B9D9EB / #75AADB family) with navy (#0B2545-ish) for text and contrast, white/light-gray surfaces. Keep text contrast accessible (WCAG AA).
- Layout: clean, generous whitespace, card/tile sections, streamlined sticky navigation with anchor links.
- Sections follow CV order: Education, Experience, Additional Information.
- Responsive (phone to desktop), semantic HTML, keyboard-accessible, respects `prefers-reduced-motion`.
- No frameworks or build step; single `index.html` with inline CSS unless complexity demands otherwise.
