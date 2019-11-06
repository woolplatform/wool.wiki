# Introduction

The WOOL package provides a visual editor for the WOOL language, and a dialogue engine that can run and preview dialogues.  These are written in HTML5 and can be run in a browser from the local filesystem.  

The editor is found in: <woolroot>/wooleditor/app/index.html.

The dialogue engine consists of a client that displays the dialogue actions, and a "server" that emulates the Java Wool server.  Ths server parses a Wool file, then you can call functions to go through the dialogue step by step.

The client can be considered a reference implementation for dialogue display clients.  As it is, it shows randomly generated avatars and you can choose a wallpaper.  The client and server can also be used stand-alone, with the code and config being encoded as URL parameters.

# Translation

The Wool editor supportes internationalisation.  The editor has a menu option "Export poeditor terms".  This generates a JSON file with all terms in the dialogue that can be read into poeditor.com. After translation, export the translations as "key-value JSON" or as PO. These can be read through the menu option "load translation".  When running the dialogue, the translations are passed to the dialogue engine.
