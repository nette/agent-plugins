---
name: nette-command-line
description: Invoke before writing or changing any PHP script run from the command line, such as a bin/ tool, a script with commands or options, or anything that reads $argv, $_SERVER['argv'] or getopt(). nette/command-line 2.0 parses and checks options, arguments and commands, generates --help and the usage errors and prints in color, so none of that is written by hand. Also trigger for code that uses it (Command, Runner, Parser, ParseResult, HelpRenderer, Console, Ansi, Normalizers), for colored terminal output and progress lines in PHP, and when upgrading from 1.x, which shows as new Parser($help), addFromHelp(), addSwitch(), parseOnly(), Parser::normalizeRealPath() or the error "Call to undefined method Parser::addFromHelp()".
---

## Nette Command-Line

```shell
composer require nette/command-line
```

Version 2.0, PHP 8.2 to 8.6, no dependencies. A method describes its command with attributes, `Runner` does the rest: parses the line, answers `--help`, reports mistakes and returns the exit code. Underneath, `Command` holds the definition, `Parser` reads a line against it and `HelpRenderer` draws the help.

**Code written for 1.x does not run on 2.0**, and some of it fails silently (`new Parser($help)` drops its arguments). To upgrade, follow [the upgrade guide](references/upgrading.md) step by step.

### A Whole Script

`Runner` needs 2.0.1 or newer.

```php
use Nette\CommandLine\Attributes as Cli;
use Nette\CommandLine\Command;
use Nette\CommandLine\Runner;

final class ImageConverter
{
	#[Cli\Command('Converts images to another format')]
	public function convert(
		#[Cli\Argument('Images to convert', repeatable: true)]
		array $files,
		#[Cli\Option('Target format', alias: '-f', enum: ['jpg', 'png', 'webp'])]
		string $format = 'webp',
		#[Cli\Flag('Only show what would be done', alias: '-n')]
		bool $dryRun = false,
	): int
	{
		// ...
		return 0;
	}
}

$program = Command::from((new ImageConverter)->convert(...));
exit((new Runner($program, errorExitCode: 1))->run());
```

- Names come from the code: `$dryRun` is `--dry-run`, the method `removeDuplicates()` is the command `remove-duplicates`; `name:` in the attribute overrides it. Renaming a parameter therefore changes the interface of the tool.
- The default value of a parameter is the default of the option and makes an argument optional. An option without a default is `null` when absent, so its parameter must be nullable (`?string $output = null`); a type that does not fit throws at the first run.
- Import the attributes as `Cli`, since `#[Command]` would clash with the class `Command`.
- An attribute takes only constant expressions, so a normalizer in it is `[Normalizers::class, 'int']` or `[self::class, 'parseWidth']`.
- Never add `--help` by hand here, `Runner` does. It also adds `--version` (`version: '1.0'`) and `--no-color` (`colorFlag: true`).
- `errorExitCode: 1` prints an exception of the handler as `Error: ...`; without it the exception passes through. An `Error` passes always. A wrong command line ends with 2.
- For a mistake the definition cannot express, throw `new UsageException($message, $command)` from the handler; a parameter typed `Command` receives the command.

Several commands are methods of one class; options common to all go to the program and a handler reads them by a parameter without an attribute, placed before those with a default:

```php
$program = new Command('images', commandRequired: true);
$program->addFlag('--quiet', 'Print nothing but errors', alias: '-q');
$program->addCommandsFrom(new ImageTools);   // public methods with #[Cli\Command]; here ?bool $quiet
exit((new Runner($program))->run());
```

### Defining without Attributes

```php
$command = new Command('convert', 'Converts files between formats.');
$command->addFlag('--verbose', 'Verbose output', alias: '-v');
$command->addOption('--output', 'Output file', alias: '-o', valueName: 'file');
$command->addOption('--jobs', 'Parallel jobs', normalizer: fn($v) => Normalizers::int($v, min: 1), default: 4);
$command->addArgument('input', 'File to convert', normalizer: Normalizers::realPath(...));

$args = (new Parser)->parse($command);   // $_SERVER['argv'], or pass the tokens without the script name
```

- The second positional argument of `add*()` is the **description**; everything else is named. `addOption('--output', '-o')` makes `-o` the description, not the alias.
- `Normalizers::int()`, `float()` and `realPath()` convert the value given to them, they do not create a normalizer: pass `Normalizers::int(...)`, or a closure when there is a range.
- There are no setters: a parameter is checked when added and cannot be changed. Definition mistakes (a name without a dash, a duplicate, a required argument with a `default`, an argument after a repeatable one) throw `InvalidArgumentException` at once.
- `addFlag()` takes neither `enum` nor `normalizer`; those belong to options and arguments.
- `new Command(..., handler: $fn)` and `addCommand(..., handler: $fn)` bind a handler by the names of its parameters, so `Runner` runs such a program too.

### Reading the ParseResult

