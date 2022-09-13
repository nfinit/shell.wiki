`term_hr`: Horizontal Rule
----------------------
Prints a line of up to 80 characters to the terminal.

**Options:**

- `-l <value>`:  custom length (override terminal width)
- `-s <string>`: character/string to repeat

**Defaults:**

- Length (interactive sessions):     79 characters
- Length (non-interactive sessions): 80 characters
- String: `-`

**Depends on:** 

- `tput` (determining terminal width, otherwise will default to 79)