---
name: clone-and-publish-websites
description: Automates the end-to-end process of cloning a template website, injecting targeted client data (logo, name, phone), and confidently deploying the new site live via GitHub and Vercel in a robust, non-interactive workflow.
---

# Clone and Publish Websites Skill

## When to use this skill
- When the user asks to "clone and deploy" a website for a new client.
- When generating franchise or agency websites that need immediate deployment.
- When combining data extraction, template customization, and live hosting into a single command sequence.
- When you need to avoid Vercel or GitHub CLI hanging issues during automated deployment.

## Context & Best Practices Integrated
This skill combines the logic from `cloning-websites`, `cloning-audio-websites`, and `github-vercel-publisher`, implementing key safety measures learned from previous errors:
1. **Vercel Interactive Hangs:** The `npx vercel deploy` command frequently hangs waiting for user prompts. Always use `npx -y vercel deploy --prod --yes` to force non-interactive execution.
2. **Vercel Authentication:** If Vercel is unauthenticated, running deployment commands will hang on browser code generation. Check authentication status first or ask the user to authorize using `npx -y vercel login`.
3. **GitHub CLI Path:** On Windows, `gh` and `git` may not be in the immediate PATH. Always prefix execution with `$env:PATH += ";C:\Program Files\Git\cmd;C:\Program Files\GitHub CLI";`.
4. **Robust Variable Replacement:** Use a combination of safe regex or explicit text replacement strings. Fallback to generic placeholders (e.g., `【社名】`, `000-0000-0000`) if source data is missing.

## Workflow

1. [ ] **Clone Template Directory**
   - Identify the source template and target directory name.
   - Run `Copy-Item -Path "<source>" -Destination "<target>" -Recurse -Exclude "node_modules", "dist", ".git"`

2. [ ] **Scrape & Extract Data**
   - Fetch the target URL using `apify-slash-rag-web-browser` or a Python script.
   - Extract: `Company Name`, `Logo URL`, `Phone Number`, `Primary Tagline/Brand Color`.

3. [ ] **Inject Content & Validation**
   - Replace old company names, meta tags, and contact details in `index.html` and core components (e.g., `src/App.tsx`).
   - Use `multi_replace_file_content` to accurately map old strings to new data.
   - Run a `grep_search` to ensure no traces of the original template name remain.

4. [ ] **Environment Authentication Check**
   - Run `$env:PATH += ";...;gh auth status"` to confirm GitHub is logged in.
   - *CRITICAL*: If unauthenticated, pause and ask the user to run `gh auth login` or `npx vercel login` manually. Do not proceed until they type "Done".

5. [ ] **Publish to GitHub**
   - Run the git init and commit sequence:
   ```bash
   $env:PATH += ";C:\Program Files\Git\cmd;C:\Program Files\GitHub CLI"
   git config --global user.name "AI Assistant" (if not set)
   git init
   git add .
   git commit -m "Initial website clone"
   git branch -M main
   gh repo create <target-directory-name> --public --source=. --remote=origin --push
   ```

6. [ ] **Deploy to Vercel**
   - Run the non-interactive Vercel deployment:
   ```bash
   npx -y vercel deploy --prod --yes
   ```
   - Parse the Vercel output to extract the live `Production: https://...` URL.

7. [ ] **Report Delivery**
   - Deliver the live Vercel URL and GitHub repository link to the user.

## Instructions
- Treat step 4 (Authentication Check) as a strict gate. Never assume Vercel or GitHub is authenticated if a new session has started.
- Ensure terminal commands are chained and explicitly run within the newly cloned directory (`Cwd` parameter in tool call).
