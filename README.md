# Hotel Management System (Java Swing)

A desktop app for hotel operations: authentication, room management, check‑in/out, and payments (Bkash, Nagad).

Author: Vinayak — GitHub: https://github.com/vinayak746

## Quick Start (Windows)

1) Install JDK 23 (Temurin)
- Download MSI: https://adoptium.net/temurin/releases/?version=23
- During install: check “Set JAVA_HOME” and “Add to PATH”.

2) Verify Java 23
```cmd
java -version
javac -version
```
Should show 23.x.

3) Compile and run (from project root)
```powershell
# Clean
Remove-Item -Recurse -Force .\out -ErrorAction SilentlyContinue
Get-ChildItem -Recurse -Include *.class | Remove-Item -Force

# Build
javac -d out Main.java myClasses\*.java myinterface\*.java

# Run (if Main is in default package)
java -cp out Main
# OR if Main has 'package myClasses;'
java -cp out myClasses.Main
```

## Features

- Sign up, Login, Forgot password
- Dashboard and user profile
- Room add/edit/view, visual overview
- Check‑In / Check‑Out (standard and U* variants)
- Payments: Bkash, Nagad

## Project Structure

```
HotelManagementSystem/
├─ Main.java
├─ myClasses/                 # Application windows and logic
│  ├─ Login.java, Signup.java, DashBoard.java, ...
│  ├─ CheckIn.java, UCheckIn.java, CheckOut.java, UCheckOut.java
│  ├─ Payment.java, BkashPayment.java, NagadPayment.java
│  └─ ManageRoom.java, ShowRoom.java, Profile.java, Edit.java, ...
├─ myinterface/               # Interfaces (must be lowercase)
│  ├─ ConfirmPayment.java
│  ├─ ClearCheckOut.java
│  ├─ CheckOutRoomSearch.java
│  ├─ CustomerDataEntry.java
│  └─ WriteCheckInInfo.java
└─ out/                       # Compiled classes (generated)
```

## Package and Naming Rules (Important)

- Classes live in package `myClasses` (capital C).
- Interfaces live in package `myinterface` (all lowercase).
- Folder names must match package names exactly in code.
- Ensure each interface file begins with:
```java
package myinterface;
```

Main class options:
- Default package (simpler):
```java
import myClasses.Login;

public class Main {
  public static void main(String[] args) {
    new Login();
  }
}
```
- Or put Main into myClasses:
```java
package myClasses;

public class Main {
  public static void main(String[] args) {
    new Login();
  }
}
```

## Installing and Selecting JDK 23

Option A: Using Temurin MSI (recommended)
- Download MSI: https://adoptium.net/temurin/releases/?version=23
- Check “Set JAVA_HOME” and “Add to PATH”.
- Restart terminals and VS Code.

Option B: Set JAVA_HOME manually (PowerShell as Administrator)
```powershell
# Set to your actual JDK 23 install path
$Jdk23 = "C:\Program Files\Eclipse Adoptium\jdk-23.0.1+11"
[Environment]::SetEnvironmentVariable("JAVA_HOME", $Jdk23, "Machine")

$sysPath = [Environment]::GetEnvironmentVariable("Path","Machine")
if ($sysPath -notlike "*%JAVA_HOME%\bin*") {
  [Environment]::SetEnvironmentVariable("Path", "$sysPath;%JAVA_HOME%\bin", "Machine")
}
```
Verify:
```cmd
echo %JAVA_HOME%
where java
where javac
java -version
javac -version
```

Temporarily switch only this terminal to JDK 23:
```powershell
$env:JAVA_HOME = "C:\Program Files\Eclipse Adoptium\jdk-23.0.1+11"
$env:Path = "$env:JAVA_HOME\bin;" + ($env:Path -split ';' | Where-Object {$_ -notmatch '\\Java\\jdk-|Eclipse Adoptium\\jdk-'} -join ';')
java -version
javac -version
```

## Build and Run

- Clean build:
```powershell
Remove-Item -Recurse -Force .\out -ErrorAction SilentlyContinue
Get-ChildItem -Recurse -Include *.class | Remove-Item -Force
javac -d out Main.java myClasses\*.java myinterface\*.java
```

- Run:
```powershell
# If Main has no package
java -cp out Main
# If Main has 'package myClasses;'
java -cp out myClasses.Main
```

- Enable debug symbols:
```powershell
javac -g -d out Main.java myClasses\*.java myinterface\*.java
```

## VS Code Setup

- Install “Extension Pack for Java”.
- Select JDK 23:
  - Ctrl+Shift+P → “Java: Configure Java Runtime” → set JDK 23 as default and project JDK.
- Optionally add workspace settings:
```json
{
  "java.configuration.runtimes": [
    { "name": "JavaSE-23", "path": "C:\\Program Files\\Eclipse Adoptium\\jdk-23.0.1+11" }
  ],
  "java.jdt.ls.java.home": "C:\\Program Files\\Eclipse Adoptium\\jdk-23.0.1+11"
}
```
- Run: Open Main.java and click Run, or use the run configuration.

## Troubleshooting

- package myinterface does not exist
  - Ensure the first line of every file in myinterface is `package myinterface;`
  - Compile including `myinterface\*.java`.

- class file has wrong version 67.0, should be 61.0
  - Your .class files were compiled with a different JDK. Clean all .class files and recompile with your active JDK:
    ```powershell
    Get-ChildItem -Recurse -Include *.class | Remove-Item -Force
    javac -d out Main.java myClasses\*.java myinterface\*.java
    ```

- @Override does not override or cannot find symbol (ConfirmPayment, ClearCheckOut, etc.)
  - The implementation method signatures must match the interface exactly (name, parameters, return type).
  - Open the interface, copy its method signature verbatim to the implementing class.
  - If you called `ClearCheckOut.ClearCheckoutField(...)`, ensure it’s actually a static method on a type named ClearCheckOut; otherwise call it on an instance.

- myClasses vs myclasses (case)
  - Java package names are case-sensitive; Windows file system is not. Keep code and folders consistent.
  - If you must rename only case, do a two-step rename:
    ```powershell
    Rename-Item .\myInterface myinterface_temp
    Rename-Item .\myinterface_temp myinterface
    ```

- java -version shows 17 after switching to 23
  - You’re in an old terminal or PATH has another JDK earlier. Reopen terminal and ensure `%JAVA_HOME%\bin` appears before other Java entries in PATH.

- OneDrive paths and execution issues
  - If file locking occurs, close apps syncing the folder or move the project to a non-OneDrive path like `C:\dev\HotelManagementSystem`.

## Useful Commands (Cheat Sheet)

```powershell
# Show Java versions and locations
echo %JAVA_HOME%
where java
where javac
java -version
javac -version

# Clean build artifacts
Remove-Item -Recurse -Force .\out -ErrorAction SilentlyContinue
Get-ChildItem -Recurse -Include *.class | Remove-Item -Force

# Compile with warnings and debug info
javac -Xlint:all -g -d out Main.java myClasses\*.java myinterface\*.java

# Run with classpath
java -cp out Main
```

## Known Conventions and Tips

- Keep UI logic on the Event Dispatch Thread (SwingUtilities.invokeLater) if you refactor startup.
- Centralize DB/file paths and avoid hardcoding absolute paths if you add persistence later.
- Prefer lowercase package names for new packages (Java convention); legacy `myClasses` remains as is for compatibility.

