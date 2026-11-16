# Job Search by Develop21 — Claude Plugin

Job Search by Develop21 is a job search planner and application tracker for Claude. With it, Claude searches for jobs across Indeed, LinkedIn, company careers pages and more, gathers new ones into one shortlist, and tracks each job you pursue through applications, interviews and offers.

It starts with your Career Profile. Claude builds it from your resume or CV and your conversation: experience, strengths, skills, target roles, career goals and more. It loads every time, so you never start over.

The Career Chat adds your stories. You take three short questionnaires on your Dashboard, on your interests, work styles and work values. Then you tell Claude about each role, and your stories are matched to standard occupations, skills, keywords and industries. Your Insights show the occupations matched to your work, your skill scores, your keywords and what your occupation pays.

Develop21 builds precise searches for the job search connectors you add, such as Indeed, ZipRecruiter and Dice. It also builds searches on LinkedIn, HiringCafe, USAJOBS and Naukri that you capture with the Develop21 Chrome extension, reads the careers pages of companies on your watchlist, and takes in forwarded job alerts.

You pick the jobs worth a look, and Claude reviews your fit honestly, in both directions: are you right for the job, and is the job right for you? Every job you take forward stays in your tracker. See the Dashboard demo at https://mcp.develop21.ai

Resumes and cover letters are tailored job by job, in the employer's language, from your own words. Truthful reframing only, never invented experience. A free Pangram AI-writing check shows whether a document reads as yours.

Develop21 never applies for you or contacts employers. Sensitive content is encrypted at rest (AES-256-GCM), and we don't sell your data or use it for ads. Your account is free within storage limits. Develop21 Storage at $4.95/month removes them and adds the Insights comparisons with the job market.

This is the official Claude plugin for [Develop21](https://develop21.ai). It bundles:

- **The Develop21 connector** (`.mcp.json`) — a remote MCP server at `mcp.develop21.ai` that keeps your career profile, saved jobs, and documents, and carries Develop21's method for each task. Connecting creates your free account inside the OAuth flow — no forms, no card.
- **The career-coach skill** (`skills/develop21-career-coach/`) — teaches Claude when and how to use the connector: profile building, job search planning and execution, honest job-fit reviews, resumes and cover letters in the employer's language, application tracking.

## Install

**claude.ai and the Claude apps:** open Customize, search for "Job Search by Develop21" and add the plugin, then connect. The guided steps are at [develop21.ai/start](https://develop21.ai/start).

**Claude Code:** run `/plugin`, find Job Search by Develop21 in the directory and install it.

To try it straight from source: `claude --plugin-dir ./claude-plugin` from a clone of this repository.

## Your data

Your career record lives in your Develop21 account, not in this plugin. View, download, or delete everything at [mcp.develop21.ai/account](https://mcp.develop21.ai/account). [Terms](https://develop21.ai/terms) · [Privacy](https://develop21.ai/privacy).

## Support

[support@develop21.com](mailto:support@develop21.com) — this repository is the published mirror of the plugin source, so issues and questions by email, please.

## O*NET

This plugin's service includes information from the O*NET Career Exploration Tools by the U.S. Department of Labor, Employment and Training Administration (USDOL/ETA). Used under the CC BY-ND 4.0 license. O*NET® is a trademark of USDOL/ETA.
