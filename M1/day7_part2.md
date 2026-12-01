### INTRO

"Hey Cloudies, welcome to another session of Technical Foundation. Today we are going to see Linux Basics II — Practice Day (Part 2) and Read/write/execute permissions, and Common beginner mistakes and corrections (wrong path, permission denied, case-sensitivity)."

---

### Slide-by-Slide Output Format

#### Slide 1
Slide Title: Linux Basics II — Practice Day (Part 2)  
Subtitle: Read/write/execute permissions  
Script:  
- **The Multi-User Security Model:**
  - Linux is an enterprise multi-user system where file access is governed by explicit permissions.
  - Running `ls -l` reveals a 10-character permission string for each file:
    `-rwxr-xr-- 1 cloudie devops 4096 Nov 20 deploy.sh`
- **Deconstructing the Permission Triad:**
  - **Character 1 (File Type):** `-` represents a regular file; `d` represents a directory.
  - **Characters 2–4 (Owner / User - `u`):** Permissions for the account that owns the file (`rwx`).
  - **Characters 5–7 (Group - `g`):** Permissions for members of the file's assigned group (`r-x`).
  - **Characters 8–10 (Others / World - `o`):** Permissions for all other accounts on the system (`r--`).
Visuals: A callout breakdown diagram of `-rwxr-xr--`: Character 1 `-` (Regular File), Characters 2-4 `rwx` (Owner), Characters 5-7 `r-x` (Group), Characters 8-10 `r--` (Others), highlighted with distinct color brackets.

---

#### Slide 2
Slide Title: Linux Basics II — Practice Day (Part 2)  
Subtitle: Read/write/execute permissions  
Script:  
- **Understanding Read, Write, and Execute:**
  - Permissions behave slightly differently on regular files versus directories:
- **1. Read (`r`):**
  - **For Files:** Open and view file contents (`cat`, `less`, `nano`).
  - **For Directories:** List directory contents using `ls`.
- **2. Write (`w`):**
  - **For Files:** Edit, modify, append to, or overwrite file contents.
  - **For Directories:** Add, delete, or rename files inside that directory.
- **3. Execute (`x`):**
  - **For Files:** Run the file as an executable program or shell script (`./script.sh`).
  - **For Directories:** Enter and traverse inside the directory using `cd`.
Visuals: A comparative 2-column table: Column 1 shows File Actions (`r`: read text, `w`: edit text, `x`: execute script). Column 2 shows Directory Actions (`r`: list files with `ls`, `w`: create/delete files, `x`: traverse into folder with `cd`).

---

#### Slide 3
Slide Title: Linux Basics II — Practice Day (Part 2)  
Subtitle: Read/write/execute permissions  
Script:  
- **Numeric (Octal) Math with `chmod`:**
  - In addition to symbolic notation (`u+x`), Linux calculates permissions using a 3-digit octal value:
- **The Value of Each Permission Bit:**
  - **Read (`r`) = 4**
  - **Write (`w`) = 2**
  - **Execute (`x`) = 1**
  - **None (`-`) = 0**
- **Calculating Permission Values:**
  - Sum the values for Owner, Group, and Others:
    - `7` = 4 + 2 + 1 (`rwx` — Full read, write, and execute)
    - `6` = 4 + 2 + 0 (`rw-` — Read and write)
    - `5` = 4 + 0 + 1 (`r-x` — Read and execute)
    - `4` = 4 + 0 + 0 (`r--` — Read only)
- **Standard Industry Examples:**
  - `chmod 755 script.sh` $\rightarrow$ Owner: full (7), Group: read+run (5), Others: read+run (5).
  - `chmod 644 config.txt` $\rightarrow$ Owner: read+write (6), Group: read (4), Others: read (4).
Visuals: An arithmetic visual formula card: `[4 (Read) + 2 (Write) + 1 (Exec) = 7]` $\rightarrow$ Breakdown showing `chmod 755` mapping to Owner: 7 (`rwx`), Group: 5 (`r-x`), Others: 5 (`r-x`).

---

#### Slide 4
Slide Title: Linux Basics II — Practice Day (Part 2)  
Subtitle: Read/write/execute permissions  
Script:  
- **Ownership Management: `chown` and `chgrp`:**
  - Permissions are only effective if file ownership is correctly configured.
  - In cloud deployments, newly downloaded files or web directories often have incorrect ownership, preventing background services from accessing them.
- **Viewing & Changing Ownership:**
  - **Check Owner:** Running `ls -l` displays the User and Group owners (`cloudie devops`).
  - **Change User Owner:** `sudo chown cloudie script.sh`
  - **Change User AND Group Simultaneously:** `sudo chown cloudie:devops script.sh`
  - **Recursive Ownership (`-R`):** Apply ownership changes to an entire directory tree:
    `sudo chown -R cloudie:devops /var/www/html`
Visuals: An ownership transfer diagram: A server folder `/var/www/html` with an unauthorized red lock is updated via `sudo chown -R cloudie:devops`, replacing the lock with green user and group badge icons.

---

#### Slide 5
Slide Title: Linux Basics II — Practice Day (Part 2)  
Subtitle: Common beginner mistakes and corrections (wrong path, permission denied, case-sensitivity)  
Script:  
- **Mistake 1: Leading Slash Confusion & Wrong Paths:**
  - **The Error:** A user tries to enter a sub-folder and types `cd /projects`, receiving:
    `bash: cd: /projects: No such file or directory`
- **The Root Cause:**
  - A leading forward slash (`/`) indicates an **Absolute Path** starting from the top-level root directory.
  - There is no `projects` directory at `/`; it is inside the user's home folder (`/home/cloudie/projects`).
