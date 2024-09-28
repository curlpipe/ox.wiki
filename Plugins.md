## Introduction

If there is a feature you would like to integrate into Ox that doesn't currently come as standard, then the plug-in API may allow you to implement this feature.

As with the rest of the configuration, the language used is Lua and plug-ins are imported in the same configuration file (`~/.oxrc`)

### Official Plug-ins

You can also use other people's plug-ins. 
See the `plugins` folder in the repository to see some pre-made plugins, including auto bracket pairs and automatic indentation. 
To enable these plug-ins, please see the `Plugin Distribution` section below.

Here are a brief list of official plugins:
- Pairs (to create a corresponding ending character for pairs of brackets or quotes)
- Autoindentation (to automatically indent / dedent your code as you write it without you needing to press the tab key so much)
- Pomodoro (to help you time your work and break time)
    - Please note that to enable this plug-in, you will need to have `load_plugin("pomodoro.lua")` at the bottom of your config file and add `{pomodoro_show}` somewhere in your status line to show the state of the timer
    - To activate the timer, run the command `pomodoro start`
    - To deactivate the timer, run the command `pomodoro stop`

#### Built-in Plug-ins

Some of the above plug-ins are "built-in" which means that you don't actually need to install them as they come with the Ox binary as standard and are enabled.

The built-in plug-ins are: `autoindent` and `pairs`.

If you want to run a modified version of a built-in plug-in, then you can place the modified lua file of these plug-ins, and install them just as you would any other plug-in (see distribution of plug-ins).

At the bottom of your user configuration file, add `load_plugin("name_of_plugin.lua")`.

If you want to *disable* a built-in plug-in because you don't like the feature, just create a user configuration and *don't* include the `load_plugin` call for the plug-in you want to disable and ox will recognise your preference and not load it in.

### Editor API

When writing plug-ins, you are very likely going to want to interact with the editor somehow, whether it's displaying a message to the user, or writing some text for them. The way to interact with the editor is through the API. There are a wide range of methods available for you to call, attached to an  `editor` table.

Here are all the commands that you can run that may come in handy:

