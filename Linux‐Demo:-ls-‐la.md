## Raw Data

Assume the user wants to build a TextFSM template from the output of the Linux command:

```bash
ls -la
```

Example output:

```bash
total 11
drwxr-xr-x 1 tmduo 197609 0 Apr  8 01:21 ./
drwxr-xr-x 1 tmduo 197609 0 Apr  8 01:19 ../
-rw-r--r-- 2 tmduo 197609 4 Apr  8 01:19 dummy.txt
-rw-r--r-- 2 tmduo 197609 4 Apr  8 01:19 physical_link_dummy.txt
-rw-r--r-- 1 tmduo 197609 4 Apr  8 01:19 symbolic_link_dummy.txt
```

---

## Expected Result

The user wants to generate a TextFSM template capable of parsing `ls -la` output.  
The extracted fields should include:

- `file_perm`
- `links`
- `uid`
- `gid`
- `file_size`
- `date_time`
- `file_path`

Below is an example of the expected parsed table:

```
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
| file_perm  | links |   uid    |   gid    | file_size |  date_time   | file_path                            |
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
| drwxrwxr-x |   2   | vboxuser | vboxuser |      4096 | Apr  3 18:03 | .                                    |
| drwxrwxr-x |   7   | vboxuser | vboxuser |      4096 | Mar 20 08:07 | ..                                   |
| -rw-rw-r-- |   2   | vboxuser | vboxuser |       170 | Apr  3 17:56 | dummy.txt                            |
| -rw-rw-r-- |   2   | vboxuser | vboxuser |       170 | Apr  3 17:56 | physical_link.txt                    |
| lrwxrwxrwx |   1   | vboxuser | vboxuser |         9 | Apr  3 18:01 | symbolic_link_dummy.txt -> dummy.txt |
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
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
non-tabular-line
(no header line)
(no header separator)
columns separated by spaces or multi-spaces
```

Column characteristics:

1. **Column 1** -> `drwxrwxr-x`  
   - Mixed characters (letters, dashes, permission bits).  
   - -> **mixed‑word column**

2. **Column 2** -> numeric link count  
   - Always digits.  
   - -> **digits column**

3. **Column 3** -> `vboxuser` (but may be numeric in other systems)  
   - Can be a username *or* a UID number.  
   - -> **word‑or‑digits column**

4. **Column 4** -> `vboxuser` (same reasoning as column 3)  
   - -> **word‑or‑digits column**

5. **Column 5** -> file size  
   - Always digits.  
   - -> **digits column**

6. **Column 6** -> `Apr  3 18:03`  
   - Contains month, day, and time.  
   - -> **3-mixed‑word column**

7. **Column 7** -> file path  
   - May contain punctuation, words, symbols, arrows (`->`), or any non‑whitespace sequence.  
   - -> **optional non‑whitespace‑sequence column**

8. **non-tabular-line**
   - The line starting with  marks the beginning of the section and should be treated as a non‑tabular line so that the TextFSM template does not attempt to parse it as table data.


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
     - Set **Count** to `7`
     - Ensure **Use Tabular Translator** is **ON** (it is **OFF** by default).
     - Ensure **Has Header Row** is **OFF** (it is **ON** by default).
     - Set **Headers** to `file_perm, links, uid, gid, file_size, date_time, file_path`
     - Set **Custom Hdrs** to `["-rw-rw-r--", " 2", " vboxuser", " vboxuser", "  170", " Apr  3 17:56", " physical_link.txt"]`
     - Set **Starting From** to `total `

4. **Build**
   - Click **Build**
     - The generated **snippet** appears in the **user-data** window (top pane).
     - The generated **TextFSM template** appears in the **output** window (bottom pane).
     - **Note**: After building, TextFSMGen automatically reset **Use Tabular Translator** (it becomes unchecked).

5. **View Parse Result**
   - Click **Result** to display the parsed output in the **Output** window.

### Snippet
```
total digits() -> Table
Table
start() mixed_word(var_file_perm)  digits(var_links)  word(var_uid)  word(var_gid)  digits(var_file_size)  3_mixed_word(var_date_time)  optional_non_wss_group(var_file_path) end() -> record

```

### Template
```
################################################################################
# Template is generated by TextFSMGen CE
# Created date: 2026-04-08
################################################################################
Value file_perm ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*)
Value links (\d+)
Value uid ([a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*)
Value gid ([a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*)
Value file_size (\d+)
Value date_time ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*(\s+[\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*){2})
Value file_path (\S+(\s+\S+)*)

Start
  ^total \d+ -> Table

Table
  ^${file_perm} +${links} +${uid} +${gid} +${file_size} +${date_time} +${file_path}$$ -> Record
```

