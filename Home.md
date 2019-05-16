![WOOL Logo](http://wool.council-of-coaches.eu/wool-logo.png)

WOOL is a dialogue specification language and accompanying set of tools that allows you to quickly and dynamically script dialogues between characters and embed them within your application with ease.

# Language Definition
A WOOL dialogue definition is essentially a definition of a series of dialogue steps (that we refer to as _nodes_) linked together through user replies.

## Glossary
We define the following terms
* Node - A dialogue step that contains one Statement and a one or more Replies.
* Statement - Something an agent says.
* Reply - A possible reply that a user of the system can give.
* Agent - A virtual speaker within a dialogue.

# Nodes
A Node consists of two parts, a `header`, and a `body`. 

## Header
The header contains the following elements:
* `title` - a `String` that uniquely identifies this `Node` within this `WoolDialogue`.
* `speaker` - a `String` that defines the name of the `Agent` speaking in this `Node`.
* `optionalTags` - a set of <`String`,`String`> pairs that define optional, additional tags for this node.

An example of how this will be defined in `.wool` file is as follows:

```
title: Start
speaker: Robin
position: -416,112
color: cyan
```

## Body
The body of a Node contains at least one Statement and zero or more Replies. A very basic example is given here.

```
Robin: Hello, my name is Robin!

[[Nice to meet you Robin!|NodeRobin2]]
[[Goodbye.|NodeEnd]]
```

This Node defines a `Statement` "_Hello, my name is Robin!_", uttered by the `Agent` "_Robin_" and two possible `Reply` options. When a user selects "_Nice to meet you Robin!_" he will be forwarded to a `Node` labeled "`NodeRobin2`", and when he selects "_Goodbye._" he will be forwarded to the Node labeled "`NodeEnd`".

# Statements

## Basic
In the end, all `Node`s should output something like this:

`Robin: Hello, how are you?`

## Including variables
You can use variables within your statements. Variables start with a `$`-sign and end whenever there is a character other than `a-z A-Z 0-9`. Don't use special characters including `-` or `_` within variable names okay? Just... don't.

`Robin: Hello $userFirstName, how are you?`

## Setting variables
Now where does that variable come from you might ask? WOOL allows you to set variables through a specific type of statement:

`<<set $userFirstName to Bob>>`

or, when your value has to contain spaces, surround it with quotes:

`<<set $greetingText to "Good morning U.S.A!">>`

## Including markup
WOOL doesn't care about your markup, if you want to add HTML tags around text, please go ahead. The parser will ignore it.

`Robin: Hello <b>$userFirstName</b>, how are you?`

## Conditionals
WOOL supports if-then-else statements, nested if you really have to. The simple example:

```
<<if $dayPart == "Morning" >>
   Robin: Good morning ladies and gentlemen!
<<elseif $dayPart == "Afternoon" >>
   Robin: Good afternoon peoples!
<<else>>
    Robin: Good evening everyone!
<<endif>>
```

## User Interface Actions
Sometimes you might want to couple some event or action to a statement uttered by a speaker. WOOL supports specifically images, video or generic actions.

The image example:

```
Robin: And here you can see a picture of a dog.
<<ui-action type="image" value="dog.png">>
```

The video example:
```
Robin: I would like to show you this cool video I found.
<<ui-action type="video" value="https://www.youtube.com/watch?v=dQw4w9WgXcQ">>
```

And the "special action" example:
```
Robin: Let me show you something in this book I found.
<<ui-action type="action" value="OPEN_RECIPE_BOOK">>
```

In this last example, the contents of the `value` parameter are completely up to you, and up to the user interface developer to interpret.

# Replies

