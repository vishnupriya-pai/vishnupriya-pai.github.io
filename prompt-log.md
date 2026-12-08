# Prompt Log & Reflection — Activity 12

**Student:** Vishnupriya Pai (`R25EI057`)  
**Course:** Portfolio Building (`B25CS0311`)  
**Target Output:** Single-file `index.html` personal portfolio blog for `https://vishnupriya-pai.github.io`

---

## 1. Initial Generation Prompt

> Build a clean, single-file `index.html` personal portfolio blog (using inline CSS and vanilla JavaScript so it can be uploaded directly to GitHub Pages with no build step) for **Vishnupriya Pai** (Roll No: `R25EI057`), a 3rd-semester B.Tech Computer Science & Engineering student at REVA University.
>
> **Sections to include:**
> 1. **Hero / Header:** Name, role/focus ("B.Tech CSE Student · Cybersecurity & Full-Stack Web Development"), GitHub avatar, and quick links to GitHub (`https://github.com/vishnupriya-pai`), HackerRank (`https://www.hackerrank.com/profile/vishnupriyagpai1`), and email (`vishnupriyagpaimes40@gmail.com`).
> 2. **About:** A concise bio covering my passion for cybersecurity, understanding how systems work, full-stack web development, and my current goal of securing an internship in Cybersecurity or Full-Stack Development while learning Cloud Computing and System Design.
> 3. **Coursework & Activities (Activities 1–4):** Highlight my foundational Git/GitHub & C Hello World repository (`Portfolio-Building-Activity-`), my pair-programming collaboration log using VS Code Live Share & GitLens (extending `hello.c` with a `greet(const char *name)` function), my C++17 LeetCode practice repository (`leetcode-solutions`) with `PROGRESS.md` and `assert` tests, and my `HackerRank-3rdSem-Portfolio` repository. Include working links to each repo.
> 4. **Featured Projects:** Showcase `AI-Multivendor-Compliance-Engine-` (SIH26155), `Career-Bridge` (React + Supabase), `Phishing-URL-Detector` (Python + Streamlit), `Password-Security-Analyzer` (Python + Streamlit), `2D-Graphics-Editor` (C TUI), and `Privashield` (TypeScript/Expo), with accurate descriptions and GitHub links.
> 5. **Skills:** Group skills cleanly into Languages, Frameworks & Databases, Cybersecurity & Domains, and Developer Tools.
> 6. **Contact:** Email, GitHub, and HackerRank links.
>
> **Tone & Style:** Professional, approachable, and technical. Use a modern dark slate/indigo theme with subtle cyan/emerald accents, crisp typography (`Inter` and `JetBrains Mono`), responsive layout for mobile and desktop, and zero invented placeholder projects.

---

## 2. Follow-Up Refinement Prompts

| # | Refinement Prompt Sent | Before (Issue Found in Review) | After (What Changed) |
| --- | --- | --- | --- |
| 1 | *"Make sure the Coursework & Activities section explicitly separates Activity 1–2 (Hello World & GitHub setup), Activity 3 (Live Share & GitLens pair-programming on `hello.c` with `greet()`), and Activity 4 (`leetcode-solutions` with 9 solved problems and `HackerRank-3rdSem-Portfolio`), and verify every repository link points to `https://github.com/vishnupriya-pai/<repo>`."* | The initial draft grouped all coursework into generic cards without clearly calling out the `greet(const char *name)` pair-programming task or the exact count of solved problems in `leetcode-solutions`. | Added a dedicated timeline/card grid for Activities 1–4 with exact details (`hello.c`, `greet()`, Live Share, GitLens, 9 C++17 LeetCode solutions) and verified direct links to `Portfolio-Building-Activity-`, `R25EI057`, `leetcode-solutions`, and `HackerRank-3rdSem-Portfolio`. |
| 2 | *"Add interactive category filter buttons (All, Coursework & DSA, Cybersecurity, Full-Stack & Systems) in the Projects section and a light/dark theme toggle in the navbar."* | All projects appeared in a single static list, making it harder to scan between coursework repos and hackathon/security projects. | Added vanilla JS filter pills that smoothly filter project cards by category, plus a working light/dark theme toggle persisted in `localStorage`. |
| 3 | *"Shorten the About section to 3 crisp sentences and remove any generic placeholder text or unverified social links."* | The About section was two long paragraphs and included a placeholder LinkedIn `#` link. | Condensed the About section to 3 focused sentences and removed the broken `#` placeholder so every visible link on the page resolves to a real profile or repository. |
| 4 | *"Add my `SkillBuild--AI` (SkillGap AI) project, which was in a private GitHub repository and local workspace, with its Next.js 15, Supabase `pgvector`, and Google Gemini stack."* | Only the 10 public GitHub repositories were listed, missing `SkillBuild--AI`. | Added **SkillGap AI (`SkillBuild--AI`)** to Featured Projects and the Portfolio Brief with accurate capabilities and repository link. |

---

## 3. Reflection

The prompt that produced the biggest improvement was **Refinement #1**, which forced the AI to map each course activity (Activities 1–4) to its exact GitHub repository and concrete technical artifact (`hello.c` with `greet()`, `leetcode-solutions` with `PROGRESS.md`, and `HackerRank-3rdSem-Portfolio`). One thing the AI initially got wrong was inserting a generic `#` placeholder for LinkedIn and writing an overly long About section; catching those during review and fixing them via follow-up prompts made the final page accurate, concise, and ready for GitHub Pages.
