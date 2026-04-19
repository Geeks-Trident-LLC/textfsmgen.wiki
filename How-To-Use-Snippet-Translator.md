
The **Snippet Translator Tool** helps users quickly generate a TextFSMGen snippet and optional Python verification code. It provides an iterative workflow for translating raw text, refining the snippet, and validating the parsing logic.

---

## **Interface Overview**

The tool contains **four text areas**, each with a distinct purpose:

### **1. User Input Area**  
Where you paste or type raw text to be translated.

### **2. Snippet Output Area**  
Displays the generated TextFSMGen snippet.  
You can edit this snippet and re‑iterate translation to refine the result.

### **3. Read‑Only Code Area**  
Shows Python verification code, snippet keyword explanations, or error messages.

### **4. Read‑Only Result Area**  
Displays Python regex patterns or the output produced by the verification code.

---

## **Core Features**

### **Translate**
Converts the raw user input into a TextFSMGen snippet.

After translation, you receive:
- Generated TextFSMGen snippet (Area 2)  
- Snippet explanation (Area 3)  
- Python regex pattern (Area 4)

### **Generate**
Produces quick Python verification code so users can validate the snippet on their own system.

After generation, you receive:
- Python verification code (Area 3)  
- Actual verification result (Area 4)

### **Iterate**
Allows users to modify the snippet in Area 2 and re‑run translation logic.

Each iteration provides:
- Updated Python verification code  
- Updated verification result  

---

## **Settings Overview**

TextFSMGen includes **five settings** that help tailor the translation behavior.

---

### **1. Variable Checkbox**  
**Applies to:** Translate  
**Default:** ON  

Automatically generates variable names for snippet tokens.

**Example:**  
- ON -> `"next day"` -> `word(var_v0) word(var_v1)`  
- OFF -> `"next day"` -> `word() word()`

---

### **2. Surrounding Notation Checkbox**  
**Applies to:** Translate  
**Default:** OFF  
**Note:** Only works when **Group** is OFF.

Treats common prefix/suffix punctuation as text instead of tokens.

**Example:**  
- ON -> `"next day."` -> `word(var_v0) mixed_word(var_v1)`  
- OFF -> `"next day."` -> `word(var_v0) word(var_v1).`

---

### **3. Group Checkbox**  
**Applies to:** Translate, Generate, Iterate  
**Default:** OFF  

Determines how tokens are grouped:

- ON -> each line in the User Input Area becomes a single token  
- OFF -> whitespace‑separated tokens (only the first non‑empty line is supported)

**Example:**  
- ON -> `"next day"` -> `words(var_v0)`  
- OFF -> `"next day"` -> `word(var_v0) word(var_v1)`

---

### **4. Generic Checkbox**  
**Applies to:** Translate  
**Default:** ON  
**Note:** Only works when **Group** is ON.

Controls whether group quantities are translated as generic matchers.

**Example:**  
Samples: `["today", "next day"]`

- Generic ON + Group ON -> `words(var_v0)`  
  (matches one or more words)

- Generic OFF + Group ON -> `1_2_word(var_v0)`  
  (matches exactly one to two words)

---

### **5. Split Option**  
**Applies to:** Translate  
**Default:** `/`

Defines the separator used when splitting mixed tokens.

**Example:**  
- Split = `%` -> `"fe80::8025%5"` -> `mixed_word(var_v0)%digits(var_v1)`  
- Split = empty -> `"fe80::8025%5"` -> `mixed_word(var_v0)`
