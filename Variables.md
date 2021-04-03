### General
The scripts can define, set and read variables within the game. They can be used to branch depending on the user's choices or to unlock features in the menu.

### Opcodes
Variables are used together with the two opcodes `set` and `if`. They both accept simple logical and mathematical operations, where `set` expects an assignment (e.g. `s_hanabi = s_hanabi + 1`) while `if` needs a boolean expression (e.g. `s_rikka >= 4 && rikka_flag == 1`) and only executes the next statement if this evaluates to `true`.

The expressions are not stored as plain text in the compiled binaries but in a tokenized form. Each token (variable names, operators, constants) is stored in a 20 bytes wide, 0-terminated string containing only the token itself (without spaces). This means that every argument's size for both opcodes **must** be a multiple of 20. But for some reason the first four bytes of such an argument are always zeroes, shifting the tokens right by four bytes and resulting in the last token only having 16 bytes of space.

Fun fact: in the original Scenario.dat files, the filler bytes of the tokens (after the null-terminator) didn't get nulled, so you can probably see some memory of the compiler leaked here.

### Global Variables
Every variable prefixed with `g_` (e.g. the ending flags like `g_hanabi_clear`) is treated as a global variable. These variables can be accessed from every save file and are stored under `%APPDATA%\Twinkle\TropicalKiss\global.sav`. The format of this file is trivial:
```
int32 var_count;
for (int i = 0; i < var_count; i++)
{
    int32 name_length;
    char name[name_length];
    int value;
}
```