### Parsed Result
```
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
| file_perm  | links |   uid    |   gid    | file_size |  date_time   | file_path                            |
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
| drwxrwxr-x |   2   | vboxuser | vboxuser |      4096 | Apr  3 18:03 | .                                    |
| drwxrwxr-x |   7   | vboxuser | vboxuser |      4096 | Mar 20 08:07 | ..                                   |
| -rw-rw-r-- |   2   | vboxuser | vboxuser |       170 | Apr  3 17:56 | dummy.txt                            |
| -rw-rw-r-- |   2   | vboxuser | vboxuser |       170 | Apr  3 17:56 | physical_link.txt                    |
| lrwxrwxrwx |   1   | vboxuser | vboxuser |         9 | Apr  3 18:01 | symbolic_link_dummy.txt -> dummy.txt |
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
```

---

## Second Draft

### Analyze

The first draft successfully parsed the given output and produced the expected results.  
However, the user requires the **uid** and **gid** columns to be treated as **word‑or‑digits columns**.

The generated snippet currently shows:

```bash
word(var_uid)  word(var_gid)
```

### Improve

To ensure that the **uid** and **gid** columns are recognized as **word‑or‑digits columns**, there are two possible approaches:

1. **Provide different sample output** where at least one cell in the uid or gid column contains a word and another contains digits.  
   This approach is more accurate but may require additional effort to gather representative data.

2. **Manually adjust the snippet** by replacing the generated patterns:  
   - Replace  
     `word(var_uid)  word(var_gid)`  
     with  
     `mixed-word(var_uid)  mixed-word(var_gid)`  
     **or**  
     `word(var_uid, or_digits)  word(var_gid, or_digits)`

---

Under **Tabular Builder Arguments** in *Config Settings*:

- Enable **Use Tabular Translator**  
- Set **Replacing** to:

```
["word(var_uid)  word(var_gid)", "word(var_uid, or_digits)  word(var_gid, or_digits)"]
```

---

### Final Result

#### Snippet
```
total digits() -> Table
Table
start() mixed_word(var_file_perm)  digits(var_links)  word(var_uid, or_digits)  word(var_gid, or_digits)  digits(var_file_size)  3_mixed_word(var_date_time)  optional_non_wss_group(var_file_path) end() -> record

```

#### Template

```
################################################################################
# Template is generated by TextFSMGen CE
# Created date: 2026-04-08
################################################################################
Value file_perm ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*)
Value links (\d+)
Value uid (([a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*)|(\d+))
Value gid (([a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*)|(\d+))
Value file_size (\d+)
Value date_time ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*(\s+[\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*){2})
Value file_path (\S+(\s+\S+)*)

Start
  ^total \d+ -> Table

Table
  ^${file_perm} +${links} +${uid} +${gid} +${file_size} +${date_time} +${file_path}$$ -> Record
```

#### Parsed Result

```
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
| file_perm  | links |   uid    |   gid    | file_size |  date_time   | file_path                            |
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
| drwxrwxr-x |   2   | vboxuser | vboxuser |      4096 | Apr  3 18:03 | .                                    |
| drwxrwxr-x |   7   | vboxuser | vboxuser |      4096 | Mar 20 08:07 | ..                                   |
| -rw-rw-r-- |   2   | vboxuser | vboxuser |       170 | Apr  3 17:56 | dummy.txt                            |
| -rw-rw-r-- |   2   | vboxuser | vboxuser |       170 | Apr  3 17:56 | physical_link.txt                    |
| lrwxrwxrwx |   1   | vboxuser | vboxuser |         9 | Apr  3 18:01 | symbolic_link_dummy.txt -> dummy.txt |
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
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

test_data = """total 16
drwxrwxr-x 2 vboxuser vboxuser 4096 Apr  3 18:03 .
drwxrwxr-x 7 vboxuser vboxuser 4096 Mar 20 08:07 ..
-rw-rw-r-- 2 vboxuser vboxuser  170 Apr  3 17:56 dummy.txt
-rw-rw-r-- 2 vboxuser vboxuser  170 Apr  3 17:56 physical_link.txt
lrwxrwxrwx 1 vboxuser vboxuser    9 Apr  3 18:01 symbolic_link_dummy.txt -> dummy.txt"""

user_data = test_data

builder = TabularTemplateBuilder(
	user_data=user_data,
	column_count=7,
	headers="file_perm, links, uid, gid, file_size, date_time, file_path",
	custom_header_text='["-rw-rw-r--", " 2", " vboxuser", " vboxuser", "  170", " Apr  3 17:56", " physical_link.txt"]',
	starting_from="total ",
	replacing_rules='["word(var_uid)  word(var_gid)", "word(var_uid, or_digits)  word(var_gid, or_digits)"]',
)

```