|  Command | Description  | Example usage  |
|---|---|---|
|  `editor:display_error` | This command will display an error message to the user (red by default)  | `editor:display_error("file not found")` which will display an error message saying "file not found"  |
|  `editor:display_warning` | This command will display a warning message to the user (yellow by default)  | `editor:display_warning("backup failed")` which will show a warning message saying "backup failed"  |
|  `editor:display_info` | This command will display an information message to the user (blue by default)  | `editor:display_info("time to take a break")` which will show info to the user asking them to take a break  |
|  `editor:prompt` | This command will ask the user for something and return what they entered | `name = editor:prompt("What's your name")` which will ask the user their name and store their answer in the `name` variable |
|  `editor:insert` | This command will insert specified text at the place where the cursor currently is in the document  | `editor:insert("3.141")` which will insert PI (the number) where the user's cursor currently is |
|  `editor:remove` | This command will essentially just simulate the user pressing the backspace key, and will delete whatever is behind the cursor  | `editor:remove()` which will simulate the user pressing backspace  |
|  `editor:insert_line` | This command will insert a line at the current position of the cursor, it essentially simulates the user pressing the enter key  | `editor:insert_line()` which will simulate the user pressing enter  |
|  `editor:remove_line` | This command will delete the line that the cursor is currently on  | `editor:remove_line()` which will remove the line where the cursor is, e.g. line 3 if the cursor is on line 3  |
|  `editor:move_to` | This command will move the cursor to a specified x and y coordinate in the document  | `editor:move_to(3, 1)` which will move the cursor to the third character (x coordinate) on the first line (y coordinate)  |
|  `editor:move_up` | This command will move the cursor one upwards  | `editor:move_up()` which will move the cursor to the line above where it currently is  |
|  `editor:move_down` | This command will move the cursor one downwards  | `editor:move_down()` which will move the cursor to the line below where it currently is  |
|  `editor:move_left` | This command will move the cursor one to the left  | `editor:move_left()` which will move the cursor to the left  |
|  `editor:move_right` | This command will move the cursor one to the right  | `editor:move_right()` which will move the cursor to the right  |
|  `editor:move_home` | This command will move the cursor to the beginning of the current line  | `editor:move_home()` which will move the cursor to the beginning of the line it is currently on  |
|  `editor:move_end` | This command will move the cursor to the end of the current line  | `editor:move_end()` which will move the cursor to the very end of the line it is currently on |
|  `editor:move_page_up` | This command will scroll up a page e.g. if the viewport is 20 lines in height, then it will scroll 20 lines upwards  | `editor:move_page_up()` which will move up one page  |
|  `editor:move_page_down` | This command will scroll down a page e.g. if the viewport is 20 lines in height, then it will scroll 20 lines downwards  | `editor:move_page_down()` which will move down one page  |
|  `editor:move_top` | This command will move the cursor to the first line in the document  | `editor:move_top()` which will move to the top of the document  |
|  `editor:move_bottom` | This command will move the cursor to the last line in the document  | `editor:move_bottom()` which will move to the bottom of the document  |
|  `editor:move_previous_word` | This command will move the cursor to the previous word (separated by spaces)  | `editor:move_previous_word()` which will move the cursor to the previous word  |
|  `editor:move_next_word` | This command will move the cursor to the next word (separated by spaces)  | `editor:move_next_word()` which will move the cursor to the next word  |
|  `editor:insert_at` | This command will insert text at a certain x and y location  | `editor:insert_at("Hello", 2, 3)` which will insert the text "hello" at the 2nd character of the 3rd line |
|  `editor:remove_at` | This command will remove the a character at a certain x and y location  | `editor:remove_at(4, 1)` which will remove the 4th character on the 1st line  |
|  `editor:insert_line_at` | This command will insert a line at a certain line number  | `editor:insert_line_at("new line", 4)` which will create a new line on line 4 of the document with the text "new line"  |
|  `editor:remove_line_at` | This command will remove the line at a certain index  | `editor:remove_line_at(4)` which will remove the 4th line in the document  |
|  `editor:open_command_line` | This command will open the command line  | `editor:open_command_line()` which will open the command line  |
|  `editor:previous_tab` | This command will move to the previous document that is currently opened in the editor  | `editor:previous_tab()` which will move focus to the previous document that is currently opened  |
|  `editor:next_tab` | This command will move to the next document that is currently opened in the editor  | `editor:next_tab()` which will move focus to the next document that is currently opened  |
|  `editor:new` | This command will create and open a new document for the user to write in  | `editor:new()` which will create a new document  |
|  `editor:open` | This command will ask the user for a file name and then open that file  | `editor:open()` which will ask the user for a file to open, and then open it  |
|  `editor:save` | This command will save the document the user is currently on  | `editor:save()` which will save the current document  |
|  `editor:save_as` | This command will ask the user for a file name and save the current document to that path  | `editor:save_as()` which will ask the user for a path to save the current document to  |
|  `editor:save_all` | This command will save all currently opened documents  | `editor:()` which will save all opened documents  |
|  `editor:quit` | This command will quit the current document (and the whole editor if all documents are quit out of)  | `editor:quit()` which will close the current document (and the whole editor if all documents have been closed)  |
|  `editor:undo` | This command will trigger an undo action  | `editor:undo()` which will undo the last change the user made  |
|  `editor:redo` | This command will trigger a redo action  | `editor:redo()` which will redo the last change the user made  |
|  `editor:search` | This command will trigger the search wizard  | `editor:search()` which will ask the user for what they wish to search for and move the cursor along all matches  |
|  `editor:replace` | This command will open the replace wizard  | `editor:replace()` which will ask the user what they want to replace and what to replace with, and then provide options to replace certain instances or all instances  |
|  `editor:get_character` | This command will get the character that the cursor is currently over  | `editor:get_character()` which will return `e`, for example, if the cursor in the editor is next to the letter `e` in the document |
|  `editor:get_character_at` | This command will get a character at a certain location within the document  | `editor:get_character_at(3, 1)` which will get the 3rd character on the first line |
|  `editor:get_line` | This command will get the line the cursor is currently on in the document  | `editor:get_line()` which will get line 2, for example, if the cursor in the document is currently at line 2 |
|  `editor:get_line_at` | This command will get the line at a certain index  | `editor:get_line_at(5)` which will get the fifth line in the document |
|  `editor:move_to_document` | This command will move to a document that is currently open | `editor:move_to_document(0)` which will move to the first document that is open in the editor |
|  `editor:move_previous_match` | This command will move to a previous instance of a certain string | `editor:move_previous_match("self")` which will search backwards until it finds the text `self`, and then move the cursor to where that text is in the document |
|  `editor:move_next_match` | This command will move to the next instance of a certain string  | `editor:move_next_match("bar")` which will search forwards until it finds the text `bar`, and then move the cursor to where that text is in the document |
|  `editor:hide_help_message` | This command will hide the in-editor help message  | `editor:hide_help_message()` which will hide the help message |
|  `editor:show_help_message` | This command will show the in-editor help message | `editor:show_help_message()` which will show the help message |
|  `editor:set_read_only` | This command will set the file's read only status  | `editor:set_read_only(true)` which will make the file that is currently open read only |
|  `editor:set_file_type` | This command will set the file type of the file that is currently open  | `editor:set_file_type("py")` which will set the file type of the file currently open to a python file, and enable language-specific features such as syntax highlighting |
|  `editor:select_up` | This command will move the cursor up whilst selecting  | `editor:select_up()` which will move the cursor up whilst selecting |
|  `editor:select_down` | This command will move the cursor down whilst selecting  | `editor:select_down()` which will move the cursor down whilst selecting |
|  `editor:select_left` | This command will move the cursor left whilst selecting  | `editor:select_left()` which will move the cursor left whilst selecting |
|  `editor:select_right` | This command will move the cursor right whilst selecting  | `editor:select_right()` which will move the cursor right whilst selecting |
|  `editor:select_all` | This command will select all the text in the currently open document  | `editor:select_all()` which will select all the text in the currently open document |
|  `editor:copy` | This command will copy the currently selected text  | `editor:copy()` which will copy the currently selected text |
|  `editor:reload_config` | This command will reload the config file for when you want to load in any changes | `editor:reload_config()` which will reload the configuration file |
|  `editor.cursor` | This command will return the current cursor position of the document  | `editor.cursor.x` which will return the x coordinate of the cursor (the character) and `editor.cursor.y` which will return the y position of the cursor (line number) |
|  `editor.document_name` | This command will return the name of the document  | `editor.document_name` which will return the name of the document that is currently being looked at |
|  `editor.document_length` | This command will return the number of lines in the document currently open  | `editor.document_length` which will return 300 if the document currently being looked at is 300 lines in length |
|  `editor.document_type` | This command will return the type of document you're looking at  | `editor.document_type` which will return "Python", for example, if you are looking at a `.py` file |
|  `editor.version` | This command will return the version of the editor  | `editor.version` which will return "0.4.3" if you're using version 0.4.3 of Ox |
|  `editor.current_document_id` | This command will give the ID of the document that the user is currently looking at  | `editor.current_document_id` which will return `1` for example, if the user is looking at the second document open and `0` if the user is looking at the first one  |
|  `editor.document_count` | This command will return the number of documents currently open  | `editor.document_count` which will return `5` if there are 5 documents currently open in the editor |
|  `editor.pasting` | This command will return true if the editor is currently having text pasted into it  | `editor.pasting` will return true if the user is currently pasting something into the editor and vice versa for false |

