The **Regex Builder Tool** helps users quickly generate regular expression patterns along with detailed explanations.  
It supports two primary ways to generate a pattern:

- Selecting predefined keywords using checkboxes  
- Providing user‑supplied data inputs

---

## Interface Overview

### 1. Semantic Group
Allows users to select predefined keywords and apply quantities to create more precise extraction patterns.

### 2. Data Group
Contains eight input textboxes that allow users to generate patterns based on their own data samples.

### 3. Control Buttons and Settings

#### 3.1 Build
Collects all parameters from keyword selections or user data and generates possible outcome snippets so users can review different scenarios.

#### 3.2 Aggregate
Combines selected keywords or user data into a single aggregate keyword.  
Examples:

- letters + digits → **word**
- letters + digits + punctuation → **mixed word**
- numbers + punctuation → **multiple non‑whitespace**

#### 3.3 Variable
Allows users to assign a variable name for capturing matches.

#### 3.4 Allowed Empty
Enables generation of patterns that match an empty string.

#### 3.5 Copy
Copies the Pattern area or Explanation area to the clipboard.

#### 3.6 Paste
Allows users to paste clipboard text into data textboxes, quantity textboxes, or the variable textbox.

#### 3.7 Reset
Restores all settings to default values and clears all textboxes.  
Also clears the Pattern area, Explanation area, and Possible Outcomes group.

#### 3.8 Help
Displays the QuickStart guide.

### 4. Possible Outcomes Group
Appears only after selecting checkboxes or clicking **Build**.

### 5. Read‑Only Pattern Area
Displays the generated Python pattern statement.

### 6. Read‑Only Explanation Area
Displays the explanation for the generated pattern.

---

# Semantic Overview

### 1. anything
Matches zero or more characters when the DOTALL flag is enabled.  
Without DOTALL, it does not match newline or carriage‑return characters.

### 2. something
Matches one or more characters when the DOTALL flag is enabled.  
Without DOTALL, it does not match newline or carriage‑return characters.

### 3. space
Matches a single blank space.

### 4. spaces
Matches one or more blank spaces.

### 5. whitespace
Matches a single whitespace character, including:

```
'\t', '\n', '\x0b', '\x0c', '\r', '\x1c', '\x1d', '\x1e', '\x1f',
' ', '\x85', '\xa0', '\u1680', '\u2000', '\u2001', '\u2002',
'\u2003', '\u2004', '\u2005', '\u2006', '\u2007', '\u2008',
'\u2009', '\u200a', '\u2028', '\u2029', '\u202f', '\u205f', '\u3000'
```

**Note:** Python’s definition of whitespace may differ from other languages or interpreters.

### 6. whitespaces
Matches one or more whitespace characters.

### 7. dot
Matches any character when DOTALL is enabled.  
Without DOTALL, does not match newline or carriage‑return characters.

### 8. dots
Matches one or more characters when DOTALL is enabled.  
Without DOTALL, does not match newline or carriage‑return characters.

### 9. alnum
Matches one alphanumeric character.

### 10. alnums
Matches one or more alphanumeric characters.

### 11. graph
Matches one printable ASCII character (`0x21`–`0x7E`).

### 12. graphs
Matches one or more printable ASCII characters.

### 13. non‑whitespace
Matches one non‑whitespace character.

### 14. non‑whitespaces
Matches one or more non‑whitespace characters.

### 15. digit
Matches one digit.

### 16. digits
Matches one or more digits.

### 17. number
Matches any of the following:

- `<digits>`
- `<digits>.<digits>`
- `.<digits>`
- `<digits>.`

Represents integer or floating‑point formats.

### 18. numbers
Matches a sequence of `<number>` values separated by `<whitespaces>`.  
Valid forms:

- `<number>`
- `<number><whitespaces><number>`

### 19. mixed_number
Matches `<prefix><number><suffix>` where:

- prefix may be `+`, `-`, `$`, `(`, etc.  
- suffix may be `%`, `)`, `]`, or a unit string

### 20. mixed_numbers
Matches a sequence of `<mixed_number>` values separated by `<whitespaces>`.  
Valid forms:

- `<mixed_number>`
- `<mixed_number><whitespaces><mixed_number>`

### 21. punctuation
Matches one punctuation character.

### 22. punctuations
Matches one or more punctuation characters.

### 23. letter
Matches one letter (`a–z` or `A–Z`).

### 24. letters
Matches one or more letters.

### 25. word
Matches an alphanumeric string (letters, digits, underscore) containing at least one letter.

### 26. words
Matches a sequence of `<word>` values separated by `<whitespaces>`.  
Valid forms:

