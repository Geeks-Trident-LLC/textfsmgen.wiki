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
