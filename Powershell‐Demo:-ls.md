## Raw Data

Assume the user wants to build a TextFSM template from the output of the Powershell command:

```bash
ls
```

Example output:

```powershell

    Directory: C:\Users\tester\workspace\dummy_test


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----          4/9/2026  11:25 AM                dummy_dir
-a----          4/9/2026  11:26 AM              7 dummy - other.txt
-a----          4/9/2026  11:11 AM              3 dummy.txt
-a----          4/9/2026  11:11 AM              3 hard_link_dummy.txt
-a---l          4/9/2026  11:16 AM              0 soft_link_dummy.txt

```

---

## Expected Result

The user wants to generate a TextFSM template capable of parsing `ls` output.  
The extracted fields should include:

- `mode`
- `lastwritetime`
- `length`
- `name`

Below is an example of the expected parsed table:

```
+--------+--------------------+--------+---------------------+
|  mode  |   lastwritetime    | length | name                |
+--------+--------------------+--------+---------------------+
| d----- | 4/9/2026  11:25 AM |        | dummy_dir           |
| -a---- | 4/9/2026  11:26 AM |   7    | dummy - other.txt   |
| -a---- | 4/9/2026  11:11 AM |   3    | dummy.txt           |
| -a---- | 4/9/2026  11:11 AM |   3    | hard_link_dummy.txt |
| -a---l | 4/9/2026  11:16 AM |   0    | soft_link_dummy.txt |
+--------+--------------------+--------+---------------------+
```

---

## Analyze Raw Data

The **tabular format** generally follows this structure:

```
<non-tabular-line>
<header-1><spaces-or-separator>...<spaces-or-separator><header-n>
<repeat-punct><spaces-or-separator>...<spaces-or-separator><repeat-punct>
<column-1><spaces-or-separator>...<spaces-or-separator><column-n>
...
<column-1><spaces-or-separator>...<spaces-or-separator><column-n>
<non-tabular-line>
```

Where:
- **non-tabular-line**
  Optional; represents additional information that may describe or contextualize the tabular data.

- **Header line**  
  `<header-1> ... <header-n>`  
  Optional; some tables are headerless.

- **Header separator line**  
  `<repeat-punct> ... <repeat-punct>`  
  Optional; used in some formats (e.g., PowerShell, Markdown).

- **Data rows**  
  Multiple occurrences of `<column-1> ... <column-n>`.

- **spaces-or-separator**  
  Typically one or more spaces, but may include punctuation depending on the format.


---

### Analysis for This Specific Output

```
non‑tabular‑line(s)
header line
header separator
columns separated by spaces or multi‑spaces
```

### Column Characteristics

1. **Column 1 -> `drwxrwxr-x`**  
   - Contains mixed characters (letters, dashes, permission bits).  
   - -> **mixed‑word column**

2. **Column 2 -> `4/9/2026  11:25 AM`**  
   - Composed of two mixed‑words (`4/9/2026`, `11:25`) and one word (`AM`).  
   - -> **3‑mixed‑word column**

3. **Column 3 -> digits (or empty for directory rows)**  
   - Numeric when present; otherwise a span of 6–16 spaces for directory entries.  
   - -> **digits column** or **spaces column**

4. **Column 4 -> file path (`dummy_dir`, `dummy - other.txt`, `dummy.txt`, …)**  
   - Can be:
     - a word (`dummy_dir`)  
     - a group of word + punct + mixed‑word (`dummy - other.txt`)  
     - a mixed‑word (`dummy.txt`)  
     - or other combinations  
   - -> **optional_non_wss_group column**  
     - Best choice because it handles word, punct, mixed‑word, or any group of these.

5. **Non‑tabular line**  
   - Lines marking the beginning of the section must be excluded so the TextFSM template does not treat them as table rows.  
   - Example to exclude:  
     ```
     Directory: C:\Users\tester\workspace\dummy_test
     ```  
   - The first valid tabular line begins at:  
     ```
     Mode                 LastWriteTime         Length Name
     ```

