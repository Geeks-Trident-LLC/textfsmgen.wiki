## **Sample**

Suppose the user wants to extract the **assigner name**, the **dividend**, and the **divisor** from the following text using a Python regex pattern:

```
result = 3/4

or 

result = 3.1/4.5

or

result = -3.1/-4.5
```

---

## **Expected Result**

The parsed output should look like this:

```python
# when sample is "result = 3/4"
{'name': 'result', 'divident': '3', 'divisor': '4'}

# when sample is "result = 3.1/4.5"
{'name': 'result', 'divident': '3.1', 'divisor': '4.5'}

# when sample is "result = -3.1/-4.5"
{'name': 'result', 'divident': '-3.1', 'divisor': '-4.5'}
```

---

## **Translate**

The current Snippet Translator settings (also the default settings) are:

- **Variable:** ON  
- **Surrounding Notation:** OFF  
- **Group:** OFF  
- **Generic:** ON  
- **Split Separator:** `/`

Translating the samples `"result = 3/4"`, `"result = 3.1/4.5"`, and `"result = -3.1/-4.5"` produces the following snippets:

```
# when sample is "result = 3/4"
word(var_v0) = digits(var_v1)/digits(var_v2)

# when sample is "result = 3.1/4.5"
word(var_v0) = number(var_v1)/number(var_v2)

# when sample is "result = -3.1/-4.5"
word(var_v0) = mixed_number(var_v1)/mixed_number(var_v2)
```

---

## **Analyse**

Different inputs generate different token types.

The **common** token snippet is:

```
word(var_v0)
```

The **varying** token snippets are:

```
digits(var_v1)/digits(var_v2)
number(var_v1)/number(var_v2)
mixed_number(var_v1)/mixed_number(var_v2)
```

### Token hierarchy

- **digits** -> a sequence of digits  
- **number** -> digits *or* floating‑point numbers  
  - therefore, `number` is the **parent** of `digits`
- **mixed_number** -> signed numbers, numbers, digits, and other numeric forms  
  - therefore, `mixed_number` is the **parent** of `number` and **grandparent** of `digits`

Because of this hierarchy, the sample:

```
result = -3.1/-4.5
```

is the most general and can cover the other cases.

---

### **Snippet**

Using `"result = -3.1/-4.5"` as the translation sample, the generated snippet is:

```
word(var_v0) = mixed_number(var_v1)/mixed_number(var_v2)
```

---

### **Explanation**

```
+------------------------------------------+
|               word(var_v0)               |
+------------------------------------------+
Pattern:   r"(?P<v0>[a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*)"
Operation: match one word containing alphanumeric or underscore characters
           with at least one alphabetic character.
Explanation:
    lst = ['result']

Evaluating:
    [bool(re.fullmatch(pattern, item)) for item in lst]

Produces:
    [True]

========================================================================

+------------------------------------------+
|           mixed_number(var_v1)           |
+------------------------------------------+
Pattern:   r"(?P<v1>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)"
Operation: match one sequence of numeric characters or a floating‑point
           number optionally surrounded by number‑related punctuation such as
           +, -, %, (, ), or $.
Explanation:
    lst = ['-3.1']

Evaluating:
    [bool(re.fullmatch(pattern, item)) for item in lst]

Produces:
    [True]

========================================================================

+------------------------------------------+
|           mixed_number(var_v2)           |
+------------------------------------------+
Pattern:   r"(?P<v2>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)"
Operation: match one sequence of numeric characters or a floating‑point
           number optionally surrounded by number‑related punctuation such as
           +, -, %, (, ), or $.
Explanation:
    lst = ['-4.5']

Evaluating:
    [bool(re.fullmatch(pattern, item)) for item in lst]

Produces:
    [True]
```

---

### **Pattern**

```python
#############################################################
# Equivalent snippet conversion:
#  'word(var_v0) = mixed_number(var_v1)/mixed_number(var_v2)'
#############################################################
pattern = r"(?P<v0>[a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*) = (?P<v1>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)/(?P<v2>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)"
```

