# ConquerStyles MCP server

[![MCP Badge](https://lobehub.com/badge/mcp/conquerstyles)](https://lobehub.com/mcp/conquerstyles)
[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-ishankakkar-conquerstyles-mcp-server-e6f83d6c/badge.svg)](https://www.tensorblock.co/mcp/servers/github-ishankakkar-conquerstyles-mcp-server-e6f83d6c)


One consistent style across everything your AI makes. All in one subscription.

ConquerStyles gives your AI everything to design, build, launch and run. A unique design crawler turns any website, codebase or document into your design system. More than 2,800 UI components, animations, motion effects, 3D scenes, UI kits and website templates are built to follow it: hero sections, carousels, cards, buttons, menus, forms, pricing tables, testimonials, galleries, data and charts, dashboards, infographics, text effects, scroll effects, micro-interactions, backgrounds, loaders and AI chat, with new designs added every week. Your presentations, documents, emails, social posts and launch videos share the same consistent style. After that, launch audits, website analytics, A/B testing, hosted forms, a built-in CMS, uptime monitoring, status pages and app releases take over, all from inside Claude, ChatGPT, Cursor and other AI tools.

No generic AI slop, no messy UI, no juggling multiple services and subscriptions.

ConquerStyles is a hosted remote MCP server: connect it to Claude, Claude Code, ChatGPT, Codex, Cursor, Google Antigravity, VS Code, Windsurf, Gemini CLI or any MCP client.

- **Design and style extractor:** a unique design crawler that extracts colours, fonts, type sizes, spacing, corners and motion from websites, codebases, GitHub repos, PowerPoint (PPT), Word documents, PDFs, brand books and screenshots. The result is a design system you can export as design tokens, Tailwind, shadcn/ui or Figma variables, and a design system generator makes one from scratch.
- **Design and style extractor:** a unique design crawler that extracts colours, fonts, type sizes, spacing, corners and motion from websites, codebases, GitHub repos, PowerPoint (PPT), Word documents, PDFs, brand books and screenshots. The result is a design system you can export as design tokens, Tailwind, shadcn/ui or Figma variables, and a design system generator makes one from scratch.
- **Design and build:** more than 2,800 UI components, animations, motion effects, 3D scenes, UI kits and website templates (more than 90 UI kits and website templates), with new designs every week: website components (hero sections, animated buttons, carousels, cards, menus, pricing tables, testimonials, forms, galleries, icons, tables, charts, infographics, colour palettes, AI chat), dashboards and admin screens, app screens, animations (scroll effects, micro-interactions, hover effects, 3D effects, particles, shaders, cinematic motion, page transitions, text effects such as a typing effect, loaders), website templates, landing pages and UI kits, as code for React, Vue, Svelte, Angular, Tailwind CSS, HTML and CSS; a design system of colours, fonts and design tokens from your website.
- **The everyday names:** animated button, typing effect, text animation, scroll effect, micro-interactions, parallax, hover effect, 3D card, glass effect, gradient background, image carousel, marquee, loading spinner, skeleton loader, custom cursor, mega menu, pop-up, cookie banner, login form, checkout page, pricing table, chatbot UI, countdown timer, before and after slider, photo gallery, dashboard, charts, infographics, timeline.
- **For any business or industry:** software and SaaS, online shops, real estate, restaurants, hotels, travel, fashion, beauty, health, fitness, finance, law firms, education, events, music, agencies, portfolios and nonprofits.
- **Create in one consistent style:** PowerPoint presentations, pitch decks, PDF documents, reports, proposals, invoices, brand guides, email newsletters, social media posts, ads, charts, infographics, launch videos and app store screenshots, made by your AI.
- **Launch:** launch audit (design, SEO, security and domain checks), WordPress and Shopify themes, website templates with a built-in CMS.
- **Grow:** website analytics (section-by-section reports, funnels, revenue by channel), A/B testing, hosted forms (contact, customer support, feedback, waitlist, newsletter).
- **Run:** uptime monitoring, alerts, status pages, domain and SSL expiry; app releases for desktop and mobile with auto-updates, licence keys, feature flags, beta testers and crash reports.
- **26 skills by their job:** build a landing page or website, make a pitch deck or PowerPoint, PDFs, emails and newsletters, a brand kit and brand guide, rebrand a website, social media posts, carousels and ads, charts and infographics, a WordPress theme, a Shopify theme, a mobile app theme, edit website content, add forms, analytics and A/B tests, run a launch check, watch uptime, release an app.

For developers, designers, founders, freelancers and agencies. **You need a ConquerStyles account; a free plan is enough to start.** Nothing is installed and no code or data ships to you beyond what your AI asks for.

```
https://mcp.conquerstyles.com/mcp
```

- Website: https://conquerstyles.com
- Docs: https://conquerstyles.com/docs/getting-started/
- Connect your AI: https://conquerstyles.com/mcp/
- Tool reference: https://conquerstyles.com/docs/mcp-tools/
- Official MCP Registry name: `com.conquerstyles/mcp`

This repository holds the public connection details of the server: this README, `server.json` and `glama.json`. The ConquerStyles service and catalog are not part of it.

---

## Contents

- [Skills and plugins](#skills-and-plugins)
- [What it covers](#what-it-covers)
- [Connect your AI](#connect-your-ai)
- [Tools](#tools)
- [How to use it](#how-to-use-it)
- [Example prompts](#example-prompts)
- [Quality: what your AI checks itself against](#quality-what-your-ai-checks-itself-against)
- [Output formats and integrations](#output-formats-and-integrations)
- [Analytics and A/B tests](#analytics-and-ab-tests)
- [Before launch](#before-launch)
- [Content](#content)
- [Ship Kit for apps](#ship-kit-for-apps)
- [Privacy and safety](#privacy-and-safety)
- [FAQ](#faq)
- [Support](#support)

---

## Skills and plugins

For some clients there is a package that brings this connection together with skills, step-by-step workflows for building, re-skinning, decks, documents, share images, launch checks and more. Look for ConquerStyles in the plugin or extension list of your client. Every other client gets the same workflows from the server, as prompts whose names begin with `skill-`.

---

## What it covers

| Area | What your AI can do |
|---|---|
| **Catalog** | Search website components (heroes, sections, backgrounds, motion, charts), signature heroes, multi-page templates, **site kits** for whole sites and **flow kits** for app screens, emails, legal pages and launch media. Every entry has a public preview page on conquerstyles.com. |
| **Styles** | Extract a style (colours, fonts, design tokens) from your website's or app's code, or from a look you show your AI; make a brand from nothing (palette, type pairing, wordmark, icon); save, version, rename and organise styles, per client if you work for several. |
| **Restyle** | Put any style on any piece or kit. Only colour and type values change; structure, scripts and motion stay exactly as made. Open-licence font files ship with the package. |
| **Build** | Collect pieces into collections and get a full build plan: base kit, pages, sections in order, the restyled code of each pick, swap options, gaps and the rules checklist, for HTML, React, Vue, Svelte or WordPress. |
| **Backend recipes** | Supabase recipes for auth, waitlists, contact and newsletter, billing and dashboard data: migrations, row-level security, seed data, tests, a typed client and billing handlers for Stripe, Paddle, Polar and others. |
| **Self-checks** | Page checks, change checks with style drift, and domain checks. All are advice for your AI, never a gate. |
| **Launch pictures and films** | Your AI draws the share images, icons, store screenshots and launch films itself, in your style, on your side. ConquerStyles gives the style, the designed frames (the Launch media kit) and the step-by-step skills; it makes no pictures or films on its servers. |
| **Hosted forms** | Contact, newsletter, waitlist (with referral codes and place in line) and generic forms for static sites, with spam protection and CSV export. |
| **Analytics and A/B tests** | Privacy-first, cookie-free analytics that knows which catalog section is which, and tests that swap a weak section for another piece or compare two headlines. |
| **Uptime** | Checks on your site, alerts, domain and certificate expiry, and a public status page in your style. |
| **Ship Kit** | Update feeds, staged rollouts, a kill switch, offline licence keys, flags, beta testers and crash reports for desktop and mobile apps. |
| **Exports** | Design tokens, Tailwind, DESIGN.md, Figma, Framer, Webflow, mobile app themes, Office templates, a shareable style guide, builder paste-ins and agent rule packs. A kit in your style also comes as a WordPress theme. |
| **Account** | Account status, connected apps, saved items, collections, community pieces, notifications, weekly drops, docs search and feedback. |

**Not every tool is on from the start.** To keep your AI's tool list short, it begins with the design tools. Analytics and forms, Launch, Uptime and Ship are groups you turn on in the ConquerStyles app, under Connect your AI. Some tools and exports depend on your plan, and taking an item for the first time takes credits. Your AI can ask `account_status` at any time what your account has, what an item takes and what is left.

---

## Connect your AI

There are two ways to sign in:

- **OAuth sign-in** for apps that support it (claude.ai, Claude Desktop, ChatGPT). Give the app the address and sign in to ConquerStyles when asked. No key needed.
- **A key** for coding tools, sent as `Authorization: Bearer <key>`. Sign in at https://conquerstyles.com/mcp/ and choose **Create a key**. The key is shown once: keep it like a password and never commit it. You can revoke it at any time.

Every tool needs a signed-in account. Without one you can look at every entry on conquerstyles.com.

Below, put your key where it says `YOUR_KEY`.

### claude.ai and Claude Desktop

Open the Connectors directory, search for **ConquerStyles** and choose Connect. Or: Settings → Connectors → Add custom connector, address `https://mcp.conquerstyles.com/mcp`. Sign in to ConquerStyles when asked.

### ChatGPT

Settings → Apps and Connectors → Advanced → turn on Developer mode → Create. Enter `https://mcp.conquerstyles.com/mcp`, choose OAuth and sign in to ConquerStyles.

### Claude Code

macOS and Linux:

```
claude mcp add --transport http --scope user conquerstyles https://mcp.conquerstyles.com/mcp --header "Authorization: Bearer YOUR_KEY"
```

Windows PowerShell (PowerShell splits `--header`, so use `add-json`):

```
claude mcp add-json --scope user conquerstyles '{\"type\":\"http\",\"url\":\"https://mcp.conquerstyles.com/mcp\",\"headers\":{\"Authorization\":\"Bearer YOUR_KEY\"}}'
```

Check with `/mcp` in Claude Code.

### Codex

Codex reads the key from an environment variable, so it never sits in a file.

```
codex mcp add conquerstyles --url https://mcp.conquerstyles.com/mcp --bearer-token-env-var CONQUERSTYLES_KEY
```

Then set `CONQUERSTYLES_KEY` (macOS: `echo 'export CONQUERSTYLES_KEY="YOUR_KEY"' >> ~/.zshrc`; Linux bash: `~/.bashrc`; Windows: `setx CONQUERSTYLES_KEY "YOUR_KEY"`) and open a new terminal. Check with `codex mcp list`.

### Cursor

One click: [Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=conquerstyles&config=eyJ1cmwiOiJodHRwczovL21jcC5jb25xdWVyc3R5bGVzLmNvbS9tY3AiLCJoZWFkZXJzIjp7IkF1dGhvcml6YXRpb24iOiJCZWFyZXIgWU9VUl9LRVkifX0%3D), then replace `YOUR_KEY` in Cursor Settings → MCP. Or add to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "conquerstyles": {
      "url": "https://mcp.conquerstyles.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

### VS Code (Copilot agent mode)

Create `.vscode/mcp.json` in your project (or run **MCP: Open User Configuration** for every project). VS Code asks for the key once and keeps it in its secure store.

```json
{
  "servers": {
    "conquerstyles": {
      "type": "http",
      "url": "https://mcp.conquerstyles.com/mcp",
      "headers": { "Authorization": "Bearer ${input:conquerstyles-key}" }
    }
  },
  "inputs": [
    { "type": "promptString", "id": "conquerstyles-key", "description": "ConquerStyles key", "password": true }
  ]
}
```

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`, then press Refresh in the MCP panel:

```json
{
  "mcpServers": {
    "conquerstyles": {
      "serverUrl": "https://mcp.conquerstyles.com/mcp",
      "headers": { "Authorization": "Bearer YOUR_KEY" }
    }
  }
}
```

### Gemini CLI

Add the server (macOS and Linux):

```
gemini mcp add --scope user --transport http conquerstyles https://mcp.conquerstyles.com/mcp --header "Authorization: Bearer YOUR_KEY"
```

On Windows, add an `mcpServers` block with `"httpUrl": "https://mcp.conquerstyles.com/mcp"` and the same header to `%USERPROFILE%\.gemini\settings.json`. Check with `/mcp`.

### Lovable, v0, Bolt, Replit and other app builders

Where the builder lets you add a custom MCP server or connector, give it `https://mcp.conquerstyles.com/mcp` with OAuth or your key. Where it does not, ask any connected AI for a paste-in: `export_style` with `kind: "paste-in"` and `target` set to `lovable`, `v0`, `bolt`, `replit`, `figma-make`, `stitch`, `framer` and others returns your style cut to fit that builder's instruction box.

### Any other MCP client

Use the streamable HTTP transport at `https://mcp.conquerstyles.com/mcp` with an `Authorization: Bearer YOUR_KEY` header, or OAuth where the client supports it.

**Check it works:** ask your AI *"List the ConquerStyles tools you can use."* If they are missing, check the key is current and the address ends in `/mcp`.

---

## Tools

Tools your account cannot use are left out of your AI's list. A tool can be switched off for a time; its description then says so, and the skills name another way.

### Catalog

| Tool | What it does |
|---|---|
| `find` | Search pieces, signature heroes, templates, kits, motion and palettes in plain words; returns a varied shortlist with previews to choose from. With a style, the closest kits come first. |
| `get` | The exact files of one entry, with its token map (which variables each colour and type role sets) and slots (sample copy and images to replace). A large package comes as a file list, fetched in a few calls. |
| `restyle` | The same entry in your style; only colour and type values change. Also as a WordPress theme or plugin. |
| `list_templates` | Older listing of templates and signature heroes; `find` covers it. |
| `get_template` | Older delivery of a template or signature hero; `get` covers most. |
| `community_list` | Browse community-made pieces, newest first. |
| `community_submit` | Submit your own piece to the community library, after a preview and your yes. |
| `community_report` | Report a community piece that breaks the rules. |

### Styles and brands

| Tool | What it does |
|---|---|
| `style_from_code` | Save a style from the code of a site or app you have: stylesheets, a Tailwind config or a component library's theme. Says which name each value was read from. |
| `style_from_file` | Save a style from a brand book, brochure or deck (PDF, DOCX, PPTX), an HTML export, or one to three pictures. Can be switched off for a time. |
| `crawl_design` | Read a public website in a browser and measure its design: colours, fonts, type sizes, spacing, corners and motion. Starts the reading and returns an id. |
| `style_from_site` | Save a style from a finished reading of a site's design. |
| `crawl_status` | Status of a site reading, by its id. |
| `crawl_result` | Read a finished site reading and its recorded design summary. |
| `reference` | Measure pictures or a PDF as a style reference. |
| `reference_judged` | Save the choices made on such a reference as a style. |
| `get_definitions` | The definitions of the choices of a reference. |
| `extract_image` | Measure pictures: palette, tone, grain, negative space and more. |
| `make_brand` | A brand from nothing: palette in light and dark, type pairing, outlined SVG wordmark, square icon and BRAND.md, saved as a style. |
| `save_style` | Save a style object you edited by hand. |
| `get_style` | Read a saved style's values and spec. |
| `list_styles` | List saved styles. |
| `new_version` | A new version of a style with changes; the earlier one is kept. |
| `rename_style` | Rename a saved style. |
| `delete_style` | Delete a saved style for good (built pieces are unchanged). |
| `list_clients` | Your clients and the styles kept for each, so "use Acme's style" just works. |
| `export_style` | A style as files for other tools. See [Output formats](#output-formats-and-integrations). |

### Collections and building

| Tool | What it does |
|---|---|
| `collections` | List your collections, open one, or list pieces you liked. |
| `get_collection` | One collection: purpose, style, base kit, pieces per slot, your picks and fit notes. |
| `collection_add` | Add a piece or kit to a collection. |
| `collection_remove` | Take one out. |
| `build_from_collection` | The full build plan: pages, sections in order, restyled code per pick, swap options, gaps, site-wide finish and the rules checklist. |
| `post_collection_results` | Record the built page's address on the collection. |
| `backend_recipe` | A Supabase recipe for auth, waitlist, contact-newsletter, billing or dashboard-data. Nothing is applied for you and no database credentials are asked for. |
| `content_model` | The content model of a site that keeps its words in a content file: every field with label, type, limit and current value. |
| `content_edit` | Edit that content file from a plain request, without touching the design. |

### Checks

| Tool | What it does |
|---|---|
| `check_page` | Check a page's HTML and CSS against the copy and design rules; each fail names the element and a fix. |
| `check_changes` | Compare a changed page with the one before: new and fixed problems, and style drift with the nearest token. Send the text of both; it opens no address. |
| `check_image` | Check a picture against a style that was made from pictures. |
| `launch_check` | Launch readiness from 0 to 100 with a fix per check (group Launch). Can be switched off for a time. |
| `launch_audit` | The longer audit, with the phone layout, speed and broken links (group Launch). Can be switched off for a time. |
| `domain_doctor` | DNS, HTTPS, mail records and headers, each fail naming the exact record to add (group Launch). |

### Analytics, forms and A/B tests (group Analytics and forms)

| Tool | What it does |
|---|---|
| `analytics_sites` | List your sites, each with its tag. |
| `analytics_add_site` | Add a site; returns the tag and where it goes. |
| `analytics_check_install` | See whether the tag is on the live site and visits arrive. |
| `analytics_note` | Mark a change on a site's timeline. |
| `analytics_report` | One site's report: traffic, sources, sections, funnels, scroll and click maps, vitals, revenue and more. |
| `analytics_insights` | A short ranked list of what to fix. |
| `propose_swap` | Catalog pieces to try in place of a weak section. |
| `start_ab_test` | Test a section against another piece, or two values such as headlines. Cookie-free split. |
| `ab_test_status` | Read your tests, each with a plain verdict. |
| `conclude_ab_test` | End a test and get the winner's files or value. |
| `forms` | List your hosted forms for static sites, or read one: the endpoint and a ready HTML form. |
| `forms_create` | Make one. A spam-protection key is entered in the app, never in a chat. |
| `forms_update` | Change one's settings. |
| `form_submissions` | Read or export what a form received. |

### Uptime (group Uptime)

| Tool | What it does |
|---|---|
| `uptime_checks` | List a site's checks with their state. |
| `uptime_add_check` | Add a check. |
| `uptime_update_check` | Change or pause one. |
| `uptime_remove_check` | Delete one with its history. |
| `uptime_run_check` | Run one now. |
| `uptime_settings` | Read the alert settings. |
| `uptime_alerts` | Set where alerts go. |
| `uptime_status_page` | Read the status page's settings. |
| `uptime_status_page_set` | Publish, change or take down the status page. |
| `domain_expiry` | When the domain and the certificate run out. |

### Ship Kit (group Ship)

| Tool | What it does |
|---|---|
| `ship_apps` | List your apps with their update feeds, or read one. |
| `ship_app_create` | Add an app. |
| `ship_app_update` | Change an app's minimum version, kill switch, trials and download page in your style. |
| `ship_release` | Read a release, the release notes and the package-manager files. |
| `ship_release_publish` | Publish a release. |
| `ship_release_update` | Steer a release: staged rollout, pause, yank, notes. |
| `ship_licences` | Read an app's offline-checked licence keys. |
| `ship_licence_issue` | Issue a licence key. |
| `ship_licence_update` | Change, revoke or restore a key. |
| `ship_licence_admins_update` | Add or remove who manages a team licence. |
| `ship_payments_set` | Connect the payment provider, so that purchases issue licences. |
| `ship_flags` | Read feature flags and remote config. |
| `ship_flag_set` | Set a feature flag or remote config value. |
| `ship_flag_delete` | Delete one. |
| `ship_testers` | List beta testers. |
| `ship_tester_invite` | Invite a beta tester. |
| `ship_tester_revoke` | End a tester's access. |
| `ship_health` | Crash groups, launches, downloads and adoption from opt-in reports. |

### Account and help

| Tool | What it does |
|---|---|
| `account_status` | Plan, credits left, what an item takes and what your account does not have. |
| `connections_list` | Your keys and connected apps with when each was last used (never shows a secret). |
| `my_items` | List or read pieces you saved to your account. |
| `save_my_item` | Save your own piece of code as a private item. |
| `notifications` | Your notifications, newest first. |
| `whats_new` | Weekly drops and the changelog. |
| `docs_search` | Search the docs and guides. |
| `send_feedback` | Send feedback to the ConquerStyles team. |

Full inputs for every tool: https://conquerstyles.com/docs/mcp-tools/

---

## How to use it

1. **See where you stand.** `account_status` says what your account has and what is left.
2. **Set the style once.** Read it from your website's code (`style_from_code`) or make one (`make_brand`). For a site or a picture you can only look at, your AI writes down its colours, faces and corner radius as a short stylesheet and sends that. If the look is not yours, say `is_own_brand: false`: it is then followed without copying brand assets or exact fonts.
3. **Start from a kit, not a blank page.** `find` with your `style_id` puts the closest kits first. `get` returns the files as made, `restyle` the ones your style changes.
4. **Fill slots, keep structure.** Replace the copy and images marked as slots with real content. Keep the structure, scripts and motion; change look only through the style's tokens.
5. **Use one style everywhere.** Pass the same `style_id` (or `client`) to `restyle` and `start_ab_test`, and as `id` to `export_style`. Share images, icons and films are drawn by your AI from the values in `get_style`.
6. **Check, fix, recheck.** Run `check_page` on what you built, and `check_changes` with your `style_id` on what you changed, with the old page as the baseline.
7. **Measure and improve.** Add analytics with `analytics_add_site`, read `analytics_insights`, and swap weak sections with `propose_swap` → `start_ab_test` → `conclude_ab_test`.
8. **Ask before spending.** If a reply asks for a yes (`needs_confirm`), tell the user the cost and what is left, and send `confirm: true` only after they agree. A refusal is final for that call: finish with what is free or already yours and say what was left out.

Tips for your AI:

- When a reply says `complete: false`, call again with `file` set to each line of `fetch_plan`.
- `client: "Acme"` works in place of a `style_id` on most style tools.
- Every check is advice. Report what is still wrong instead of hiding it.
- Unsure how something works? `docs_search` answers from the docs.

---

## Example prompts

- "Use ConquerStyles. Save the look of this project's stylesheet as *Studio*. Then build me a landing page for a ceramics school from the closest kit, in that style."
- "I have no brand yet. Make one for a bike repair shop called Spoke, show me three wordmark options, and save the one I pick."
- "Here are two screenshots of our brand book. Save that look as my style and write it into the project as a Tailwind v4 theme."
- "Find a pricing section with a calm, editorial mood and restyle it to my saved style as a React component."
- "Add a sign-in, empty, loading and error screen to my app from a flow kit, restyled to Acme's style."
- "Give me the Supabase recipe for a waitlist with referral codes, and a hosted waitlist form I can drop into the kit."
- "Check the pages you just built with `check_page`, fix every problem, then check again."
- "Compare the page I changed with the version before and tell me what got worse, including any style drift."
- "Is my site ready to launch? Check it and give me the fixes as code."
- "Draw the share images, favicons and manifest for these five pages in my style, then make a 20-second launch film from the Launch media kit."
- "Which section on my homepage are people leaving at? Propose a replacement and start an A/B test."
- "Change the six-week course price to 260 and add a changelog entry for the new export."
- "Export my style as an agent pack for Cursor so it follows the style without the server."
- "Set up update feeds and licence keys for my Tauri app and publish 1.2.0 to 10 percent of users."

---

## Quality: what your AI checks itself against

ConquerStyles does not gate or grade your work on a server. It delivers a self-sufficient style plus a rules checklist, and your AI checks its own output against them and fixes what fails. Every check returns the element, a plain fix, and the tool or catalog piece that helps.

**The three rules nothing gets past**

1. **The layout holds** at phone, tablet, laptop and desktop widths (390, 768, 1024 and 1440 px): no overlaps, no sideways scroll, edges that line up, comfortable tap targets.
2. **Text stays readable**: contrast holds in light and dark, on every colour the style uses.
3. **Nothing is a placeholder**: no grey boxes or filler text. Every part shows real content, or it is not drawn.

**The usual AI look, kept to a budget**: not banned, used only where it earns its place:

- no default gradient text or glowing buttons unless the style is built on them;
- plain words: stock marketing phrases and vague button labels are flagged;
- motion with a reason, not faded onto every section;
- eyebrow labels, italic accents and pill badges only where the style or you ask for them, one way of stressing words, and no layout repeated down the page.

**Style fidelity** (`check_changes` with a style): colours, faces, radius and spacing off the style's tokens or spacing grid are reported as drift, each with the nearest token to use.

---

## Output formats and integrations

Code comes as HTML, CSS and JS, with **React**, **Vue 3** (script setup) and **Svelte 5** (runes) components where the catalog has them. `restyle` with `format: "wordpress"` gives a kit in your style as a **WordPress block theme**, or one section as a block-pattern plugin. `export_style` turns a style into:

| Target | What you get |
|---|---|
| **Design tokens** | DTCG tokens and app tokens; every token carries a use line and a do-not line |
| **Tailwind** | a v4 `theme.css` with an `@theme` block and the other mode as a `data-theme` override, plus a v3 config |
| **DESIGN.md** | the whole style as one Markdown file |
| **Figma** | Tokens Studio JSON for Figma variables and styles, light and dark, with a roles map |
| **Framer** | colour and text styles, light and dark, a tokens code component, and a paste-in for Framer's AI |
| **Webflow** | variables and utility classes, to enter in the Variables panel |
| **Mobile app themes** | Expo, NativeWind, Uniwind, Unistyles, Tamagui and Flutter `ThemeData`, light and dark; also from a kit's own look |
| **Builder paste-ins** | the style cut for v0, Lovable, Bolt, Figma Make, Stitch, Framer, Replit, Cursor, Windsurf, Copilot, Aider, Continue, Cody or a chat |
| **Agent pack** | an offline bundle plus the rule files coding agents read on their own, for Claude, Codex, Cursor, Cline, Copilot, Windsurf and Gemini |
| **Offline bundle** | STYLE.md, definitions, tokens and CSS, and the checklist in one bundle |
| **Style guide** | a page that shows the style drawn as its own guide, with a public link if you want one |
| **Office** | Word templates and starters, PowerPoint templates and a pitch deck that also imports into Google Slides |

Backend and services: Supabase recipes; billing handlers for Stripe, Stripe managed payments, Paddle, Polar and a Lemon Squeezy migration (Next.js route handlers and Cloudflare Workers); hosted forms with optional Cloudflare Turnstile; Google Search Console in analytics.

---

## Analytics and A/B tests

Privacy-first analytics with one script tag and no cookies, built to know your design: reports name the catalog section people reach, leave or rage-click at.

- **Traffic**: pages, sources, channels (including AI assistants), countries, cities, regions, networks, devices, landing and exit pages, three-step paths, realtime.
- **Behaviour**: section funnels, scroll maps, click maps by screen width, rage and dead clicks, form field drop-off (field names only), web vitals, returning visitors.
- **Search and AI**: Google Search Console queries and landing pages, SEO site checks, AI crawler visits and AI-assistant referral trends.
- **Revenue**: revenue, MRR and churn, net revenue, revenue by first and last channel and by section and A/B variant, from Stripe, Paddle, Lemon Squeezy, Freemius, Gumroad, Polar, Shopify and many other providers, or a webhook or CSV. Channel earnings, affiliate platforms, a built-in `?ref=` tracker and deal-site reports.
- **Change notes**: restyles, content edits and tests file a note on the site's timeline, so reports show before and after.
- **Close the loop**: `analytics_insights` → `propose_swap` → `start_ab_test` → `ab_test_status` → `conclude_ab_test`. The winner comes back as restyled files.

---

## Before launch

Your AI goes through the pages with `check_page` and a list of its own: titles, descriptions, share pictures, icons, robots.txt, the sitemap, the 404 page, links, and the page at phone width. `domain_doctor` looks at the domain and its mail records. When `launch_check` and `launch_audit` are switched on, they do the first part in one go, with a score and a fix for every finding. Pages behind a sign-in are never read.

---

## Content

Some templates keep their words, prices, lists and pictures in `content/content.json` with a model in `content/model.json`, apart from the design files. For those your AI uses `content_model` to see every field and `content_edit` to change content from a plain request ("set the contact email to hi@example.com", "add a blog post about glazing"). Every value is checked against the model, and no keys or passwords are taken. On any other site your AI changes the words in the pages themselves and compares the result with the page before. The server never writes to your repository.

---

## Ship Kit for apps

For Electron, Tauri, Expo and React Native, Capacitor, Flutter desktop and native macOS apps: update feeds per platform, stable and beta channels, staged rollouts that grow over the same devices, pause and yank, a minimum version and a kill switch; offline-checked licence keys with device limits, leases, grace days, trials and team licences; payment webhooks (Stripe, Paddle, Lemon Squeezy, Gumroad, Freemius, Polar, Dodo) that issue keys on purchase and revoke them on refund; flags, beta testers, a download page in your style; and opt-in crash reports and launch stats that identify no one.

---

## Privacy and safety

- Read-only on the web: checks never submit anything and never read pages behind a sign-in.
- No credentials held for your services: database recipes and billing handlers are returned for you to apply. A key another service needs is entered by you in the ConquerStyles app, never given to your AI.
- Analytics is cookie-free; crash reports and launch counts are opt-in, with random install ids kept only as a daily hash.
- `connections_list` shows your keys and connected apps but never a secret. Revoke a key or connected app at any time from your workspace.
- What ConquerStyles receives: your requests and usage records; the styles, items and collections you save; the text or pictures your AI sends to be read or checked; what visitors type into a hosted form you add; and what you set up for analytics, uptime and Ship. In full: the [privacy policy](https://conquerstyles.com/legal/privacy/).

---

## FAQ

**What is ConquerStyles?**
A hosted MCP server: website components, templates and UI kits, a design system to put on all of them, and the launch audit, analytics, A/B testing, hosted forms, uptime monitoring and app releases to run what your AI builds.

**Is it "my brand's" design system?**
It is one consistent style across everything you and your AI make. You may have no brand yet (use `make_brand`), work with a client's style, or keep many styles for many clients. The same style then flows into sites, app screens, share images, exports and decks.

**Do I install anything?**
No. You connect your AI to the hosted server. No code or data ships to you beyond the files your AI asks for.

**Which AI tools work?**
Any MCP client: claude.ai, Claude Desktop, Claude Code, ChatGPT, Cursor, Codex, VS Code, Windsurf, Gemini CLI and more. App builders without MCP support can use a paste-in from `export_style`.

**Does restyling change the layout or motion?**
No. Only colour and type values change. Structure, scripts and motion stay exactly as made.

**Can I use it without signing in?**
No tool runs without an account. A free account is enough to connect, search and take the free set of items, and every entry can be seen on conquerstyles.com without one.

**Does it block my AI from shipping?**
No. Every check is advice. Your AI reads the rules checklist, checks its own work and fixes what fails.

**Can I take a style outside ConquerStyles?**
Yes: export it to tokens, Tailwind, DESIGN.md, Figma, Framer, Webflow, mobile app themes, Office templates, or an agent pack your coding tools read on their own.

**A tool I expected is missing. Why?**
Ask your AI to run `account_status`. It may be in a group you have not turned on, not part of your account, or switched off for a time.

**What does it cost?**
There is a free plan, and paid plans for more: see the pricing page of the ConquerStyles website.

**What's new?**
New pieces and kits arrive in weekly drops. Ask your AI to run `whats_new`, or see https://conquerstyles.com/drops/.

---

## Questions and answers

**How do I connect ConquerStyles to Claude?** Add ConquerStyles from Claude's connector directory, or add the MCP server address https://mcp.conquerstyles.com/mcp as a custom connector, and sign in once. Claude Code can install the ConquerStyles plugin with its skills.

**How do I connect ConquerStyles to ChatGPT?** Add the MCP server address https://mcp.conquerstyles.com/mcp in ChatGPT's plugins and sign in once. A plugin for ChatGPT and Codex is coming to OpenAI's directory.

**How do I connect ConquerStyles to Cursor, VS Code, Google Antigravity or Gemini CLI?** Add the MCP server address, or install the ConquerStyles extension for VS Code, the plugin for Google Antigravity or the extension for Gemini CLI, and sign in once.

**What can Claude, ChatGPT or Cursor do with ConquerStyles?** They can find website components and templates and show previews, write the code in your style for React, Vue, Svelte, Tailwind CSS or HTML, extract a style from your website, make presentations, PDF documents, emails and social media graphics, run a launch audit, read your website analytics, create hosted forms, watch uptime and release desktop and mobile apps.

**How do I extract the design system of a website?** Give your AI the website's address. The ConquerStyles design crawler reads the design in detail: colours, fonts, type sizes, spacing, corners and motion. The result is saved as a design system that Claude, ChatGPT or Cursor can use, and that you can export as design tokens, Tailwind, shadcn/ui or Figma variables.

**Which skills does the ConquerStyles plugin add to Claude and ChatGPT?** It adds 26 skills. They build landing pages and websites, pitch decks, PDFs, emails, brand kits, brand guides, social media posts, ads, charts, WordPress and Shopify themes and mobile app themes, and they run launch checks, forms, analytics, A/B tests, uptime monitoring and app releases.

**Which industries does ConquerStyles have website designs for?** For any business: software and SaaS, online shops, real estate, restaurants, hotels, travel, fashion, beauty, health, fitness, finance, law firms, education, events, music, agencies, portfolios and nonprofits. Your AI puts each design into your colours, fonts and words.

**Can AI make animated buttons, scroll effects and 3D effects for my website?** Yes. ConquerStyles gives Claude, ChatGPT, Cursor and other AI tools ready animated buttons, scroll animations, hover effects, 3D effects and page transitions as code for React, Vue, Svelte, Tailwind CSS and HTML.

**What is an MCP server for design?** It is a connection that gives an AI tool design knowledge and tools it does not have by itself. ConquerStyles is an MCP server with website components, templates, UI kits and design systems, so an AI tool builds from real designs in one consistent style.

**How do I stop AI from making every website look the same?** Give the AI a design system and real components. With ConquerStyles your AI uses your saved colours and fonts and professionally designed components instead of inventing a generic look.

**Can AI build a landing page in my own style?** Yes. ConquerStyles extracts the style from your website's code or a screenshot, and your AI builds the landing page with components and templates in those colours and fonts.

**Why choose it over other component libraries?** Component libraries stop at the code, and analytics, forms, uptime and release tools are separate products. Here your AI builds with components and templates, launches, measures and monitors inside the tool you already use. One subscription in place of several, with a free plan.

---

## Support

support@conquerstyles.com · https://conquerstyles.com · Published by BuyLifetimeApps

The files in this repository are MIT licensed. The ConquerStyles service and catalog are not part of this repository.