---


## First Draft

> **Note**: Iterative drafts should use **TextFSMGen Application** to generate the snippet, template, and parsed results.

1. **Launch the application** using one of the following:
   - `python -m textfsmgen --gui`
   - `textfsmgen --gui`
   - `textfsm-app`
2. **Load the test data** into both the **user-data** and **test-data** window
   - Using **Open** button
   - Or **File > Open**.
3. **Configure Settings**
   - Click **Settings** button to open Configuration dialog
   - Under **Tabular Builder Arguments**:
     - Set **Count** to `4`
     - Ensure **Use Tabular Translator** is **ON** (it is **OFF** by default).
     - Ensure **Has Header Row** is **ON** (it is **ON** by default).
     - Set **Starting From** to `Mode `

4. **Build**
   - Click **Build**
     - The generated **snippet** appears in the **user-data** window (top pane).
     - The generated **TextFSM template** appears in the **output** window (bottom pane).
     - **Note**: After building, TextFSMGen automatically reset **Use Tabular Translator** (it becomes unchecked).

5. **View Parse Result**
   - Click **Result** to display the parsed output in the **Output** window.

### Snippet
```
Mode                 LastWriteTime         Length Name -> Table
Table
start() mixed_word(var_mode)  3_mixed_word(var_lastwritetime)  digits(var_length)  optional_non_wss_group(var_name) end() -> record
start() mixed_word(var_mode)  3_mixed_word(var_lastwritetime) 7_16_space() optional_non_wss_group(var_name) end() -> record

```

### Template
```
################################################################################
# Template is generated by TextFSMGen CE
# Created date: 2026-04-09
################################################################################
Value mode ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*)
Value lastwritetime ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*(\s+[\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*){2})
Value length (\d+)
Value name (\S+(\s+\S+)*)

Start
  ^Mode +LastWriteTime +Length Name -> Table

Table
  ^${mode} +${lastwritetime} +${length} +${name}$$ -> Record
  ^${mode} +${lastwritetime}  {7,16} ${name}$$ -> Record
```

### Parsed Result
```
+--------+--------------------+--------+---------------------+
|  mode  |   lastwritetime    | length | name                |
+--------+--------------------+--------+---------------------+
| d----- | 4/9/2026  11:25 AM |        | dummy_dir           |
| -a---- | 4/9/2026  11:26 AM |   7    | dummy - other.txt   |
| -a---- | 4/9/2026  11:11 AM |   3    | dummy.txt           |
| -a---- | 4/9/2026  11:11 AM |   3    | hard_link_dummy.txt |
| -a---l | 4/9/2026  11:16 AM |   0    | soft_link_dummy.txt |
+--------+--------------------+--------+---------------------+
```

---

## Second Draft

### Analyze

The first draft successfully parsed the given output and produced the expected results because the test data includes a variety of file‑path formats. This makes it a strong example for validating the parser.

However, depending on the **actual file names** in the user’s input, the generated snippet may not use:

```
optional_non_wss_group(var_name)
```

Instead, the fourth column may be inferred as one of several more specific TextFSMGen keywords. This happens when **all** file names in that column match a narrower pattern.

Below are the possible outcomes:

- **`digits(var_name)`** — when all file names consist only of digits.  
- **`numbers(var_name)`** — when all file names are numeric formats such as `1.1`, `1.3`, etc.  
- **`word(var_name)`** — when all file names are alphabetic or underscore‑based words.  
- **`words(var_name)`** — when all file names are a single word or a group of words.  
- **`mixed_word(var_name)`** — when all file names follow mixed‑word patterns (e.g., `alnum-alnum`, `alnum.alnum`).  
- **`mixed_words(var_name)`** — when all file names are mixed‑word or groups of mixed‑word tokens.  
- **`non_wss_group(var_name)`** — when all file names are composed of any combination of word, number, digits, punctuation, or mixed‑word tokens.

