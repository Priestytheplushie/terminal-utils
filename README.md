# Terminal Utils

Simple terminal utility functions and a composition-based ANSI color/style builder for Chord CLIs and text games. 

## Install

Install using `tabs`:

```bash
tabs add Priestytheplushie/terminal-utils
```

Or clone locally and import `./lib.chr`:

```bash
git clone https://github.com/Priestytheplushie/terminal-utils.git
```

## Usage

### Colors and Style 
For quick usage, you can call the helper functions directly. Nesting styles does not reset the outer colors 

```chord
import { red, green, bold, rgb } from "terminal_utils";

func main() {
	println(green("Saved!"));
	println(red("Crit " + bold("50") + " dmg!")); // stays red after "50"
	println(rgb("Chord teal", 20, 196, 178));
}
```

To create a reusable color or style, call the `Style()` constructor and chain modifier methods. All modifier methods return the `Style` note, and `Style.paint(text)` wraps a `string` with ANSI codes and resets at the end, eliminating any leftover styles:

```chord
import { Style } from "terminal_utils";

func main() {
	// Save a reusable preset:
	Style banner = Style().bg_blue().white().bold();
	Style danger = Style().fg_rgb(255, 80, 80).underline();

	println(banner.paint("  DUNGEON CRAWLER  "));
	println(danger.paint("Low HP!"));
}
```

### Input & UI Helpers

`input_int` asks for any integer and re-prompts safely on invalid input instead of panicking. `menu` prints numbered choices (`1..N`) and returns the 0-based index:

```chord
import { clear, bar, box, typewriter, menu, input_int, green } from "terminal_utils";

func main() {
	clear();
	box("Hero", [
		"HP " + green(bar(7, 10, 10, "#", "-")),
		"Gold: 25"
	]);
	typewriter("A wild Slime appears!", 20);

	int bet = input_int("Enter gold to bet: ");
	println("Betted:", bet);

	string[] actions = ["Attack", "Defend", "Run"];
	int pick = menu("What do you do?", actions);
	println("You chose:", actions[pick]);
}
```

## Reference

### Colors & Style Helpers

| Name | Returns | Description |
| --- | --- | --- |
| `RESET`, `FG_RESET`, `BG_RESET` | `string` | Raw ANSI reset constants |
| `red(s)`, `green(s)`, `yellow(s)`, `blue(s)`, `magenta(s)`, `cyan(s)`, `white(s)`, `gray(s)` | `string` | Wraps `s` in a foreground color (resets with `\x1b[39m`) |
| `bold(s)`, `dim(s)` | `string` | Wraps `s` in bold or dim text (resets with `\x1b[22m`) |
| `underline(s)` | `string` | Underlines `s` (resets with `\x1b[24m`) |
| `rgb(string s, int r, int g, int b)` | `string` | 24-bit foreground color (`0..255` per channel) |
| `bg_rgb(string s, int r, int g, int b)` | `string` | 24-bit background color (`0..255` per channel) |

### `Style` Note

Start with `Style()`. All modifier methods return `Style` for chaining.

| Methods | Returns | Description |
| --- | --- | --- |
| `red()`, `green()`, `yellow()`, `blue()`, `magenta()`, `cyan()`, `white()`, `gray()` | `Style` | Sets foreground color |
| `fg_rgb(int r, int g, int b)` | `Style` | Sets 24-bit foreground color |
| `bg_red()`, `bg_green()`, `bg_blue()` | `Style` | Sets background color |
| `bg_rgb(int r, int g, int b)` | `Style` | Sets 24-bit background color |
| `bold()`, `dim()`, `underline()` | `Style` | Enables text attribute |
| `paint(string text)` | `string` | Applies composed ANSI codes and resets with `\x1b[0m` |

### Screen Control

| Function | Returns | Description |
| --- | --- | --- |
| `clear()` | `void` | Clears the screen and moves cursor to top-left |
| `move_to(int row, int col)` | `void` | Moves cursor to `(row, col)` (1-based) |
| `hide_cursor()` / `show_cursor()` | `void` | Hides or restores the terminal cursor |
| `reset_all()` | `void` | Prints `\x1b[0m` to clear all active styling |

### Input & UI

| Function | Returns | Description |
| --- | --- | --- |
| `input(string prompt)` | `string` | Prints `prompt` without newline and reads one line |
| `input_int(string prompt)` | `int` | Re-prompts until the user enters a valid integer |
| `menu(string prompt, string[] options)` | `int` | Prints numbered options (`1..N`) and returns the 0-based index |
| `pause(string prompt)` | `void` | Prints `prompt` and waits for Enter |
| `hr(int width, string ch)` | `string` | Returns `ch` repeated `width` times |
| `bar(int cur, int max_val, int width, string fill, string empty)` | `string` | Returns a clamped progress bar like `[#######---]` |
| `typewriter(string text, int delay_ms)` | `void` | Prints `text` one character at a time with `delay_ms` pause |
| `box(string title, string[] lines)` | `void` | Prints an ASCII box around `lines` with an optional `title` |

## License

This project is licensed under the [MIT](LICENSE) license.