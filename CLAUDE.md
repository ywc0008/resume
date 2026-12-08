# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

A static HTML5/CSS3 online resume (CV) website for a Korean front-end developer. This is a simple static website with no build process or dependencies beyond basic web technologies.

The single `index.html` is one compact document (3 printed A4 pages), the same on screen and in print, with no view modes. The detail behind each line lives in the Notion portfolio. See Content Writing Guidelines → One Compact Page.

## Architecture

- **Single-page static site**: Built with semantic HTML5 structure
- **CSS Architecture**:
  - `assets/css/common.css` - Global CSS reset (removes default margins, padding, list styles)
  - `assets/css/style.css` - Main layout and component styles
- **Asset Organization**:
  - `assets/font/noto/` - Korean Noto Sans font files for proper Korean text rendering
  - `assets/bower_components/components-font-awesome/` - Font Awesome icons for contact info
  - `assets/img/` - Favicon, plus `profile.jpg` kept only for PDF exports whose application form requires a photo (not referenced by `index.html`)

## Development Commands

This is a static website - no build process, dependencies, or package managers required. Simply open `index.html` in a browser to view the resume.

For local development:
```bash
# Serve locally using Python (if available)
python -m http.server 8000
# Then open http://localhost:8000 in your browser

# OR using Node.js (if available)
npx serve .

# OR simply open the file directly
open index.html
```

No linting, building, or testing commands are configured - this is a pure static HTML/CSS project.

## Key Design Patterns

- **Layout Strategy**: The header is a flex row (`.contact-container`) holding the name (`h2`), job title (`h3`) and contact list. The absolutely positioned `header h1`, `.name-container` and `.job-container` rules in `style.css` style markup that is commented out in `index.html`
- **Typography Hierarchy**:
  - h2 (22px) - Section headings (경력사항, 사이드 프로젝트, 기술스택), placed above each section's body
  - h3 (18px) - Sub-headings within sections
- **List Styling Conflict**: `common.css` removes all list styles globally (`list-style: none`), but `style.css` adds disc bullets for experience details (`list-style: disc`) and circle bullets for nested lists (`list-style: circle !important`). When editing lists, be aware of this override pattern.
- **Responsive Considerations**: Fixed 960px width layout designed for desktop viewing

## Content Structure

The resume contains these main sections:
- **Header**: Name/title and contact info with flexbox layout. No profile photo (see Keyword & ATS Strategy → Contact info)
- **자기소개 (Introduction)**: Personal introduction paragraph in `<p class="introduction">`
- **경력사항 (Experience)**: Work history grouped company → project. Each company (name, position, dates) lists its projects, each with a title, period and nested bullets, plus a grey link line when the project is public (see Content Writing Guidelines → Company → Project Format). There is no separate 프로젝트 section for company projects any more (folded into 경력사항 2026-12-02)
- **사이드 프로젝트 (Side Projects)**: Personal projects separate from work projects (uses same `experience` class structure)
- **기술스택 (Skills)**: Category text lists (`Languages: …`, `Technologies: …`, `Tools: …`) - ONLY section using `resume-item skill` class. Skill bars were retired 2026-08-16 (see Content Writing Guidelines → Skills Section)
- **자격증 (Certifications)**: Professional certifications with issuing organizations (uses `experience` class)
- **대외활동 (External Activities)**: Awards, competitions, and volunteer work (uses `experience` class)
- **교육 (Education)**: Academic background (uses `experience` class)
- **Footer**: Copyright notice with year and GitHub link (update year manually when needed)

## Important Technical Details