In short, TextFSMGen selects the **most specific matching keyword** based on the uniformity of the file‑path column. If the file names vary widely, it falls back to the more general:

```
optional_non_wss_group(var_name)
```

---

### Improve

If the first‑draft generated snippet requires a fallback rule, follow these steps:

1. **Identify the variable that needs fallback handling.**  
   For example, in PowerShell `ls` output, the fallback typically applies to the `name` column.  
   In this case, the variable is `var_name`.

2. **Choose the most appropriate replacement keyword** that can match *all* possible values in that column.  
   For file names, the correct choice is usually `optional_non_wss_group`.

3. **Define the fallback rule** using the selected variable and replacement keyword:  
   ```
   fallback(var_name, optional_non_wss_group)
   ```

---

Under **Tabular Builder Arguments** in *Config Settings*:

- Enable **Use Tabular Translator**  
- Set **Replacing** to:

```
fallback(var_name, optional_non_wss_group)
```

---

### Final Result

#### Snippet
```
Mode                 LastWriteTime         Length Name -> Table
Table
start() mixed_word(var_mode)  3_mixed_word(var_lastwritetime)  digits(var_length)  optional_non_wss_group(var_name) end() -> record
start() mixed_word(var_mode)  3_mixed_word(var_lastwritetime) 7_16_space() optional_non_wss_group(var_name) end() -> record

```

#### Template

```
################################################################################
# Template is generated by TextFSMGen CE
# Created date: 2026-04-09
################################################################################
Value mode ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*)
Value lastwritetime ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*(\s+[\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*){2})
Value length (\d+)
Value name (\S+(\s+\S+)*)

Start
  ^Mode +LastWriteTime +Length Name -> Table

Table
  ^${mode} +${lastwritetime} +${length} +${name}$$ -> Record
  ^${mode} +${lastwritetime}  {7,16} ${name}$$ -> Record
```

#### Parsed Result

```
+--------+--------------------+--------+---------------------+
|  mode  |   lastwritetime    | length | name                |
+--------+--------------------+--------+---------------------+
| d----- | 4/9/2026  11:25 AM |        | dummy_dir           |
| -a---- | 4/9/2026  11:26 AM |   7    | dummy - other.txt   |
| -a---- | 4/9/2026  11:11 AM |   3    | dummy.txt           |
| -a---- | 4/9/2026  11:11 AM |   3    | hard_link_dummy.txt |
| -a---l | 4/9/2026  11:16 AM |   0    | soft_link_dummy.txt |
+--------+--------------------+--------+---------------------+
```

---

## API

### Python Code
```python
from textfsmgen.core.template import TabularTemplateBuilder
from textfsm import TextFSM
from io import StringIO
from pprint import pprint
from textfsmgen.libs.utils import get_data_as_tabular

test_data = """


    Directory: C:\\Users\\tester\\workspace\\dummy_test


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----          4/9/2026  11:25 AM                dummy_dir
-a----          4/9/2026  11:26 AM              7 dummy - other.txt
-a----          4/9/2026  11:11 AM              3 dummy.txt
-a----          4/9/2026  11:11 AM              3 hard_link_dummy.txt
-a---l          4/9/2026  11:16 AM              0 soft_link_dummy.txt
"""

user_data = test_data

builder = TabularTemplateBuilder(
	user_data=user_data,
	column_count=4,
	starting_from="Mode ",
	replacing_rules="fallback(var_name, optional_non_wss_group",
)

```

### Snippet
```python
print(builder.snippet)
```

```
Mode                 LastWriteTime         Length Name -> Table
Table
start() mixed_word(var_mode)  3_mixed_word(var_lastwritetime)  digits(var_length)  optional_non_wss_group(var_name) end() -> record
start() mixed_word(var_mode)  3_mixed_word(var_lastwritetime) 7_16_space() optional_non_wss_group(var_name) end() -> record
```

