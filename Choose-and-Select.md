The operations `choose` and `select` are a rare example of macro instructions that depend on each other. They could be compared to a `switch-case` in other languages and are used to execute conditional calls based on the user's decision (multiple choice questions). The `choose "\xn"` instruction marks the beginning of such a block and is followed by _n_ pairs of a `show` (defining the text shown to the user for this option) and a `select` (containing the call that should be performed when choosing this option).

An example could look like this:
```
choose    "\x3"              # A choose-select block with 3 options will follow
show      "Option 1"         # Text for option 1
select    "a00@S02"          # Call label a00@S02 in case option 1 was selected
show      "Another option"   # Text for option 2
select    "a01@S03"          # Call label a01@S03 in case option 2 was selected
show      "Last option"      # Text for option 3
select    "a03@SEL1"         # Call label a03@S01 in case option 3 was selected
```

The scenes that the `select`s call are usually labelled with an S or SEL.