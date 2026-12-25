# Build Your First Linux Software with Python

**A beginner-friendly guide to creating a Python application, packaging it as `.deb` and `.rpm`, installing it from the terminal, and publishing it on your website.**

---

## What you will build

You will create a small terminal application that:

1. Asks the user to enter their name.
2. Prints a short personalized story.
3. Displays the local date and time.
4. Displays basic information about the computer and operating system.

You will package the same Python application in two formats:

- **`.deb`** for Ubuntu, Debian, Linux Mint, and other Debian-based distributions.
- **`.rpm`** for Fedora and other RPM-based distributions.

The Python application itself does not need to change between the two package formats.

## 1. Understand the package formats

| Package | Common Linux distributions | Typical installation command |
|---|---|---|
| `.deb` | Ubuntu, Debian, Linux Mint | `sudo apt install ./file.deb` |
| `.rpm` | Fedora, RHEL, Rocky Linux, AlmaLinux | `sudo dnf install ./file.rpm` |

> **Small correction:** The RPM package extension is `.rpm`, not `.rmp`.
>
> A `.deb` or `.rpm` file is a package-manager archive. It does not automatically turn Python code into a compiled native executable. In this tutorial, the package installs a Python script and declares Python 3 as a dependency.

## 2. Do I need Linux, or can I build this on Windows using VS Code?

**You can write the application on Windows using VS Code. You do not need to use a Linux desktop for writing Python code.** VS Code is an editor; the operating system used for packaging is a separate matter.

The distinction is:

- **Writing the Python code:** You can do this on Windows, Linux, or macOS.
- **Running the Python code:** You can test it on Windows too. Some system-information fields will naturally differ between Windows and Linux.
- **Building a `.deb`:** Use a Debian-based Linux environment with tools such as `dpkg-deb`.
- **Building an `.rpm`:** Use an RPM-based Linux environment with tools such as `rpmbuild`.
- **Testing installation:** Test each package on a compatible Linux distribution.

Windows does not provide the standard Linux package-building environment by default. You should therefore build Linux packages inside Linux rather than trying to create them with ordinary Windows commands.

### Recommended setup if your main computer runs Windows

Use **VS Code + WSL 2 + Ubuntu** for development and `.deb` packaging. WSL 2 provides a Linux environment on Windows without requiring you to replace Windows or dual-boot.

1. Open PowerShell as Administrator.
2. Install WSL and Ubuntu:

   ```powershell
   wsl --install -d Ubuntu
   ```

3. Restart Windows if prompted, then open the Ubuntu app from the Start menu.
4. Complete Ubuntu's first-time setup by creating a Linux username and password.
5. In Ubuntu, install the development tools:

   ```bash
   sudo apt update
   sudo apt install python3 dpkg-dev
   ```

6. Install the **WSL** extension in VS Code.
7. Open your project folder from the Ubuntu terminal using:

   ```bash
   code .
   ```

   This opens the folder in VS Code while the terminal, Python interpreter, and Linux packaging tools run inside Ubuntu/WSL.

8. Keep the project inside your Linux home directory, for example `~/name-story`, rather than under `/mnt/c`, for a smoother Linux development workflow.

This setup is suitable for learning Python and building the `.deb` package. For the `.rpm` section, use a Fedora virtual machine or another Fedora build environment. You can still edit the files with VS Code.

### If you already have a Linux machine

You can do everything directly on Linux. For the first package, Ubuntu or Linux Mint is a convenient choice. You can build and test the `.deb` there, then use a Fedora virtual machine for the `.rpm` steps.

### What about building both packages from Windows?

You can manage the whole project from Windows and use Linux environments for the actual package builds. A practical beginner workflow is:

- VS Code on Windows connected to Ubuntu in WSL 2 for the source code and `.deb` package.
- A Fedora VM for the `.rpm` package.
- A real Linux machine or clean virtual machine for final installation tests.

Do not assume that a package built for one distribution will work on every Linux distribution. Test on the distributions and versions you intend to support.

## 3. Prepare the Linux environment

The first build in this guide uses Ubuntu or Linux Mint. Open its terminal and run:

```bash
sudo apt update
sudo apt install python3 dpkg-dev
```

