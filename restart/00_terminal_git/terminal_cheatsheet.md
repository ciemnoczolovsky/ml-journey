# Terminal cheatsheet

## Navigation
- `pwd` - prints the current (working) directory
- `cd path` - goes to the given path
- `cd` or `cd ~` - goes to the home directory
- `cd -` - goes back to the previous directory

## Listing
- `ls` - lists non-hidden files and directories in the current directory
- `ls -a` - also shows hidden files (dotfiles, e.g. `.zshrc`)
- `ls -l` - long listing: permissions, owner, group, size, modification date
- `ls -lh` - long listing with human-readable sizes (e.g. 4.0K, 12M)
- `ls -R` - lists a directory and all its subdirectories recursively

## Files and directories
- `mkdir name` - creates a directory
- `mkdir -p a/b/c` - creates the whole path at once, including missing parent directories
- `touch file` - creates an empty file, or updates its modification date if it exists
- `cp source destination` - copies a file (source stays in place)
- `cp -r source destination` - copies a directory with all its contents
- `mv source destination` - moves a file, or renames it if it stays in the same directory
- `rm file` - removes a file (no trash, no undo)
- `rm -r dir` - removes a directory with all its contents (check `pwd` first!)

## Reading and searching
- `cat file` - prints file contents
- `wc -l file` - counts lines in a file (`wc` = word count)
- `find dir -name "*.txt"` - searches a directory tree for files matching a pattern
- `grep text` - keeps only lines containing the text (usually after a pipe)
- `tail -n 10 file` - prints the last 10 lines
- `history` - shows previously executed commands

## Output, redirection and pipes
- `echo text` - prints text; use quotes to keep multiple spaces or special characters: `echo "a    b"`
- `command > file` - writes output to a file, **overwriting** it (creates the file if missing)
- `command >> file` - appends output to the end of a file (creates the file if missing)
- `command1 | command2` - pipe: sends the output of command1 as input to command2
  - e.g. `history | tail -40 > history.txt`, `ls /opt/homebrew/bin | grep python`

## Shell and PATH
- `$PATH` - environment variable with a list of directories the shell searches for programs, left to right
- `echo $PATH` - shows the PATH
- `which name` - shows which file will run for a given command
- `man name` - opens the manual page (`q` to quit)
- `Tab` - autocompletes names; `Ctrl+C` - interrupts a running command

## Paths
- `/` - root directory (start of the whole filesystem)
- `~` - home directory (`/Users/quesh`)
- `.` - current directory
- `..` - parent directory
- absolute path - starts with `/` or `~`, works from anywhere, e.g. `/Users/quesh/Documents`
- relative path - starts with a name, `.` or `..`, resolved from the current directory, e.g. `Documents`, `../Documents`

## File permissions
- 1st character: `d` = directory, `-` = regular file
- characters 2-4: owner (user), 5-7: group, 8-10: others
- `r` - file: read contents / directory: list contents (`ls`)
- `w` - file: modify / directory: add or remove entries
- `x` - file: execute / directory: enter it (`cd`)
- `-` - permission not granted
- e.g. `-rw-r--r--` = owner reads and writes, group and others only read

## Python environment
- `python3` on this Mac = old Python 3.8 (python.org installer); Homebrew 3.12 is available only as `python3.12`
- venv (virtual environment) - separate, isolated Python with its own libraries for a specific project, so different projects can use different package versions without conflicts
- `python3.12 -m venv .venv` - creates a venv
- `source .venv/bin/activate` - activates it (adds `.venv/bin` to the front of `$PATH`, prompt shows the venv name)
- `deactivate` - leaves the venv and restores the previous `$PATH`
- don't confuse: virtual environment (venv) vs environment variable (`$PATH`)

## Git
- repo: https://github.com/ciemnoczolovsky/ml-journey
- remote URL (SSH): `git@github.com:ciemnoczolovsky/ml-journey.git`
- `git init` - turns the current directory into a repo (creates `.git`); always check `pwd` first
- `git status` - shows the branch and file states: untracked, staged, modified
- `git add file` - stages a file for the next commit
- `git commit -m "Add something"` - saves staged changes (English, imperative mood)
- `git log --oneline` - commit history, one commit per line
- `git remote add origin <url>` - connects the local repo to GitHub
- `git push -u origin main` - first push; afterwards just `git push`
- `ssh -T git@github.com` - tests SSH authentication with GitHub
- Git tracks files, not directories; keep empty directories with a `.gitkeep` file