# Backtick Escape Sequences (DRAFT)

D2INI uses pairs of backticks (``` `` ```) to escape characters that would otherwise cause [`configparser.ConfigParser`] to incorrectly parse INI files or fail.

## Choice of Delimiters

Backticks are chosen because they are never used in vanilla LoD tabbed TXT files, and thus unlikely to conflict with most modded TXT files. When a column name or value actually contains a backtick, it is escaped using a backslash: `` \` ``.

C-style `"double quotes"` are used in several comment fields in vanilla TXT files, including `Missiles.txt`. `'single quotes'` are used prominently in formula fields to refer to skills and stats.

## Backslashes

Backlashes (`\`) are used by fields that refer to files (images, animations, audio, etc.) in the game MPQs. These are normally not surrounded by backticks; when they are surrounded by backticks, they are replaced with double backslashes: `\\`

## Whitespace

When reading an INI file, [`configparser.ConfigParser`] strips leading/trailing whitespace around keys and values. To prevent this, column names and values with leading/trailing whitespace are surrounded in backticks.

```ini
; Becomes 'key name' and 'value'
  key name   =   value  
; Becomes '  key name  ' and '  value  '
`  key name  ` = `  value  `
```

## Brackets

[`configparser.ConfigParser`] interprets any line that starts with a non-empty pair of brackets (`[]`) as a new section. To circumvent this, column names that begin with an opening bracket are surrounded in backticks.

```ini
; Misinterpreted as a new section!
[key] name = value
; Safe    
`[key] name` = value
```

This also applies to column names with whitespace followed by a pair of non-empty brackets. However, the whitespace handling rule takes care of this:

```ini
; Misinterpreted as a new section!
  [key] name = value
; Safe    
`  [key] name` = value
```

## Comments

Semicolons (`;`) are reserved for line comments *only*. Any column name with a leading semicolon (possibly after whitespace) are surrounded with backticks, to prevent them from being interpreted as a comment line.

```
; Is a comment
;key name = value

; D2INI treats these lines as normal key-value pairs!
`;key name` = value
key = ;value
```

Hash signs (`#`) are frequently used in vanilla TXT files, and thus are not used as comment characters.

## Key-Value Delimiters

[`configparser.ConfigParser`] uses the first equal sign in a line as the key-value delimiter. Any following equal signs are treated as part of the value.

Equal signs in column names (but not values) are escaped using `\e`.

Colons (`:`) are frequently used in formula fields, and thus are not used as key-value delimiters.

[`configparser.ConfigParser`]: https://docs.python.org/3/library/configparser.html