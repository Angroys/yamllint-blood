# yamllint-blood: a yamllint alternative in Blood for linting YAML files

yamllint-blood is an independent port of [yamllint](https://github.com/adrienverge/yamllint) 1.38.0 written in [Blood](https://github.com/anomalyco/blood) for linting YAML files from the command line. It reads the same configuration files and inline disable comments as yamllint and prints the same reports for all 23 rules, for users who want faster YAML linting without a Python runtime. This is an independent port, not the yamllint project. Blood is pre-alpha, and so is this tool.

Part of [Mac on Blood](https://github.com/Angroys/mac-on-blood), a collection of open source tools and Python libraries rebuilt in Blood.

## Build

With Blood 0.0.23, in this folder:

```sh
blood build yamllint.main -o yamllint-blood
blood test
```

## Use

```sh
yamllint-blood .                         # every .yaml, .yml and .yamllint file below this folder
yamllint-blood -f parsable a.yaml        # file:line:column: [level] message (rule)
yamllint-blood -d relaxed a.yaml         # another preset
yamllint-blood -c my-config.yaml --strict a.yaml
cat a.yaml | yamllint-blood -
```

The configuration is `.yamllint`, `.yamllint.yaml` or `.yamllint.yml` in this folder or one above it, then
`$YAMLLINT_CONFIG_FILE`, then `~/.config/yamllint/config`, else the `default` preset.

```yaml
extends: default
rules:
  line-length: {max: 120, level: warning}
  truthy: disable
ignore: |
  vendor/
```

`# yamllint disable`, `enable`, `disable-line` (each with optional `rule:<name>`) and `disable-file` work.

The exit code is 1 for errors, 2 for warnings with `--strict` or a wrong command line, 255 for a file that cannot
be read or a wrong configuration, else 0.

## What works

- All 23 rules of yamllint with their options, `level`, `ignore` and `ignore-from-file`.
- The `default` and `relaxed` presets, and `extends` with a file.
- Output formats `standard`, `parsable`, `colored`, `github` and `auto`.
- The command line as Python's `argparse` reads it: shortened options (`--form`), `-sfparsable`, `-f=parsable`,
  the same errors, and a help text that fits the terminal.
- `locale`, with the C library of the system, as in yamllint.
- Configurations with anchors, `<<` merges, tags and several documents. Errors show the same text and place.
- Patterns in options and in `ignore` follow Python's `re` and pathspec, look-around and back references included.
- UTF-8, UTF-16 and UTF-32 input, and `YAMLLINT_FILE_ENCODING` with the text encodings of Python 3.15.
- The order of files is the one the file system gives.

## What is missing or different

- It cannot be imported as a Python library (`import yamllint`).
- `\N{name}` in a pattern, and in the `unicode_escape` encoding, stops with a message: the table of character
  names is not included.
- The `idna` encoding refuses text that contains `xn--`.
- `~user` at the start of `YAMLLINT_CONFIG_FILE` is not resolved. `~` alone is, from `$HOME`.
- Where yamllint ends with a Python traceback (invalid UTF-8, a missing configuration file, a wrong pattern), this
  prints only the last line of it. The exit code is the same.
- Where a rule of yamllint crashes on unusual YAML (`IndexError`, `TypeError`), this goes on with the file.
- Python's `FutureWarning` for odd patterns such as `[[a]` is not printed.
- `(?a:\W)` finds non-ASCII letters and digits, as Python documents. Python 3.15 itself misses some of them.
- Numbers in the configuration stop at 64 bits.
- Control characters, and `truthy` after a new `---`, follow yamllint's development version (commit 96246fb).
- `--version` prints its own version and the one of yamllint it follows.
- Only run on macOS on Apple silicon.

## Checked against yamllint

- yamllint's own test suite, with its command line, linter and settings checks answered by this program: 417 of
  418 tests pass. The other one replaces Python's line separator to pretend to run on Windows. The two test files
  for Python internals (decoder and parser) were left out.
- The 1131 cases collected from the rule tests are in `tests/cases.json` and run with `blood test`.
- Same reports as commit 96246fb on 1530 YAML files and 1500 randomly damaged ones under five configurations,
  except where yamllint itself crashed (101 of 15,150 runs).
- 1500 random command lines gave the same output, errors and exit codes. So did 496 chosen runs with odd
  configurations, encodings, folders and variables, but for the differences listed above.
- Random tests against Python: 210,000 patterns, 117,000 ignore patterns, 80,000 configurations and more than
  2 million byte sequences in all encodings. One pattern differed, see `(?a:\W)` above.

## Measured

Apple silicon Mac, macOS, three runs each while the machine was very busy, so this gives CPU time, and it is approximate.
yamllint 1.38.0 ran on Python 3.15.

| | yamllint | yamllint-blood |
|---|---|---|
| Start-up, one small file | 60 ms CPU, 25 MB | under 10 ms CPU, 3 MB |
| 246 files | 0.84 to 0.93 s CPU, 25 MB | 0.01 s CPU, 3 MB |
| One 1.9 MB file | 7.6 to 8.1 s CPU, 110 to 133 MB | 0.07 s CPU, 85 MB |
| One 0.3 MB file, nearly all rules on | 1.7 to 1.9 s CPU, 42 MB | 0.02 s CPU, 19 MB |
| 4000 keys sorted by the en_US locale | 1.2 to 1.3 s CPU, 30 MB | 0.55 s CPU, 5 MB |

## Questions

### Can yamllint-blood replace yamllint?

For command-line linting on macOS with Apple silicon, it implements all 23 rules and passed 417 of 418 tests from yamllint's suite. However, Blood is pre-alpha and so is this tool, it cannot be imported as a Python library (`import yamllint`), it has only been run on macOS Apple silicon, and features like `\N{name}`, `xn--` in `idna`, `~user` paths, and config numbers above 64 bits are not supported.

### How fast is yamllint-blood compared to yamllint?

In approximate CPU time benchmarks measured by this project on an Apple silicon Mac against yamllint 1.38.0 on Python 3.15, linting 246 files took 0.01 s CPU and 3 MB versus 0.84 to 0.93 s CPU and 25 MB. On one 1.9 MB file, this project measured 0.07 s CPU and 85 MB versus 7.6 to 8.1 s CPU and 110 to 133 MB.

### Does yamllint-blood work with existing yamllint configuration files?

Yes, it reads `.yamllint`, `.yamllint.yaml`, `.yamllint.yml`, `$YAMLLINT_CONFIG_FILE`, and `~/.config/yamllint/config`, and supports the `default` and `relaxed` presets, `extends`, `ignore`, `ignore-from-file`, and inline `# yamllint` disable comments. One limit is that `~user` at the start of `YAMLLINT_CONFIG_FILE` is not resolved, though `~` alone is resolved from `$HOME`.

## Licence

GPL-3.0-or-later, see `LICENSE`. The rules, messages, options and test cases come from
[yamllint](https://github.com/adrienverge/yamllint), Copyright (C) 2016 Adrien Vergé and contributors.
The YAML scanner and parser follow [PyYAML](https://github.com/yaml/pyyaml), MIT, see `LICENSE-PYYAML`. Patterns,
the command line and the encodings follow [Python](https://www.python.org), whose tables they use, see
`LICENSE-PYTHON`. Ignore patterns follow [pathspec](https://github.com/cpburnz/python-pathspec), MPL-2.0.
