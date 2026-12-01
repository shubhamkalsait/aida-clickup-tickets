### INTRO

"Hey Cloudies, welcome to another session of Technical Foundation. Today we are going to see Linux Basics II — Practice Day (Part 1) and Architecture of Linux —Hardware, kernel, shell, Application, user layers in plain words, and Linux filesystem tree (all 19 directories)."

---

### Slide-by-Slide Output Format

#### Slide 1
Slide Title: Linux Basics II — Practice Day (Part 1)  
Subtitle: Architecture of Linux —Hardware, kernel, shell, Application, user layers in plain words  
Script:  
- **The 5-Layer Stack of Linux:**
  - Linux is organized as a structured hierarchy of five distinct layers.
  - Each layer performs a specialized role, protecting the underlying physical components while providing a stable computing environment.
- **The 5 Layers from Bottom to Top:**
  - **1. Hardware Layer:** The physical electronics (CPU, RAM, storage drives, network cards).
  - **2. Kernel Layer:** The core operating system engine directly managing hardware resources.
  - **3. Shell Layer:** The command interpreter (Bash, Zsh) translating human commands into kernel instructions.
  - **4. Application Layer:** User software and utilities (`python3`, `git`, `nginx`, `ls`).
  - **5. User Layer:** The human operator or automated script issuing commands at the terminal.
Visuals: A 5-tier architectural stack diagram: Bottom tier: Hardware (circuits/chips) $\rightarrow$ Tier 2: Kernel (engine icon) $\rightarrow$ Tier 3: Shell (terminal prompt `$_`) $\rightarrow$ Tier 4: Applications (software packages) $\rightarrow$ Top tier: User (developer persona).

---

#### Slide 2
Slide Title: Linux Basics II — Practice Day (Part 1)  
Subtitle: Architecture of Linux —Hardware, kernel, shell, Application, user layers in plain words  
Script:  
- **The Core Foundation: Hardware & Kernel:**
- **1. The Hardware Layer:**
  - Includes the Central Processing Unit (CPU), Random Access Memory (RAM), persistent storage (SSD/HDD), and network adapters.
  - Hardware only understands raw electrical states (binary 1s and 0s).
- **2. The Kernel Layer (The Engine Room):**
  - The central brain of the Linux operating system.
  - **Responsibilities:**
    - CPU Scheduling: Decides which process runs on which CPU core and for how long.
    - Memory Management: Allocates RAM blocks to running programs and isolates them so they cannot overwrite one another.
    - Device Drivers: Communicates directly with hardware peripherals.
  - **Kernel Space vs. User Space:** The kernel runs in a protected memory zone (Kernel Space). If an application crashes in User Space, the operating system remains stable.
Visuals: A split diagram showing the hardware tier at the base connecting into a central "Kernel Engine" block with gears labeled "CPU Scheduling", "RAM Allocation", and "Device Drivers", protected by a memory firewall.

---

#### Slide 3
Slide Title: Linux Basics II — Practice Day (Part 1)  
Subtitle: Architecture of Linux —Hardware, kernel, shell, Application, user layers in plain words  
Script:  
- **The Interaction Layers: Shell, Applications & Users:**
- **3. The Shell Layer (The Command Interpreter):**
  - A program that accepts text input from the user, interprets the command syntax, and executes the necessary system requests.
  - Common shells: **Bash** (Bourne Again Shell, the Linux default) and **Zsh**.
- **4. The Application Layer:**
  - Standard command utilities: `ls`, `grep`, `cat`, `mkdir`.
  - Development tools & runtimes: `python3`, `gcc`, `git`.
  - Background server services: Apache, Nginx, PostgreSQL.
- **5. The User Layer:**
  - System administrators, developers, and automated background service accounts interacting with the system through terminal sessions or scripts.
Visuals: A sequence diagram: User types `mkdir project` $\rightarrow$ Shell interprets string and verifies syntax $\rightarrow$ Calls the system utility $\rightarrow$ Kernel allocates filesystem inode on disk $\rightarrow$ Success signal returns to terminal.

---