`parse()` returns a read-only `ParseResult`, **which is not an array**: `$args['--output']` and `isset($args['--output'])` end with a fatal error. Values are read by `get()` under the names as defined, dashes included: `$args->get('--output')`, `$args->get('input')`. A name that was never defined throws `InvalidArgumentException`. `toArray()` returns all the values.

| Definition | Absent | Given bare | Given with a value |
|---|---|---|---|
| flag | `null` | `true` | refused |
| `negatable: true, default: true` | `true` | `true`, `--no-x` gives `false` | refused |
| option | `null` or `default` | throws, value required | the string |
| `valueOptional: true` | `null` or `default` | `true` | only as `--x=value` |
| argument | throws unless `optional: true` | – | the string |

- An optional value is attached with `=`. `--format xml` is the option without a value followed by the argument `xml` – or, in a program with commands, ``Unknown command `xml` ``. With `enum: [...]` the next token is taken when it is one of the allowed values.
- `default` is what the parameter is worth when **absent** and is returned as given, never normalized nor checked against `enum`.
- `enum: Format::class` (a backed enum) parses straight into the case.
- `repeatable: true` collects an array, `[]` when absent. Without it the last value wins.
- `wasProvided('--x')` tells a value equal to the default from the default itself; `isEmpty()` means nothing followed the script name.
- A normalizer runs only on values from the line. Its exception reaches you as a `ParseException` naming the parameter.
- `$args->command` is the `Command` selected by the first positional word, the program itself when there is none. Options of the program are accepted before the command and after it.

### Without Runner

`Parser` neither prints the help nor reports mistakes. A flag marked `standalone: true` answers on its own: the parser returns it as `true`, the other flags as given and every other parameter at its default, requiring nothing. An unknown option is still refused.

```php
$program->addFlag('--help', 'Print this help', alias: '-h', standalone: true);
try {
	$args = (new Parser)->parse($program);
	if ($args->get('--help')) {
		(new HelpRenderer)->render($args->command);   // the help of the command the user asked about
		exit(0);
	}
	exit($args->run());   // runs the handler; without handlers use match ($args->command)
} catch (UsageException $e) {
	(new HelpRenderer)->renderError($e);   // message and help to STDERR
	exit(2);
}
```

`ParseException` extends `UsageException` and adds `$e->reason`, a `ParseFailure` case (`UnknownOption`, `MissingArgument`, ...), `$e->parameter` and `$e->token`, the part of the line as given. Messages and descriptions write code in backticks: ``Unknown option `--fromat`. Did you mean `--format`?``

The help is generated from the definition; `addSection()` and `addText()` add headings and paragraphs, `hidden: true`, `valueName:` and `defaultDescription:` shape it. For a test, `(new HelpRenderer(width: 80))->renderToString($program)` returns it as plain text, and `$runner->run([...])` takes the tokens and returns the exit code.

### Console

- `$console->color('red', $text)`: the **color comes first**, but `write($text, 'red')` and `writeLine($text, 'red')` take it second. An unknown color name throws even with colors off; `null` means no color. Colors are `'fg'` or `'fg/bg'` from `black`, `gray`, `silver`, `white`, `navy`, `blue`, `green`, `lime`, `teal`, `aqua`, `maroon`, `red`, `purple`, `fuchsia`, `olive`, `yellow`, drawn in the colors of the terminal theme; a color independent of the theme is `'#87D7FF'`, `'#8DF'` or a palette number such as `'117'`.
- One console per stream: `new Console` writes to STDOUT, `new Console(STDERR)` to STDERR, and each decides colors for itself. How many is a `ColorDepth` (`None`, `Ansi16`, `Ansi256`, `TrueColor`), detected from the stream, `NO_COLOR`, `FORCE_COLOR` and `COLORTERM`; `new Console(colorDepth: ColorDepth::None)` or `setColorDepth(ColorDepth::None)` wins over all of them. There is no `useColors()`.
- Gate colors on `hasColors()`, and progress bars on `isTerminal()` – colors may be off at a real terminal.
- `(new Prompt($console))->choose('Overwrite?', ['y', 'n'], default: 'n')` asks the user; it throws unless `isInteractive()`, so check that first.
- `$console->link($url, $text)` makes a clickable link; in a pipe or without colors the URL follows the text in parentheses.
- `setStatus($lines)` draws one line or a list of them in place; the next output erases them and the next `setStatus()` redraws them below; `clearStatus()` at the end. It does nothing when the stream is not a terminal.
- Measure with `Ansi::measure()`, `Ansi::pad()`, `Ansi::truncate($s, $width, keepEnd: true)`, never `strlen()`; `Ansi::strip()` removes foreign escape sequences.

### Documentation

The full Nette documentation for this topic is bundled with the plugin. Read a page when you need details beyond this skill:

- [Command-Line](../../docs/command-line/index.md) – overview, a whole script from its description to running it
- [Arguments, Options and Commands](../../docs/command-line/arguments.md) – parameters, converting values, commands, handlers, attributes, Runner, help, errors, testing
- [Terminal Output](../../docs/command-line/console.md) – colors, links, the progress line, questions for the user
