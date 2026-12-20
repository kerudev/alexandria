# linux/commands/grep

`grep` searches regex patterns on files and prints the matching lines. Its name
comes from the `ed` text editor, where the `g/re/p` command stands for
`global/regex/print`.

<!-- index-start -->
## Index

- [Usage](#usage)
- [Flags](#flags)
  - [Matching Control](#matching-control)
  - [General Output Control](#general-output-control)
  - [Output Line Prefix Control](#output-line-prefix-control)
  - [Context Line Control](#context-line-control)
  - [File and Directory Selection](#file-and-directory-selection)
  - [Pattern Syntax](#pattern-syntax)
- [References](#references)
<!-- index-end -->

## Usage

General syntax:

```sh
grep [option]... [patterns] [file]...
```

If the `-e` and `-f` flags are not specified, `grep` will search for one
pattern on one file.

## Flags

### Matching Control

Docs: https://www.gnu.org/software/grep/manual/grep.html#Matching-Control-1

- `-e/--regexp <PATTERNS>`: searches for basic regex. It's used by default, so
  you can omit it. Use it to search multiple patterns.

- `-f/--file <FILE>`: searches patterns inside a file. It's used by default, so
  you can omit it. Use it to search on multiple files.

- `-i/-y/--ignore-case`: returns results that match the case or not. 

- `--no-ignore-case`: opposite of `-i`.

- `-v/--invert-match`: outputs non-matching lines.

- `-w/--word-regexp`: forces pattern to match whole words.

### General Output Control

Docs:
https://www.gnu.org/software/grep/manual/grep.html#General-Output-Control-1

- `-c/--count`: print the total of matching lines.

- `-l/--files-with-matches`: returns just the paths that match the pattern.

- `-L/--files-without-match`: the opposite of `-l`.

- `-m/--max-count <N>`: stop reading after `N` matches.

### Output Line Prefix Control

Docs:
https://www.gnu.org/software/grep/manual/grep.html#Output-Line-Prefix-Control-1

- `-H/--with-filename`: print the file name for each match. Default when there
  is more than one file to search.

- `-h/--no-filename`: opposite of `-H`. Default when there is only one file to
    search.

- `-n/--line-number`: prefix output with the matching line index.

### Context Line Control

Docs: https://www.gnu.org/software/grep/manual/grep.html#Context-Line-Control-1

- `-A/--after-context <N>`: prints `N` lines after matching lines.

- `-B/--before-context <N>`: prints `N` lines before matching lines.

- `-C/--context <N>/-<N>`: combines `-A` + `-B`.

- `--group-separator <SEP>`: prints a separator (`--` by default).

- `--no-group-separator`: do not print a separator between groups of lines.


### File and Directory Selection

Docs:
https://www.gnu.org/software/grep/manual/grep.html#File-and-Directory-Selection-1

- `-r/--recursive`: read files inside a directory. Most commonly used when
  running `grep <PATTERN> -r .`.

### Pattern Syntax

Docs: https://www.gnu.org/software/grep/manual/grep.html#grep-Programs-1

- `-E/--extended-regexp`: searches for extended regex, meaning you can escape
  special characters.

## References

- GNU manual: https://www.gnu.org/software/grep/manual/grep.html
- Man pages: https://www.man7.org/linux/man-pages/man1/grep.1.html