Now you know how to interact and control the editor from your plug-ins, you can get to work writing them.

Please note that you can use all APIs available in the standard library of Lua, e.g. shell commands.

#### Examples of Plug-ins

##### Displaying the date and time to the user in the editor

```lua
handle = io.popen("date") -- run the "date" command to get the date and time
date = handle:read("*a") -- read the result of the command
handle:close()

-- Now display to the user the date and time
editor:display_info("The date and time is currently: " .. date)
```

##### Auto HTML tags

Here, we ask the user for their HTML tag name e.g. `body` or `h1` and then insert both the starting and ending tags for them to use

```lua
tag_name = editor:prompt("Tag name")
editor:insert("<" .. tag_name .. ">\n\n</" .. tag_name .. ">" )
```

For example, if the user puts in `style`, it would write:

```html
<style>

</style>
```

in their document (at the location of where the cursor currently is)

This would be a quick way to write HTML tags without having to repeat yourself all the time

### Running your plug-ins

Now you've been able to understand how to write your plug-ins, we must go over how to start them when in the editor.

There are three ways to trigger plug-ins:

1. On key press
2. When a command is run (by default, you can access the command line by using the key combination <kbd>Ctrl</kbd> + <kbd>K</kbd> and then typing in a command there)
3. When rendering the status line, greeting message or help message

#### Key Bindings

##### The format of keys

In the configuration file, key presses are represented with strings.

Modifiers, such as `ctrl`, `alt` and `shift` come first, followed by key codes e.g. `backspace` or `z` or `4`

Here are some examples:
- `a` - the a key on the keyboard is pressed
- `ctrl_a` - the control key is held down, followed by the a key being pressed
- `ctrl_alt_s` - the control key is held down, then the alt key is held, then the s key is pressed
- `esc` - the escape key is pressed