### TextFSM Template
```python
print(builder.template)
```

```
################################################################################
# Template is generated by TextFSMGen CE
# Created date: 2026-04-09
################################################################################
Value mode ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*)
Value lastwritetime ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*(\s+[\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*){2})
Value length (\d+)
Value name (\S+(\s+\S+)*)

Start
  ^Mode +LastWriteTime +Length Name -> Table

Table
  ^${mode} +${lastwritetime} +${length} +${name}$$ -> Record
  ^${mode} +${lastwritetime}  {7,16} ${name}$$ -> Record
```

### Parse Result

```python
stream = StringIO(builder.template)
parser = TextFSM(stream)
rows = parser.ParseTextToDicts(test_data)
```

#### `pprint` Output
```python
pprint(rows)
```

```python
[{'lastwritetime': '4/9/2026  11:25 AM',
  'length': '',
  'mode': 'd-----',
  'name': 'dummy_dir'},
 {'lastwritetime': '4/9/2026  11:26 AM',
  'length': '7',
  'mode': '-a----',
  'name': 'dummy - other.txt'},
 {'lastwritetime': '4/9/2026  11:11 AM',
  'length': '3',
  'mode': '-a----',
  'name': 'dummy.txt'},
 {'lastwritetime': '4/9/2026  11:11 AM',
  'length': '3',
  'mode': '-a----',
  'name': 'hard_link_dummy.txt'},
 {'lastwritetime': '4/9/2026  11:16 AM',
  'length': '0',
  'mode': '-a---l',
  'name': 'soft_link_dummy.txt'}]
```

#### Print Result as Table Text

```python
formatted_result = get_data_as_tabular(rows)
print(format_result)
```

```
+--------+--------------------+--------+---------------------+
|  mode  |   lastwritetime    | length | name                |
+--------+--------------------+--------+---------------------+
| d----- | 4/9/2026  11:25 AM |        | dummy_dir           |
| -a---- | 4/9/2026  11:26 AM |   7    | dummy - other.txt   |
| -a---- | 4/9/2026  11:11 AM |   3    | dummy.txt           |
| -a---- | 4/9/2026  11:11 AM |   3    | hard_link_dummy.txt |
| -a---l | 4/9/2026  11:16 AM |   0    | soft_link_dummy.txt |
+--------+--------------------+--------+---------------------+
```

### Complete Code Snippet

```python
from textfsmgen.core.template import TabularTemplateBuilder
from textfsm import TextFSM
from io import StringIO
from pprint import pprint
from textfsmgen.libs.utils import get_data_as_tabular

# Sample PowerShell `ls` output

test_data = """


    Directory: C:\\Users\\tester\\workspace\\dummy_test


Mode                 LastWriteTime         Length Name
----                 -------------         ------ ----
d-----          4/9/2026  11:25 AM                dummy_dir
-a----          4/9/2026  11:26 AM              7 dummy - other.txt
-a----          4/9/2026  11:11 AM              3 dummy.txt
-a----          4/9/2026  11:11 AM              3 hard_link_dummy.txt
-a---l          4/9/2026  11:16 AM              0 soft_link_dummy.txt
"""

user_data = test_data

# Build a TextFSM template from tabular data

builder = TabularTemplateBuilder(
	user_data=user_data,
	column_count=4,
	starting_from="Mode ",
	replacing_rules="fallback(var_name, optional_non_wss_group",
)

# Print generated snippet

print(builder.snippet)

# Print generated TextFSM template

print(builder.template)


# Parse the data using the generated template

stream = StringIO(builder.template)
parser = TextFSM(stream)
rows = parser.ParseTextToDicts(test_data)


# Parsed output as list of dictionaries

pprint(rows)

# Parsed output in tabular text format

formatted_result = get_data_as_tabular(rows)
print(format_result)

```