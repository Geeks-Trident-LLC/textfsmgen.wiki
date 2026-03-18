## High‑Level Overview

TextFSM Generator supports **two primary workflows** for generating TextFSM templates. Each workflow serves a different type of input and user experience.

---

### Free‑Form Workflow

The **Free‑Form workflow** is fully manual and gives users complete control.  
It is ideal when the user already understands the data and wants to craft a snippet from scratch.

In this workflow, the user:

- analyzes the raw text  
- organizes the expected output  
- manually edits and refines the snippet  
- iterates until the generated template matches the expected result  

```
+-----------+   manually    +---------+   refine until    +-----------+   generate    +----------+
| Free-Form |  --------->   | Snippet |  <------------->  |  TextFSM  |  ---------->  | TextFSM  |
|  Input    |     edit      +---------+      match        | Generator |               | Template |
+-----------+                                             +-----------+               +----------+
```

---

### Semi‑Structured Workflow

The **Semi‑Structured workflow** is more guided.  
Users start by identifying the type of semi‑structured data they have:

- **Category‑format data** (key–value or section‑based)  
- **Tabular data** (column‑aligned or row‑based)  

TextFSM Generator then:

1. Analyzes the structure  
2. Automatically produces a **generic snippet**  
3. Allows the user to tweak and iterate until the snippet matches all expected outcomes  
4. Generates the final TextFSM template  

```
+-----------------+        +----------------------+    refine until    +---------+
| Semi-Structured | -----> |  TextFSM Generator   |  <---------------> | Snippet |
|     Input       |        |  Generate => Snippet |       match        +---------+
+-----------------+        +----------------------+ 
                                           |
                                           |      generate
                                           v
                                   +----------------------+
                                   |   TextFSM Template   |
                                   +----------------------+
```

---

