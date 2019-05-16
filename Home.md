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

# Basic Nodes
The basis of the WOOL dialogue language is the definition of Nodes, linked together to form an interactive dialogue.

`Robin: Hello, my name is Robin!`

`[[Nice to meet you Robin!|NodeRobin2]]`
`[[Goodbye.|NodeEnd]]`