What these tools do:

| Tool | Purpose |
|---|---|
| `python3` | Runs the Python application. |
| `dpkg-dev` | Provides Debian packaging utilities, including `dpkg-deb`, which creates `.deb` packages. |
| `apt` | Downloads and installs system packages and resolves dependencies. |

For RPM packaging, use Fedora and install:

```bash
sudo dnf install python3 rpm-build rpmdevtools
```

| Tool | Purpose |
|---|---|
| `dnf` | Fedora's package manager. |
| `rpm-build` | Provides `rpmbuild`, which creates RPM packages. |
| `rpmdevtools` | Provides helper commands such as `rpmdev-setuptree`. |

> **You do not need all tools on one machine.** Use Ubuntu/Mint to create and test the `.deb`. Use Fedora to create and test the `.rpm`. A virtual machine is fine for the Fedora part.

## 4. Create the project folders

On your Ubuntu/WSL/Linux environment, run:

```bash
mkdir -p ~/name-story/src
mkdir -p ~/name-story/packaging/rpm
mkdir -p ~/name-story/dist
cd ~/name-story
```

Your project will look like this:

```text
name-story/
├── src/
│   └── name_story.py
├── packaging/
│   └── rpm/
│       └── name-story.spec
└── dist/                 # Finished packages go here
```

- `src/` holds the Python application.
- `packaging/rpm/` holds the RPM build instructions.
- `dist/` holds the finished package files.

## 5. Write the Python application

Create the source file:

```bash
nano src/name_story.py
```

Paste this complete program:

```python
#!/usr/bin/env python3
"""A small example app for learning Linux packaging."""

import os
from datetime import datetime


def make_story(name: str) -> str:
    return (
        f"One day, {name} decided to explore the world of Linux. "
        "With curiosity and a little courage, they started learning "
        "how computers work. Every command taught them something new. "
        f"By the end of the day, {name} had created their very first "
        "Linux application. The adventure had just begun!"
    )


def show_system_info() -> None:
    now = datetime.now().astimezone()

    print("\n--- Basic system information ---")
    print(f"Local time: {now:%Y-%m-%d %H:%M:%S %Z}")
    print(f"OS family: {os.name}")
    print(f"Home directory: {os.path.expanduser('~')}")
    print(f"Current directory: {os.getcwd()}")
    print(f"CPU cores available: {os.cpu_count() or 'Unknown'}")

    # os.uname() is available on Linux and other Unix-like systems.
    if hasattr(os, "uname"):
        system = os.uname()
        print(f"Kernel: {system.sysname} {system.release}")
        print(f"Machine architecture: {system.machine}")


def main() -> None:
    name = input("Enter your name: ").strip()

    if not name:
        print("Please enter a name and try again.")
        return

    print(f"\nHello, {name}!")
    print("\n--- Your story ---")
    print(make_story(name))
    show_system_info()


if __name__ == "__main__":
    main()
```

Save the file. In Nano, press `Ctrl+O`, press `Enter`, then press `Ctrl+X`.

## 6. Understand the code and its modules

This application deliberately uses only Python features and modules included with a normal Python 3 installation. You do **not** need to run `pip install` for this project.

| Module or feature | What it does in this application |
|---|---|
| `os` | Lets Python interact with the operating system. Here it reads the home directory, current directory, CPU count, OS family, and (where available) Linux kernel details. |
| `datetime` | Reads the current date and time. `astimezone()` represents it in the computer's local time zone. |
| `input()` | Built-in function that asks the user to type their name. |
| `print()` | Built-in function that displays the story and system information in the terminal. |
| `.strip()` | String method that removes whitespace from the beginning and end of the entered name. |
| f-strings | Python formatting feature that inserts values, such as the name or system time, into text. |
| `hasattr()` | Checks whether an object has a particular attribute. Here it prevents calling `os.uname()` on platforms where it is unavailable, such as standard Windows Python. |

### Important lines

```python
#!/usr/bin/env python3
```

This is called a **shebang**. It tells Linux to run the file with the Python 3 interpreter found in the user's environment. It lets us launch the installed file as a normal terminal command.

```python
import os
from datetime import datetime
```

