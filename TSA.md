# TSA (TS Assembly)

TSA is an assembly format I have created to describe scenario programs of the TS System engine. TSA scripts can be compiled to Scenario.dat files supported by Tropical Kiss using my assembler and are produced by the disassembler. It is not the orignal scripting language the developers of the game used (you can find original code in the SCREEN.pak file under "scene") and is rather uncomfortable to use since it is just a translation of the opcodes and arguments to a human readable format (that's why I call it assembly rather than a script).

## Syntax
Every instruction consists of an opcode and an optional argument. The opcode can either be described by its hex code (without leading `0x`) or by its name found on the [[Opcodes]] page if it has one. The argument must be in string format and in quotation marks but supports most escape sequences, especially `\x00` to create any byte in hex format (e.g. `"\x5a"` would create the byte 0x5a).

Examples:
```
scenario    "a01@a01"
text        "Hello, this is a text"
meta        "\n"
return

begin
camera      "200 200 100"
text        "Wooh, I just moved the camera!"
meta        "\n"
return

begin
choose      "\x02"
meta        "Choose option 1"
select      "b01@b01"
meta        "Or rather option 2"
select      "b03@b03"
exit
```

Indents, white spaces and tabs are ignored.

## Comments
A comment can be created as a line comment using a `#` or as a block comment using brackets `(...)` (I know, this is unusual. But I don't use them elsewhere so I thought: why not? It's kinda intuitive if you can just bracket stuff that should be ignored).

Examples:
```
# This is a line comment. Everything in this line will be ignored.
camera   "0 0 0" # They can also come after an instruction
(I am a block comment) text "This will be printed." (And I'm a comment, too.)
meta (I can also be between opcode and argument) "\n"
(I have not yet decided if
I am allowed to cover multiple lines, so better don't do this)
```