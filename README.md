# Linux Assignment -- Basic Commands & File System

**Student:** Karthik\
**Environment:** Windows Subsystem for Linux (WSL) -- GNU Bash\
**Assignment:** Linux Basics, File System Navigation, File & Directory
Management\
**Total Marks:** 30

## Overview

This folder contains practical work for the Linux command-line
assignment. The exercises cover directory navigation, file and directory
management, reading files, and using Bash help and information commands.

## Environment

The commands were executed in WSL from Windows PowerShell. The working
directory used for the practice was:

``` bash
/mnt/c/Users/kushb/Desktop/New folder (2)/Linux_Practice
```

## Section A -- Basic Navigation Commands

  -------------------------------------------------------------------------
  Task                    Command(s)                Result / Notes
  ----------------------- ------------------------- -----------------------
  Q1. Show current        `pwd`                     Displayed the current
  directory                                         working directory.

  Q2. List files and      `ls`                      Listed the items in the
  directories                                       current location.

  Q3. Detailed and hidden `ls -l`, `ls -a`          Displayed detailed file
  listing                                           information and hidden
                                                    entries.

  Q4. Navigate            `cd ~`, `cd ..`,          Used to open the home
  directories             `cd "New folder"`         directory, move to the
                                                    parent directory, and
                                                    enter a named
                                                    directory. The `cd -`
                                                    command (return to the
                                                    previous directory)
                                                    should also be
                                                    demonstrated if
                                                    required.

  Q5. Display directory   `tree`                    Attempted, but the
  tree                                              command was not
                                                    installed in the WSL
                                                    environment.

  Q6. Create and enter    `mkdir Linux_Practice`,   Created the practice
  practice folder         `cd Linux_Practice`       directory and entered
                                                    it.
  -------------------------------------------------------------------------

## Section B -- File & Directory Management

  ----------------------------------------------------------------------------------------------------------------
  Task                    Command(s)                                                       Result / Notes
  ----------------------- ---------------------------------------------------------------- -----------------------
  Q7. Create three        `mkdir Documents Images Projects`                                Created the three
  directories                                                                              directories.

  Q8. Create five empty   `touch student.txt employee.txt notes.txt data.txt report.txt`   Created the requested
  files                                                                                    files.

  Q9. Rename a file       `mv student.txt student_data.txt`                                Renamed `student.txt`
                                                                                           to `student_data.txt`.

  Q9. Move a file         `mv report.txt Documents/`                                       This is the command
                                                                                           required to move
                                                                                           `report.txt` into
                                                                                           `Documents`. The
                                                                                           supplied terminal
                                                                                           transcript does not
                                                                                           show this command being
                                                                                           completed.

  Q10. Delete a file      `rm data.txt`                                                    Removed `data.txt`.

  Q11. Delete an empty    `rmdir Projects`                                                 Removed the empty
  directory                                                                                `Projects` directory.

  Q12. Create a           `mkdir -p directory1/directory2/directory3`                      Created the nested
  three-level directory                                                                    directory structure.
  structure                                                                                The `tree` display
                                                                                           could not be completed
                                                                                           because `tree` was
                                                                                           unavailable.
  ----------------------------------------------------------------------------------------------------------------

