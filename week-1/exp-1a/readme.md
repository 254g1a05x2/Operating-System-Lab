# Experiment 1(a): Practicing Basic UNIX Commands

## Aim
To practice basic UNIX commands.

## 1. GENERAL COMMANDS

```bash
# 1. Display current date and time
date
```

# Output:
![Date](date.png)

```bash
# 2. Display date only
date +%D
```
# Output:
![Date](date +%D.png)

```bash
# 3. Display time only
date +%T
```

# Output:
![Time](date %+T.png)

```bash
# 4. Display year
date +%Y
```

# Output:
![Year](date +%Y.png)

```bash
# 5. Display hour
date +%H
```

# Output:
![Hour](date +%H.png)

```bash
# 6. Display current month calendar
cal
```

# Output:
![Calendar](cal.png)

```bash
# 7. Display calendar of a year
cal 2026
```

# Output:
![Year Calendar](calyear.png)

```bash
# 8. Display calendar of a specific month and year
cal 2027
```

# Output:
![Month Calendar](/cal 2027.png)

```bash
# 9. Display all logged-in users
who
```

# Output:
![Who](who.png)

```bash
# 10. Display current user details
who am i
```

# Output:
![Who Am I](who am i.png)

```bash
# 11. Display terminal name
tty
```
# Output:
![TTY](tty.png)

```bash
# 12. Display operating system
uname
```

# Output:
![Uname](uname.png)

```bash
# 13. Display kernel version
uname -r
```

# Output:
![Kernel Version](uname -r.png)

```bash
# 14. Display node name
uname -n
```

# Output:
![Node Name](uname -n.png)

```bash
# 15. Display given text
echo "Hello"
```

# Output:
![Echo](echo.png)

```bash
# 16. Display home directory
echo $HOME
```



```bash
# 17. Basic calculator
bc
```

# Output:
![Calculator](bc.png)

```bash
# 18. Print a file
ls
```

# Output:
![Ls](ls.png)

```bash
# 19. Display manual of a command
man ls
```

# Output:
![Manual](man ls.png)

```bash
# 20. Display command history
history
```

# Output:
![History](history.png)

```bash
# 21. Exit
exit
```


```

## 2. DIRECTORY COMMANDS

```bash
# 22. Display present working directory
pwd
```

# Output:
![PWD](pwd.png)

```bash
# 23. Create a directory
mkdir dir
```

# Output:
![Mkdir](mkdir1.png)

```bash
# 24. Create multiple directories
mkdir dir1 dir2
```

# Output:
![Multiple Directories](mkdir2.png)

```bash
# 25. Change directory
cd dir
```

# Output:
![CD](subdir.png)

```bash
# 26. Switch to home directory
cd
```

# Output:
![Home Directory](cd.png)

```bash
# 27. Switch to root directory
cd /
```

# Output:
![Root Directory](cd-1.png)

```bash
# 28. Move to parent directory
cd ..
```

# Output:
![Parent Directory](cd(..).png)

```bash
# 29. Remove empty directory
rmdir subdir
```


```
## 3. FILE COMMANDS

```bash
# 30. Create a file with contents
cat > file1
```

# Output:
![Create File](cat-1.png)

```bash
# 31. Display file contents
cat file1
```

# Output:
![Display File](cat-2.png)

```bash
# 32. Append contents to a file
cat >> file1
```

# Output:
![Append File](cat-3.png)

```bash
# 33. Copy a file
cp file1 file2
```
# output:
![copy](src.png)
```bash
# 34. Copy with confirmation
cp -i file1 file2
```
![copy-1](cp-i.png)

```bash
# 35. Copy directory recursively
cp -r dir1 dir2
```
![copy-2](cp-r.png)
```bash
# 36. Rename a file
mv file1 file2
```
![old](oldnew.png)
```bash
# 37. Move multiple files to a directory
mv f1 f2 f3 dir
```
![move](/mv.png)

```bash
# 38. Remove a file
rm file1
```

```bash
# 39. Remove all non-hidden files
rm *
```

# 40. Remove files and directories recursively
rm -r *
```


```bash
# 41. List files and directories
ls
```
![list](ls.png)

```bash
# 42. Check a file or directory
ls file1
```


```bash
# 43. List files matching a pattern
ls name*
```


```bash
# 44. List hidden files
ls -a
```
![list](ls -a.png)

```bash
# 45. List directory contents in columns
ls -x dir
```

```bash
# 46. Recursive listing
ls -R
```
![ls-r](ls -r.png)

```bash
# 47. Long listing
ls -l
```
![list](ls -l.png)
```bash
# 48. Compare two files
cmp file1 file2
```

# 49. Count lines, words and bytes
wc file1
```
```bash
# 50. Change file permissions
chmod 740 file1
```



## Result
Thus, the basic UNIX commands were practiced and their outputs were verified successfully.