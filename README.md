*This project has been created as part of the 42 curriculum by tkul and eryildiz.*

# Minishell

## Description

Minishell is an interactive Unix shell written in C for the 42 School Common Core. It turns a Readline input line into command and redirection tokens, executes built-ins or external programs, and connects pipeline stages through Unix file descriptors. This repository contains the subsequent team implementation. The earlier Minishell Prototype has a separate Git history.

The source covers the main mandatory execution paths. The examples and diagrams below come from static analysis of commit `7bb7ba4`. See [Testing and Verification](#testing-and-verification) for the verification scope and [Known Limitations](#known-limitations) for the behaviors that remain incomplete.

## Features

| Source-supported path | Scope |
| --- | --- |
| Interactive input | A colorized Readline prompt, in-process history for top-level commands, and exit on end of input |
| Lexing and parsing | Quote-aware pipe and space splitting, quote removal, basic syntax checks, and typed redirection operands |
| Expansion | Environment lookup and `$?` substitution outside single quotes, with implementation-specific handling of multiword values |
| Execution | Seven built-ins, executable path lookup, `fork`, `execve`, and foreground waits |
| Stream routing | Multi-stage pipelines, input and output redirection, append mode, and pipe-backed heredoc |
| Interactive signals | Prompt handling for `SIGINT` and a terminal setting that disables the quit character |

The root target has no implementation of the optional `&&` and `||` operators, grouping with parentheses, or current-directory `*` expansion.

## Technical Architecture

[main.c](main.c) allocates `t_data`, installs signal handling, and copies the startup environment into separate environment and export arrays. [start.c](start.c) reads commands in a loop. It skips empty and space-only lines, records other accepted input in the current session history, trims spaces, and prepares the token-list array. The parser builds one token list per pipeline segment. The executor creates per-stage state from those lists, sets up redirections, and dispatches each command. After execution, the shell releases the per-command allocations along the normal cleanup path and returns to the prompt.

```mermaid
flowchart TD
    A["main · initialize signals and shell state"] --> B["ft_start_shell · read a line"]
    B -->|"EOF"| C["Print exit and return stored status"]
    B -->|"Empty or spaces only"| B
    B -->|"Command line"| D["ft_run · record history and allocate token heads"]
    D --> E["ft_parser · split, expand, classify, validate"]
    D -->|"Setup error"| J["Release available token storage"]
    E -->|"Parse error"| J
    E --> F["ft_start_execute · prepare stages and pipe arrays"]
    F --> G["ft_start_exec · collect heredoc and open redirections"]
    G --> H["Dispatch parent built-in or fork child stages"]
    H -->|"Parent exit built-in"| K["End the shell process"]
    H -->|"Normal return"| I["Close pipes and wait where applicable, then free execution state"]
    I --> J
    J --> B
```

### Data Structures

| Type or field | Role and lifetime |
| --- | --- |
| `t_data` | Owns session state such as `env`, `export`, `cwd` and `status`. It also carries scratch fields for parsing and execution between helpers. |
| `t_token` | A doubly linked node with a string, a type, and an insertion index used by the expansion buffer. The parser stores one list head per segment in a null-terminated `t_token **` array. |
| `t_split` and `t_lexer` | Temporary split indices and quote state, and temporary variable-key and value storage used during parsing. |
| `t_exec` | Per-stage execution record holding input and output names, modes and descriptors, heredoc state, command kind, and error information. |
| `args`, `forks` and `pipes` | A null-terminated argument vector for `execve`, a child PID array, and a flattened read/write descriptor array with adjacent entries for each pipe. |

The token lists own their copied strings. Redirection filenames and the active heredoc delimiter are copied into execution records. An error record can refer to an existing string. [free.c](free.c) contains the cleanup routines for split arrays, tokens and execution records. Descriptor closure is handled separately in [exec_close.c](exec_close.c) and [exec_fclose.c](exec_fclose.c).

## Lexer and Parser

1. `ft_count_pipes` scans the input while tracking unquoted, single-quoted, and double-quoted state. It counts `|` outside quotes and consults `is_valid` for leading, trailing, and adjacent pipeline separators. `ft_control_quotes` separately detects unmatched quotes.
2. `ft_init_redirections` pads unquoted `<`, `>`, `<<` and `>>` with spaces. `ft_split_by_quote` then splits first on unquoted `|` and again on unquoted literal spaces. The split retains the quotes for the next pass.
3. `ft_parser` retains a copy of each segment's pre-expansion words. `ft_remove_quotes` removes paired quote characters and invokes expansion while tracking the current quote type. The parser compares the original and transformed words when recognizing redirection operators, so a word such as `">"` can remain an argument.
4. `ft_create_token` uses the current word and the preceding token to classify command names, arguments, redirection operators, filenames and heredoc delimiters. `ft_redirect_arrange` can promote a word after leading redirections to command type. `ft_control_token` checks for a missing operand at the end of a list. The token types are declared in [minishell.h](minishell.h).

For `DEMO=ready` in the shell environment, this input sends the argument `ready|steady` through a two-stage pipeline and directs the second stage's output to `result.txt`.

```sh
echo "$DEMO|steady" | tr a-z A-Z > result.txt
```

| Parser stage | First segment | Second segment |
| --- | --- | --- |
| Split words | `echo`, `"$DEMO\|steady"` | `tr`, `a-z`, `A-Z`, `>`, `result.txt` |
| Typed tokens after expansion | `CMD echo`, `ARG ready\|steady` | `CMD tr`, `ARG a-z`, `ARG A-Z`, `OUT_RED >`, `FILE result.txt` |
| Execution state | Built-in with the first pipe as output | `tr` with the first pipe as input and a truncating file output |

The quoted pipe is part of the first argument. The next pipe is the separator. The filename becomes redirection metadata. It is omitted from the external command's `argv`.

## Environment and Expansion

- `env` stores a null-terminated array of `KEY=value` entries for variable lookup and child processes. `export` is a second array for the `export` display. `ft_getenv_by_key` scans for an exact key followed by `=` and returns an allocated copy of the value.
- `$?` is replaced with the decimal representation of `data->status`. Outside single quotes, `$NAME` consumes letters, digits or underscores. A missing name is removed from the word. Single quotes protect dollar expressions and both quote types protect pipe and space separators during the initial split.
- For a found variable, `process_dollar_variable` removes the original expression and buffers chunks of the value with insertion indices. The buffer splits chunks using the same quote-aware space splitter. `ft_apply_token_buffer` inserts indexed chunks into the current token or appends separate tokens for negative indices. This can collapse spaces inside a quoted multiword value and does not provide general shell field splitting.
- `export KEY=value` changes both arrays. A bare `export KEY` updates the display list. `unset` searches both arrays and shifts pointers to close a removed slot. `cd` changes the process directory and updates `PWD` and `OLDPWD` in the environment, with a separate `PWD` update in the export list.

See [dollar.c](dollar.c), [remove.c](remove.c), [token.c](token.c), [built_export_utils.c](built_export_utils.c) and [built_unset.c](built_unset.c).

## Built-in Commands

A standalone built-in runs in the parent. It can update the environment, change the shell's working directory or exit the session. A pipeline built-in runs in a forked child and its changes stay in that child.

| Built-in | Implemented behavior |
| --- | --- |
| [`echo`](built_echo.c) | Prints argument tokens separated by spaces. Leading `-n` flags, including repeated `n` characters, suppress the trailing newline. |
| [`cd`](built_cd.c) | Reads the first following token as the path, or `HOME` when no token follows. Uses `stat` and `chdir`, then refreshes the working directory and environment. The path is checked for existence and directory type. |
| [`pwd`](built_other.c) | Prints the cached working directory. There is no option parser. |
| [`export`](built_export.c) | Without arguments, sorts the display array and prints `declare -x` entries. Processes bare identifiers and `KEY=value` assignments. Stops scanning operands after an invalid identifier. |
| [`unset`](built_unset.c) | Validates keys and removes matching entries from both arrays. The current removal is prefix-based and the handler resets the status after its loop. |
| [`env`](built_other.c) | Prints environment entries without arguments. The argument check uses the first pipeline segment even when `env` runs later in the pipeline. |
| [`exit`](built_exit.c) | Prints `exit`, exits with `0` without an operand, and checks an optional decimal operand. Too many following tokens report an error and keep the shell open; rejected numeric text selects `255`. |

## Process Execution and Pipelines

`ft_set_path` looks for command tokens. A name containing `/` is copied and checked as a direct path. Other names are joined to the colon-separated directories in the shell's own `PATH`. `find_in_path` stops at the first existing candidate, using `access(F_OK)`. `ft_set_args` uses the resolved program path for `argv[0]` and copies `ARG` tokens into the rest of the vector. External commands receive the shell's `env` array directly through `execve`.

`ft_init_pipes` allocates and opens one pipe pair per command stage, so the ordinary `N`-stage data flow uses `N - 1` of those pairs. For an ordinary pipeline, the first child duplicates its outgoing write end to standard output. Middle children duplicate the preceding read end to standard input and their own write end to standard output. The last child duplicates only the preceding read end. Children close unused pipe descriptors, and the parent closes its copies after dispatching the stages. `ft_wait_part` starts with the final stage's PID and uses its normal exit status for the foreground result.

```mermaid
flowchart TD
    P["Parent shell · allocate pipes and fork stages"] --> A["Child 0 · duplicate pipe 0 write end to stdout"]
    P --> B["Child 1 · duplicate pipe 0 read end to stdin and pipe 1 write end to stdout"]
    P --> C["Child 2 · duplicate pipe 1 read end to stdin"]
    A ==>|"Bytes through pipe 0"| B
    B ==>|"Bytes through pipe 1"| C
    P --> W["Parent · close pipe ends and wait, last stage first"]
```

The diagram shows the ordinary three-stage path without file redirection. A redirected stage runs through [exec_redirection.c](exec_redirection.c) and [exec_dupered.c](exec_dupered.c). A standalone built-in saves standard input and output with `dup` and restores them with `dup2` after dispatch. The single external-command path sets up its redirections in a child before calling `execve`.

## Redirections and Heredoc

| Operator | Source execution path |
| --- | --- |
| `< file` | Opens the file `O_RDONLY` and routes it to standard input through `dup2`. The standalone built-in input branch has a separate early-return case. |
| `> file` | Opens the file with `O_WRONLY \| O_CREAT \| O_TRUNC` and requests mode `0644` for a new file. |
| `>> file` | Opens the file with `O_WRONLY \| O_CREAT \| O_APPEND` and requests mode `0644`. |
| `<< delimiter` | Uses `readline("> ")` in the shell process and compares input lines with the delimiter. The writer expands supported dollar expressions and writes newline-terminated content to a pipe. The eventual command receives the read end as standard input. Heredoc lines are outside top-level history. |

The parser keeps operators and operands in list order. The executor visits them in the parent and stores the current input and output names in `t_exec`. It opens files during that pass, so an earlier output may already have been created or truncated before a later operator replaces its destination. Heredoc collection runs before a stage is launched. The code advances across multiple delimiters and writes content when handling the last heredoc. Delimiter quote provenance is lost during parsing, so quoting the delimiter does not suppress body expansion.

## Signals, Exit Status and Errors

- `ft_signals` configures the terminal with `tcgetattr` and `tcsetattr`, disables the terminal's quit character, and registers handlers for `SIGINT` and `SIGQUIT`. At the prompt, `ctrl_c` clears the Readline input and redisplays it. When `g_qsignal` is set, the same handler prints a newline. The source uses this flag during stage setup and launch and clears it after normal dispatch. It does not distinguish all foreground and heredoc contexts.
- Ctrl+D is handled through end of input from `readline`. The loop prints `exit` and returns the stored shell status. Ctrl+\ is disabled through the terminal setting, with a separate handler still registered for `SIGQUIT`.
- Built-ins set `data->status` directly. A normally exited final child supplies `WEXITSTATUS`. There is no `WIFSIGNALED` conversion to `128 + signal`. `$?` uses the stored integer, including the parser's internal `258` for recognized syntax errors.
- Path diagnostics and redirection errors use the execution record's error code and associated string. The code emits `127` for an unresolved command and uses `126` on some directory and permission paths. Ordinary built-in errors often use `1`. The error propagation is uneven across failure branches.

## Engineering Approach and Coding Constraints

The main interface is [minishell.h](minishell.h). Separate translation units implement scanning, token construction, path resolution, execution, built-ins, and cleanup. The split helper works with either delimiter by sharing the quote state machine. The execution layer reads typed tokens, so it does not have to parse the original string again. The file-opening, descriptor duplication, pipe closing, and wait routines expose the different ownership stages of an intermediate Unix pipeline.

The local assignment requires C, the 42 Norm, compiler warnings `-Wall -Wextra -Werror`, standard Makefile targets, an approved external API set and release of project-managed allocations. It permits at most one global variable for the received signal number. The root Makefile has the required targets and flags, adds `-g`, and defaults to `gcc`. The shell instead uses its single global `g_qsignal` as a Boolean execution flag. The source also calls direct `strlen` and `strncmp` in a few built-ins, outside the subject's listed external helpers. The root build compiles selected Libft sources in `lib/` directly. The local subject describes building authorized Libft via its own Makefile under `libft/`.

Short helpers such as `ft_set_quote_type`, `ft_init_dupes_first` and `ft_init_dupes_last` isolate decisions. Four-parameter interfaces such as `ft_run_builtin` and `ft_heredoc_loop` use state structs for shared context. These are examples of function decomposition and parameter grouping. Exact Norm checks for function length, local declarations, parameter counts, and file layout were unavailable on the verification host. Memory and file-descriptor hygiene were reviewed statically, with gaps documented below.

## Algorithmic Complexity

| Operation | Cost justified by the source |
| --- | --- |
| Quote scan and boundary detection | A single state scan is `O(n)` for `n` input characters. The pipe-validation path can rescan the line for each unquoted pipe. Changing the line for each redirect copies the current string, so many edits can make normalization quadratic. |
| Word extraction and token construction | Split scanning is linear in the scanned bytes before copying. `ft_substr` can revisit the source length per slice. `get_last_token` and `token_add_back` also walk the list, giving up to `O(t²)` traversal for a segment with `t` tokens. Per-line token storage grows with token count and copied text. |
| Environment lookup and export sorting | Each lookup can inspect all environment entries and compare their prefixes against the key. Listing exports uses recursive bubble sort with `O(e²)` string comparisons for `e` entries. Array growth duplicates existing strings. |
| Executable lookup | Searches up to `p` candidates for `p` nonempty PATH components. Each candidate incurs string construction and a filesystem existence check. |
| Pipeline setup | Allocates `O(s)` PID and pipe entries for `s` stages. The parent makes `s` pipe calls and each ordinary child scans the descriptor array, so the aggregate closure scan across children is `O(s²)`. |

## Function Reference

| Function | Responsibility |
| --- | --- |
| [`int ft_start_shell(t_data *data)`](start.c) | Reads and dispatches input lines until EOF. |
| [`int ft_count_pipes(t_data *data, char *str, int can_thow_err)`](start.c) | Counts unquoted pipe separators with optional validation. |
| [`char **ft_split_by_quote(const char *str, char c)`](utils.c) | Scans for a delimiter outside a matched quote pair and returns a string array. |
| [`int ft_parser(t_data *data)`](parser.c) | Constructs and validates per-segment token lists from the input. |
| [`int ft_create_token(t_data *data, char *str, int i, int j)`](token.c) | Classifies a word and applies the expansion buffer to its segment. |
| [`int ft_remove_quotes(t_data *data, char **s)`](remove.c) | Removes paired quotes and evaluates permitted dollar expressions. |
| [`int process_dollar_variable(t_data *data, char **str, int *i, int quote)`](dollar.c) | Finds the variable, removes its expression and prepares buffered substitutions. |
| [`char *ft_getenv_by_key(char *key, char **env)`](main.c) | Returns an allocated copy for an exact environment key. |
| [`void ft_start_execute(t_data *data)`](executor.c) | Sets up execution records and dispatches the command stages. |
| [`char *find_in_path(char *path, char *cmd)`](exec_utils4.c) | Returns a direct path or the first existing path candidate. |
| [`void ft_set_args(t_data *data, t_token *token)`](exec_utils2.c) | Builds `argv` from the path and argument tokens. |
| [`void ft_run_builtin(t_data *data, int i, t_token *token, t_exec *exec)`](is_builtin.c) | Routes a command to its built-in handler. |
| [`int ft_exec_init_redirection(t_data *data, t_exec *exec, t_token *token)`](exec_redirection.c) | Scans and opens a stage's redirection operands. |
| [`void ft_heredoc_loop(t_data *data, t_token *token, t_exec *exec, int pipe_fd[2])`](exec_heredoc_utils.c) | Reads heredoc input and forwards eligible lines to the writer. |
| [`void ft_wait_part(t_data *data)`](exec_utils4.c) | Waits for child processes and extracts the final stage's normal exit status. |
| [`void free_exec_data(t_data *data, t_exec **exec, int cmd_amount)`](free.c) | Frees stage records and temporary execution arrays. |

## Project Structure

```text
.
|-- README.md
|-- Makefile
|-- minishell.h
|-- main.c, start.c, signal.c
|-- parser*.c, token*.c, dollar*.c, redirections.c
|-- executor.c, exec_*.c, pipe.c
|-- built_*.c, is_builtin.c
|-- other root C helpers for validation, errors and cleanup
\-- lib/
    |-- Libft sources, libft.h and Makefile
    \-- readline/   Readline headers, library files and local documentation
```

## Instructions

The Makefile targets a Unix-like environment. It uses GCC by default, a POSIX terminal, GNU Readline headers and libraries, and `libtinfo`. The bundled Readline library files are x86-64 ELF artifacts. On a compatible host, use a checkout that preserves symbolic links or supply compatible installed libraries. The Windows checkout stores the committed Readline symbolic links as regular link-target text files.

From the project root, with compatible dependencies and a trusted existing Readline archive at the path below, build and launch in an interactive terminal. The `CPPFLAGS` override points to the bundled include root expected by `#include <readline/readline.h>`. The file check prevents entry into the Makefile's download recipe when the archive is absent.

```sh
test -f lib/readline/lib/libreadline.a && make CPPFLAGS=-I./lib/readline/include && ./minishell
```

The runtime linker must also be able to locate a compatible shared Readline and `libtinfo` if the build links them dynamically.

| Make target | Behavior |
| --- | --- |
| `all` or `make` | Compiles the shell and selected Libft sources and links the `minishell` executable. |
| `run` | Builds via `all` and starts `./minishell`. |
| `clean` | Runs the `lib/` clean target and removes root build objects listed in the Makefile. |
| `fclean` | Runs `clean` and removes the executable and local Libft archive if present. |
| `re` | Declares `fclean` and `all` as prerequisites for a rebuild. |
| `RLclean` | Deletes the entire `lib/readline/` tree, including tracked files. A later build with the archive missing enters the download recipe. |

Two tracked root object files are outside the current link object list.

## Usage Examples

These commands illustrate the source paths. The descriptions are statically derived expectations.

```sh
pwd
cd .
echo -n ready
echo '$HOME'
export DEMO=ready
echo "$DEMO"
unset DEMO
```

`pwd` prints the stored directory. `cd .` exercises the in-process directory update. `echo -n ready` omits the trailing newline. The single-quoted expression prints the literal `$HOME`, and the double-quoted expression expands the assigned value to `ready`.

The next examples assume `cat`, `tr` and `false` are available on `PATH`. Run the file examples in a scratch directory.

```sh
echo alpha > minishell-example.txt
echo beta >> minishell-example.txt
cat < minishell-example.txt
echo alpha | tr a-z A-Z
false
echo $?
```

The redirections write and read two lines. The pipeline passes `alpha` to `tr`, which is expected to print `ALPHA`. After a normally exited `false` returning `1`, `echo $?` is expected to print `1`.

```sh
cat << END
status: $?
END
```

The shell reads the body until `END`, substitutes the stored status, and sends the body to `cat` through the heredoc pipe.

## Testing and Verification

| Check | Result |
| --- | --- |
| Static implementation review | Examined the local subject, all 43 root C sources, the header, both Makefiles, the selected local library routines, and Git history. The root Makefile lists all 43 root C sources. |
| Repository checks | The team checkout preserves `7bb7ba4`, its tracked tree and original commit authorship. README source paths and function signatures were checked against the local tree. |
| Build and runtime | The Windows host had Git Bash but no compatible compiler or Make, and WSL had no installed Linux environment. The project was neither built nor run. No bundled binaries or dependency-download recipes were executed. |
| Norminette and memory | Norminette and a compatible dynamic memory checker were unavailable. The findings on standards, signals, memory and descriptors come from source review. |
| Tests | The tracked tree contains no project-specific test suite. The bundled Readline directory includes its own upstream examples. |

## Known Limitations

- The lexer uses literal spaces rather than general shell whitespace. Multiword expansion, leading redirection, and mixed redirection sequences have edge cases. There is no optional operator grouping or wildcard handling.
- `PATH` lookup checks existence rather than executability before choosing a candidate. Direct-path checks and `execve` error handling differ between the standalone and pipeline branches. The redirected pipeline branch can return from a failed `execve` without explicitly terminating the child.
- Descriptor handling is incomplete across failure paths and repeated redirections. A standalone built-in can skip output duplication when input is also redirected. Heredoc always expands dollar expressions and writes synchronously before launching the consumer, so a body that fills the pipe can block.
- The wait routine can wait for the last PID twice and leaves signal-derived status unmapped. Several allocation and fork failure paths have incomplete cleanup. The EOF path does not explicitly free all session allocations or clear Readline history.
- `unset` can remove another variable with a matching prefix and resets errors at the end. Bare `export` entries, empty values, `env` argument handling in pipelines and the numeric rules for `exit` differ from a complete shell implementation.

## Technical Skills Demonstrated

| Area | Evidence in this implementation |
| --- | --- |
| Lexical and algorithm design | Explicit quote state drives separator detection, staged token construction and position-based variable replacement. |
| C data ownership | Linked tokens, null-terminated arrays, copied strings, explicit release paths and borrowed diagnostic values model different lifetimes. |
| Unix process control | `fork`, `execve` and `waitpid` separate program launch from parent-shell state and foreground status handling. |
| Descriptor and terminal programming | `pipe`, `open`, `dup`, `dup2` and `close` route bytes across processes and files. Terminal attributes and Readline handlers control interactive input. |
| Modular implementation | The shared header defines the data model. Dedicated files encapsulate built-ins, expansion, environment management and execution stages. |

## Resources

- [Shell interfaces and types](minishell.h)
- [Quote-aware scanner](utils.c) and [parser](parser.c)
- [Execution dispatcher](executor.c) and [pipeline routing](exec_run.c)
- [Build rules](Makefile), [Libft rules](lib/Makefile) and [bundled Readline documentation](lib/readline/share/doc/readline/README)

AI assisted with local source analysis, the static traces, and drafting this README and its diagrams. The implementation and its Git history predate this documentation work.

## Authors

- **Tuğçe Kul** (`tkul`)
- **Eren Yıldız** (`eryildiz`)

This project was developed collaboratively, combining algorithm design, shell parsing, Unix process management, and low-level C programming.
