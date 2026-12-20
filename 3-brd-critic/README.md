# BRD Critic

Reviews a sample refund automation Business Requirements Document (BRD) with NotebookLM. Each AI finding was checked against the BRD text, and unsupported findings were corrected or rejected.

## Key finding
The BRD cannot be built as written. It has no measurable objective, no Finance approval threshold, no notification trigger and no audit requirement. Without a threshold, developers cannot build the approval rule.

## Process
1. Uploaded the BRD to NotebookLM and checked the source with a test summary.
2. Ran three prompts: conflicts, missing rules, and untestable language.
3. Checked each output against the BRD. Several AI rewrites contained invented targets and values, so they were replaced with bracketed decisions for stakeholders to set.
4. Reviewed optional outputs (user stories and Section 7 assumptions). One assumption presented an unresolved decision as settled, so it was reworded.

## Contents
- `source/refund_automation_BRD.docx`: the sample BRD, with intentional gaps
- `outputs/Project3_Issue_Log.csv`: 13 verified issues, with BRD location, priority and stakeholder question
- `outputs/01` to `05`: NotebookLM records with verdicts
- `outputs/Project3_BRD_Critic_Portfolio.docx`: full write-up, including testable rewrites, acceptance criteria and interview stories

## About the document
The BRD is a **sample created for practice**. The issues describe that document, not a real project. Rewrites keep bracketed placeholders where stakeholder decisions are needed.

## Tools
NotebookLM · Microsoft Word · Excel
