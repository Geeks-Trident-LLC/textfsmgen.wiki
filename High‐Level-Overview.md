TextFSM Generator supports **two primary workflows** for generating TextFSM templates. Each workflow serves a different type of input and user experience.

---

## Free‑Form Workflow

The **Free‑Form workflow** is fully manual and gives users complete control.  
It is ideal when the user already understands the data and wants to craft a snippet from scratch.

In this workflow, the users:

- Analyze the raw text to understand its structure and the fields that need to be extracted.
- Apply field keywords (e.g., `word(...)`, `digits(...)`, `number(...)`) to mark the sub‑sections of text that should become extractable values.
- Iteratively refine the snippet until the generated template consistently produces the expected output.

```
+-----------+   manually  +---------+  refine until   +-----------+
| Free-Form |  -------->  | Snippet |  <----------->  |  TextFSM  |
|  Input    |     edit    +---------+      match      | Generator |
+-----------+                                         +-----------+
                                                            |
                                                   generate |
                                                            V
                                                 +------------------+
                                                 | TextTSM Template |
                                                 +------------------+
```

---

## Semi‑Structured Workflow

The **Semi‑Structured workflow** is more guided.  
Users start by identifying the type of semi‑structured data they have:

- **Category‑format data** (key–value or section‑based)  
- **Tabular data** (column‑aligned or row‑based)  

TextFSM Generator then:

1. **Users need to identify the input format**  
   Determines whether the raw text belongs to a **Category Format** or **Tabular Format**.

2. **Users need to configures the required parameters**  
   - **Category Format:** specify the key–value separator (e.g., colon, equals sign) and the expected number of pairs.  
   - **Tabular Format:** specify the total number of columns; depending on the table style, additional parameters guide how the engine performs translation.

3. **Translates and generates the snippet**  
   - **First Pass:** converts the raw text into a **generic snippet** based on the detected structure.  
   - **Second Pass:** the user refines and iterates on the snippet until it matches all expected outcomes.

4. **Generates the final TextFSM template**  
   Produces a fully structured, ready‑to‑use TextFSM template based on the refined snippet.

```
+-----------------+        +----------------------+    
| Semi-Structured |        | TextFSM Generator    |  refine until  +---------+
|     Input       | -----> +----------------------+ <------------> | Snippet |
+-----------------+        | Translate => Snippet |     match      +---------+
                           +----------------------+ 
                                      |
                                      | generate
                                      v
                             +------------------+
                             | TextFSM Template |
                             +------------------+
```

---

## Walk-Through Process
- ### Free-Form Data
- ### Semi-Structured Data - Category Format
- ### Semi-Structured Data - Tabular Format
 


