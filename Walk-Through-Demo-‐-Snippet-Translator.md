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

---
### Verify

Click **Generate* to produce the Python verification code 

#### Python Code
```python

########################################################################
# Raw Data: 'result = -3.1/-4.5'
# Sample  : 'result = -3.1/-4.5'
# Snippet : 'word(var_v0) = mixed_number(var_v1)/mixed_number(var_v2)'
# Pattern : r"(?P<v0>[a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*) = (?P<v1>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)/(?P<v2>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)"
########################################################################

import re
from textfsmgen.core.patterns import LinePattern
from textfsmgen.libs.text import get_list_of_lines


# When raw data consists entirely of whitespace, group_flag is always True
group_flag = False

raw_data = "result = -3.1/-4.5"

# When group_flag is False, only the first non-empty line is used
if not group_flag:
    lines = [line for line in get_list_of_lines(raw_data) if line.strip()]
    assert lines, "No non-empty lines found in raw_data"
    samples = lines[0:1]
else:
    samples = get_list_of_lines(raw_data)

pattern = r"(?P<v0>[a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*) = (?P<v1>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)/(?P<v2>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)"

# Run pattern against each test data line

for sample in samples:
    match = re.fullmatch(pattern, sample)
    assert match is not None, f"Pattern failed on: {repr(sample)}"
    print(match.groupdict() or match)

```

#### Result

```
{'v0': 'result', 'v1': '-3.1', 'v2': '-4.5'}
```

Values are correctly parsed and extracted.

---

## **Iterate**

Since the snippet correctly parsed and extracted the expected values, the next step is to update the variable names accordingly.

Replace:

- `v0` -> `name`
- `v1` -> `divident`
- `v2` -> `divisor`

Click **Iterate** to produce the updated verification code:

```python
########################################################################
# Raw Data: 'result = -3.1/-4.5'
# Sample  : 'result = -3.1/-4.5'
# Snippet : 'word(var_name) = mixed_number(var_divident)/mixed_number(var_divisor)'
# Pattern : r"(?P<name>[a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*) = (?P<divident>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)/(?P<divisor>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)"
########################################################################

import re
from textfsmgen.core.patterns import LinePattern
from textfsmgen.libs.text import get_list_of_lines


# When raw data consists entirely of whitespace, group_flag is always True
group_flag = False

raw_data = "result = -3.1/-4.5"

# When group_flag is False, only the first non-empty line is used
if not group_flag:
    lines = [line for line in get_list_of_lines(raw_data) if line.strip()]
    assert lines, "No non-empty lines found in raw_data"
    samples = lines[0:1]
else:
    samples = get_list_of_lines(raw_data)

pattern = r"(?P<name>[a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*) = (?P<divident>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)/(?P<divisor>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)"

# Run pattern against each test data line

for sample in samples:
    match = re.fullmatch(pattern, sample)
    assert match is not None, f"Pattern failed on: {repr(sample)}"
    print(match.groupdict() or match)

```

**Result**

```python
{'name': 'result', 'divident': '-3.1', 'divisor': '-4.5'}
```

The updated variable names are correctly applied and extracted.

---

## Summary

The following snippet:

```
word(var_name) = mixed_number(var_divident)/mixed_number(var_divisor)
```

produces this Python regex pattern:

```
pattern = r"(?P<name>[a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*) = (?P<divident>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)/(?P<divisor>[+\(\[\$-]?(\d+([,:/-]\d+)*)?[.]?\d+[\]\)%a-zA-Z]*)"
```

Using the input:
```
result = -3.1/-4.5
```

The extracted values are:

```python
{'name': 'result', 'divident': '-3.1', 'divisor': '-4.5'}
```