# Translations files structure
Colobot: Gold Edition uses [gettext format](https://en.wikipedia.org/wiki/Gettext) to translate strings in game. With custom Python scripts they're compiled during engine compilation into `po`, `mo` and `txt` files, which are used by engine. They're stored in 3 directories:

* interface strings are stored as .mo files inside `./lang/[language_code]/` directories 
* SatCom texts are stored as.txt files inside `./data/help/[language_code]` directories
* level strings are stored in `po` files, they're scattered across `./data/levels/[level_type]/` subdirectories. More details in the section dedicated to them.

## PO files structure

Detailed description of gettext format can be found here https://www.gnu.org/software/gettext/manual/html_node/PO-Files.html. But in short it does looks like this:
```gettext
# SOME DESCRIPTIVE TITLE.
# Copyright (C) YEAR THE PACKAGE'S COPYRIGHT HOLDER
# This file is distributed under the same license as the PACKAGE package.
# FIRST AUTHOR <EMAIL@ADDRESS>, YEAR.
#
#, fuzzy
msgid ""
msgstr ""
"Project-Id-Version: PACKAGE VERSION\n"
"Report-Msgid-Bugs-To: \n"
"POT-Creation-Date: DATE\n"
"PO-Revision-Date: YEAR-MO-DA HO:MI+ZONE\n"
"Last-Translator: FULL NAME <EMAIL@ADDRESS>\n"
"Language-Team: LANGUAGE <LL@li.org>\n"
"Language: \n"
"MIME-Version: 1.0\n"
"Content-Type: text/plain; charset=CHARSET\n"
"Content-Transfer-Encoding: 8bit\n"
"Plural-Forms: nplurals=INTEGER; plural=EXPRESSION;\n"

msgid "Colobot rules!"
msgstr ""

msgid "Maximize"
msgstr ""

msgid "Minimize"
msgstr ""

msgid "Normal size"
msgstr ""

msgid "Close"
msgstr ""
```

As you see we have a header, containing some information about translator, used tool or anything else, and a lot of lines starting with `msgid` and `msgstr`. First one contains the string that we're going to replace with second one. Remember that both of them have to be inside of quotation marks. This might be important, because if you want to put them inside your string, you need to mark them with `\` escape character, like this:
```gettext
msgstr "Example text \" using escape characters\" to avoid issues"
```
There are more characters that needs to be escaped with `\`, some of them are listed [here](https://www.gnu.org/software/gettext/manual/html_node/Interpolation-I.html).

## Requirements

You need to download a repository from https://github.com/colobot/colobot/ or https://github.com/colobot/colobot-data/, in order to get source files. Best way to do it is:
* fork our repository on GitHub
* download your fork with software supporting GitHub repositories
* edit anything you want
* prepare commits and push them to your fork repository
* prepare pull request to our repository

This way might seem to be more complicated than just download zip file and share it by any file hosting, but it helps us to work with the changes and merge them with main code. Also it sets your name in the history of project for infinity and beyond.

You also need Python 2.7+ to run the scripts, CMake to set everything up and gettext library.

And at last you need any text editor. Plain Notepad will be enough, but any alternative with syntax highlight might come handy to make it easier to read these files.

So, to sum it up:
* any git client (if you don't have any favorite: https://desktop.github.com/)
* CMake >= 2.8
* gettext >= 0.18
* Python 2.7+
* any text files editor

Instructions how to install them are mentioned in README files in repositories and on wiki homepage.

### Interface translations

In order to check translated string in game you need to complete whole compilation environment and build the engine by yourself. Instructions how to do it are available in main repository in README files and on wiki homepage.

Note that levels and help files doesn't need an engine to be recompiled.

# Editing existing translations

## Interface strings
As mentioned before, they're stored in main repository inside `po` directory. Here we see a set of .po files. Just open the file you want to edit with your favorite text editor.

Find the line you want to edit and - well - change it as you wish. Remember that you need to edit text next to `mgstr` label, otherwise it just won't work. 

Now you need to build the engine from source. We know that's not the most convenient method to check how new lines fit in the game, we're working on that.

## Help strings

These are stored inside `colobot-data` repository in subdirectories of `help` directory. The algorithm is similar to the one above, you need to locate proper .po file and edit the lines you want to edit.

## Level strings

These are a little bit more tricky. Inside `levels/[gamemode]` directory you can see the `chapterXYZ` and `po` directories. Here `po` contains translations of chapters strings. 

Next we go into `chapterXYZ` directory, where we can find `levelZYX` directories and few `.txt` files. You can ignore these files and go to level you want to change.

Again we're looking for `po` directory. Now open a file with your language and change what you want.

Now compile your changes and see how it works.

If you're happy with your changes, then push the changes on your repository and create a pull request. We encourage to publish the changes this way, as it make it easier for us to work with changes. Also it sets your name in the history of project for infinity and beyond.

# Add new language
New language requires from you to make new `po` files, fill them and add new language to list in the engine.

## Creating new `po` files
Simplest way is probably copying `pot` file, rename the new file to `[language_code].po` and add new lines.

## Add language to list
This step requires a number of steps, but it shouldn't be too difficult.

Keep in mind that Colobot engine at this point only supports single characters language codes, so "collisions" are likely to happen. We're going to fix this in the future.

You need to add your language in these files:
### [app.cpp](https://github.com/colobot/colobot/blob/master/src/app/app.cpp)
* switch inside `CApplication::GetLanguageChar()` function
* if...else inside `CApplication::SetLanguage()` function and in switch below inside same function
### [language.cpp](https://github.com/colobot/colobot/blob/master/src/common/language.cpp)
* LANGUAGE_MAP map
### [language.h](https://github.com/colobot/colobot/blob/master/src/common/language.h)
* Language enum
### [screen_setup_game.cpp](https://github.com/colobot/colobot/blob/master/src/common/language.h)
* bottom of `CScreenSetupGame::CreateInterface()` function

Now compile the game, check if every section translates properly and push your changes.