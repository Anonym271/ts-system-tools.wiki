The instruction `meta` (working title, might change later) forwards Shift-JIS encoded instructions to the engine that usually have to do with text output. There are three ways it is used in Tropical Kiss, depending on situation and arguments:

* `meta "\n"`: most common one, stands for "Display text". Displays all the text that was given by the `text` instructions before. Note that text won't show until this instruction is given!
* `meta "Option text"`: as part of a [[Choose and Select]] block
* `meta "<RB \"furigana text\">`, `meta "</rb>"`: used to display ruby annotations (furigana) over the text.

### Furigana
To display furigana over a kanji one has to surround a `text` instruction containing the kanji with the above XML `meta` instructions:
```
text            "俺は何もないところで"   # The start of the sentence (optional)
meta            "<RB \"つまづ\">"       # The start tag containing the furigana text
text            "躓"                    # The kanji that should be furigana-ed
meta            "</rb>"                 # The end tag
text            "いてしまったのだ。"      # The rest of the sentence (optional)
meta            "\n"                     # The "Display text" command
```
This example (taken from the game) displays the following text: 俺は何もないところで<ruby>躓<rt>つまづ</ruby>いてしまったのだ。

So in fact this is as if you would write "俺は何もないところで<RB "つまづ">躓&le;/rb>いてしまったのだ。", but you have to give the parts containing XML to the engine before it gets converted to text.