### Snippet
```python
print(builder.snippet)
```

```bash
total digits() -> Table
Table
start() mixed_word(var_file_perm)  digits(var_links)  word(var_uid, or_digits)  word(var_gid, or_digits)  digits(var_file_size)  3_mixed_word(var_date_time)  optional_non_wss_group(var_file_path) end() -> record
```

### TextFSM Template
```python
print(builder.template)
```

```bash
################################################################################
# Template is generated by TextFSMGen CE
# Created date: 2026-04-08
################################################################################
Value file_perm ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*)
Value links (\d+)
Value uid (([a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*)|(\d+))
Value gid (([a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*)|(\d+))
Value file_size (\d+)
Value date_time ([\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*(\s+[\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*){2})
Value file_path (\S+(\s+\S+)*)

Start
  ^total \d+ -> Table

Table
  ^${file_perm} +${links} +${uid} +${gid} +${file_size} +${date_time} +${file_path}$$ -> Record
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
[{'date_time': 'Apr  3 18:03',
  'file_path': '.',
  'file_perm': 'drwxrwxr-x',
  'file_size': '4096',
  'gid': 'vboxuser',
  'links': '2',
  'uid': 'vboxuser'},
 {'date_time': 'Mar 20 08:07',
  'file_path': '..',
  'file_perm': 'drwxrwxr-x',
  'file_size': '4096',
  'gid': 'vboxuser',
  'links': '7',
  'uid': 'vboxuser'},
 {'date_time': 'Apr  3 17:56',
  'file_path': 'dummy.txt',
  'file_perm': '-rw-rw-r--',
  'file_size': '170',
  'gid': 'vboxuser',
  'links': '2',
  'uid': 'vboxuser'},
 {'date_time': 'Apr  3 17:56',
  'file_path': 'physical_link.txt',
  'file_perm': '-rw-rw-r--',
  'file_size': '170',
  'gid': 'vboxuser',
  'links': '2',
  'uid': 'vboxuser'},
 {'date_time': 'Apr  3 18:01',
  'file_path': 'symbolic_link_dummy.txt -> dummy.txt',
  'file_perm': 'lrwxrwxrwx',
  'file_size': '9',
  'gid': 'vboxuser',
  'links': '1',
  'uid': 'vboxuser'}]
```

#### Print Result as Table Text

```python
formatted_result = get_data_as_tabular(rows)
print(format_result)
```

```
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
| file_perm  | links |   uid    |   gid    | file_size |  date_time   | file_path                            |
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
| drwxrwxr-x |   2   | vboxuser | vboxuser |      4096 | Apr  3 18:03 | .                                    |
| drwxrwxr-x |   7   | vboxuser | vboxuser |      4096 | Mar 20 08:07 | ..                                   |
| -rw-rw-r-- |   2   | vboxuser | vboxuser |       170 | Apr  3 17:56 | dummy.txt                            |
| -rw-rw-r-- |   2   | vboxuser | vboxuser |       170 | Apr  3 17:56 | physical_link.txt                    |
| lrwxrwxrwx |   1   | vboxuser | vboxuser |         9 | Apr  3 18:01 | symbolic_link_dummy.txt -> dummy.txt |
+------------+-------+----------+----------+-----------+--------------+--------------------------------------+
```

### Complete Code Snippet

```python
from textfsmgen.core.template import TabularTemplateBuilder
from textfsm import TextFSM
from io import StringIO
from pprint import pprint
from textfsmgen.libs.utils import get_data_as_tabular

# Sample Linux `ls` output

test_data = """total 16
drwxrwxr-x 2 vboxuser vboxuser 4096 Apr  3 18:03 .
drwxrwxr-x 7 vboxuser vboxuser 4096 Mar 20 08:07 ..
-rw-rw-r-- 2 vboxuser vboxuser  170 Apr  3 17:56 dummy.txt
-rw-rw-r-- 2 vboxuser vboxuser  170 Apr  3 17:56 physical_link.txt
lrwxrwxrwx 1 vboxuser vboxuser    9 Apr  3 18:01 symbolic_link_dummy.txt -> dummy.txt"""

user_data = test_data

# Build a TextFSM template from tabular data

builder = TabularTemplateBuilder(
	user_data=user_data,
	column_count=7,
	headers="file_perm, links, uid, gid, file_size, date_time, file_path",
	custom_header_text='["-rw-rw-r--", " 2", " vboxuser", " vboxuser", "  170", " Apr  3 17:56", " physical_link.txt"]',
	starting_from="total ",
	replacing_rules='["word(var_uid)  word(var_gid)", "word(var_uid, or_digits)  word(var_gid, or_digits)"]',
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