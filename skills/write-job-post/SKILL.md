---
name: write-job-post
description: Write a job post and save it as a draft in easy.jobs. Use when someone wants to create a job, write a job description, or reuse an existing job post.
---

# Write a job post

1. Ask only for what is missing: title, location or remote, employment type, seniority, must-have skills, salary range, application deadline.
2. If the user wants the style of an existing job, read it with `get_job`. To start from an easy.jobs template, use `list_job_templates`.
3. Write a summary, responsibilities, requirements, nice-to-have and benefits. Use inclusive language and leave out requirements the role does not need.
4. Show the text and change it until the user is happy.
5. Look up the category, skills and location with `list_job_categories`, `list_job_skills` and `list_countries`, `list_states`, `list_cities`.
6. Call `create_job` without `confirm` and show the preview. Call it again with `confirm: true` only after the user agrees.

Rules:

- `create_job` saves a draft. Tell the user it is not public yet.
- Publish with `publish_job` only when the user asks for it, again with the preview first.
- Do not invent a salary, benefits or company facts.
