# Personal Website Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a GitHub Pages personal portfolio site for Zhao Zhixin using academicpages as the base template.

**Architecture:** Use the academicpages Jekyll structure and customize configuration, author data, navigation, pages, portfolio entries, images, and downloadable files. Keep the site mostly content-driven so it remains easy to maintain on GitHub Pages.

**Tech Stack:** Jekyll, academicpages, Markdown, YAML, GitHub Pages, Bundler where available.

---

## File Structure

- `_config.yml`: site title, author profile, contact links, repository URL, locale, and navigation settings.
- `_data/navigation.yml`: top-level navigation for About, Experience, Projects, and CV.
- `_pages/about.md`: homepage profile, skills, representative projects, education, and contact.
- `_pages/experience.md`: internship experience content from the resume.
- `_pages/cv.md`: CV summary and downloadable resume link.
- `_portfolio/*.md`: project pages for Campus Assistant, Xiaozhi AI Alarm, WhatsApp automation, and irrigation robot.
- `images/profile.png`: copied headshot from the resume source.
- `files/resume.pdf`: copied original resume PDF.
- `README.md`: short maintenance note for the personalized site.

### Task 1: Initialize Academicpages Template

**Files:**
- Create or populate: repository root

- [ ] **Step 1: Fetch the academicpages template**

Run:

```powershell
git clone https://github.com/academicpages/academicpages.github.io.git .
```

Expected: the repository root contains `_config.yml`, `_pages`, `_portfolio`, `_data`, `Gemfile`, and academicpages theme files.

- [ ] **Step 2: Check repository status**

Run:

```powershell
git status --short
```

Expected: clean template state or only local documentation files if they were created before cloning.

### Task 2: Add Personal Assets

**Files:**
- Create: `images/profile.png`
- Create: `files/resume.pdf`

- [ ] **Step 1: Copy the headshot**

Run:

```powershell
Copy-Item -LiteralPath D:/python/Auto-CV/images/you.png -Destination images/profile.png -Force
```

Expected: `images/profile.png` exists and renders as the site profile photo.

- [ ] **Step 2: Copy the resume PDF**

Run:

```powershell
Copy-Item -LiteralPath D:/python/Auto-CV/resume.pdf -Destination files/resume.pdf -Force
```

Expected: `files/resume.pdf` exists and can be downloaded from the CV page.

### Task 3: Configure Site Identity

**Files:**
- Modify: `_config.yml`
- Modify: `_data/navigation.yml`

- [ ] **Step 1: Update site configuration**

Set the author name to `赵止信`, title to `赵止信 | AI Agent & Full-Stack Portfolio`, avatar to `/images/profile.png`, email to `1935724779@qq.com`, GitHub username to `Jason76789`, and locale to `zh-CN`.

- [ ] **Step 2: Update navigation**

Keep only the key portfolio navigation entries:

```yaml
main:
  - title: "About"
    url: /
  - title: "Experience"
    url: /experience/
  - title: "Projects"
    url: /portfolio/
  - title: "CV"
    url: /cv/
```

### Task 4: Replace Primary Pages

**Files:**
- Modify: `_pages/about.md`
- Create or modify: `_pages/experience.md`
- Modify: `_pages/cv.md`

- [ ] **Step 1: Write the About page**

Include a concise Chinese profile, core skill groups, featured project links, education, and contact details.

- [ ] **Step 2: Write the Experience page**

Include the two internships:

```text
东莞市守望境达科技有限公司（实习），软件工程师，2026.3 - 2026.6
广东省仝智机器人有限公司（实习），AI智能体测试工程师，2025.7 - 2025.8
```

- [ ] **Step 3: Write the CV page**

Include a short CV summary and a download link:

```markdown
[下载完整简历 PDF](/files/resume.pdf)
```

### Task 5: Replace Portfolio Entries

**Files:**
- Modify or create: `_portfolio/campus-assistant.md`
- Modify or create: `_portfolio/xiaozhi-alarm-mcp.md`
- Modify or create: `_portfolio/whatsapp-feishu-automation.md`
- Modify or create: `_portfolio/irrigation-robot.md`

- [ ] **Step 1: Remove unrelated sample portfolio entries**

Delete academicpages demo entries from `_portfolio` so the project page only shows Zhao Zhixin's projects.

- [ ] **Step 2: Add Campus Assistant**

Create a portfolio entry with title `小智AI校园助手（Campus Assistant）`, project dates `2025.7 - 2026.2`, technologies `FastAPI, FastMCP, React 19, TypeScript, Capacitor, WebSocket, ESP32`, and repository link `https://github.com/Jason76789/campus-assistant`.

- [ ] **Step 3: Add Xiaozhi AI Alarm**

Create a portfolio entry with title `小智AI闹钟`, project dates `2026.1 - 2026.2`, technologies `MCP, ESP32, hardware timer, OLED/LCD, audio codec`, and repository link `https://github.com/Jason76789/xiaozhi-alarm-mcp`.

- [ ] **Step 4: Add WhatsApp automation**

Create a portfolio entry with title `WhatsApp客服聊天记录自动化抓取与飞书多维表格入库系统`, project dates `2026.3 - 2026.5`, technologies `Playwright, Feishu API, Windows scheduled tasks, data cleaning, upsert`, and repository link `https://github.com/Jason76789/wa`.

- [ ] **Step 5: Add irrigation robot**

Create a portfolio entry for the competition project with title `灌溉机器人运动控制与多传感器协同系统`, dates `2024.9 - 2024.12`, and award `全国大学生信息安全与对抗技术竞赛智能安全赛道全国三等奖`.

### Task 6: Clean Template Content

**Files:**
- Modify: `_pages/*.md`
- Modify: collections such as `_publications`, `_talks`, `_teaching` if present

- [ ] **Step 1: Remove or hide unused academic sections**

Disable or clear demo publications, talks, teaching, and unrelated sample data from visible navigation.

- [ ] **Step 2: Update README**

Replace template README content with a short note that this is Zhao Zhixin's personal website based on academicpages.

### Task 7: Validate

**Files:**
- Inspect: generated site files

- [ ] **Step 1: Search for template placeholders**

Run:

```powershell
rg "academicpages|Your Name|Name Surname|Teaching|Talks|Publications|Portfolio item" .
```

Expected: no visible placeholder content remains in active pages.

- [ ] **Step 2: Build if Ruby/Bundler is available**

Run:

```powershell
bundle exec jekyll build
```

Expected: site builds successfully into `_site`.

- [ ] **Step 3: If Bundler is unavailable, verify file-level output**

Run:

```powershell
Test-Path _config.yml; Test-Path _pages/about.md; Test-Path _pages/experience.md; Test-Path _pages/cv.md; Test-Path images/profile.png; Test-Path files/resume.pdf
```

Expected: all checks return `True`.
