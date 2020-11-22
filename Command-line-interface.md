# Command line interface

This will cover how to start Ox from your command line and the options you can use to launch Ox in a specific way.

You can access the help menu by running
```sh
ox --help
```
This will display the help menu and provide a list of all the arguments available.

Ox can be started up by using the command
```sh
ox
```
This will launch Ox into a blank document, ready to be edited.

You can open files by providing the names like so:
```sh
ox file.rs
```
This will automatically open up the file `file.rs`

You can also open multiple files at once.
```sh
ox file1.rs file2.rs file3.rs
```
After running this, you'll see all your files (`file1.rs`, `file2.rs`, `file3.rs` in this case) opened in tabs across your screen.

You can check your version by running
```sh
ox --version
```

You can also change the configuration directory by running
```sh
ox --config /path/to/configuration.ron
```
The editor will read a specific configuration file on your system.

In versions above 0.2.7, you can use a handy trick from the command line to jump to a specific location in the file. You can do this by formatting your files like this:
```sh
ox file.txt:100
```
This above will open `file.txt` and automatically go to the 100th line in the file

Here's another example:
```sh
ox file.txt:100:10
```
This is another format in where it will open up `file.txt` and jump to the 100th line and 10th character across.

In general, the format of this feature is as follows:
```sh
ox FILENAME:LINE:CHARACTER
```

Also in 0.2.7 and above, you can access a read only mode by providing the `-r` argument
```sh
ox -r file.txt
```
This will open `file.txt` in read only mode. This means that you will not be able to edit the file.