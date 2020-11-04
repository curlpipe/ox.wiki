# Configuration

This will go over how to customize and tweak Ox to make it your own. It'll teach you how to make your own syntax highlighting rules, change colours in the editor, and what each item in the configuration is.

Before continuing, this is a part of the editor that will change very very frequently with versions 0.*.* and when updating, you may need to check this section for changes to how the configuration file is structured.

## Setting up a configuration file
You can create a configuration file in 2 different places or specify a particular place for the editor to source a configuration file from.

## Example configuration file
```rust
/*
    My very own (awesome) Ox configuration file!
    
    Ox uses RON. RON is an object notation similar to JSON.
    It makes it easy and quick for Ox to parse.

    Config name: NAME
    Author:      AUTHOR
    YEAR:        YEAR
*/

// General settings for Ox
(
    general: General(
        line_number_padding_right: 2, // Line number padding on the right
        line_number_padding_left:  1, // Line number padding on the left
        tab_width:                 4, // The amount of spaces for a tab
        undo_period:               5, // Seconds of inactivity for undo
    ),

    // RGB values for the colours of Ox
    theme: Theme(
        editor_bg:        (41, 41, 61), // The main background color
        editor_fg:        (255, 255, 255), // The default text color
        status_bg:        (59, 59, 84), // The background color of the status line
        status_fg:        (35, 240, 144), // The text color of the status line
        line_number_fg:   (65, 65, 98), // The text color of the line numbers
        active_tab_fg:    (255, 255, 255),
        active_tab_bg:    (41, 41, 61),
        inactive_tab_fg:  (255, 255, 255),
        inactive_tab_bg:  (59, 59, 84),
    ),
    // Colours for the syntax highlighting
    highlights: {
        "comments":   (113, 113, 169),
        "keywords":   (134, 76, 232),
        "references": (134, 76, 232),
        "strings":    (39, 222, 145),
        "characters": (40, 198, 232),
        "digits":     (40, 198, 232),
        "booleans":   (86, 217, 178),
        "functions":  (47, 141, 252),
        "structs":    (47, 141, 252),
        "macros":     (223, 52, 249),
        "attributes": (40, 198, 232),
        "headers":    (47, 141, 252),
        "symbols":    (47, 141, 252),
        "global":     (86, 217, 178),
    },
    // Language specific settings
    languages: [
        Language(
            name: "Rust", // Name of the language
            icon: " ", // Icon for the language
            extensions: ["rs"], // Extensions of the language
            // Keywords of the language
            keywords: [
                "as", "break", "const", "continue", "crate", "else", 
                "enum", "extern", "fn", "for", "if", "impl", "in", 
                "let", "loop", "match", "mod", "move", "mut", "pub", 
                "ref", "return", "self", "static", "struct", "super", 
                "trait", "type", "unsafe", "use", "where", "while", 
                "async", "await", "dyn", "abstract", "become", "box", 
                "do", "final", "macro", "override", "priv", "typeof", 
                "unsized", "virtual", "yield", "try", "'static",
                "u8", "u16", "u32", "u64", "u128", "usize",
                "i8", "i16", "i32", "i64", "i128", "isize",
                "f32", "f64", "String", "Vec", "str", "Some", "bool",
                "None", "Box", "Result", "Option", "Ok", "Err",
            ],
            // Syntax definitions
            definitions: {
                "comments":   [
                    "(?m)(//.*)$", 
                    "(?ms)(/\\*.*?\\*/)",
                ],
                "strings":    [
                    "(\".*?\")",
                ],
                "characters": [
                    "('.')", 
                    "('\\\\.')",
                ],
                "digits":     [
                    "\\b(\\d+.\\d+|\\d+)",
                    "\\b(\\d+.\\d+(?:f32|f64))",
                ],
                "booleans":   [
                    "\\b(true)\\b", 
                    "\\b(false)\\b",
                ],
                "functions":  [
                    "fn\\s+([a-z_][A-Za-z0-9_]*)\\s*\\(",
                ],
                "structs":    [
                    "(?:trait|enum|struct|impl)\\s+([A-Z][A-Za-z0-9_]*)\\s*", 
                    "impl(?:<.*?>|)\\s+([A-Z][A-Za-z0-9_]*)",
                    "([A-Z][A-Za-z0-9_]*)::",
                    "impl.*for\\s+([A-Z][A-Za-z0-9_]*)",
                ],
                "macros":     [
                    "\\b([a-z_][a-zA-Z0-9_]*!)",
                ],
                "attributes": [
                    "(?ms)^\\s*(#(?:!|)\\[.*?\\])",
                ],
                "references": [
                    "&str", "&mut", "&self", 
                    "&i8", "&i16", "&i32", "&i64", "&i128", "&isize",
                    "&u8", "&u16", "&u32", "&u64", "&u128", "&usize",
                    "&f32", "&f64",
                ]
            }
        ),
    ],
)
```

## The parts of the configuration file

### General
| Variable                  | Description                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                  | Default value | Image |
|---------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|-------|
| line_number_padding_right | This changes the amount of padding, measured in space characters (" "), to the right of the line numbers                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | 2             |   ![](https://i.postimg.cc/cLV7G3c0/image.png)    |
| line_number_padding_left  | This changes the amount of padding, measured in space characters (" "), to the left of the line numbers.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     | 1             |   ![](https://i.postimg.cc/Y9BxYF4b/image.png)    |
| tab_width                 | This changes the amount of spaces within a tab.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | 4             |   ![](https://i.postimg.cc/tC8nsjnz/image.png)    |
| undo_period               | This is the amount of time in seconds for the changes in the current patch to be commited. Editor events are grouped by patches. For example if you type "Hello World" in to the editor you could split it up into 2 patches, one inserts "Hello " and the other inserts "World". This is so that when you initiate an undo, it removes words instead of having to spam the undo key binding to remove individual characters. There are several circumstances where Ox will commit a patch and start a new one, one of them is when you have stopped typing for the number of seconds defined here, perhaps for a break or for thought. Ox will automatically save the changes and put them onto the undo stack in case you need to go back. | 5             |   ![](https://i.postimg.cc/bYWwTRYy/image.png)    |

### Theme


### Highlights


### Languages
