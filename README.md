# Extracting and Inspecting a Python EXE in WSL

This guide documents the workflow used to inspect a Windows executable believed to have been created with Python and PyInstaller.

In every command below, replace `program_name` with the actual filename without or with its extension as shown. The placeholder keeps the procedure reusable for other executables.

> Important: An extracted executable is not automatically safe. Do not run the `.exe`, use Wine, or double-click it on the Windows host. WSL is integrated with Windows and is not a strong malware-isolation boundary.

## What this process can recover

PyInstaller usually bundles Python bytecode (`.pyc`) rather than the original `.py` files. Extraction can reveal:

- bundled modules and package names;
- Python classes, functions, and strings;
- Python bytecode that can be disassembled;
- readable Python-like source when a compatible decompiler is available.

Comments, formatting, and sometimes meaningful variable names are normally lost. Exact original source code cannot be guaranteed.

## What a `.pyc` file is

A `.pyc` file is Python bytecode: the compiled form of a Python module that the interpreter can load. It is not the original `.py` source file.

A typical `.pyc` contains:

- a magic number identifying the Python bytecode format;
- header metadata and flags;
- a serialized Python code object;
- bytecode instructions;
- constants such as strings and numbers;
- names of imported modules, functions, classes, and variables.

Useful code-object fields include:

```text
co_names       names referenced by the code
co_consts      constants and nested code objects
co_varnames    local variable names
co_filename    filename recorded in the bytecode
co_code        bytecode instructions
```

### Why the Python version matters

Python bytecode is version-specific. Python 3.14 uses a different format from Python 3.11 or 3.12, so a decompiler must support the exact version that created the `.pyc` file. The extracted application contained `python314.dll`, and `decompyle3` reported that Python 3.14 was unsupported. That means extraction succeeded, but that decompiler could not reconstruct normal Python source.

Classes, functions, imports, strings, and much of the control flow may still be recoverable. Comments, formatting, and the exact original source structure generally are not.

### Inspecting a `.pyc` without running the application

Disassemble the bytecode:

```bash
python3 -c 'import marshal,dis; f=open("./program_name.pyc","rb"); f.read(16); dis.dis(marshal.load(f))' | less
```

The command skips the `.pyc` header, loads the serialized code object, and prints instructions. It does not execute the application code.

Print names and constants from the top-level code object:

```bash
python3 -c 'import marshal; f=open("./program_name.pyc","rb"); f.read(16); c=marshal.load(f); print("NAMES:", c.co_names); print("CONSTANTS:", c.co_consts)'
```

Search readable strings without loading the bytecode:

```bash
strings ./program_name.pyc | less
```

## Prerequisites

Run these commands in WSL:

```bash
python3 --version
```

The executable being inspected may contain Python 3.14 bytecode. Check the bundled DLL names and the decompiler output rather than assuming the version. If `decompyle3` reports that the version is unsupported, the bytecode can still be inspected, but that tool cannot convert it into normal Python source.

## 1. Locate the executable

The purpose of this step is to confirm the exact path and spelling before using the file. Linux shells treat spaces, parentheses, and other characters specially, so quoting the filename prevents the shell from splitting it into multiple arguments.

Windows drives are mounted in WSL under `/mnt`:

```bash
cd /mnt/c/Users/abele/Downloads
find . -type f -iname "*.exe"
```

For a file named `program_name.exe`, quote the filename when it contains spaces or shell-special characters:

```bash
ls -lh "program_name.exe"
```

## 2. Copy the file into WSL

The purpose of this step is to create a separate working copy. It preserves the original file and keeps analysis artifacts—such as extracted archives and decompiled output—away from the Downloads folder. `YOUR_WINDOWS_USERNAME` must be replaced with the Windows account folder name.

Copy it to a Linux-side working directory. This avoids modifying the original Downloads copy:

```bash
mkdir -p ~/exe-analysis
cp "/mnt/c/Users/YOUR_WINDOWS_USERNAME/Downloads/program_name.exe" ~/exe-analysis/
cd ~/exe-analysis
```

Confirm the file exists:

```bash
ls -lh
```

## 3. Download the PyInstaller extractor

PyInstaller stores the application and its dependencies inside an executable archive. `pyinstxtractor.py` reads that archive and writes its contents to disk. It does not need to launch the target application, which makes it suitable for static inspection.