- **The Technical Correction:**
  - **1. Check Current Location:** Run `pwd` to confirm where you are standing.
  - **2. Use Relative Paths:** `cd projects` (or `cd ./projects`).
  - **3. Or Use Home Notation:** `cd ~/projects` or `cd /home/cloudie/projects`.
- **Productivity Practice: `Tab` Autocompletion:**
  - Type the first few characters and press `Tab`. The terminal will auto-fill valid paths, preventing typos.
Visuals: A path diagnostic comparison: A red path line showing `/projects` searching root and failing, contrasted with a green path line showing `~/projects` correctly locating the folder inside `/home/cloudie`.

---

#### Slide 6
Slide Title: Linux Basics II — Practice Day (Part 2)  
Subtitle: Common beginner mistakes and corrections (wrong path, permission denied, case-sensitivity)  
Script:  
- **Mistake 2: Case-Sensitivity & Spaces in Filenames:**
- **Strict Case-Sensitivity:**
  - Unlike Windows, Linux is strictly case-sensitive:
    `app.py`, `App.py`, and `APP.PY` are three completely independent files in the same directory!
  - Running `cat Readme.md` fails if the file is named `readme.md`.
  - **Correction:** Use `ls` to verify exact casing and match it precisely.
- **Spaces in File Names:**
  - Running `rm My Project.py` attempts to delete two separate files: `My` and `Project.py`!
  - The shell uses spaces to divide arguments.
  - **Correction:** Wrap names in quotes (`rm "My Project.py"`) or escape spaces (`rm My\ Project.py`).
  - **Standard Practice:** Avoid spaces entirely; use kebab-case (`my-project.py`) or snake_case (`my_project.py`).
Visuals: A file explorer display showing `file.txt`, `File.txt`, and `FILE.TXT` existing simultaneously with different sizes, alongside an argument parser diagram showing how unquoted spaces split filenames.

---

#### Slide 7
Slide Title: Linux Basics II — Practice Day (Part 2)  
Subtitle: Common beginner mistakes and corrections (wrong path, permission denied, case-sensitivity)  
Script:  
- **Mistake 3: Permission Denied & Administrative Privileges:**
  - Encountering `Permission denied` indicates that access control is functioning as intended:
- **Scenario A: Running a Newly Created Script:**
  - Running `./deploy.sh` results in: `bash: ./deploy.sh: Permission denied`.
  - **Cause:** Text files are created without execute (`x`) permissions by default.
  - **Correction:** Grant execution permission: `chmod +x deploy.sh`, then execute `./deploy.sh`.
- **Scenario B: Modifying System Configuration Files:**
  - Running `nano /etc/hosts` produces: `[ Error writing /etc/hosts: Permission denied ]`.
  - **Cause:** Configuration directories outside `/home` require administrative privileges.
  - **Correction:** Prepend `sudo` ("SuperUser DO") to execute with root privileges:
    `sudo nano /etc/hosts`
Visuals: A troubleshooting flow tree: Terminal shows "Permission denied" $\rightarrow$ Branch 1: Is it an unexecutable script? $\rightarrow$ Run `chmod +x script.sh` $\rightarrow$ Branch 2: Is it a protected file in `/etc`? $\rightarrow$ Run with `sudo`.

---

#### Slide 8
Slide Title: Linux Basics II — Practice Day (Part 2)  
Subtitle: Common beginner mistakes and corrections (wrong path, permission denied, case-sensitivity)  
Script:  
- **The Terminal Troubleshooting Checklist (4 Diagnostic Steps):**
  - When a Linux command fails, avoid random guessing. Follow this 4-step diagnostic sequence:
- **1. Where Am I? (`pwd`):**
  - Confirm your current working directory to ensure relative paths point to the right destination.
- **2. What Is Here? (`ls -la`):**
  - List all files including hidden ones, checking spelling, casing, and current permission flags.
- **3. Who Am I? (`whoami` & `groups`):**
  - Check which user account you are running as, and verify whether your user belongs to the required permission group.
- **4. Read the Error Message Verbatim:**
  - Linux errors are concise and accurate: `No such file`, `Permission denied`, or `Command not found` tell you exactly which barrier was hit.
Visuals: A 4-step illuminated dashboard checklist card: Step 1 (`pwd` - Location Check) $\rightarrow$ Step 2 (`ls -la` - File & Permission Check) $\rightarrow$ Step 3 (`whoami` - Identity Check) $\rightarrow$ Step 4 (Error Diagnosis & Resolution).

---

### Outro

"And that is the complete picture of Linux permissions, ownership, and essential terminal troubleshooting!

Today, we covered:
- The multi-user permission model, decoding 10-character permission strings (-rwxr-xr--) across Owner, Group, and Others.
- The behavioral difference of read, write, and execute permissions on files versus directories.
- Calculating octal numeric permissions using binary arithmetic (Read=4, Write=2, Execute=1) with chmod.
- Managing user and group ownership with chown to secure system files and directories.
- Resolving leading slash path confusion by mastering absolute versus relative paths.
- Handling strict Linux case-sensitivity and safely escaping spaces in filenames.
- Resolving permission denied errors using chmod +x and sudo.
- And applying the 4-step terminal troubleshooting checklist (pwd, ls -la, whoami, inspect error) to debug command failures like a pro.

With these permission controls and debugging instincts in your toolkit, you can navigate, secure, and operate any Linux production server with confidence.

Thank you so much for learning with us today.

Keep learning, keep experimenting, and keep building. See you in the next session, Cloudies!"
