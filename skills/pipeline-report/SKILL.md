---
name: pipeline-report
description: Write a hiring status report across a company's published easy.jobs jobs. Use when someone asks how hiring is going, for a pipeline summary, or for a weekly recruiting update.
---

# Hiring pipeline report

1. If the company is unclear, use `list_companies` and ask which one is meant.
2. Get the totals with `get_company_stats` and `get_job_stats`.
3. List the published jobs with `list_jobs`.
4. For each job with applicants, get the stages with `get_job_pipeline`.
5. Report the overall numbers first, then for each job: candidates per stage, where candidates are piling up, and whether it expires soon or has no applicants.

Rules:

- Use only numbers the tools returned. If a tool is refused because of the plan or a permission, say so.
- Refer to candidates by application id, not by name, unless asked.
- Change nothing in easy.jobs.
