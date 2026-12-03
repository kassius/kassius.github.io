software de desenvolvimento auditivo para músicos

https://github.com/birdears/birdears

> birdears
```console
Usage: birdears [options] <command> [--help]

  birdears ─ Functional Ear Training for Musicians!

Options:
  --debug / --no-debug  Turn on debugging
  --urwid / --no-urwid  Use urwid as interface (default)
  --cli / --no-cli      Use command line as interface
  --prompt              Wait for input before new question ('cli' only)
  --no-scroll           Clear screen on new question (implies --prompt)
  --no-resolution       Do not play resolution after answer ('cli' only)
  -h, --help            Show this message and exit.

Commands:
  melodic       Melodic interval recognition
  harmonic      Harmonic interval recognition
  dictation     Melodic dictation
  instrumental  Instrumental melodic dictation (time-based)
  notename      Note name by interval recognition
  load          Load exercise preset from .toml config file <filename>.

  You can use 'birdears <command> --help' to show options for a specific
  command.

  Global options can also be set as environment variables (e.g., DEBUG=1).

  More info at https://github.com/iacchus/birdears.
```

## modes

[[melodic]]
[[harmonic]]
[[instrumental]]
[[dictation]]