#### Slide 4
Slide Title: Linux Basics II — Practice Day (Part 1)  
Subtitle: Linux filesystem tree (all 19 directories)  
Script:  
- **The Inverted Filesystem Tree:**
  - Unlike Windows, which separates storage into independent physical drive letters (`C:\`, `D:\`), Linux organizes all files and connected drives into a single **Inverted Tree**.
  - The tree originates at a single universal starting point called **Root**, represented by a forward slash: **`/`**.
  - Every file and directory on a Linux machine branches out from `/`.
- **The Filesystem Hierarchy Standard (FHS):**
  - Linux distributions follow the **FHS** standard, which defines exactly 19 primary top-level directories under `/`.
  - This consistent layout ensures software and cloud engineers know where files are stored regardless of the Linux distribution (Ubuntu, Debian, RHEL, CentOS).
Visuals: An inverted tree diagram: At the top sits a single trunk node labeled `/ (Root)`. Nineteen branches descend downward into organized functional clusters, contrasting with Windows multi-drive icons.

---

#### Slide 5
Slide Title: Linux Basics II — Practice Day (Part 1)  
Subtitle: Linux filesystem tree (all 19 directories)  
Script:  
- **FHS Group 1: Essential Binaries & Boot Files:**
- **1. `/bin` (Essential User Binaries):**
  - Fundamental executable command programs accessible to all users (`ls`, `cp`, `mv`, `rm`, `cat`, `bash`).
- **2. `/sbin` (System Binaries):**
  - Administrative executables reserved primarily for system maintenance and the root administrator (`reboot`, `fdisk`, `iptables`, `shutdown`).
- **3. `/boot` (Static Bootloader Files):**
  - Contains everything needed to boot the operating system: the Linux kernel image (`vmlinuz`), initial RAM disk (`initrd`), and GRUB bootloader configurations.
- **4. `/lib` (Essential Shared Libraries):**
  - Shared code libraries required by the binaries in `/bin` and `/sbin` to execute.
- **5. `/lib64` (64-Bit System Libraries):**
  - Dedicated 64-bit shared library files on 64-bit architecture systems.
Visuals: An infographic showing 5 directory folders: `/bin` (wrench icon for common tools), `/sbin` (admin key icon for system commands), `/boot` (power button icon for kernel startup), and `/lib` / `/lib64` (shared library puzzle blocks).

---

#### Slide 6
Slide Title: Linux Basics II — Practice Day (Part 1)  
Subtitle: Linux filesystem tree (all 19 directories)  
Script:  
- **FHS Group 2: User Spaces, Configurations & Temporary Files:**
- **6. `/home` (User Workspaces):**
  - Contains personal home directories for regular users (`/home/cloudie`). Non-root users have full ownership here. Shortcut: `~`.
- **7. `/root` (Superuser Home):**
  - The dedicated home directory for the administrative superuser (`root`). Kept separate from `/home` so maintenance is possible even if user storage partitions fail.
- **8. `/etc` (Host-Specific System Configurations):**
  - The central nervous system for configurations. Contains plain text setup files for the OS and services (`/etc/passwd`, `/etc/hosts`, `/etc/ssh/sshd_config`).
- **9. `/tmp` (Temporary Storage):**
  - A scratchpad directory where any user or process can write temporary files. Automatically emptied on system reboot.
Visuals: Four distinct folder graphics: `/home` (user desktop icon), `/root` (locked administrator vault), `/etc` (configuration toggle control panel), and `/tmp` (temporary whiteboard with an eraser).

---

#### Slide 7
Slide Title: Linux Basics II — Practice Day (Part 1)  
Subtitle: Linux filesystem tree (all 19 directories)  
Script:  
- **FHS Group 3: Virtual Filesystems & Runtime State:**
- **10. `/dev` (Device Nodes):**
  - Represents physical and virtual hardware as files (`/dev/sda` for hard drives, `/dev/null` for data disposal, `/dev/urandom` for random bytes).
- **11. `/proc` (Process Information Pseudo-Filesystem):**
  - An in-memory virtual directory created dynamically by the kernel. Contains live system diagnostics (`/proc/cpuinfo`, `/proc/meminfo`) and running process IDs (`/proc/<PID>`).
- **12. `/sys` (System Hardware Subsystem):**
  - A virtual filesystem exporting kernel data structures, device attributes, and hardware driver settings.
- **13. `/run` (Runtime Variable Data):**
  - Stores system state data accumulated since boot time, such as process IDs (`.pid` files) and system lock files.
Visuals: A hardware-to-file abstraction diagram: A physical CPU and RAM chip connecting directly into virtual folders `/dev`, `/proc`, `/sys`, and `/run`, demonstrating how hardware properties read as text files.

---

#### Slide 8
Slide Title: Linux Basics II — Practice Day (Part 1)  
Subtitle: Linux filesystem tree (all 19 directories)  
Script:  
- **FHS Group 4: Storage Mounts, Add-ons & Variable Data:**
- **14. `/media` (Removable Media):**
  - Automatic mount point for removable storage (USB flash drives, external SSDs, CD-ROMs).
- **15. `/mnt` (Manual Mounts):**
  - A temporary mount point used by system administrators to attach storage partitions manually.
- **16. `/opt` (Optional Add-on Packages):**
  - Destination for third-party software packages installed outside standard package managers (e.g., custom enterprise applications, Google Chrome).
- **17. `/srv` (Service Data):**
  - Site-specific data served by system services, such as web server roots or FTP repositories.
- **18. `/usr` (User System Resources):**
  - Secondary read-only software hierarchy containing multi-user utilities and documentation (`/usr/bin`, `/usr/lib`, `/usr/share`).
- **19. `/var` (Variable Dynamic Data):**
  - Holds dynamic data that grows continuously: spool queues, databases, and system logs (`/var/log`).
Visuals: A 6-tile layout: `/media` (USB icon), `/mnt` (mounting bracket), `/opt` (third-party package box), `/srv` (web server icon), `/usr` (software suite icon), and `/var` (scrolling audit log monitor).

---

#### Slide 9
Slide Title: Linux Basics II — Practice Day (Part 1)  
Subtitle: Linux filesystem tree (all 19 directories)  
Script:  
- **Complete Reference Map: The 19 Directories at a Glance:**
  - Master this 4-category classification to navigate any Linux server instantly:
- **1. Binaries & Boot (5):**
  - `/bin`, `/sbin`, `/boot`, `/lib`, `/lib64`
- **2. Users & Configuration (4):**
  - `/home`, `/root`, `/etc`, `/tmp`
- **3. Devices & Virtual Kernels (4):**
  - `/dev`, `/proc`, `/sys`, `/run`
- **4. Storage, Services & Growth (6):**
  - `/media`, `/mnt`, `/opt`, `/srv`, `/usr`, `/var`
- **The Golden Distinction: `/` vs. `/root`:**
  - **`/` (Root Directory):** The top ancestor of the entire filesystem. Every absolute path begins here.
  - **`/root` (Root User Home):** Simply one specific home directory located at `/root`.
Visuals: A complete, color-coded 19-directory reference cheat sheet grouped into 4 functional quadrants: Blue (Binaries/Boot), Green (Users/Config), Purple (Devices/Virtual), Orange (Storage/Services).

---

### Outro

"And that is the complete picture of Linux architecture and the filesystem hierarchy!

Today, we covered:
- The 5-layer architecture of Linux: Hardware, Kernel, Shell, Application, and User layers.
- How the kernel coordinates CPU scheduling, memory management, and device drivers in isolated kernel space.
- The role of the shell as the command interpreter bridging user instructions and system utilities.
- The inverted filesystem tree originating at / and the Filesystem Hierarchy Standard (FHS).
- And the functional roles of all 19 primary directories—from essential binaries in /bin to system configurations in /etc and dynamic logs in /var.

With this foundational understanding of Linux internals and directory structure, you are ready to master permissions and command-line troubleshooting in Part 2!

Thank you so much for learning with us today.

Keep learning, keep experimenting, and keep building. See you in the next session, Cloudies!"
