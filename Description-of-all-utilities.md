# List of scripts and executable present in the repo and what they do.


## ccopy and cpaste

- **To copy an output into clipboard run with `command args | ccopy` for example `type example.txt | ccopy` will copy the contents of a text file called example.txt**
- **To paste into the terminal type `cpaste` or to paste into a file type `cpaste > filename.ext` where filename is the filename and ext is the extension like txt**

---

## listcmd.exe

**Run it by simply typing `listcmd` or with `listcmd --details` etc.
Displays all commands available in your windows cmd installation. Pretty useful if you ever find yourself in winPE or something. 

```
listcmd - list everything callable from Windows cmd
usage: listcmd [--details | --dup | --help]
  (no args)  unique callable names only: builtins, doskey macros, and the
             PATH file that wins bare-name resolution for each name
  --details  full report: builtins, macros, and every PATH file with its
             location and a SHADOWED tag
  --dup      only names present in more than one PATH directory, each with
             its count and every path, in PATH resolution order
  --help     this help
```

---

## refreshenv.bat 

**Run it by simply typing `refreshenv`** 

The refreshenv refreshes system ENV and PATHS for windows cmd in the same session, taken from Chocolatey but is a modified version that fixes a bug present in choco's version.

- The difference being that it fixed a [bug](https://github.com/chocolatey/choco/issues/3829) where the choco's native refreshenv would erase volatile Paths.
- A [PR](https://github.com/chocolatey/choco/pull/3830) remains waiting to be merged upstream.
- The difference from my PR version (where the bug has been fixed) higher includes the removal of WMIC here since it doesnt really exist on Win 24H2 and higher.

---

## runver.exe

**Run it as `runver N executable`, such as `runver 2 python`**

- When more than one executable (binary or script whatever) are present on PATH, the first one is executed by default on windows.
- If you want to run the other ones you will have to type to full path to that executable.
- An example would be having two python for example, in my case, that's python 3.10 and 3.11 and the python 3.11 is the one executed by calling python launches python 3.11
- **Runver let's you run the second executable by simply calling it `runver 2 python`**

Example:

```
> where python
C:\Program Files\Python311\python.exe
C:\Users\Rev Oconner\AppData\Local\Programs\Python\Python310\python.exe

> runver 2 python --version
Python 3.10.11

> runver 1 python --version
Python 3.11.9

> runver list nasm
1  C:\Users\Rev Oconner\AppData\Local\bin\NASM\nasm.exe
2  C:\Users\Rev Oconner\AppData\Local\Microsoft\WinGet\Packages\BrechtSanders.WinLibs.MCF.UCRT_Microsoft.Winget.Source_8wekyb3d8bbwe\mingw64\bin\nasm.exe
```

Help:

```
runver - run the Nth program of a given name found on PATH

usage: runver <n> <program> [args...]
       runver --list <program>
       runver --switch <a> <b> <program>

  <n>       1-based index in cmd's search order, so 1 is what typing
            the bare name would run, 2 the first shadowed one, and so on
  --list    show every match with its index, in search order
  --switch  swap the saved PATH entries of match <a> and match <b> in place,
            needs elevation when either one is in the system PATH

example: runver --list python
         runver 2 python -c "import sys; print(sys.version)"
         sudo runver --switch 1 3 python
```

### Important note
- Around 2001, there used to be a malware called runver.exe. So some niche antivirus might end up flagging it as one simply because it's an exe with the same name. It got flagged on virus total by 4 vendors. 
- Link to the run as shown [virustotal scan](https://www.virustotal.com/gui/file/ee58096778ea56aff04218ebfdaaea9ba5883d72cf5e17de772b32db122a5241)

<img width="350" height="auto" alt="image" src="https://github.com/user-attachments/assets/715e2f27-ad18-4256-aebe-fd21847c666d" />

---

## unblock.bat

**Run it as `unblock`**
- Removes the "This file came from another computer and might be blocked to help protect this computer" (mark of the web) on a downloaded file interactively using powershell being the scene.
- Does a recursive unblock on a path or non recursive unblock depending on your choice.
- To run in the folder you are in simply use `.`

<img width="553" height="auto" alt="image" src="https://github.com/user-attachments/assets/df7b4fee-20bc-4da7-b598-8d0f097ce521" />

Example:

```
> unblock
Paste the folder path: .

1. Unblock all files recursively (includes subfolders)
2. Unblock files in that folder only

Select option (1 or 2): 1
```

---

## vercel-rm.bat
**Requires Vercel CLI installed and logged in to work**
**Run as `vercel-rm website` where website is the project name**

- Deletes multiple entries of vercel deployment to cleanup your dashboard.
- Keep the latest entry from each branch (git deployments).


---

## wingetstore.bat

**Run it as `wingetstore [args]`**
- If for some reason you do not have microsoft app store installed neither the service running but want to install store apps, the native `winget` installer works fine for installing and uninstalling but not for upgrading. 
    - winget will happily update from any other source but not store apps, as it cannot fetch the store version so winget has no way to compare if the store version is newer or not.
- this script runs another powershell script beside it, which fetches this data directly from web, and then uses winget as a backend to force upgrade the app.

### Syntax

- `wingetstore list` shows all 68 Store apps with installed version, catalog version and status.
- `wingetstore upgrade` shows only apps with something newer, with the version difference.
- `wingetstore upgrade --all` runs winget install from the msstore source with --force for each of those.
- `wingetstore upgrade <id>` does the same for one app. The id can be a Store product id, a package family name or part of the name. If a name matches more than one app it lists them and stops.
