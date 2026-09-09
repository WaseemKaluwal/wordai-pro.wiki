# ⚡ Welcome to the WordAI Pro Wiki

Welcome to the official documentation and user guide for **WordAI Pro** — the premier, zero-server AI Copilot, Academic Research Assistant, and Document Automation Studio engineered specifically for **Microsoft Word** (Word Online, Windows Desktop, macOS, and iPad).

---

## 📑 Wiki Directory & Quick Navigation

| Topic | Description | Link |
| :--- | :--- | :--- |
| 🚀 **Quick Start & Sideloading** | Get up and running in Word within 60 seconds (No installs required). | [Jump to Section](#-quick-start--sideloading-guide-60-seconds) |
| 🤖 **AI Providers Setup (BYOK)** | Connect to 12 frontier providers (Gemini, OpenAI, Claude, DeepSeek, Groq, Ollama). | [Jump to Section](#-ai-provider-configuration-12-providers--byok) |
| ✏️ **In-Place Canvas Copilot** | Rewrite, shorten, expand, and polish highlighted text directly on the Word page. | [Jump to Section](#%EF%B8%8F-in-place-canvas-copilot-ctrl--shift--e) |
| 📋 **28 Document Frameworks** | Skeletons, AI Smart-Drafting, and compliance audits for academic & business docs. | [Jump to Section](#-document-frameworks-studio-28-frameworks) |
| 🎯 **10 Executive CV / Resumes** | ATS-compliant, role-tailored CV templates (Banking, Teaching, Tech, Legal, Healthcare). | [Jump to Section](#-executive-cv--career-studio-10-specialized-templates) |
| 🪄 **AI Humanizer & Voice Studio** | Eliminate robotic AI clichés with the 98% human originality engine & Writing DNA cloner. | [Jump to Section](#-ai-humanizer--writing-dna-studio) |
| 🎓 **Citations & Bibliography** | Discover 250M+ scholarly papers and append formatted bibliographies (APA, MLA, IEEE). | [Jump to Section](#-academic-citation-engine--auto-bibliography) |
| 📊 **Table Studio** | Convert unstructured data, metrics, or comparisons into native styled Word tables. | [Jump to Section](#-text-to-native-word-table-studio) |
| 🔒 **Privacy & Offline Setup** | 100% client-side security architecture and air-gapped local AI via Ollama. | [Jump to Section](#-privacy-architecture--local-offline-ai-ollama) |
| ⌨️ **Keyboard Shortcuts** | Master all global hotkeys for frictionless document workflows. | [Jump to Section](#%EF%B8%8F-keyboard-shortcuts-reference) |
| ❓ **Troubleshooting & FAQ** | Solutions to common manifest, network, and formatting questions. | [Jump to Section](#-troubleshooting--frequently-asked-questions) |

---

## 🚀 Quick Start & Sideloading Guide (60 Seconds)

WordAI Pro runs completely in Microsoft Word without requiring Node.js, command lines, or administrator rights.

### Method 1: Microsoft Word Online (Free & Instant)
1. Open **[office.com](https://www.office.com)** in any browser (Chrome, Edge, Safari, Firefox) and open a document.
2. In the top ribbon, click **Insert** $\rightarrow$ **Add-ins** $\rightarrow$ **My Add-ins**.
3. In the top-right corner of the dialog, select **Upload My Add-in**.
4. Browse and select the **`manifest.xml`** file from your local `WordAI Pro` folder (or download it from this repository).
5. The purple **WordAI Pro** icon will appear on your ribbon. Click **Open WordAI Pro** to launch the copilot.
6. Click **⚙️ Settings** at the top of the sidebar, choose your provider (e.g. **Google Gemini** or **Groq**), paste your API key, and click **Save Settings**.

> [!TIP]
> **Completely Free Setup:** You can get a free API key with 15 requests per minute from [Google AI Studio](https://aistudio.google.com/). No credit card is required.

### Method 2: Microsoft Word Desktop (Windows / macOS)
1. Place `manifest.xml` in a shared local folder on your computer.
2. Open Microsoft Word $\rightarrow$ **File** $\rightarrow$ **Options** $\rightarrow$ **Trust Center** $\rightarrow$ **Trust Center Settings...** $\rightarrow$ **Trusted Add-in Catalogs**.
3. Add your folder's UNC path or URL to the trusted catalogs and check **Show in Menu**.
4. Restart Word, open **Insert** $\rightarrow$ **Add-ins** $\rightarrow$ **Shared Folder**, and select **WordAI Pro**.

---

## 🤖 AI Provider Configuration (12 Providers — BYOK)

WordAI Pro is strictly **BYOK (Bring Your Own Key)**. You communicate directly with the AI providers from your browser sandbox without any middleman servers:

| Provider | Recommended Model | Pricing / Limits | Best For |
| :--- | :--- | :--- | :--- |
| **Google Gemini** | `gemini-2.0-flash` | **Free tier available** (AI Studio) | Ultra-fast writing, high token window, general tasks |
| **Groq Cloud** | `llama-3.3-70b-versatile` | **Free tier available** (500+ tok/s) | Instant generation, instant canvas rewriting |
| **OpenAI** | `gpt-4o`, `o3-mini` | Pay-per-token API | Complex reasoning, high-stakes executive analysis |
| **Anthropic** | `claude-3-5-sonnet` | Pay-per-token API | Academic elegance, nuanced prose, sophisticated tone |
| **DeepSeek** | `deepseek-chat`, `deepseek-reasoner` | Extremely low cost | Deep logic, math, long-form academic research |
| **Ollama (Local)** | `llama3.2`, `deepseek-r1` | **100% Free & Offline** | Confidential corporate, medical, or legal documents |
| **OpenRouter** | `meta-llama/llama-3.3-70b` | Unified aggregator | Access to 200+ models under one unified balance |
| **Mistral AI** | `mistral-large-latest` | Pay-per-token API | Multilingual accuracy and structured compliance |

---

## ✏️ In-Place Canvas Copilot (`Ctrl + Shift + E`)

WordAI Pro writes, rewrites, and inserts directly onto the Microsoft Word document canvas in real time:

1. Highlight any sentence, paragraph, or section in your Word document.
2. Press **`Ctrl + Shift + E`** (or click the **⚡ Popup** button in the sidebar).
3. The floating glassmorphic Copilot appears displaying:
   - The selected text snippet & real-time word count.
   - **7 Instant Transformation Chips**:
     - `✏️ Rewrite`: Rephrases the text with improved flow and clarity.
     - `✨ Improve`: Elevates vocabulary, conciseness, and impact.
     - `🔍 Fix Grammar`: Corrects punctuation, agreement, and spelling silently.
     - `➖ Shorten`: Trims word count by 30–40% without losing core ideas.
     - `➕ Expand`: Elaborates arguments with structural detail and context.
     - `💼 Formal`: Converts conversational tone to corporate/academic prose.
     - `☕ Casual`: Converts rigid technical phrasing into approachable copy.
   - **Direct Custom Prompt Input**: Give custom commands like *"Rephrase in passive voice"* or *"Add bullet points"*.
4. Review the result using the **3-Way Switcher**:
   - **Preview Mode**: Clean rendered output.
   - **Redline Diff Mode**: Highlights removed phrases in strikethrough red and new phrasing in green.
   - **Side-by-Side Mode**: Compares original and revised text in synchronized panels.
5. Click **⚡ Replace Selection** to update the document canvas, or click **↩️ Undo** if you want to restore the original text.

---

## 📋 Document Frameworks Studio (28 Frameworks)

Never start with an empty page. The Framework Studio provides 28 end-to-end scaffolds divided into 5 enterprise domains:

### 1. 🎓 Academic & Scientific (6 Frameworks)
- **Research Proposal:** Aims, significance, theoretical framework, methodology, timeline, and budget.
- **Thesis / Dissertation (5 Chapters):** Full structure covering Introduction, Literature Review, Methodology, Findings, and Discussion.
- **PRISMA Systematic Review:** Protocol-compliant synthesis with identification, screening, eligibility, and inclusion matrices.
- **IMRaD Journal Article:** Standard structure for peer-reviewed journal submission.
- **Scientific Lab Report:** Hypotheses, variables, apparatus, procedures, calculations, and error analysis.
- **Academic Case Study:** Problem statement, environmental scan, alternatives, and evaluation metrics.

### 2. 💼 Business & Strategy (6 Frameworks)
- **Executive Business Plan:** Value proposition, market analysis, operations, and financial models.
- **Harvard Business Case Analysis:** Root-cause analysis, stakeholder impact, decision matrices, and risk plans.
- **Project Charter & SOW:** Objectives, scope boundaries, RACI matrices, deliverables, and sign-offs.
- **Standard Operating Procedure (SOP):** Step-by-step sequential workflows with quality audits.
- **Quarterly Business Review (QBR):** OKR retrospectives, revenue metrics, and strategic roadmaps.
- **Enterprise White Paper:** Problem landscape, technical deep-dive, and strategic business case.

### 3. ⚖️ Legal & Governance (3 Frameworks)
- **Mutual Non-Disclosure Agreement (NDA):** Confidentiality carve-outs, IP ownership, return of materials, and governing law.
- **Master Services Agreement (MSA):** Statement of work protocols, indemnification, warranties, and liability caps.
- **Privacy Policy & GDPR/CCPA Notice:** Data controllers, lawful basis, user subject rights, and cookie disclosures.

### 4. 📢 Marketing & Public Relations (3 Frameworks)
- **AP-Style Press Release:** Standard news agency structure with boilerplate, dateline, and media contacts.
- **Go-To-Market (GTM) Plan:** ICP definition, channel distribution, pricing strategy, and launch timeline.
- **Executive Crisis Communication Plan:** Holding statements, stakeholder prioritization, and escalation trees.

---

## 🎯 Executive CV & Career Studio (10 Specialized Templates)

Each template features an industry-specific executive summary, specialized core competency taxonomy, quantifiable Google XYZ bullet points, and clean 2-column tables:

1. 🏦 **Banking & Financial Services CV:** Credit risk underwriting, Basel III ratios, AML/KYC compliance, and core banking platforms (Finacle, T24).
2. 👩‍🏫 **Teaching & Education CV:** Differentiated instruction (IEP/504), backward curriculum design (UbD), LMS mastery, and student outcome metrics.
3. 🏥 **Healthcare & Clinical Specialist CV:** Acute patient care, triage protocols, EHR systems (Epic, Cerner), JCAHO standards, and HIPAA compliance.
4. 💻 **Tech & Software Engineering CV:** Microservices, cloud architecture (AWS/GCP), CI/CD automation, and two-column technical skills matrix.
5. 💼 **Executive Leadership & Management Resume:** P&L stewardship ($50M+), digital transformation, M&A integration, and Board governance.
6. 📊 **Accounting, Audit & Corporate Finance Resume:** CPA/ACCA compliance, US GAAP/IFRS technical reporting, SOX 404 controls, and ERP (SAP S/4HANA).
7. 📢 **Sales, Digital Marketing & Growth Resume:** High-quota pipeline closing ($10M+), CAC/LTV payback optimization, and SEO/SEM funnel scaling.
8. 🛠️ **Product & Agile Project Manager Resume:** Strategic product roadmaps, PRD authoring, RICE feature prioritization, and sprint velocity.
9. ⚖️ **Legal Counsel & Corporate Attorney CV:** Commercial contract drafting, M&A due diligence, regulatory counseling, and Bar credentials.
10. 🎓 **Academic Scholar & Faculty CV:** Peer-reviewed publications in APA, grant funding ($1M+), doctoral mentorship, and university appointments.

---

## 🪄 AI Humanizer & Writing DNA Studio

WordAI Pro solves the issue of robotic-sounding AI outputs:

* **AI Cliché Eliminator:** Identifies and replaces overused AI transition words (*"delve into"*, *"testament to"*, *"rich tapestry"*, *"furthermore"*, *"in conclusion"*, *"moreover"*).
* **Burstiness & Rhythm Polish:** Alternates sentence length dynamically between punchy single-clause statements and compound complex thoughts to match natural human writing cadence.
* **Originality Rating Scorecard:** Evaluates generated passages and returns an interactive **98% Human Scorecard** with vocabulary variation metrics.
* **Personal Writing DNA:** Paste 200–500 words of your own authentic writing into **Writing DNA Studio**. The engine analyzes your sentence structure, vocabulary tier, and formality profile, saving a persistent persona that guides all future generations.

---

## 🎓 Academic Citation Engine & Auto-Bibliography

* **Real Scholarly Works (250M+ Papers):** Queries the live **OpenAlex Scholarly Database** and **Crossref DOI Registry** to find real peer-reviewed papers with authentic DOIs, eliminating AI hallucinated citations.
* **5 Academic Citation Standards:** Generates perfect in-text citations and reference list items in:
  - **APA 7th Edition**
  - **MLA 9th Edition**
  - **Harvard Referencing**
  - **Chicago Manual of Style (17th Ed.)**
  - **IEEE Style**
* **1-Click Document Bibliography Insertion:** Click **"Append to Bibliography"** to automatically search for or create the `# References` heading at the very end of your open Word document and insert the formatted citation with proper hanging indents.

---

## 📊 Text to Native Word Table Studio

Say goodbye to poorly aligned plaintext tables:

1. Select any unstructured text, comma-separated list, comparison data, or schedule in Word.
2. Open **Table Studio** in the WordAI Pro sidebar.
3. Choose a styling theme:
   - **Corporate Indigo:** Indigo headers (`#4f46e5`) with slate borders.
   - **Executive Slate:** Charcoal headers (`#1e293b`) with clean zebra-striping.
   - **Emerald Financial:** Forest green headers (`#059669`) with subtle shading.
4. Click **Convert & Insert Table**. WordAI Pro structures the data and inserts an authentic Microsoft Word table directly into your page.

---

## 🔒 Privacy Architecture & Local Offline AI (Ollama)

WordAI Pro is engineered from the ground up for strict confidentiality:

* **Zero Cloud Databases & Zero Telemetry:** WordAI Pro does not operate a user database, telemetry tracker, or logging proxy.
* **Direct Client-to-API Communication:** Every request travels directly from Microsoft Word in your browser to your chosen provider via TLS-encrypted HTTPS.
* **100% Air-Gapped Local AI via Ollama:**
  For classified, financial, healthcare, or proprietary corporate documents:
  1. Download and install [Ollama](https://ollama.com/) on your workstation.
  2. Open your terminal and run:
     ```bash
     ollama run llama3.2
     ```
  3. In WordAI Pro **Settings**, set:
     - **Provider:** `Ollama (Local)`
     - **Base URL:** `http://localhost:11434/v1`
     - **Model:** `llama3.2` (or `deepseek-r1:latest`)
  4. Now, all document processing runs 100% locally on your computer's CPU/GPU with **zero internet traffic leaving your device**.

---

## ⌨️ Keyboard Shortcuts Reference

| Shortcut | Action | Where It Works |
| :--- | :--- | :--- |
| **`Ctrl + Shift + E`** | **Open In-Place Copilot Popup** | Anywhere in Word or Taskpane |
| **`Ctrl + Shift + R`** | **Quick Rewrite Selection** | Word Document Canvas |
| **`Ctrl + Shift + S`** | **Quick Summarize Selection** | Word Document Canvas |
| **`Ctrl + Shift + I`** | **Quick Improve Selection** | Word Document Canvas |
| **`Ctrl + Shift + G`** | **Trigger Main AI Generation** | WordAI Pro Taskpane |
| **`Ctrl + Shift + D`** | **Toggle Dark Mode / Light Mode** | Taskpane & Popup |
| **`Ctrl + Shift + H`** | **Open History & Presets Drawer** | Taskpane |
| **`Escape`** | **Dismiss Modal or Popup** | Global |

---

## ❓ Troubleshooting & Frequently Asked Questions

<details>
<summary><strong>Q1: Why did the Word ribbon icon show a generic broken picture?</strong></summary>

**Answer:** If Word was sideloaded with an older manifest that had incorrect icon paths, it displays a fallback placeholder icon. In the latest `manifest.xml`, icon URLs point to `https://waseemkaluwal.github.io/wordai-pro/assets/icon-32.png` (HTTP 200 OK). Re-upload `manifest.xml` under **Insert** $\rightarrow$ **Add-ins** $\rightarrow$ **Upload My Add-in** to refresh the logo.
</details>

<details>
<summary><strong>Q2: Why does WordAI Pro not leave raw asterisks (**) in Word?</strong></summary>

**Answer:** WordAI Pro includes a proprietary **Markdown-to-Word HTML Parser (`markdownToRichWordHtml`)**. It converts markdown into Word-compliant semantic HTML before insertion. Word natively parses this into authentic Word bold styles (`<strong>`), real heading styles, bullet hierarchies, and table grids.
</details>

<details>
<summary><strong>Q3: Can I use WordAI Pro on Word for Mac or Word on iPad?</strong></summary>

**Answer:** Yes. WordAI Pro uses the universal Microsoft Office Add-in JavaScript API (`WordApi 1.3+`), making it fully compatible across Word on Windows, Word on Mac, Word Online, and Word on iPad.
</details>

<details>
<summary><strong>Q4: Where are my API keys saved?</strong></summary>

**Answer:** API keys are stored exclusively in your browser/Word sandbox's encrypted local storage (`localStorage`). They are never saved to any external database or server.
</details>

---

<p align="center">
  <b>WordAI Pro — Built for Students, Researchers, and Professionals Worldwide</b><br>
  <sub>For issues and feature requests, visit the <a href="https://github.com/waseemkaluwal/wordai-pro/issues">GitHub Issues</a> tracker.</sub>
</p>