- `<word>`
- `<word><whitespaces><word>`

### 27. mixed_word
Matches alphanumeric characters combined with punctuation, containing at least one letter or digit.

### 28. mixed_words
Matches a sequence of `<mixed_word>` values separated by `<whitespaces>`.  
Valid forms:

- `<mixed_word>`
- `<mixed_word><whitespaces><mixed_word>`

---

## Quantity Overview

### 1. optional
In most cases, matches zero or one semantic unit.  
However, when combined with a **group**, the TextFSM Generator treats it as matching zero or one *group*, not zero or one semantic.  
Example:  
`optional_word_group` matches one or more words separated by whitespaces.

### 2. optional_group
Matches one or more semantics separated by whitespaces.

### 3. group
Matches two or more semantics separated by whitespaces.

### 4. some
Matches one or more semantics when the semantic type is:

- space(s)
- whitespace(s)
- dot(s)
- alpha(s)
- graph(s)
- non_whitespace(s)
- digit(s)
- letter(s)
- punctuation(s)

Matches one or more semantics separated by whitespaces when the type is:

- number  
- mixed_number  
- word  
- mixed_word  

### 5. zero_or_one
Matches zero or one semantic.

### 6. zero_or_more
Matches zero or more semantics when the semantic type is:

- space(s)
- whitespace(s)
- dot(s)
- alpha(s)
- graph(s)
- non_whitespace(s)
- digit(s)
- letter(s)
- punctuation(s)

Matches zero or more semantics separated by whitespaces when the type is:

- number  
- mixed_number  
- word  
- mixed_word  

### 7. one_or_more
Matches one or more semantics when the semantic type is:

- space(s)
- whitespace(s)
- dot(s)
- alpha(s)
- graph(s)
- non_whitespace(s)
- digit(s)
- letter(s)
- punctuation(s)

Matches one or more semantics separated by whitespaces when the type is:

- number  
- mixed_number  
- word  
- mixed_word  

### 8. exact quantity
Matches an exact number of semantics when the semantic type is:

- space(s)
- whitespace(s)
- dot(s)
- alpha(s)
- graph(s)
- non_whitespace(s)
- digit(s)
- letter(s)
- punctuation(s)

Matches an exact number of semantics separated by whitespaces when the type is:

- number  
- mixed_number  
- word  
- mixed_word  

### 9. quantity range
Matches a quantity range (low to high) of semantics when the semantic type is:

- space(s)
- whitespace(s)
- dot(s)
- alpha(s)
- graph(s)
- non_whitespace(s)
- digit(s)
- letter(s)
- punctuation(s)

Matches a quantity range (low to high) of semantics separated by whitespaces when the type is:

- number  
- mixed_number  
- word  
- mixed_word  

---

## Other Configuration

### 1. Variable
Allows the user to assign a capture name for the generated pattern.

### 2. Allowed Empty
Allows the user to specify that the pattern should match an empty string.

---

## Brief Step Walk‑Through Examples

### Example 1: Using Predefined Semantics

Click the **“word”** semantic.

The snippet `word()` will appear in the **Possible Outcomes** group.

#### Pattern Area
```python
pattern = r"[a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*"
```

#### Explanation Area
```
+------------------------------------------+
|                  word()                  |
+------------------------------------------+
Pattern:   r"[a-zA-Z0-9_]*[a-zA-Z][a-zA-Z0-9_]*"
Operation: Matches one word containing alphanumeric or underscore
           characters with at least one alphabetic character.
Explanation:
    lst = ['event_loop', 'grid8', 'grain']

Evaluating:
    [bool(re.fullmatch(pattern, item)) for item in lst]

Produces:
    [True, True, True]
```

**Note:** The sample data is generated by the TextFSM Generator Samples module.

---

### Example 2: Using User Data

Enter **“Hello Python!”** into one of the textboxes in the Data Group.

Click **Build**.

The snippet `mixed_word_group()` will appear in the **Possible Outcomes** group.

#### Pattern Area
```python
pattern = r"[\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*(\s+[\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*)+"
```

#### Explanation Area
```
+------------------------------------------+
|            mixed_word_group()            |
+------------------------------------------+
Pattern:   r"[\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*(\s+[\x21-\x7e]*[a-zA-Z0-9][\x21-\x7e]*)+"

Explanation:
    lst = ['Hello Python!']

Evaluating:
    [bool(re.fullmatch(pattern, item)) for item in lst]

Produces:
    [True]
```

**Note:**  
- The sample data comes from user input.  
- This snippet is always displayed first in the Possible Outcomes group.