##### Mapping key bindings to plug-ins

When the user presses a key, Ox will send that key press through to your configuration file. It will check in a table called `event_mapping` for a key combination corresponding to the key the user pressed and then run the function that was attached to that key combination.

It's probably better demonstrated with an example:

```lua
event_mapping = {
    ["ctrl_h"] = function()
        editor:display_info("You pressed CTRL and H")
    end,
}
```

here you can see the binding of ctrl h to a function which will display an info message to the user.

in the default config file (in `config/.oxrc` in the repository) you can see a list of all the key bindings that are used by default.

You are free to use any key binding for whatever purpose you please.

#### Custom Commands

So, perhaps you don't want to run a plugin on a key press, or you would like your plug-in to act differently depending on what the user inputs. This can be done through custom commands.

Just like with key bindings, you can add custom commands into the configuration file at `~/.oxrc`.

When a command is run, it is shown to the configuration file, which can then determine how to deal with that command.

The `command` table defines how to handle various commands to the user. The keys are the command name, and the values are functions.

Here is an example:

```lua
commands = {
    ["greet"] = function(arguments)
        editor:display_info("Hello, " .. arguments[1] .. ", nice to meet you")
    end,
}
```

When the user writes a command that starts with `greet`, followed by some arguments (separated by spaces), it will take the first argument the user provided, and display a message to greet the user.

For example, if I were to open the command line using <kbd>Ctrl</kbd> + <kbd>K</kbd> (which is the default key binding for opening the command line), and run the command `greet James` then the first argument would be `James`, and the editor would display `Hello, James, nice to meet you`. Arguments are a list of what the user has put in (after the initial command name, which is `greet` in this case)

You could extend on this (to demonstrate multiple arguments) as such:

```lua
commands = {
    ["greet"] = function(arguments)
        first_name = arguments[1]
        surname = arguments[2]
        editor:display_info("Nice to meet you, " .. first_name .. " " .. surname)
    end,
}
```

where we use the first argument as the first name and the second as the surname.

E.g. `greet James Smith` would display `Nice to meet you, James Smith` to the console (here using both the first and second argument)

#### On The Status Line, Greeting Message or Help Message

In your plugin, if you were to write a function that returned a string, such as:

```lua
function show_pomodoro()
    return "Time remaining: " .. pomodoro.time_left .. " minutes"
end
```

then you would be able to put the return value of this function into the status line, by adding `{show_pomodoro}` in one of the parts of the status line, greeting message or help message.

Now, every time the editor renders, it will call your lua function, take the string that was returned and then display on the status line.

This makes your plug-ins feel just like a built-in feature!

### Distribution of Plug-ins

There may come a time where you want to distribute your plug-in or download someone else's plug-in.

#### Downloading a Plug-in

You can see a list of plug-ins you might want to use in the `plugins` folder in the repository. This includes plug-ins such as auto bracket pairs (for quick editing) and auto indentation in code files.

You may also find another plug-in elsewhere, such as on github.

Plug-ins should be in a single lua file (or multiple lua files with a central one that imports the others).

Download all lua files and place them in your `~/.config/ox/` folder (on unix based systems) or in an `ox` folder in your user's home directory on windows (e.g. `C:/Users/Boris/ox/`).

Then, in your configuration file, you can import plugins by using the `load_plugin` function, which takes as argument the file name of the plug-in e.g. `pomodoro.lua`: `load_plugin("pomodoro.lua")`.

##### Example

Say you want to install the `pairs.lua` plug-in, which is included in the `plugins` folder.

1. Download it and put it in the `~/.config/ox/` folder as `~/.config/ox/pairs.lua`
2. Load it in your configuration file (it is best to put it at the bottom of the config file)
    ```lua
    load_plugin("pairs.lua")
    ```
    Ox will look in the directory for the plug-in `pairs.lua`, which we downloaded in step 1
3. Now when the editor is opened, the plugin should be up and running


#### Packaging a Plug-in

If you want to set key bindings in your plug-in, you can do it, for example, like this:

```lua
event_mapping["ctrl_h"] = function()
    -- Your plugin code goes here
end
```

This just adds to the same `event_mapping` object the user has in their config file.

Similarly, to add in a command, you can do the following:

```lua
commands["name"] = function(arguments)
    -- Your plugin code goes here
end
```

To package a plug-in, simply take the lua files where you have written your plug-in and then you are free to distribute them on github or through other means where users can download and import them.

Coming soon: an easy plug-in manager to speed up plug-in installation
