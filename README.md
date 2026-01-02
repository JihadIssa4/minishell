# minishell

A simple shell implementation in C, inspired by bash, as part of the 42 School curriculum.

## About

Minishell is a project that challenges students to create their own Unix shell. This project provides a deep understanding of processes, file descriptors, and system calls while recreating the basic functionality of bash.

## Features

### Core Functionality

- **Interactive prompt** - Display a prompt when waiting for a new command
- **Command history** - Navigate through previously executed commands
- **Command execution** - Search and launch executables based on PATH or relative/absolute paths
- **Quote handling** - Proper handling of single `'` and double `"` quotes
- **Redirections**:
  - `<` - Input redirection
  - `>` - Output redirection
  - `<<` - Here-doc (delimiter-based input)
  - `>>` - Output redirection in append mode
- **Pipes** - Implement `|` to chain commands
- **Environment variables** - Handle `$` expansion
- **Exit status** - Handle `$?` to expand to the exit status of the last command
- **Signal handling**:
  - `ctrl-C` - Display new prompt on a new line
  - `ctrl-D` - Exit the shell
  - `ctrl-\` - Do nothing

### Built-in Commands

Minishell implements the following built-in commands:

- `echo` - Display text (with `-n` option)
- `cd` - Change directory (relative or absolute path)
- `pwd` - Print working directory
- `export` - Set environment variables
- `unset` - Unset environment variables
- `env` - Display environment variables
- `exit` - Exit the shell

## Compilation

### Requirements

- `gcc` compiler
- `make`
- `readline` library

### Build

```bash
make        # Compile minishell
make clean  # Remove object files
make fclean # Remove object files and executable
make re     # Recompile everything
```

The executable will be named `minishell`.

## Usage

### Running the Shell

```bash
./minishell
```

### Example Commands

```bash
# Simple command execution
minishell$ ls -la

# Pipes
minishell$ cat file.txt | grep "pattern" | wc -l

# Redirections
minishell$ echo "Hello World" > output.txt
minishell$ cat < input.txt > output.txt

# Here-doc
minishell$ cat << EOF
> line 1
> line 2
> EOF

# Append redirection
minishell$ echo "new line" >> file.txt

# Environment variables
minishell$ echo $PATH
minishell$ echo $USER

# Exit status
minishell$ ls nonexistent
minishell$ echo $?

# Built-in commands
minishell$ pwd
minishell$ cd /tmp
minishell$ export VAR=value
minishell$ echo $VAR
minishell$ unset VAR
minishell$ env
minishell$ exit
```

## Implementation Details

### Architecture

1. **Lexical Analysis (Lexer)**
   - Tokenizes input string into tokens
   - Identifies operators, words, quotes, variables

2. **Parsing**
   - Builds command structure from tokens
   - Validates syntax
   - Creates execution tree

3. **Expansion**
   - Expands environment variables
   - Handles `$?` for exit status
   - Processes quotes

4. **Execution**
   - Sets up pipes and redirections
   - Forks processes for external commands
   - Executes built-ins in the parent process
   - Handles process termination and status

### Key Concepts

**Process Management:**
- `fork()` - Create child processes
- `execve()` - Execute commands
- `wait()` / `waitpid()` - Wait for child processes

**File Descriptors:**
- `dup2()` - Duplicate file descriptors for redirections
- `pipe()` - Create pipes for command chaining
- `open()` / `close()` - File operations

**Signals:**
- `signal()` / `sigaction()` - Handle signals (SIGINT, SIGQUIT)
- Different behavior in parent vs. child processes

**Environment:**
- Maintain a copy of environment variables
- Update and access through built-ins

## Testing

### Test Cases

```bash
# Basic commands
ls
pwd
echo "test"

# Pipes
ls | grep minishell | wc -l
cat file | head -n 5 | tail -n 2

# Redirections
echo "test" > file.txt
cat < file.txt
cat << END | grep test
test line
another line
END

# Variables
export VAR=42
echo $VAR
echo "$VAR"
echo '$VAR'

# Exit status
ls nonexistent
echo $?

# Edge cases
""
"   "
echo ""
echo ''
echo "   "
```

### Tools

- Compare behavior with bash
- Test with invalid syntax
- Test memory leaks with `valgrind`
- Test file descriptor leaks with `lsof`

```bash
# Check for memory leaks
valgrind --leak-check=full --show-leak-kinds=all ./minishell

# Check for open file descriptors
lsof -c minishell
```

## Common Pitfalls

- **Memory leaks** - Free all allocated memory
- **FD leaks** - Close all file descriptors
- **Signal handling** - Different behavior in parent/child
- **Quote parsing** - Handle nested and empty quotes
- **Pipe execution** - Proper FD management in multi-pipe commands
- **Built-in execution** - Execute in parent for `cd`, `export`, `unset`, `exit`

## Resources

- [Bash Reference Manual](https://www.gnu.org/software/bash/manual/bash.html)
- [GNU Readline Library](https://tiswww.case.edu/php/chet/readline/rltop.html)
- Unix system calls man pages: `man fork`, `man execve`, `man pipe`, etc.
- [Writing Your Own Shell](https://www.cs.purdue.edu/homes/grr/SystemsProgrammingBook/Book/Chapter5-WritingYourOwnShell.pdf)

## Authors

Jihad Issa - jissa
Charbel Khazen - ckhazen

## License

This project is part of the 42 School curriculum.

## Acknowledgments

Thanks to the 42 community and peers who helped debug and test this project.
