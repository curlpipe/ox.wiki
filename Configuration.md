## Introduction

Ox uses [Lua](https://lua.org) as a configuration language.

You can find an example configuration file (which is probably the easiest way to learn how to configure).

As standard, your configuration file is located in `~/.oxrc`.

Ox will **not** install this for you as standard, and instead will use built-in defaults.

You will need to create this `~/.oxrc` file yourself. I recommend pulling the default configuration file found in the `config` folder in the main repository and copying it to `~/.oxrc`. 

You can use the following commands to do this:

```sh
cd ~
curl -O https://github.com/curlpipe/ox/raw/master/config/.oxrc
```

Then, feel free to play around with this configuration file.

See the `Configuration` section below to see more details on how the configuration file is structured

## Configuration

You can change many aspects of Ox:
- Colours of the editor
- Colours of the syntax highlighter
- Line numbers
- Status line contents and padding / alignment
- Contents and visibility of the greeting message

### Format of Colours

This is a very important part to understand

Colours in the ox configuration file can be of the following form:

`{RED, GREEN, BLUE}` for rgb colours

`"HEX CODE"` for hex codes (be sure to include the \#)

`"COLOUR NAME"` for various colour names e.g. `red`, `green`, `darkblue`, `magenta` etc

### Editor Colours

Be sure to check out the `Format of Colours` section above to learn how to structure colours

In the configuration file, the `colors` table is in charge of storing the colours the editor should be.

You can change the colours of the editor by setting the following variables:

Note `foreground` is equivalent to text colour and `background` is the background colour of the text.

---
**Editor**

background found in `colors.editor_bg`

it can be set (for example) like `colors.editor_bg = "black"`

![](https://i.postimg.cc/Jnx1Nn7F/image.png)

foreground found in `colors.editor_fg`

it can be set (for example) like `colors.editor_fg = "black"`

![](https://i.postimg.cc/vHzW4Ld7/image.png)

---
**Line Numbers**

background found in `colors.line_number_bg`

it can be set (for example) like `colors.line_number_bg = "black"`

foreground found in `colors.line_number_fg`

it can be set (for example) like `colors.line_number_fg = "black"`

![](https://i.postimg.cc/0j70WL3h/image.png)

---
**Status Line**

background found in `colors.status_bg`

it can be set (for example) like `colors.status_bg = "black"`

foreground found in `colors.status_fg`

it can be set (for example) like `colors.status_fg = "black"`

![](https://i.postimg.cc/ZYv7vQf8/image.png)

---
**Highlight**

found in `colors.highlight`

it can be set (for example) like `colors.highlight = "black"`

---
**Active Tabs**

found in `colors.active_tab_bg` and `colors.active_tab_fg`

it can be set (for example) like `colors.active_tab_fg = "black"`

![](https://i.postimg.cc/7hbySnWC/image.png)

---
**Inactive Tabs**

found in `colors.inactive_tab_bg` and `colors.inactive_tab_fg`

it can be set (for example) like `colors.inactive_tab_bg = "black"`

![](https://i.postimg.cc/44FGsjYp/image.png])

---
**Info Message**

background found in `colors.info_bg`

it can be set (for example) like `colors.info_bg = "black"`

foreground found in `colors.info_fg`

it can be set (for example) like `colors.info_fg = "black"`

![](https://i.postimg.cc/3W5ptFFW/image.png)

---
**Warning Message**

background found in `colors.warning_bg`

it can be set (for example) like `colors.warning_bg = "black"`

foreground found in `colors.warning_fg`

it can be set (for example) like `colors.warning_fg = "black"`

![](https://i.postimg.cc/sfBN0fJR/image.png)

---
**Error Message Background**

background found in `colors.error_bg`

it can be set (for example) like `colors.error_bg = "black"`

foreground found in `colors.error_fg`

it can be set (for example) like `colors.error_fg = "black"`

![](https://i.postimg.cc/nrQBKP76/image.png)

---

### Syntax Highlighter Colours

![](https://i.postimg.cc/ygbDd3Gj/image.png)

The `syntax` object is in charge of all things syntax highlighting.

Use the `set` method to set the colour of certain tokens.

Note "tokens" refers to the different snippets of programs that should be highlighted. For example "return" is a keyword in many languages, and therefore, all keywords found in a source file will become "keyword tokens" and will all share a common colour. For example, in rust, keyword tokens include "return", "fn", "if" etc, and it makes sense that all these should be the same colour. These all become keyword tokens. 

So to set the colour of these tokens, which themselves are groups of certain snippets of text (e.g. "return"), you can do the following:

`syntax:set("TOKEN NAME", COLOUR)`

where `TOKEN NAME` becomes the name of the token and `COLOUR` is the corresponding colour (see the `Format of Colours` section above to see how to write colours into the configuration file)

So for example, if we wanted to make keywords orange, we should include the following in the configuration file:

```lua
syntax:set("keyword", {255, 165, 0})
```

Here, the RGB value of orange is provided.

If you want a full list of the tokens that are provided to ox with explanations of what they cover, here you go:

- `string` refers to strings in various programming languages
- `comment` refers to comments in various programming languages
- `digit` refers to digits in various programming languages
- `keyword` refers to keywords in various programming languages
- `attribute` refers to attributes in various programming languages
- `character` refers to characters in various programming languages
- `type` refers to types in various programming languages
- `function` refers to function names in various programming languages
- `header` refers to headers in various programming language
- `macro` refers to macro names in various programming languages
- `namespace` refers to namespaces in various programming languages
- `struct` refers to the names of structs, classes, enums in various programming languages
- `operator` refers to operators in various programming languages e.g. +, \-, \* etc
- `boolean` refers to booleans in various programming langauges e.g. true / false
- `table` refers to tables in various programming languages
- `reference` refers to references in various programming languages
- `tag` refers to tags in various markup langauges e.g. HTML \<p\> tags
- `heading` refers to headings in various markup languages e.g. \# in markdown
- `link` refers to links in various markup languages e.g. URLs
- `key` refers to keys in various markup languages
- `quote` refers to quotes in various markup languages e.g. \> in markdown
- `bold` refers to quotes in various markup languages e.g. \*\* in markdown
- `italic` refers to quotes in various markup languages e.g. \* in markdown
- `block` refers to code blocks in various markup languages e.g. \`\`\` \`\`\` in markdown
- `list` refers to bullet lists in various markup languages e.g. lines starting with \- in markdown

You can set each of these tokens individually. I recommend using the default configuration file and tweaking it from there

### Line Numbers

You can enable or disable line numbers by setting `line_numbers.enabled`

E.g. `line_numbers.enabled = false` disables line numbers, `line_numbers.enabled = true` enables line numbers

### Status Line

A status line is made up of "parts" these are groups of information.

For example, if you want some of the status line on the left (e.g. file name, file type) and some of the status line on the right (e.g. cursor position), then you must create two parts.

To create parts, you can use the `status:add_part` method to add a part to the status line.

E.g. `status:add_part("PART FORMAT STRING")`

An example part format string is as follows: `This is my file: {file_name}`

If you look at the file `text.txt` This will show `This is my file: test.txt`

Anything between `{` and `}` is used to bring data from the editor and interpolate it into the status line.

The following options are available:

- `{file_name}` - The name of the file that is currently open
- `{modified}` - Will show `[+]` if the current file differs from the file on the disk and will show nothing if not
- `{file_type}` - This shows the type of file i.e. `Rust` for files with the `rs` extension
- `{cursor_y}` - The line the cursor is on
- `{cursor_x}` - The character the cursor is on (horizontally)
- `{line_count}` - The number of lines in the document currently open

Anything outside of these `{}` will be put in as is, which allows you to put separators or static text

After adding your parts to the status line, the next thing you can set is the alignment / padding

There are two modes to pad / align status parts:

- `around` - this will place padding to the left, right and between parts
- `between` - this will place padding only between parts

You're probably going to want to use `between`, unless you want a more unique look to your status line.

The best way to understand what these look like is to experiment with them.

To set the alignment mode, you can set the `status_line.alignment` variable as such:

```lua
status_line.alignment = "around"
-- OR --
status_line.alignment = "between"
```

### Greeting Message

You can enable / disable the greeting message by setting `greeting_message.enabled`:

```lua
-- For enabling the greeting message: --
greeting_message.enabled = true

-- For disabling the greeting message: --
greeting_message.enabled = false
```

You can also set the actual contents of the greeting message as such:

```lua
greeting_message.format = [[
Ox editor version {version}
]]
```

Here, if you are running version `0.3.3` of the editor, then the greeting message will show `Ox editor version 0.3.3`

As with status lines, anything between `{` and `}` will be replaced with information from the editor.

The following options are available:

- `{version}` - the version of the editor that is running
- `{highlight_start}` - starts the highlight colour from being used as text colour
- `{highlight_end}` - stops the highlight colour from being used as text colour

NOTE: when using `{highlight_start}` or `{highlight_end}`, it is best practice to put these on their own line as not doing so can mess with the alignment of the greeting message.

## Plug-ins

Coming soon: an api to interact with editor commands to help build plug-ins and extra functionality not included as standard
