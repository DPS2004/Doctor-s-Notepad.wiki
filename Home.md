# Doctor's Notepad Documentation

Doctor's Notepad is currently in active development, and usage may change at any time.

For now, this assumes that you know the basics of Lua, and how to run it from the command prompt. Prebuilt versions may come at a later time.

## Basic usage

`lua main.lua <project folder>`

or `luajit main.lua <project folder>` for a small performance boost.

A project folder is a folder that contains an .rdlevel file named `level.rdlevel`, and all of the assets that it needs, and a lua script named `level.lua`. Example levels can be found in the repo.

## Extensions

All functions in Doctor's Notepad are divided into different extensions. Extensions are loaded at the start of `main.lua`. If you wish to make your own extension, a template is provided.