These import modules that ship with Python. They are not third-party packages and are available with a normal Python 3 installation.

```python
os.path.expanduser("~")
os.getcwd()
os.cpu_count()
os.uname()
```

These read the home directory, current working directory, available CPU count, and (on Linux/Unix) kernel and machine details. The program calls `os.uname()` only when that function exists.

```python
if __name__ == "__main__":
    main()
```

This makes `main()` run when you execute this file directly. It also prevents the program from starting automatically if another Python file imports it.

### Linux tools are not Python modules

The following are command-line tools, not Python imports:

| Tool | Purpose |
|---|---|
| `apt` / `dnf` | Install system packages. |
| `dpkg-deb` | Build or inspect `.deb` packages. |
| `rpmbuild` | Build RPM packages from a spec file. |
| `rpmdev-setuptree` | Prepare standard RPM build folders. |
| `tar` | Create a compressed source archive. |
| `install` | Copy a file and set its permissions. |
| `wget` | Download files from a website. |
| `sha256sum` | Calculate a file checksum. |

## 7. Run the application before packaging

From the project folder, run:

```bash
python3 src/name_story.py
```

Example output (your system values will be different):

```text
Enter your name: Alex

Hello, Alex!

--- Your story ---
One day, Alex decided to explore the world of Linux. With curiosity and a little courage, they started learning how computers work. Every command taught them something new. By the end of the day, Alex had created their very first Linux application. The adventure had just begun!

--- Basic system information ---
Local time: 2026-12-24 19:30:00 IST
OS family: posix
Home directory: /home/alex
Current directory: /home/alex/name-story
CPU cores available: 8
Kernel: Linux 6.x.x
Machine architecture: x86_64
```

> **If it runs here, package it next.** Fix Python errors before making a package. Packaging installs your program; it does not repair bugs in the source code.

## 8. Build a Debian package (`.deb`)

A Debian package contains your application files plus package metadata. In this guide, the script will be installed at `/usr/bin/name-story`, which makes the command available from any terminal directory.

### Step 8.1 — Create the package staging folders

Run these commands on Ubuntu, Debian, or Linux Mint:

```bash
cd ~/name-story
mkdir -p build/deb/DEBIAN
mkdir -p build/deb/usr/bin
mkdir -p dist
```

`build/deb/` is a temporary folder that imitates the Linux filesystem layout. `DEBIAN/` holds package metadata. `usr/bin/` is where the command will be installed.

### Step 8.2 — Copy the application into the staged location

```bash
install -m 755 src/name_story.py build/deb/usr/bin/name-story
```

`install` is a Linux file-copy utility. The `-m 755` option sets permissions so the owner can read, write, and execute the file, while other users can read and execute it. The destination filename `name-story` becomes the command users type.

### Step 8.3 — Create Debian package metadata

Run:

```bash
cat > build/deb/DEBIAN/control <<'EOF'
Package: name-story
Version: 1.0.0
Section: utils
Priority: optional
Architecture: all
Depends: python3
Maintainer: Your Name <you@example.com>
Description: A small Python story and system information app
 A beginner-friendly terminal program for Linux.
EOF
```

Replace the maintainer name and email with your own details. Keep the second description line indented by one space.

| Control field | Meaning |
|---|---|
| `Package` | Unique package name used by `apt`/`dpkg`. |
| `Version` | Release version. Increase it when you publish an updated app. |
| `Architecture: all` | The script is not tied to a specific CPU architecture. |
| `Depends: python3` | The target Linux machine must have Python 3 installed. The package manager can install the dependency if needed. |
| `Maintainer` | Contact information for the package maintainer. |

### Step 8.4 — Build the `.deb` file

```bash
dpkg-deb --build --root-owner-group build/deb dist/name-story_1.0.0_all.deb
```

If the command succeeds, the package is created at:

```text
dist/name-story_1.0.0_all.deb
```

The filename includes the package name, version, and architecture. The `_all` part means it is not tied to a particular CPU architecture.

### Step 8.5 — Inspect the package

```bash
dpkg-deb --info dist/name-story_1.0.0_all.deb
dpkg-deb --contents dist/name-story_1.0.0_all.deb
```

The first command shows package metadata. The second lists the files that will be installed.

