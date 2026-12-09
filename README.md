Linux Assignment – Basic Commands & File System

Student: Kushb
Environment: Windows Subsystem for Linux (WSL) – GNU Bash
Topic: Linux Basics, File System Navigation, File & Directory Management
Total Marks: 30

Overview

This assignment demonstrates practical use of basic Linux commands through the WSL terminal. It covers directory navigation, file and directory management, file reading, and Linux help and information commands.

Environment

Commands were executed using Windows PowerShell and WSL.

Working directory:

/mnt/c/Users/kushb/Desktop/New folder (2)/Linux_Practice

Section A – Basic Navigation Commands

Question| Command(s)| Description
Q1| "pwd"| Displays the current working directory.
Q2| "ls"| Lists files and directories.
Q3| "ls -l"| Displays detailed file information.
Q3| "ls -a"| Displays hidden files and directories.
Q4| "cd ~"| Navigates to the home directory.
Q4| "cd .."| Moves to the parent directory.
Q4| "cd "New folder""| Navigates to a specific directory.
Q5| "tree"| Attempts to display the directory structure.
Q6| "mkdir Linux_Practice"| Creates the practice directory.
Q6| "cd Linux_Practice"| Enters the practice directory.

Note: The "tree" command was attempted but was not installed in the WSL environment.

Section B – File & Directory Management

Question| Command(s)| Description
Q7| "mkdir Documents Images Projects"| Creates three directories.
Q8| "touch student.txt employee.txt notes.txt data.txt report.txt"| Creates five empty files.
Q9| "mv student.txt student_data.txt"| Renames the student file.
Q9| "mv report.txt Documents/"| Moves report.txt into Documents.
Q10| "rm data.txt"| Deletes data.txt.
Q11| "rmdir Projects"| Deletes an empty directory.
Q12| "mkdir -p directory1/directory2/directory3"| Creates a three-level directory structure.

Section C – File Reading & Information Commands

Question| Command(s)| Description
Q13| "cat notes.txt"| Displays file contents.
Q14| "less notes.txt"| Opens a file for reading.
Q15| "head -n 5 system.sh"| Displays the first five lines.
Q16| "tail -n 5 system.sh"| Displays the last five lines.
Q17| "wc system.sh"| Displays line, word, and byte counts.

The "system.sh" file was used for the "head", "tail", and "wc" demonstrations.

Section D – Linux Help & Information Commands

Question| Command(s)| Description
Q18| "man ls"| Opens the manual page for ls.
Q19| "help"| Displays Bash built-in command information.
Q20| "which ls"| Shows the executable path of ls.
Q20| "type ls"| Identifies the type of ls command.
Q20| "whereis ls"| Locates binary, source, and manual files related to ls.

Screenshots

The following six screenshots are included in the "screenshots" folder.

Screenshot 1

"Screenshot 1" (screenshots/1.png)

Screenshot 2

"Screenshot 2" (screenshots/2.png)

Screenshot 3

"Screenshot 3" (screenshots/3.png)

Screenshot 4

"Screenshot 4" (screenshots/4.png)

Screenshot 5

"Screenshot 5" (screenshots/5.png)

Screenshot 6

"Screenshot 6" (screenshots/6.png)

Project Structure

Linux_Practice/
│
├── README.md
│
├── screenshots/
│   ├── 1.png
│   ├── 2.png
│   ├── 3.png
│   ├── 4.png
│   ├── 5.png
│   └── 6.png
│
├── Documents/
├── Images/
│
├── directory1/
│   └── directory2/
│       └── directory3/
│
├── employee.txt
├── notes.txt
└── student_data.txt

Conclusion

This assignment provided practical experience with Linux terminal commands, including navigation, file creation, directory management, file reading, and command-line help utilities. All six screenshots are provided as visual evidence of the practical work.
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
-   [ ] Move `report.txt` into `Documents` and capture the result.
-   [ ] Add text to `notes.txt` and verify it with `cat` and `less`.
-   [ ] Capture successful `tree` output, if available.
-   [ ] Run `man ls`, `which ls`, `type ls`, and `whereis ls`.
-   [ ] Re-run `head`, `tail`, and `wc` on the intended file inside
    `Linux_Practice`, if the assignment requires all file-reading tasks
    to be performed there.

## Conclusion

This practical exercise demonstrates the use of essential Linux commands
for navigating directories, creating and managing files, reading file
contents, and accessing command help. The checklist identifies the
remaining items that should be verified before final submission.