- **Fixed Width Layout**: 960px container with centered positioning
- **Header Layout**: Uses `display: flex` with `align-items: end` for contact container
- **Single Column**: each section's `h2` sits above its body in normal flow, and the body spans the full 960px wrapper (840px of text inside the 60px side padding). The right-hand heading column (a 720px body with headings at `right: -240px`) was dropped 2026-12-02: in print it left a quarter of every page empty
- **Korean Typography**: Noto Sans Korean font family specifically for Korean text rendering
- **Icon Integration**: Font Awesome icons positioned absolutely within contact list items
- **Print Support (Cmd+P → PDF)**: `assets/css/style.css` ends with an `@page` rule and an `@media print` block that make the printout deterministic instead of depending on browser defaults. Printing produces the whole page. What the block does, and why:
  - `@page { size: A4; margin: 0 }` — fixes paper and margins so the browser's default margins do not stack on top of the page's own side padding (the "double margin" look). Side margin is 0 because the wrapper's 60px padding already provides it
  - **No browser headers/footers (2026-12-03)**: Chrome and Firefox (48+) print their date/title/URL/page-number lines only where the `@page` margin leaves room for them, so the top/bottom margin is 0 too. The 10mm top/bottom whitespace is the wrapper's print padding (`calc(10mm / 0.826)`, because the zoom scales it) with `box-decoration-break: clone`, which repeats the padding on every printed page. Do not move the whitespace back into `@page`: the headers return. Verified in Firefox 161 (silent print to PDF with the default header prefs) and Chromium (`displayHeaderFooter: true`): no header text on any page, page breaks unchanged
  - `.resume-wrapper { zoom: 0.826 }` — 960px → 210mm, so the print is the screen layout scaled to the paper width, the same in every browser, rather than each browser's own shrink-to-fit. `body`/`html` backgrounds are forced white, the card shadow removed
  - Vertical rhythm is tightened (header/section/footer padding, sub-bullet gap 10→3px) so the printout does not spill a lone footer onto an extra page. Print rules that fight `#main ul li` must carry `#main` too — the id selector wins otherwise (this bit us once)
  - `#main .resume-item h2 { break-after: avoid }` — a section heading never ends a page alone (headings flow above their body since the single-column change)
  - Break rules: `break-inside: avoid` on bullet groups (`.detail > li`), skills rows, the whole skills section (`#main .skill`, heading + 4 short rows; on the list alone, Firefox, which ignores the h2's `break-after: avoid`, left the heading by itself at the bottom of page 2, fixed 2026-12-03), and the intro; `break-after: avoid` on entry headings (company `h3` / `.company`, and a work project's `.work-project-title` / `.work-project-meta`) so a company/project title never ends a page alone. Deliberately **not** on tall blocks (a company entry, a whole section): an unbreakable block taller than the space left is pushed to the next page and leaves a blank gap
  - Measured with Chromium `page.pdf` and `preferCSSPageSize`, every page rasterized and inspected. 2026-12-02 (after the compact rewrite and the single-column layout): 3 A4 pages, selectable text, the last page carries 기술스택 through 교육 and the footer. History: 4 pages before the company → project format, 5 after it, 3 after the compact rewrite
  - The blank space at the bottom of some pages comes from `break-inside: avoid` on bullet groups, not from spacing. Tightening print spacing (project gap 14→12px, top-level bullet gap 10→6px) moved no page break and was reverted. To shorten the printout, cut lines, not spacing
  - Cmd+P checklist for the user: 용지 A4, 여백 "기본값" (Chrome takes the `@page` values), 배율 "기본값", "머리글 및 바닥글" can stay checked (nothing prints, see above), "배경 그래픽" not needed. After any layout or spacing change, re-run the measurement above — page count is the regression test

## Content Writing Guidelines

Sources:

- Primary: [GreatFrontEnd — Ultimate Guide to Front End Engineer Resumes](https://www.greatfrontend.com/front-end-interview-playbook/resume) (front-end-specific advice; the only resume page in that playbook. Last re-read against the live page 2026-09-12 — every point of the article is reflected below)
- Secondary: [Tech Interview Handbook — Resume](https://www.techinterviewhandbook.org/resume/) (the general software-engineer guide the primary one links to for non-front-end-specific advice: ATS, section order, summary, contact info)

Apply these when writing or reviewing resume **content** (wording, what to include), as opposed to the markup rules in Editing Guidelines below. Where this repo deliberately deviates from a guide, the deviation is noted inline as "Repo decision".

### One Compact Page (Repo decisions 2026-12-01, 2026-12-02)

`index.html` is one document, the same on GitHub Pages, on a plain open, and in print. On 2026-12-01 the user retired the 2026-09-12 split (a compact 이력서 by default, the full 경력기술서 only at `?full`), because the compact default hid most of the content from anyone who did not know about `?full`. On 2026-12-02 the user made that one page compact (3 printed pages, down from 5) after comparing it with a peer's compact resume: the resume carries the claims and numbers, the Notion portfolio carries the process and judgment. Nothing is hidden any more, because the detail has its own home.

- **Do not reintroduce a condensed view** (`career-only`, `only-full` / `only-compact`, a `?full` script, a toggle link) unless the user asks for one. Old `?full` links still work: the parameter is ignored and the same page renders
- **Length**: 3 A4 pages (2026-12-02). The guides say 1 page under 5 years, 2 max; 3 is the user's choice. If one application needs 1–2 pages, make it for that application and do not change this page to fit
- **Per project: one top-level line and at most 2 sub-lines**, the strongest ones (a number, or a diagnosis story). A sub-line that drops out goes to the Notion portfolio if it is not there already, so it is moved, not lost. A side project may keep several top-level lines, each with at most 1 sub-line
- **Writing rule kept from the split**: a top-level bullet must stand alone (action verb, what, one number, stack). Put the headline metric in the top-level line and let sub-bullets carry the how (approach, secondary numbers, technology detail). Never repeat a sentence across the two levels
- **Verification after any 경력사항 / 사이드 프로젝트 edit**: print `index.html` to PDF and check the text is selectable, the page count is still 3, and the last page is not a lone footer

### Company → Project Format (Repo decision 2026-12-02)

경력사항 lists each company's work by project. The user chose this over the earlier split, where a company entry held summary lines and a separate 프로젝트 section held the detail (how 텔로스 used to be written), and over one long list of top-level lines per company (how 오렌지스퀘어 used to be written).

- **Why**: this is the usual Korean 경력기술서 shape (company → project, each with its period, role and stack). 오렌지스퀘어 has 8 projects (2026-12-03), mostly internal admins and webviews with no public URL, which fit neither "3–5 lines per company" nor a URL-centred 프로젝트 section. Writing each project once, under its company, also removes the read-it-twice duplication of the split. The Notion portfolio uses the same company → project shape
- **Project block**: a title (what the project is, a noun phrase), a grey link line only if the project is public, then one top-level line (the claim with its headline number, role words that state scope, such as "프론트엔드를 맡아", stay here) and its sub-bullets (the how). State the scope of the role, not the headcount: no "단독", "혼자" or "1인". The user removed "단독" and then "프론트엔드 1인으로" from every line on 2026-12-02 (no reason was given; do not invent one). Team size, and who else worked on the project, belong in the Notion portfolio, where the collaborators appear beside it
- **No stack line (Repo decision 2026-12-02)**: projects carried a grey per-project stack line under the title until the user removed them all on 2026-12-02. Do not add them back. The technologies that matter are named inside the top-level line (e.g. "(React 19 + Vite + TanStack Router·Query)", "(Python + Playwright)") and in the 기술스택 section. Dropping the lines took some names off the page entirely (Storybook, React Hook Form, shadcn/ui, ESLint, Docker, HeroUI, Pydantic, Lighthouse); add one back to a bullet or to 기술스택 only if a target job listing asks for it. The grey line under the title (`work-project-meta`) now holds only a public link, for the projects that have one
- **Only what the user can explain in an interview (Repo decision 2026-12-03)**: every line is a question an interviewer may ask. The WP 이벤트 로그 마스터 block (a Kotlin/Spring backend API plus admin screens, built mostly with AI) was removed from the resume and the portfolio because the user would not be confident answering backend questions on it, even though the work shipped. Using AI is not the test; being able to explain the decisions is. The record stays in the career notes, so the block can come back if the user later wants it
- **A block is a project, not a sprint (Repo decision 2026-12-03)**: blocks should be of similar size (months of work with a result). The 운영 어드민 결제 서비스 관리 메뉴 block (11 menus added to the existing ops admin in one sprint) was removed: next to multi-month projects it made the page read like a feature list, and its headline was a feature count, not a result. It stays in the Notion portfolio, where its judgments (API over the mock, endpoint permission check before opening the proxy) read well
- **No per-project period (Repo decision 2026-12-03)**: the user removed the period next to each company project and the side project. Dates stay only on the company tenure line (회사 재직 기간, recruiters count years from it), 자격증, 대외활동 and 교육. Project periods live in the Notion portfolio
- **텔로스 projects carry no number (Repo decision 2026-12-03)**: neither project had users to measure, and the user moved to 오렌지스퀘어 right after 푸드테크 was built. Their lines state scope (what was designed and built) instead. A review should not flag them, and no number should be invented for them. 고민줌인 carries three scope sub-bullets (관리자 대시보드, 포인트 출금·계좌정보, 전역 알림), restored on 2026-12-07 at the user's request after the 2026-12-03 audit had cut them along with the rest of its detail; keep them, so that 텔로스 does not read as a four-line entry
- **Order within a company**: by strength of result, not chronology. Project periods overlap heavily (two run 2026.01–11), so chronology would say little anyway
- **Company summary line (Repo decision 2026-12-06)**: one `<p class="company-summary">` under the company header, before the project list, saying what the company's product is and which part the user built (the shape a senior colleague's resume uses). 오렌지스퀘어 has one; 텔로스 has none until the user supplies a line. Use only figures the company has published. The line says "누적 가입자 300만, MAU 약 60만", both checked against published sources on 2026-12-06 (누적 앱 가입자 약 300만: the 디지털타임스 article reposted on orangesquare.kr, 2026-04; MAU 약 60만, a three-month average: 이코노미스트 2026-08-14). "이용자 400만, MAU 50만" from a colleague's resume could not be found in a published source and was not used; change the figures only from a published source
- **Side projects stay a separate section** (사이드 프로젝트); they are not company work

### Bullet Point Formula

Every achievement bullet should follow: **Action verb + specific work + measurable outcome + technology** (TIH phrasing: `[Accomplishment summary]: [Action] that resulted in [quantifiable outcome]`).

- Bad: "웹사이트 개발 (HTML, CSS, JavaScript 사용)" — generic, no scale or impact
- Good (existing example in this resume): "한 요청 안에서 여러 번 실행되던 API 서비스 팩토리를 React cache로 묶어 서버 중복 요청 약 90% 감소"
- Guide's model bullet: "Built a performant e-commerce website that allowed users to browse from hundreds of items, add to their cart and checkout with PayPal. The site has 20k MAU, loads under 2 seconds and a Lighthouse score of 98. Technologies used: Next.js, React, GraphQL, CSS modules" — note the order: what the product does (feature scope) → **scale, complexity, and impact** numbers → the stack. Generic bullets like "built a website" get filtered out
- Quantify scale, complexity, and impact wherever possible. A bullet without a number should prompt: "can this be measured?"
- **Only include a number when it works in your favor.** A small figure (e.g., two-digit user counts, a handful of seed feeds) reads as "no traction" and hurts more than no number — leave it out and let the live URL speak; add it once it has grown. Numbers pulled from a repo's docs must be checked against the *current* state before use (Repo decision 2026-08-16, learned on Indieblog)
- Use active voice. Repo convention (not from the guide): lead bullets with a strong action verb — 구축, 설계, 개선, 자동화, 최적화, 도입, 마이그레이션. Bullets that end in a bare noun phrase ("투표 등록 시스템", "관리자 대시보드") are task listings, not achievements — rewrite them
- **No em dashes (`—`) in resume text** (Repo decision 2026-12-01): the user reads "A — B" as an AI-writing tell. Join the parts with a Korean connective ending (`~해`, `~하며`, `~로`, `~후`) or a comma, or put a list of details in parentheses. This applies to `index.html` content only, not to this file
- **No security detail about the current employer** (Repo decision 2026-12-06): this page and its repository are public. Say what was built and why, and leave out how a security control works (authentication steps, how sensitive data is revealed, token handling), the name of a regulator inspection, which product had a vulnerable dependency, the exact version running in production, and counts that show how many screens lack a control. Verification numbers (inputs compared, tests, files touched) and major-version migrations stay
- List positions and side projects in reverse chronological order (projects inside a company are ordered by strength of result, see Company → Project Format)

### Front-End Metrics Worth Quantifying

- **Product work**: what the feature does + user impact (MAU, users served, feature scope)
- **Performance**: % gain in load time, page/bundle size reduction, Lighthouse score
- **Testing**: number of tests written, critical flows covered, coverage % (e.g., "커버리지 90%+")
- **SEO**: number/% of errors and warnings reduced (measurable via Ahrefs, Semrush, Search Console)
- **Accessibility (a11y)**: errors fixed, workflows meeting WCAG AA/AAA, components improved
- **Tooling / modernization**: migrations (e.g., "Next.js 14→15", jQuery→React, TypeScript introduction) with scale context — LoC touched, number of engineers affected, time saved (e.g., "월 4시간 이상 반복 작업 자동화")

### Section Priority & Ordering

- 경력사항 (Work Experience) is the most important section — it should take up the majority of the page and carry the most detail. Frame bullets as contributions to the employer's **business goals**, not as a task log. Each entry needs company, title, team, and `MM/YYYY`-style dates
- A project that belongs to a job lives only under that company in 경력사항 (see Company → Project Format). Do not repeat it in 사이드 프로젝트
- 교육 (Education) goes below experience unless recent grad / under ~3 years experience with weak work history. GPA only if ≥ 3.5/4.0
- 자격증 / 대외활동 (Awards, Certifications): include only job-relevant items and quantify — TIH format `[Year] | [Quantification] | [Competition]` (e.g., "2023 | 전라북도지사상 (N팀 중 최우수) | 전북 청년 빅데이터 경진대회")
- TIH's recommended order for ATS: summary → contact → skills → experience → education → projects → other. **Repo decision**: this resume keeps 자기소개 → 경력사항 → 사이드 프로젝트 → 기술스택 → 자격증 → 대외활동 → 교육 (skills after projects; the separate 프로젝트 section was folded into 경력사항 2026-12-02). Reordering is a deliberate layout change, not a routine content edit
- Use standard section headings; never put symbols in headings (ATS parsing)

### Professional Summary (자기소개)

- Under ~50 words, active voice, action words, and **start with the role noun** ("프론트엔드 개발자 …") — this is the ATS keyword anchor
- Answer "why am I a fit for this job", not general philosophy. Lead with the strongest selling points (years, stack, domain), then working style
- TIH suggests turning the section title itself into a < 10-word headline (e.g., "Next.js 기반 서비스 개발 3년차 프론트엔드 개발자"). **Repo decision**: heading stays "자기소개"; put the headline as the first sentence of `.introduction` instead
- **Repo decision (2026-12-02, revised 2026-12-06)**: after the headline, the intro describes **how the user works**, not where. No company / side-project split, no specific metrics (they stay in the bullets), and no quoted tool slogans (the pstack "go deep first" line was tried and removed). The 2026-12-02 wording listed five working-style claims as parallel "A는 ~하고, B는 ~합니다" pairs and drew the feedback that it read as AI-written, so the intro is now four short sentences of different shapes: the headline, where the user spends time (building environments where AI agents run, verify, and review the code they wrote), "직접 사용해 본 도구와 기술을 팀에 자주 공유하고, 개선점은 PoC로 구현해 제안합니다", and "데이터를 통한 의사결정을 하려고 합니다" (the user's own sentence). The proposing sentence was cut on 2026-12-06 and restored the same day at the user's request: it is a trait they want stated, so do not drop it to save length. Keep it to those few claims; ownership, codebase cleanup and reproduction-first debugging are shown by the bullets, not restated here. When the user gives a rough line for this paragraph, keep their wording and fix only length and spelling; do not polish it into matched clauses or add "~하는 식입니다" style illustrations. The register is written Korean (문어체), because a 자기소개 is a written piece: a spoken-style draft ("~는 편입니다", "되도록 데이터를 보고 합니다") was tried and rejected the same day as stranger than what it replaced. Still no empty evaluative words ("좋은 툴과 기술" was rejected as awkward) and no stacked near-synonyms ("정량적 지표와 데이터"); say "데이터", not "숫자"

### Projects (경력사항의 회사 프로젝트 / 사이드 프로젝트)

- Include at least 2 projects; each should state the technology stack explicitly — especially modern technologies the target company uses. This helps ATS ranking and leaves a deeper impression on the reader. Company projects name their key stack inside the top-level line; there is no per-project stack line (see Company → Project Format)
- Side projects signal passion and currency — technologies NOT used at the current job are a positive signal, so name them
- **Every side project links to both the code (GitHub) and the live site where possible.** Repos should have a polished README with screenshots. A company project links only when it is publicly reachable (internal admins and webviews have no link). If a live URL is a company dev/staging domain, verify it is publicly reachable — a dead link is worse than none. 푸드테크 디지털 통합 플랫폼 has no link by the user's choice (2026-12-06): the site is reachable but they judged it too thin to show, so do not add the link back. Indieblog links only the live site: its repository is private by the user's choice (2026-12-07), which is a normal choice for a service in operation. Do not flag the missing code link in a review, deduct for it, or suggest publishing the code; the portfolio carries the evidence and says the code is private
- Non-trivial open-source contributions or maintained OSS projects are worth their own bullet

### Skills Section (기술스택)

- **Format: category text lists, not proficiency bars.** Guide example: `Languages: HTML, CSS, JavaScript, TypeScript` / `Technologies: React, Next.js, Tailwind CSS, Jest, Storybook, Cypress, React Query, Yarn, webpack`. TIH format: `[Category]: [skills separated by "|"]`
- **Do NOT use skill bars, percentages, star ratings, or any self-assessed proficiency scale.** Neither guide uses them: the number is unverifiable, anything under ~70% reads as a weakness, and ATS cannot parse a bar. **Repo decision (2026-08-16)**: the original template's `.skill-bar` markup is retired; see Editing Guidelines for the replacement markup
- Keep at least one line each for Languages and Technologies. HTML, CSS, JavaScript must be in Languages ("otherwise there's something hugely wrong"); TypeScript belongs there too
- Do NOT list every technology touched — "two React-family frameworks beats a wall of React, Angular, Vue, Svelte, and Solid". Cap at 1–2 entries per category
- Guide's categories (1–2 entries each; not every category applies — include only the relevant ones): JavaScript libraries (React, Angular, Vue, Svelte), metaframeworks (Next.js, Gatsby, Nuxt, SvelteKit), state management (Redux, Flux, Jotai, Zustand, Relay), CSS (CSS Modules, Styled Components, Tailwind CSS, Sass, Less), CSS frameworks (Bootstrap, MUI, Chakra UI, Bulma), unit testing (Jest, Vitest, Storybook, Mocha, Jasmine, Karma), data fetching (GraphQL, tRPC, TanStack Query, SWR), integration testing (Cypress, Selenium, Puppeteer, WebdriverIO, Playwright), language tooling (Babel, TypeScript, Flow, ESLint), build tools — optional (webpack, Vite, Parcel, Gulp, Rollup, Browserify), package management — optional (npm, Yarn, pnpm)
- Selection criteria, in priority order: (1) appears in the target job listing and you have real experience with it, (2) architecture-influencing (React dictates the surrounding choices) rather than utility (Underscore/Lodash is swappable), (3) widely known or rapidly gaining popularity — shows you keep up with the ecosystem, and the company may be moving to it, (4) demonstrates breadth — never two technologies serving the identical purpose (few job listings ask for it, and it reads as a red flag); too many entries of one category makes your actual skills harder to read
- Only list what you can defend in an interview
- AI tooling (Claude Code) is a repo-specific addition not covered by the guides — keep it to a single "Tools" line. List only tools actually in daily use (Cursor dropped 2026-08). Protocols/specs like MCP are not skills — if there is real experience building MCP servers or similar, it belongs in an experience bullet with an outcome, not in the skills list
- **Tools the user uses, not infrastructure they provisioned (Repo decision 2026-12-09)**: the user confirmed that the company's AWS hosting (S3 + CloudFront), Jenkins, the CI runners, and the Sentry and SonarQube setups were provisioned by the infra team. So 기술스택 has no Infra or AWS line, and the "Backend" line holds only the Indieblog stack the user runs alone. The Tools line names what the user wrote or operated on top of that infrastructure: GitHub Actions (CI, quality-gate and PR-automation workflows at work, the Indieblog collector cron), Sentry (alert rules, error triage) and SonarQube (wiring the gate into CI, clearing issues). Bullets keep the same boundary: they may say the user chose static hosting, wrote the deploy script, set alert rules or passed a gate, never that the user built the hosting or installed a server. Not listed, by the interview rule above: Nest.js (the user is studying it) and FastAPI (used once, AI-built, at the AI_TOP_100 finals). Either can be added after the user ships something with it

### Keyword & ATS Strategy

- Use "프론트엔드" / "Front End" terminology consistently (job title, intro, experience entries) — recruiters and ATS search by these keywords, so sprinkle "Front End" across the resume where possible. If the official title was "Software Engineer" but the work was mostly front end, retitle as "Front End Engineer" / "Front End Software Engineer" / "Software Engineer (Front End)" (Korean: "프론트엔드 개발자") — only where truthful
- Mirror the language of the target job description in Skills, and repeat the same keywords naturally in Experience bullets. Some ATS weight a skill by frequency and by which section it appears in — but never keyword-stuff; a human reads it next
- Spell out abbreviations at least once (e.g., "Amazon Web Services (AWS)")
- To generalize across a role type: collect 3–5 job descriptions, run a word-frequency pass, and make sure the recurring keywords with real experience behind them appear in the resume
- Contact info: name at the very top; personal email; GitHub and personal site are good-to-haves. TIH also lists phone, city, and LinkedIn — **Repo decision**: this is a public web page, so phone/address are omitted; add them to the PDF export for a specific application if required. **Repo decision (2026-12-01)**: no profile photo either, for the same reason (personal data on a public page), and it carries nothing an ATS can read. TIH's contact-info list has no photo. `assets/img/profile.jpg` is kept for applications whose own form requires one; do not re-add it to `index.html`

### Format & Delivery (guide rules that apply when exporting this HTML resume to PDF)

- Front-end engineers are expected to have a keen sense of design, so a resume that is not visually neat reflects poorly on the candidate. It does not need to be fancy — just neat and visually pleasing
- Single column, common fonts (Arial, Calibri, Garamond, or the OS-installed Korean equivalent), 1–2 fonts total (at most one for headings and one for body), minimum ~11px/10pt body text
- The guide says to author in Word / Google Docs / Pages / LaTeX so ATS can parse the file, and to avoid design software (Figma, Canva, Photoshop). **Repo decision**: this semantic HTML page is the source of truth and browser print-to-PDF is the export path; that is only acceptable because the output is real text — never render text as images or rely on CSS-generated content to carry information
- Submit as PDF with **selectable text** — never a screenshot/image. When printing this page to PDF, run the "plain-text test": copy-paste the PDF into a .txt and check nothing is missing, garbled, or reordered
- Do not rely on headers/footers or decorative graphics to carry information (ATS may drop them)
- Under 5 years of experience: one page preferred, two maximum. **Repo decision (2026-12-01)**: this page prints 3 pages (2026-12-02); see One Compact Page

### Length & Density

- Everything written here is shown, so every addition still has to earn its place. Decide whether it is a top-level line (the claim, with its number) or a sub-bullet (the how). A project holds at most 2 sub-lines; adding one means dropping a weaker one to the portfolio (see One Compact Page)
- Less is more: a few strong, quantified achievements beat many average ones. Do not list everything just to show quantity
- The guide's emphasis is quantifying impact, not listing tasks — bullets that cannot show scale or outcome are candidates for rewriting with metrics first, trimming second
- Trim order when the page feels too long: (1) task-list bullets with no metric, (2) sub-bullets that restate the parent, (3) technology lists in parentheses that the 기술스택 section already carries

### Review Checklist

Run this before calling a content edit done:

- [ ] Every achievement bullet has a number (scale, %, time, count) or an explicit reason it cannot
- [ ] Every bullet starts with an action verb, active voice
- [ ] No em dash in the resume: `grep -c '—' index.html` prints 0
- [ ] No project appears in both 경력사항 and 사이드 프로젝트
- [ ] Skills: Languages + Technologies lines present, ≤ 2 per category, no proficiency bars, everything defensible in interview
- [ ] Every side project, and every public company project, has a live URL and/or GitHub link, and the link resolves
- [ ] "프론트엔드 / Front End" appears in title, intro, and each role
- [ ] 자기소개 starts with the role noun and is under ~50 words
- [ ] Every company project has a title (no period, no stack line), and its top-level line has a number (except the 텔로스 projects, see Company → Project Format)
- [ ] Printed to PDF, the text is selectable and the last page is not a lone footer (3 pages is the target, see One Compact Page)

## Editing Guidelines

When making content updates to the resume:

- **Section Wrapper Classes**:
  - Most sections use `<section class="resume-item experience">` with `.inner` div
  - Skills section is the ONLY exception: `<section class="resume-item skill">`
- **Date Formatting**: Use format `YYYY.MM - YYYY.MM` or `YYYY.MM - 진행중` for ongoing projects/jobs
- **Ongoing Projects**: Use `진행중` for projects still in progress (not completed)
- **Employment Duration**: When showing employment duration like "재직중(X년 Y개월)", calculate from start date to current date
- **Order**: Side projects are ordered by date (most recent first). Projects inside a company are ordered by strength of result (see Content Writing Guidelines → Company → Project Format)
- **Side Project Structure Pattern**:
  - Title: `<h3>Project Name</h3>`
  - URL: `<a class="company" href="URL" target="_blank">URL</a>`
  - No period (Repo decision 2026-12-03, see Company → Project Format)
  - Details: `<ul class="detail"><li>Main point<ul><li>Sub-point</li></ul></li></ul>`
- **Experience Structure Pattern**:
  - Company: `<h3>Company Name</h3>`
  - Position: `<h4 class="company">Position • Team Name</h4>`
  - Period with ongoing status: `<span class="date">YYYY.MM - <span class="now-working">재직중</span></span>`
  - Projects: `<ul class="work-projects">`, one `<li class="work-project">` per project holding
    - Title: `<h4 class="work-project-title">Project Name</h4>`
    - No period (Repo decision 2026-12-03). The title's 140px right padding in `style.css` dates from when a period sat there; it is harmless and can stay
    - Link line, public projects only: `<p class="work-project-meta"><a href="URL" target="_blank">domain</a></p>`. No stack list (see Content Writing Guidelines → Company → Project Format)
    - Details: `<ul class="detail"><li>Achievement<ul><li>Sub-point</li></ul></li></ul>`
  - Do not name these classes `project`: the `.project` rules in `style.css` belong to the retired template, and `.project ul li { font-size: 0 }` would hide the text
- **Certification/Education Pattern**:
  - Title: `<h3>Certification/Degree Name</h3>`
  - Issuer: `<h4 class="company">Organization Name</h4>`, for 대외활동 entries only. 자격증 entries are one line each (title + date, no issuer) since 2026-12-02: the issuers are well known and the second line cost vertical space
  - Date: `<span class="date">YYYY.MM</span>`
- **List Styling**: Use `<ul class="detail">` for main bullet points; nested `<ul>` automatically get circle bullets
- **Spacing Control**: Add `.add-margin-bottom` class to `<li>` elements when extra spacing needed between major items
- **No view-mode markup**: the two-mode classes (`career-only`, `only-full`, `only-compact`, `mode-link`) and the `<head>` script that read `?full` were removed 2026-12-01. Do not add them back (see Content Writing Guidelines → One Compact Page)
- **Skills List** (replaces the retired skill-bar markup): one `<li>` per category, `<h3>` for the category label and `<p class="skill-list">` for the comma-separated items — `<li><h3>Languages</h3><p class="skill-list">HTML, CSS, JavaScript, TypeScript</p></li>`. Never reintroduce `<div class="skill-bar">` / `style="width: XX%"`
- **HTML Validation Rules**:
  - Never nest heading tags (e.g., `<h3>` inside `<h3>`)
  - All URLs should have `target="_blank"` attribute
  - Always wrap contact list URLs in `<a>` tags with appropriate Font Awesome icon in `<span><i class="fa fa-*"></i></span>`
- **Date Logic Verification**:
  - Employment duration calculations must be accurate from start date to current date
  - 교육 shows the graduation month only (`2025.02`), with "졸업" in the title (Repo decision 2026-12-06): the user dropped the start year so the entry does not read as a ten-year enrollment. Do not restore the `2015.03 - 2025.02` period or the "(졸업)" suffix on the date
  - Certification dates must not be in the future
- **Footer Updates**: When a new year begins, update footer copyright year: `© YYYY`