## 9. Install and test the `.deb` package

Install the package from the project folder:

```bash
sudo apt install ./dist/name-story_1.0.0_all.deb
```

Now run the installed command from any directory:

```bash
name-story
```

You should see the name prompt, personalized story, local time, and system details.

To see which files belong to the package:

```bash
dpkg -L name-story
```

To uninstall it cleanly:

```bash
sudo apt remove name-story
```

> **Why use `apt install ./file.deb`?** The `./` tells `apt` that this is a local package file. `apt` can also resolve package dependencies. `dpkg -i` is a lower-level alternative, but `apt` is usually more convenient for local installation.

## 10. Build an RPM package (`.rpm`)

The RPM recipe describes how to build the same Python script for Fedora and other RPM-based systems. Do this section on Fedora, preferably in a virtual machine.

### Step 10.1 — Prepare the RPM build tree

On Fedora, run:

```bash
sudo dnf install python3 rpm-build rpmdevtools
rpmdev-setuptree
mkdir -p ~/name-story/packaging/rpm
```

`rpmdev-setuptree` creates the standard directories under `~/rpmbuild`: `BUILD`, `RPMS`, `SOURCES`, `SPECS`, and `SRPMS`.

### Step 10.2 — Create the RPM spec file

```bash
nano ~/name-story/packaging/rpm/name-story.spec
```

Paste this recipe:

```spec
Name:        name-story
Version:     1.0.0
Release:     1
Summary:     A small Python story and system information app
License:     MIT
BuildArch:   noarch
Requires:    python3
Source0:     %{name}-%{version}.tar.gz

%description
A beginner-friendly terminal program that prints a personalized
story and basic Linux system information.

%prep
%setup -q

%build
# This is a pure Python script; no compilation is required.

%install
mkdir -p %{buildroot}%{_bindir}
install -m 0755 name_story.py %{buildroot}%{_bindir}/name-story

%files
%{_bindir}/name-story
```

The spec file is the RPM build instruction sheet:

- `Name` and `Version` identify the package.
- `BuildArch: noarch` means it is not CPU-architecture-specific.
- `Requires: python3` declares the runtime requirement.
- `%{_bindir}` expands to the system binary directory, normally `/usr/bin`.
- `%prep`, `%build`, and `%install` describe the build stages.
- `%files` lists the files that belong in the resulting package.

> **License note:** The sample spec uses `MIT` as an example. Before publishing publicly, choose the license you actually intend to use, include its license text in your project, and update the spec accordingly.

### Step 10.3 — Put the source archive in `SOURCES`

Run these commands from the project folder on Fedora:

```bash
cd ~/name-story
mkdir -p /tmp/name-story-1.0.0
cp src/name_story.py /tmp/name-story-1.0.0/
mkdir -p ~/rpmbuild/SOURCES ~/rpmbuild/SPECS
tar -czf ~/rpmbuild/SOURCES/name-story-1.0.0.tar.gz \
  -C /tmp name-story-1.0.0
cp packaging/rpm/name-story.spec ~/rpmbuild/SPECS/
```

The archive must contain a top-level folder named `name-story-1.0.0`, with `name_story.py` inside it. That matches the `%setup` instruction and the spec filename/version.

### Step 10.4 — Build the RPM

```bash
rpmbuild -ba ~/rpmbuild/SPECS/name-story.spec
```

The finished binary RPM should appear in:

```text
~/rpmbuild/RPMS/noarch/name-story-1.0.0-1.noarch.rpm
```

Copy it into your project `dist` folder:

```bash
mkdir -p ~/name-story/dist
cp ~/rpmbuild/RPMS/noarch/name-story-1.0.0-1.noarch.rpm \
  ~/name-story/dist/
```

## 11. Install and test the `.rpm` package

On Fedora, install the local RPM using `dnf`:

```bash
sudo dnf install ./dist/name-story-1.0.0-1.noarch.rpm
```

Run and test it:

```bash
name-story
```

Inspect the RPM metadata and installed files:

```bash
rpm -qip dist/name-story-1.0.0-1.noarch.rpm
rpm -ql name-story
```

Remove the application:

```bash
sudo dnf remove name-story
```

