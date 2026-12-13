# Terminal cheatsheet

## Commands
- `pwd` - shows current directory
- `cd path` - goes to given path
- `cd` or `cd ~` - goes to the home directory
- `cd -` - goes to the previous directory
- `ls` - lists all non-hidden files/directories in current directory
- `ls -lh` - long list: permissions, owner, size, modification date
- `ls -a` - shows also hidden files
- `ls -h` - human readable format, e.g. 4.0K, 12M, instead of raw bytes
- `mkdir name` - creates directory with a given name
- `mkdir -p a/b/c/` - creates whole path at once, including missing parent directories
- `touch file` - creates empty file, or updates modification date, if such file already exists
- `cp source destination` - copies file from one to other destination
- `mv source destination` - moves a file to another location, or renames it if source and destination are in the same directory
- `ls -R` - lists directory and everything inside other directory inside parent directory
- `rm file` - removes file
- `rm -r dir` - removes directory with all of content inside directory

## Paths
- `/` - root directory
- `~` - home directory
- `.` - current directory
- `..` - parent directory
- `~` or `/` - when path starts with one of these two characters it is absolute path (e.g. /Users/quesh/Documents)
- if it starts with regular name from a directory where you already are e.g. 'Documents' it is relative path (e.g. ../Documents)

## File permissions:
First character in permission string:
- `d` - directory
- `-` - file 
In permission string:
- 2-4 characters - owner/user
- 5-7 characters - group
- 8-10 characters - other users
Permissions:
- `r` - read file, or use ls in directory
- `w` - modify file or remove/add files/directories inside directory
- `x` - execute file or use cd on directory
- `-` - no permission
