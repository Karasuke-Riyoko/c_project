# C Project in Antigravity IDE

This workspace is fully set up to compile, run, and debug C (and C++) programs.

## Available Ways to Run C Programs

### 1. One-Click Run (Code Runner)
- Open any `.c` file (e.g. `main.c`).
- Click the **Play button (▶)** in the top-right corner of the editor, or press **`Ctrl + Alt + N`**.
- It compiles with `gcc` and executes directly inside the integrated terminal (supporting interactive input like `scanf`).
- To stop a running program, press **`Ctrl + Alt + M`**.

### 2. Standard VS Code Build & Run Tasks
- Press **`Ctrl + Shift + B`** to build the active C file.
- Press **`Ctrl + Shift + P`** -> select **Tasks: Run Task** -> **C/C++: gcc build & run active file**.

### 3. Debugging with GDB
- Open your `.c` file and set breakpoints (click left of line numbers).
- Press **`F5`** (or go to **Run and Debug** in the sidebar).
- The debugger will compile with debug symbols (`-g`) and launch via GDB.

### 4. Direct Terminal
You can also open the terminal (`Ctrl + ~`) and run:
```powershell
gcc main.c -o main.exe
.\main.exe
```
