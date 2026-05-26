---
type: AutoCADCommand
commandName: GetTiles
blurb: Get tile info from a dcl file
aliases: [GetTiles]
tags: [admin, unreviewed]
cmdAliases:
categories: [Admin]
dwgtypes: 
  - "[[Any Drawing]]"
---
# GetTiles
Get tile info from a dcl file



An autolisp dialog is built in a language called "Dialog Control Language", "DCL".
In the dialog file, each dialog element is refered to as a tile, and each tile has a unique "key" by which it can be identified through the autolisp code.
GetTiles allows the user to select a dialog file, and get a list of all the tiles found within that .dcl file, in a plain-text document.
