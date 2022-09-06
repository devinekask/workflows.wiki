# Terminal

A basic knowledge of how to use the command line is essential in our field.

As a starter, have a look at [this article](https://www.freecodecamp.org/news/command-line-for-beginners/) You don't have to know everything by heart, it is just to give you some background info. You can skip the 'grid' and 'script' part.

## Important Terminal commands

The following commands should be easy for any developer to use:

- `ls`: Display a list of files and folders in the current folder. If you also want to see the hidden files & the file attributes, you can run `ls -al`.
- `cd foldername`: Navigates to the folder named after the command. This folder will then become the active folder in your Terminal. In this example, navigate to the folder named "folder name". Instead of a relative name (i.e. a name of a folder that is in the current active folder), you can also enter a full path (starting with a forward slash). Tip: you can drag a folder or file from your finder to the terminal window to place the full path to that folder or file in the window.
- `cd ..`: Navigate to the parent directory so that it becomes the active directory.
- `mkdir foldername`: create a folder with the name specified after the command. In this case, create a folder called "folder name" in the active folder.
- `rm -d foldername`: delete a particular folder. This only works if the folder is empty. If you want to delete a non-empty folder, you can use additional options: `rm -rdf foldername` will delete the folder including subfolders and files.
- `rm filename`: delete a specific file.
- `mv originalname newname`: move or rename a file. You can also use absolute / relative paths to move files to another folder.
- `cp originalname newname`: copy a file to a new location.
- `cat filename`: display the contents of a particular file in your terminal window.
- `echo "hello world"`: display the text between the quotes in the terminal window.

TODO ### Options - and -- =

TODO ### Hidden files

TODO ### Profile file

TODO ### VS Code terminal

### Autocomplete

By using the `tab` key, you can trigger autocomplete on commands or file and folder names. Type part of the command or part of the path and press tab to autocomplete. This way you can save a lot of time, and you also avoid typing errors.

By using the `up` (and then `down`) keys, you can browse through your previous commands. Very useful!

### Passing output to somewhere else

You can also write output from a command to a file, using the `>` character:

- `ls > test.txt` will write the output of the ls command to a file called test.txt.
- `echo "hello world" > hello.txt` will write the output of the echo command (the text "hello world") to a file called hello.txt.

### Dollar sign

When providing examples of command line commands and output, a dollar sign is used to indicate the difference between a command and output. A `$` means that you have to run that command.

When a fragment only contains commands, no dollar signs are used.

## Warning

Do not just copy-paste terminal statements without understanding what they do. If you are not sure, try to grasp them by using a tool like <https://explainshell.com/>

---

[Next: Git intro](git-01-intro)
