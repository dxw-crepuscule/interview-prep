# Interview Prep

An interview preparation skill that generates questions, spoken answers, and detailed analysis across five areas, tailored to a company, business, role, and job description.

The skill instructions and generated answers are in Chinese by default. This repository contains the reusable skill only; it does not include personal resumes, work history, project materials, or generated interview records.

## What it covers

| Area | Fixed questions | Dynamic questions |
| --- | ---: | ---: |
| Role analysis and competency fit | 3 | 2 |
| Business understanding and development | 2 | 3 |
| Company analysis | 5 | 2 |
| Competitor companies and businesses | 4 | 2 |
| AI opportunities for business development | 4 | 2 |
| **Initial total** | **18** | **11** |

Every question includes a spoken answer designed for roughly 2–3 minutes of practice and a detailed analysis with reasoning, supporting evidence, practical actions, and relevant sources. Dynamic questions are AI-generated predictions, not verified interview questions from the target company.

## Install in your interview workspace

This version is designed as a **project-local Codex skill**. Run these commands from the root of your interview preparation workspace:

```bash
mkdir -p .agents/skills
git clone https://github.com/dxw-crepuscule/interview-prep.git .agents/skills/interview-prep
```

The resulting layout must be:

```text
your-interview-workspace/
  .agents/skills/interview-prep/
    SKILL.md
    agents/openai.yaml
```

The skill resolves the workspace root from that location. Do not install this version in a global skills directory without adapting its workspace resolution.

It can use relevant personal materials from these optional workspace folders:

- `01_个人定位/` — professional positioning
- `02_工作经历/` — work experience
- `03_项目案例库/` — project case studies
- `04_简历库/` — resumes

You may also provide your background directly in the conversation. Missing personal evidence is identified rather than invented. The skill requires an agent with local file access and web research tools for current company and industry information.

## Use

In your workspace, ask:

```text
请使用 $interview-prep 做面试前准备：
公司：
业务：
岗位名称：
JD：
```

One invocation prepares all five areas. All generated questions and answers go into a single local file:

```text
06_面试题库/面试前准备问答总库.md
```

The file is created on first use and organized by company and role. Repeated preparation adds dated records while preserving earlier versions. The skill creates clickable navigation for company groups and individual records.

## Revisit and extend

```text
回看某公司某岗位的准备记录。
修改某公司某岗位某日期记录中的 F3-03 答案。
把这道题加入第三部分固定题：……
```

Reading previous records does not automatically rewrite them or refresh their research date. Adding a fixed question updates the skill template for future runs; older records are only changed when requested. The initial count of 29 questions increases as fixed questions are added.

## Research and answer standards

- Verify current claims using web research, prioritizing primary sources.
- Focus on the last 90 days for recent developments; identify any expanded time window.
- Separate verified facts, analytical judgments, proposals, and evidence gaps.
- Distinguish internal group products, affiliated companies, and external partners.
- Ground personal answers in the candidate's actual experience.
- Connect AI recommendations to previously identified business problems, with measurable goals, validation methods, and practical limitations.
- Keep all preparation records local; uploading generated records is not part of the skill's workflow.

## Validation status

The skill's metadata, fixed-question coverage, dynamic-question counts, and local output conventions have been checked. A complete end-to-end run using a real company and job description has not yet been performed.
