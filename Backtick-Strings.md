# Backtick Strings

D2INI uses pairs of backticks (``` `` ```) to surround and escape characters that would otherwise cause [`configparser.ConfigParser`] to fail or incorrectly parse an INI file.

## Choice of Delimiters

Backticks are used as delimiters for escaped strings, because they are never used in vanilla LoD tabbed TXT files, and thus unlikely to conflict with modded TXT files. When a column name or cell does contain backticks, it is escaped using a backslash: `` \` ``.

Single and double quotes are not used as delimiters, as they are occasionally found in vanilla TXT files. `"double quotes"` are used in several comment fields in vanilla TXT files, including `Missiles.txt`. `'single quotes'` are used prominently in formula fields to refer to skills and stats.

## Backslashes

Backslashes (`\`) are used to escape special characters inside backtick strings.

| Character  | Unescaped | Escaped |
|------------|-----------|---------|
| Equal sign | `=`       | `\e`    |
| Backslash  | `\`       | `\\`    |

Backslashes are also used by fields that refer to resource files (images, animations, audio, etc.) in MPQs. These strings do not need to be escaped; but when they are, each backslash is replaced with double backslashes (`\\`).

## Whitespace

When parsing an INI file, [`configparser.ConfigParser`] strips leading/trailing whitespace around keys and values. Column names and values with leading/trailing whitespace are escaped to preserve them.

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

This also applies to column names with leading whitespace followed by a pair of non-empty brackets. However, the whitespace handling rule takes care of this:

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

[`configparser.ConfigParser`] uses the first equal sign in a line as the key-value delimiter. Any following equal sign is treated as a part of the value.

Equal signs in column names (but not values) are escaped with `\e`.

Colons (`:`) are frequently used in formula fields. To avoid excessive escaping, these are not used as key-value delimiters, and are treated like normal characters.

[`configparser.ConfigParser`]: https://docs.python.org/3/library/configparser.html