# Return To Zero Wiki

## Summary
1. How to install/compile the sources
2. How to add an action or condition
3. How to create a page
4. How to create your custom game

## 1.How to install/compile the sources
Let's learn how to get the sources and compile.

### Download the sources
Go to the release and download one tagged with <code>custom</code>.

### Compile the sources
To compile the code, go to the folder named <code>cmp</code> for compiling.

If you haven't installed [chocolatey](https://chocolatey.org/) run <code>dependencies.ps1</code> to install it with the [llvm](https://community.chocolatey.org/packages/llvm) library.

If you have already installed [chocolatey](https://chocolatey.org/), only execute <code>choco install llvm</code> from powershell.

When it's done, just execute <code>build.ps1</code>, and a messagebox will ask you to direct start your build or last build.

The build is located in the sources root.

### Add a source file
To add a source file, open the file names <code>list.txt</code> located in the folder <code>code</code>.

Write the source "*.c" path from where is located the <code>build.ps1</code> and thats all.

You can write comment line using a "#".

And now you are ready to code.

## 2.How to add an action or condition
In the source <code>cmd.c</code> you'll find two function (the two first).

In `void execute_cmd(char* cmd, Page* page);` you can add an action.

In `bool test_cond(char* cond, Player player);` you can add a condition.

## 3.How to create a page
All pages is write in a [toml](https://toml.io/en/) file.

Please go to [the toml website](https://toml.io/en/) before create your first page.

You need to create two table.
1. [info]
2. [buttons]

#### INFO
In you have two field:
1. `title` store the title printed to the screen.
2. `text` store the text printed to the screen.

#### BUTTONS
You can create how many you want buttons.

Each button is defined an array with 3 values:
1. Title
2. Actions
3. Condition

To find all actions and conditions possible, go to the main [README](https://github.com/eVisualUser/Return-To-Zero/blob/main/README.md).

## 4.How to create your custom game.
Let's doing it step by step:
1. Create a project directory.
2. Place a copy of the executable in (if you wont compile, download a game release and thief the executable).
3. Get the `input` file from the sources and edit it as your wish.
4. Create a folder named `pages`
4. In this folder create a file names `index.csv`
5. Create a page named `failed.toml`, this page will be loaded if you a page doesn't exist.
6. Create your first page, that can be your main menu.
7. Write the path of your first page into the csv file with this id next (example : `./menu.toml;000;`).
8. Execute the executable and try your game.