## Section C -- File Reading & Information Commands

  -----------------------------------------------------------------------
  Task                    Command(s)              Result / Notes
  ----------------------- ----------------------- -----------------------
  Q13. Write and display  `cat > notes.txt`,      `cat` was opened for
  text                    `cat notes.txt`         input, but the attempts
                                                  shown were interrupted
                                                  with `Ctrl+C`. The
                                                  transcript does not
                                                  show text being saved
                                                  in `notes.txt`; add
                                                  text and verify the
                                                  file content.

  Q14. Read a file with   `less notes.txt`        Ran `less` on
  `less`                                          `notes.txt`. The file
                                                  appears to have been
                                                  empty at that point.

  Q15. Display first five `head -n 5 system.sh`   Displayed the first
  lines                                           five lines of
                                                  `system.sh` from the
                                                  parent directory, not a
                                                  file inside
                                                  `Linux_Practice`.

  Q16. Display last five  `tail -n 5 system.sh`   Displayed the last five
  lines                                           lines of `system.sh`
                                                  from the parent
                                                  directory.

  Q17. Count lines,       `wc system.sh`          Reported `16` lines,
  words, and characters                           `39` words, and `280`
                                                  bytes for `system.sh`.
                                                  Note: `wc` without
                                                  options reports lines,
                                                  words, and bytes; use
                                                  `wc -m system.sh` to
                                                  count characters.
  -----------------------------------------------------------------------

## Section D -- Linux Help & Information Commands

  -----------------------------------------------------------------------
  Task                    Command(s)              Result / Notes
  ----------------------- ----------------------- -----------------------
  Q18. Open the `ls`      `man ls`                The transcript shows
  manual                                          `man` without an
                                                  argument and
                                                  `man system.sh`, but
                                                  does not show `man ls`.

  Q19. Display Bash       `help`                  Displayed the Bash
  built-in help                                   built-in command list.

  Q20. Find information   `which ls`, `type ls`,  These commands are
  about `ls`              `whereis ls`            required, but their
                                                  execution is not shown
                                                  in the supplied
                                                  transcript.
  -----------------------------------------------------------------------

## Screenshots

The six terminal screenshots for this assignment are stored in the
`screenshots/` directory. They are referenced below in upload order.

### Screenshot 1

![Screenshot 1](screenshots/1.png)

### Screenshot 2

![Screenshot 2](screenshots/2.png)

### Screenshot 3

![Screenshot 3](screenshots/3.png)

### Screenshot 4

![Screenshot 4](screenshots/4.png)

### Screenshot 5

![Screenshot 5](screenshots/5.png)

### Screenshot 6

![Screenshot 6](screenshots/6.png)

## Useful Commands for Final Verification

Run these from the `Linux_Practice` directory to complete or verify the
items noted above:

``` bash
# Return to the previous directory
cd -

# Move report.txt into Documents (if report.txt is still in this directory)
mv report.txt Documents/

# Add text to notes.txt, then display it
echo "Linux command practice notes." > notes.txt
cat notes.txt
less notes.txt

# Display the first and last five lines of a file
head -n 5 notes.txt
tail -n 5 notes.txt

# Count lines, words, and characters
wc -l -w -m notes.txt

# Display the directory structure
tree

# Open the ls manual page
man ls

# Locate and identify ls
which ls
type ls
whereis ls
```

If `tree` is not installed, the terminal may report that the command is
unavailable. Install it using the package manager configured for the WSL
distribution, or mention the limitation and provide a screenshot of the
attempted command as evidence.

## Submission Checklist

-   [x] Screenshots of terminal practice are available.
-   [x] `Linux_Practice` directory was created.
-   [x] `Documents`, `Images`, and `Projects` were created; `Projects`
    was later removed as requested.
-   [x] Five requested text files were created.
-   [x] `student.txt` was renamed to `student_data.txt`.
-   [x] `data.txt` was deleted.
-   [x] A three-level nested directory was created.
-   [x] Re-run `head`, `tail`, and `wc` on the intended file inside
    `Linux_Practice`, if the assignment requires all file-reading tasks
    to be performed there.
-   [ ] Move `report.txt` into `Documents` and capture the result.
-   [ ] Add text to `notes.txt` and verify it with `cat` and `less`.
-   [ ] Capture successful `tree` output, if available.
-   [ ] Run `man ls`, `which ls`, `type ls`, and `whereis ls`.

## Conclusion

This practical exercise demonstrates the use of essential Linux commands
for navigating directories, creating and managing files, reading file
contents, and accessing command help. The checklist identifies the
remaining items that should be verified before final submission.
