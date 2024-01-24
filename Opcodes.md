This is a summary of everything I have found out about the opcodes in the scene system so far.

The embedded compiler in the TSSystem binary defines at least 168 instructions (I will upload more details on the embedded compiler soon(TM)).
However, only **59 opcodes** are actually used in the game Tropical Kiss.

The following is a summary of what I found out by analysing the Scenario.dat and with trial and error. The opcodes that need further research (besides the unknown ones) are **marked**:
|Opcode (Hex)|Opcode (Dec)|Name|Description|Argument (Example)|
|-----------:|-----------:|----|-----------|---------|
|0003|  3|`meta`|Gives [[Meta Instructions]] to the engine. Name might change, I don't like it.|Text (Shift-JIS encoded)|
|**0004**|  4|`select`|Option of a `choose` operation. [Details](https://github.com/Anonym271/ts-system-tools/wiki/Choose-and-Select)|Scene label (`a03@S1`, `c19_H@SEL1`)|
|0007|  7|`speaker`|Set current speaker name|Text (Shift-JIS encoded)|
|0032| 50|`text`|Set dialog text|Text (Shift-JIS encoded)|
|0045| 69|`return`|Return from frame / function.|None|
|0048| 72|`clear`|Clear text. Nearly always the beginning of a frame.|None|
|005A| 90|`scene`|Set current scene label (always the instruction at a scene's base)|Scene label (`a00@S1`)|
|0065|101|`event_cg`|Hide all characters, set background to given event CG|CG name (`EV_HA02_0`) or `black`, `white`|
|**0066**|102|`event_cg2`|Same as `event_cg` (?), only used once|CG name (`EV_IZ01_0`) or `black`, `white` (probably)|
|0067|103|`bg`|Set background image|BG name (`bg11_0`) or `black`, `white`|
|0069|105||unknown|One number (usually `0`, sometimes `500` or `2000`)|
|006B|107|`char_speed`|Sets the speed (duration in ms) of the **next** character movement/show/hide animation.|Duration in ms (`0`, `2000`)|
|**006C**|108||Again some kind of `char_sprite`|same as `char_sprite`|
|006D|109||unknown|None|
|**006E**|110|`if`|Execute next statement only if expression is true|Operation on [[Variables]]|
|**0071**|113|`set`|Set variable to a value|Operation on [[Variables]]|
|0072|114|`jump`|Jump to scene without returning|Scene label (`a03@S3`)|
|**0073**|115|`choose`|Lets the player choose between different `select` options. [Details](https://github.com/Anonym271/ts-system-tools/wiki/Choose-and-Select)|Number of choices, binary, one byte|
|0075|117||unknown|Mostly 1 or 2 numbers (`13`, `20 1000`, `stop 500`)|
|0076|118||unknown|1 number (`500`) or none|
|0077|119|`sound`|Play sound effect|SE name (`se016`)|
|0078|120||unknown but some kind of sleep function. Usually together with `scene_show`|Again 1 or 2 numbers|
|0079|121|`char_sprite`|Set character sprite (& position, if given) and show character|\<chara\> \<face\> \<outfit\> [x y z] (`ha kanasii SEI_B_DEF`, `ha yorokob2 SEI_A_DEF 0 0 -400`)|
|**007A**|122|`char_hide`|Hide given character, or all if none is given|Character ID (`ha`) or none (or `0` in one case, wtf?!)|
|**007B**|123|`char_sprite2`|Same as `char_sprite` (?), only used once|\<chara\> \<face\> \<outfit\> (`nt tanosii sfk_b`) (and maybe also position)|
|007C|124|`call`|Call a scene (with returning)|Scene label (`a00@a00`)|
|**0099**|153|`shake`|Shake the screen|None|
|009A|154||unknown|None|
|**00A0**|160|`exit`|Exit the application (Probably. Occurs 2x in a row sometimes)|None|
|00A3|163|`voice`|Play voice file|voice file name (`v_ha0000`)|
|**00B4**|180|`char_move`|Move character to position|\<chara\> \<x\> \<y\> \<z\> [duration (ms)] [&#x200B;[[Movement]]&#x200B;] (`ha 100 -10 -200 150 2`)|
|00BB|187|`wait`|Sleep for n milliseconds|Time in ms. May have a second arg, I have no idea what it does.|
|**00E7**|231|`video`|Play video file|`op`, `ED_Main`, `ED_Main2`|
|**00E9**|233|`sound2`|Play sound effect, only used once|`SE062`|
|00EA|234||unknown|none or `2000` (coordinate?)|
|00EB|235||apply or remove effect|`sepia`, `Grayscale` or none|
|00EC|236||apply or remove effect|`sepia`, `Grayscale` or none|
|00ED|237|`hide_color`|Set color to show when `scene_hide` is active|`white`, `black`, `shite` (prob. typo by devs)|
|00EF|239|`chip_load`|Load chip image into slot|<slot_number> <filename> (`0 CI_SD01`)|
|00F0|240|`chip_show`|Show chip image in the given slot|<slot_number> (`0`)|
|00F1|241|`chip_unload`|Unload and hide chip image in the given slot|<slot_number> (`0`)|
|**00F5**|245|`camera`|Move camera|\<x\> \<y\> \<z\> [duration (ms)] [&#x200B;[[Movement]]&#x200B;] (`450 350 650 250 2`)|
|00F6|246||unknown|`0` or `1`|
|00F7|247|`scene_show`|Shows the scene (if hidden by `scene_hide`)|none|
|00F8|248|`scene_hide`|Hides everything in the scene (except text)|none|
|**00FE**|254|`date_a`|Show date screen (slow)|Date in M/DD format (`6/16`)|
|**00FF**|255|`date_b`|Show date screen (fast)|Date in M/DD format (`6/16`)|
|**0101**|257|`map`|Show [[Map]]|Date in M/DD format (`6/16`)|
|0102|258||unknown|Text (Shift-JIS encoded)|
|0103|259||unknown|none|
|0104|260||unknown|none|
|0105|261||unknown|none|
|0106|262||unknown|`413 307 1500` or something near to this|
|0107|263||unknown|none|
|0108|264||unknown|none|
|0109|265||unknown|none|
|010A|266||unknown|none|
|010B|267|`title`|Set current chapter title|Text (Shift-JIS encoded)|
|010C|268||unknown|`0` or `1`|