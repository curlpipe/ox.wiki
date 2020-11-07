# Configuration

This will go over how to customize and tweak Ox to make it your own. It'll teach you how to make your own syntax highlighting rules, change colours in the editor, and what each item in the configuration is.

Ox uses the [RON](https://github.com/ron-rs/ron) configuration format. You can learn it by clicking it. It is quite easy to learn and allows a greater level of control for configuration.

Before continuing, this is a part of the editor that will change very very frequently with versions 0.\*.\* and when updating, you may need to check this section for changes to how the configuration file is structured.

## Setting up a configuration file
You can create a configuration file in 2 different places or specify a particular place for the editor to source a configuration file from.

You can provide Ox with an argument that tells it the path to the configuration file. E.g. `ox --config ~/.config/ox.ron`

By default, Ox will look at your `XDG_CONFIG_HOME` directory for the configuration file.
In case you don't have this defined, Ox will look for the configuration file in `~/.config/ox/ox.ron`.
You don't need to define a configuration file as Ox has built in values.

If your configuration file has missing fields or has invalid syntax, you will see an error in your command bar below the status line explaining the issue.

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
        // Values:
        // %f - File name
        // %F - File name with full path
        // %I - Language specific icon with leading space
        // %i - Language specific icon
        // %n - Language name
        // %l - Current line number in the document
        // %L - Total number of lines in the document
        // %x - X position of the cursor
        // %y - Y position of the cursor
        // %v - Version of the editor (e.g. 0.2.6)
        // %d - Dirty file indicator text
        // %D - Dirty file indicator icon
        status_left:  " %f%d %D │ %n %i", // Left part of status line
        status_right: "並 %l / %L │ 﫦(%x, %y) ", // Right part of status line
        tab: "%I%f%d", // Tab formatting
    ),
    // Custom defined macros
    macros: {
        // Macro to move a line up
        "move line up": [
            "store line 1", // Store current line in bank #1
            "delete 0",     // Delete current line
            "move 1 up",    // Move cursor up by 1
            "line above",   // Insert an empty line above
            "move 1 up",    // Move cursor up to the empty line
            "load line 1",  // Load line in bank #1 over the empty line
        ],
        // Macro to move a line down
        "move line down": [
            "store line 1", // Store the current line in bank #1
            "delete 0",     // Delete the current line
            "line below",   // Create an empty line below
            "move 1 down",  // Move cursor down to empty line
            "load line 1",  // Overwrite empty line with line in bank #1
        ],
    },
    // RGB values for the colours of Ox
    theme: Theme(
        editor_bg:        (41, 41, 61), // The main background color
        editor_fg:        (255, 255, 255), // The default text color
        status_bg:        (59, 59, 84), // The background color of the status line
        status_fg:        (35, 240, 144), // The text color of the status line
        line_number_fg:   (65, 65, 98), // The text color of the line numbers
        active_tab_fg:    (255, 255, 255), // The text color of the active tab
        active_tab_bg:    (41, 41, 61), //  The background color of the active tab
        inactive_tab_fg:  (255, 255, 255), // The text color of the inactive tab(s)
        inactive_tab_bg:  (59, 59, 84), // The text color of the inactive tab(s)
        default_theme:    "default", // The default syntax highlights to use
    ),
    // Colours for the syntax highlighting
    highlights: {
        "default": {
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
        "alternative": {
            "comments":   (113, 113, 169),
            "keywords":   (64, 86, 244),
            "references": (64, 86, 244),
            "strings":    (76, 224, 179),
            "characters": (110, 94, 206),
            "digits":     (4, 95, 204),
            "booleans":   (76, 224, 179),
            "functions":  (4, 95, 204),
            "structs":    (4, 95, 204),
            "macros":     (110, 94, 206),
            "attributes": (4, 95, 204),
            "headers":    (141, 129, 217),
            "symbols":    (249, 233, 0),
            "global":     (76, 224, 179),
        },
    },
    // Key bindings
    keys: {
        // Keybinding: [Oxa commands]
        Ctrl('q'): ["quit"], // Quit current document
        Ctrl('s'): ["save"], // Save current document
        Ctrl('w'): ["save ?"], // Save current document as
        Ctrl('p'): ["save *"], // Save all open documents
        Ctrl('n'): ["new"], // Create new document
        Ctrl('o'): ["open"], // Open document
        Ctrl('d'): ["prev"], // Move to previous tab
        Ctrl('h'): ["next"], // Move to next tab
        Ctrl('z'): ["undo"], // Undo last edit
        Ctrl('y'): ["redo"], // Redo last edit
        Ctrl('f'): ["search"], // Trigger search command
        Ctrl('r'): ["replace"], // Trigger replace command
        Ctrl('a'): ["replace *"], // Trigger replace all command
        Alt('a'):  ["cmd"], // Open the command line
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
| status_left  | This is where the format of the left part of the status line is held, you can see the default configration file to learn how this is formatted.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                             |  %f%d %D │ %n %i        |   ![](https://i.postimg.cc/tC8nsjnz/image.png)    |
| status_right | This is where the format of the right part of the status line is held, you can see the default configration file to learn how this is formatted.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | 並 %l / %L │ 﫦(%x, %y) |   ![](https://i.postimg.cc/tC8nsjnz/image.png)    |
| tab          | This is where the format of the tab line is held, you can see the default configuration file to learn how this is formatted.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                              | %I%f%d        |   ![](https://i.postimg.cc/tC8nsjnz/image.png)    |

### Macros
This is where the macros are stored. Macros are a group of Oxa commands that tell the editor to do an action. Ox comes with several fundamental built-in macros that you can utilise and combine to create more complicated and specific purpose editing functions. An example could be writing a macro to move the line that the cursor is in up or down.

Here is an example of a macro that can do that:
```rust
"move line up": [
    "store line 1", // Store current line in bank #1
    "delete 0",     // Delete current line
    "move 1 up",    // Move cursor up by 1
    "line above",   // Insert an empty line above
    "move 1 up",    // Move cursor up to the empty line
    "load line 1",  // Load line in bank #1 over the empty line
],
```
Here, we move the line upwards through the rest of the lines. Typing "move line up" into the command mode or binding it to a key and pressing that key binding will trigger the commands within this macro. The beauty of macros are that you can stack them on top of each other and use your macros to build other bigger more complicated macros.

You can learn how to use Oxa by taking a look at the Oxa section of the wiki.

### Theme
This contains the colours for the parts of the editor such as the background colours. Note that the syntax highlighting colours are not defined here.

| Variable        | Description                                                 | Default value   | Image |
|-----------------|-------------------------------------------------------------|-----------------|-------|
| editor_bg       | The RGB Value for the background of the editor              | (41, 41, 61)    |   ![](https://i.postimg.cc/Jnx1Nn7F/image.png)    |
| editor_fg       | The RGB Value for the default text of the editor            | (255, 255, 255) |   ![](https://i.postimg.cc/vHzW4Ld7/image.png)    |
| status_bg       | The RGB Value for the background of the status line         | (59, 59, 84)    |   ![](https://i.postimg.cc/ZYv7vQf8/image.png)    |
| status_fg       | The RGB Value for the text colour of the status line        | (35, 240, 144)  |   ![](https://i.postimg.cc/ZYv7vQf8/image.png)    |
| line_number_fg  | The RGB Value for the text colour of the line numbers       | (65, 65, 98)    |   ![](https://i.postimg.cc/0j70WL3h/image.png)    |
| active_tab_fg   | The RGB Value for the text colour for the active tab colour | (255, 255, 255) |    ![](https://i.postimg.cc/7hbySnWC/image.png)   |
| active_tab_bg   | The RGB Value for the background of the active tab          | (41, 41, 61)    |   ![](https://i.postimg.cc/7hbySnWC/image.png)    |
| inactive_tab_bg | The RGB Value for the background of the inactive tabs       | (59, 59, 84)    |    ![](https://i.postimg.cc/44FGsjYp/image.png])   |
| inactive_tab_fg | The RGB Value for the text colour of the inactive tabs      | (255, 255, 255) |   ![](https://i.postimg.cc/44FGsjYp/image.png)    |
| default_theme   | The name of the theme to use when starting Ox               | default         |   ![](https://i.postimg.cc/NFgmd173/image.png)    |

### Keys
This is a section where you get to tell Ox what to do on what key binding. This is a very simple section to understand.

```rust
keys: {
    Ctrl('q'): ["quit"], // Quit current document
    Ctrl('s'): ["save"], // Save current document
    Ctrl('n'): ["new"], // Create new document
    Ctrl('o'): ["open"], // Open document
    Alt('a'):  ["cmd"], // Access the command line
},
```
In this example, you can see Oxa commands linked up to commands. The left side is the key binding, where `Ctrl` links up to the control key on your keyboard and the `Alt` links up to your alt key on your keyboard. The characters enclosed by the brackets are the key you need to press while holding the modifier key. The part on the right, you can see the array of Oxa commands to run. You can put your custom macros here or the pre-defined ones. You can bind any control or alt key you wish and link it to any commands.

### Languages
The syntax highlighting works by selecting "tokens". Tokens are the parts of the code that you want highlighted.
The tokens can be anything from numbers to strings to keywords. 
You can define the tokens manually using [Regular Expressions](https://github.com/curlpipe/awesome-learning#regex), however I have pre-written the token definitions for many languages already, which can be found in the example configuration file in the `config` folder.

| Variable    | Description                                                                                        | Examples                                                                                                 | Image |
|-------------|----------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------------------------|-------|
| name        | This is where you can name the language.                                                           | E.g. "Rust", "Ruby", "Javascript", "Python"                                                              |       |
| icon        | This is where you can set an icon for the language using NerdFonts or other unicode characters.    | E.g. ""                                                                                                 |       |
| extensions  | This is an array of the file extensions related to the language.                                   | E.g. Python files have the extensions of "py" or "pyw" so we can put this into an array as ["py", "pyw"] |       |
| keywords    | This is where you can put your keywords for the language.                                          | E.g. ["print", "return", "while", "for"]                                                                 |       |
| definitions | This is where you can define the tokens of the language. You can read about what tokens are above and below. | E.g. "digit": [r"\d"],                                                                                   |       |

#### Understanding the `definitions` section.
Here is an example of a "definitions" section:
```rust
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
}
```

Here we are defining 3 tokens, `characters`, `strings` and `comments`. Each of these are a specific parts of the code that we want to highlight. Each token is an array with strings inside them which contain regular expressions [which you can click here to learn about](https://github.com/curlpipe/awesome-learning#regex). The regular expressions format follows the Rust regular expressions which you can read about by clicking [here](https://docs.rs/regex/#syntax). Some of the tokens start with `(?ms)`. This tells Ox that these tokens span multiple lines, e.g. Multiline comments. You can also define more than one expression for one token, in case the same token has more than 1 form.

You can create new tokens by just adding an item to the definitions section in case there is something else you wish to highlight.

You can link these tokens up to specific colours in the `highlights` section below.

### Highlights
This is the section where you can choose the colours for your syntax highlighting.

You can create your own tokens by adding them to the languages section above. The language definitions link up to this part of the config file. You can link up certain tokens that are defined in the language definitions to an RGB value. For example, you can link up `strings` to be green. `(0, 255, 0)` is a shade of green you could use, that might be an eyesore for you, in that case you can use a colour picker to select a different shade of green or a different colour entirely.

Here is an example of a highlights section:
```rust
highlights: {
    "default": {
        "comments": (113, 113, 169),
        "keywords": (134, 76, 232),
        "strings":  (134, 76, 232),
    },
}
```
Here we are assigning colours to the tokens `strings`, `characters` and `digits` defined in the languages section. The "default" is the theme name. You can store multiple themes in one config file and switch between them using the `theme` command which you can learn about in the Oxa section in this wiki.

