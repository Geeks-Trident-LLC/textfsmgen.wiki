Feature | TextFSM | TextFSMGen
------- | ------- | ----------
Purpose | Parse semi‑structured text (e.g., network CLI output) using templates | Automatically generate TextFSM templates from human‑readable snippets
Designed For | Network engineers, automation developers, anyone parsing CLI output | Developers, testers, QA teams, and engineers who want faster, easier template creation
Template Creation | Manual; requires regex knowledge and careful state design | Automatic; converts English‑style descriptions into full templates
Learning Curve | Moderate to high (regex + FSM concepts) | Low; focuses on natural‑language‑driven template generation
Output | Structured tables (lists of rows/records) | TextFSM templates + optional test scripts (pytest, unittest, standalone)
Usage Modes | Python API | CLI, GUI, programmatic API, and upcoming web version
Extensibility | Templates can be reused or shared | Supports custom builders, tabular parsing, and integration into other tools
Best For | Parsing workflows where templates already exist | Creating new templates quickly, standardizing team workflows, and reducing regex complexity


---

## 🧠 Summary

- TextFSM is the engine: a powerful, template‑driven parser for structured extraction.
- TextFSMGen is the accelerator: it `creates` those templates for you, turning natural‑language snippets into ready‑to‑use TextFSM templates and optional test scripts.