Download `pyinstxtractor.py` from its official project repository, or place an already downloaded copy in the working directory:

```bash
curl -L -o pyinstxtractor.py \
  https://raw.githubusercontent.com/extremecoders-re/pyinstxtractor/master/pyinstxtractor.py
```

## 4. Extract the executable

This step separates the bundled files from the executable container. The resulting directory may contain the Python runtime, third-party packages, native extensions, the compressed `PYZ` archive, and compiled `.pyc` modules. The extraction directory name is based on the executable filename.

Do not execute the `.exe`; this command only reads its archive structure:

```bash
python3 pyinstxtractor.py "program_name.exe"
```

A successful PyInstaller extraction normally creates a directory similar to:

```text
program_name.exe_extracted/
```

Inspect the extracted files:

```bash
cd "program_name.exe_extracted"
find . -maxdepth 2 -type f | sort
```

Common contents include `PYZ.pyz`, `PYZ.pyz_extracted/`, Python DLLs, `.pyd` files, and `.pyc` files.

## 5. Find likely application bytecode

PyInstaller bundles many dependency files, so an extracted directory can contain hundreds of `.pyc` files. Searching for names such as `main`, `run`, or `__main__` reduces the number of files to inspect. This is only a heuristic: the actual entry point may have a custom name, while library files can also contain words such as `main`.

Many `.pyc` files are standard-library or third-party dependency files. Search for likely entry points and application names first:

```bash
find . -type f -name "*.pyc" \
  -not -path "./venv/*" | \
  grep -Ei "main|app|run|start|launcher|__main__|program_name"
```

In the investigated file, the likely application bytecode was:

```text
./program_name.pyc
```

Files such as `unittest/main.pyc` and `_pyrepl/main.pyc` are Python library files, not necessarily the application entry point.

## 6. Try decompilation when supported

Decompilation translates bytecode instructions into approximate Python syntax. The virtual environment keeps the decompiler’s packages isolated from the rest of WSL, while the `decompiled` directory keeps generated files separate from the extracted evidence. Decompilation is useful for understanding logic, but its output should not be treated as the exact original source.

Create an output folder and install `decompyle3` in a virtual environment:

```bash
python3 -m venv venv
source venv/bin/activate
pip install decompyle3
mkdir -p decompiled
```

Decompile the likely application bytecode:

```bash
decompyle3 -o decompiled ./program_name.pyc
```

If successful, inspect the generated file:

```bash
find decompiled -type f -print
less decompiled/program_name.py
```

## 7. If the bytecode version is unsupported

Disassembly is the fallback because it only asks the matching Python interpreter to display instructions; it does not require a source-code reconstruction algorithm. Redirecting the output to a text file makes a large result searchable and preserves it for later review.

An error such as this means the extractor worked, but the decompiler cannot decode that Python version:

```text
Unsupported Python version, 3.14, for decompilation
```

The next safest option is disassembly. From the directory containing `program_name.pyc`:

```bash
python3 -c 'import marshal,dis; f=open("./program_name.pyc","rb"); f.read(16); dis.dis(marshal.load(f))' > program_name_disassembly.txt
```

Read the result without executing the program:

```bash
less program_name_disassembly.txt
```

Inside `less`, use `Space` to scroll, `/class_name` or `/function_name` to search, and `q` to exit.

Readable strings can also be reviewed:

```bash
strings ./program_name.pyc | less
```

The disassembly shows instructions rather than normal source code. Reconstructing source from it is manual and may be incomplete.

## Troubleshooting

### `decompyle3` says Python 3.14 is unsupported

This is a tool-compatibility limitation. Look for a decompiler that explicitly supports the bytecode version, or use disassembly as shown above. Do not downgrade or alter the executable to force it to run.

### No `.pyc` files are found

The program may use another packager, such as Nuitka, or the extraction may not have succeeded. Check the extractor output and inspect the top-level extracted files.

### `.pyd` files appear

`.pyd` files are compiled native extensions. They are not ordinary Python source files and generally require native reverse-engineering tools to inspect.

## Safety reminder

Do not run the original executable during this workflow. WSL 2 uses virtualization internally, but it shares significant integration with the Windows host. For behavioral testing, use a disposable full virtual machine or Windows Sandbox with a snapshot and networking disabled.