Fedora uses `dnf`. RHEL, Rocky Linux, and AlmaLinux also commonly use `dnf`. openSUSE commonly uses `zypper`. Package compatibility should still be tested on the specific distribution versions you plan to support.

## 12. Publish the packages on your website

A static website can serve `.deb` and `.rpm` files just like images or PDFs. For a Vite/React site, put the files in the `public` folder:

```text
your-website/
└── public/
    └── downloads/
        ├── name-story_1.0.0_all.deb
        └── name-story-1.0.0-1.noarch.rpm
```

Copy the final files from `dist` into `public/downloads`, then deploy your website. The `public` folder contents are served as static files by common static-site hosts.

### Add download links to your webpage

```html
<a href="/downloads/name-story_1.0.0_all.deb" download>
  Download for Ubuntu / Debian (.deb)
</a>

<a href="/downloads/name-story-1.0.0-1.noarch.rpm" download>
  Download for Fedora / RPM Linux (.rpm)
</a>
```

After deployment, your download addresses will look like:

```text
https://yourdomain.com/downloads/name-story_1.0.0_all.deb
https://yourdomain.com/downloads/name-story-1.0.0-1.noarch.rpm
```

Replace `yourdomain.com` with your real domain. Confirm both links work in a browser before announcing the release.

## 13. Download and install from the website

A Linux user can click the download link in a browser or use the terminal. The commands below download the package into the current directory.

### Ubuntu, Debian, or Linux Mint

```bash
wget https://yourdomain.com/downloads/name-story_1.0.0_all.deb
sudo apt install ./name-story_1.0.0_all.deb
name-story
```

### Fedora

```bash
wget https://yourdomain.com/downloads/name-story-1.0.0-1.noarch.rpm
sudo dnf install ./name-story-1.0.0-1.noarch.rpm
name-story
```

The package manager installs the application into `/usr/bin` and records it in the system package database. After installation, users run `name-story`; they do not need to open the Python source file.

## 14. Verify downloads with a checksum

A checksum helps users confirm that the downloaded file matches the file you published. Generate checksums after building the release:

```bash
cd ~/name-story
sha256sum dist/*
```

Publish the output in a `checksums.txt` file next to the packages. After downloading, a user can run `sha256sum` on the local package and compare the result character by character.

HTTPS and checksums are good basic release hygiene. Package signing and signed repositories are later, stronger steps.

## 15. Common problems

| Problem | What to check or try |
|---|---|
| `name-story: command not found` | Confirm installation succeeded. Check the package file list with `dpkg -L name-story` or `rpm -ql name-story`. |
| `/usr/bin/env: python3: No such file` | Install Python 3 on the target machine. The package declares `python3` as a dependency. |
| `Permission denied` | The staged app must be executable. Rebuild using `install -m 755`. |
| Unable to locate package/file | For a local package, include `./` before the filename and confirm the file path is correct. |
| RPM source archive missing | Ensure the tarball exists in `~/rpmbuild/SOURCES` and is named exactly `name-story-1.0.0.tar.gz`. |
| Package installs but command fails | Run `python3 src/name_story.py` before packaging and check the terminal error message. |
| `dpkg-deb` or `rpmbuild` command not found | Install the appropriate build tools in the Linux environment you are using. |

## 16. Release checklist

- [ ] The program runs with `python3 src/name_story.py`.
- [ ] The `.deb` installs and runs on a Debian-based test machine.
- [ ] The `.rpm` installs and runs on an RPM-based test machine.
- [ ] The package version and download filenames match.
- [ ] The website links return the correct package files over HTTPS.
- [ ] You have generated and published SHA-256 checksums.
- [ ] You have tested uninstalling the package.
- [ ] The package metadata contains your real maintainer details and chosen license.

## What you have learned

You created a Python command-line application, used Python's standard library to read time and system information, declared its runtime dependency, packaged it for two Linux package ecosystems, installed and removed it with package managers, and published downloadable release files on a website.

**The key idea:** You can write your application in VS Code on Windows, but build and test Linux packages inside suitable Linux environments. Start with Ubuntu/WSL and the `.deb` package, then move on to Fedora and `.rpm` packaging.