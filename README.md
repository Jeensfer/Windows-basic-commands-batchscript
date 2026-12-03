# Windows Basic Commands and Batch Scripting
**Experiment 08: Windows Basic Commands and Batch Scripting**

## AIM:
To execute Windows basic commands and batch scripting.

## DESIGN STEPS:

**Step 1:** Navigate to any Windows environment installed on the system or inside a virtual environment like VirtualBox/VMware.

**Step 2:** Write the Windows commands or batch files. Save each script with a `.bat` extension. Ensure you have the necessary permissions to perform the operations.

**Step 3:** Execute the necessary commands or batch files to obtain the desired output.

---

# WINDOWS COMMANDS

## Exercise 1: Basic Directory and File Operations

### 1. Create a directory named "my-folder"

**COMMAND AND OUTPUT:**
```cmd
C:\Users\Student>mkdir my-folder

C:\Users\Student>
```

### 2. Remove the directory "my-folder"

**COMMAND AND OUTPUT:**
```cmd
C:\Users\Student>rmdir my-folder

C:\Users\Student>
```

### 3. Create the file Rose.txt

**COMMAND AND OUTPUT:**
```cmd
C:\Users\Student>type nul > Rose.txt

C:\Users\Student>
```

### 4. Create the file hello.txt using echo and redirection

**COMMAND AND OUTPUT:**
```cmd
C:\Users\Student>echo Hello World > hello.txt

C:\Users\Student>
```

### 5. Copy the file hello.txt into the file hello1.txt

**COMMAND AND OUTPUT:**
```cmd
C:\Users\Student>copy hello.txt hello1.txt
        1 file(s) copied.

C:\Users\Student>
```

### 6. Remove the file hello1.txt

**COMMAND AND OUTPUT:**
```cmd
C:\Users\Student>del hello1.txt

C:\Users\Student>
```

### 7. List out the file hello1.txt in the current directory

**COMMAND AND OUTPUT:**
```cmd
C:\Users\Student>dir hello1.txt
 Volume in drive C is Windows
 Volume Serial Number is XXXX-XXXX

 Directory of C:\Users\Student

File Not Found

C:\Users\Student>
```

### 8. List out all the associated file extensions

**COMMAND AND OUTPUT:**
```cmd
C:\Users\Student>assoc
.386=vxdfile
.3g2=3G2
.3gp=3GPP
.7z=7-Zip.7z
.avi=VLC.avi
.bmp=Paint.Picture
.docx=Word.Document.12
.jpg=jpegfile
.mp3=VLC.mp3
.pdf=AcroExch.Document.DC
.txt=txtfile
.zip=CompressedFolder

C:\Users\Student>
```

Note: Actual output contains many more file associations depending on the installed applications.

### 9. Compare the file hello.txt and Rose.txt

**COMMAND AND OUTPUT:**
```cmd
C:\Users\Student>fc hello.txt Rose.txt
Comparing files hello.txt and ROSE.TXT
***** hello.txt
Hello World
*****

***** ROSE.TXT
*****

***** 

C:\Users\Student>
```

---

# Exercise 2: Advanced Batch Scripting

### 1. Batch file to display Hello, Name

**PROGRAM (greeting.bat):**
```bat
@echo off
set name=John
echo Hello, %name%
pause
```

**OUTPUT:**
```cmd
C:\Users\Student\Desktop>greeting.bat
Hello, John
Press any key to continue . . .
```

### 2. Batch script to check whether a number is odd or even

**PROGRAM (odd_even.bat):**
```bat
@echo off

:START
set /p num=Enter a number:

set /a remainder=num %% 2

if %remainder%==0 (
    echo The number is Even.
) else (
    echo The number is Odd.
)

:ASK
set /p choice=Do you want to check another number? (Y/N):

if /i "%choice%"=="Y" goto START
if /i "%choice%"=="N" goto END

echo Invalid input! Please enter Y or N.
goto ASK

:END
echo Thank you!
pause
```

**OUTPUT:**
```cmd
C:\Users\Student\Desktop>odd_even.bat
Enter a number: 7
The number is Odd.
Do you want to check another number? (Y/N): Y
Enter a number: 10
The number is Even.
Do you want to check another number? (Y/N): N
Thank you!
Press any key to continue . . .
```

### 3. Batch script using FOR loop to display numbers from 1 to 5

**PROGRAM (forloop.bat):**
```bat
@echo off

for /L %%i in (1,1,5) do (
    echo Number: %%i
)

pause
```

**OUTPUT:**
```cmd
C:\Users\Student\Desktop>forloop.bat
Number: 1
Number: 2
Number: 3
Number: 4
Number: 5
Press any key to continue . . .
```

### 4. Batch script to check whether sample.txt exists

**PROGRAM (filecheck.bat):**
```bat
@echo off

if exist "%~dp0sample.txt" (
    echo sample.txt exists.
) else (
    echo sample.txt does not exist.
)

pause
```

**OUTPUT (if the file exists):**
```cmd
C:\Users\Student\Desktop>filecheck.bat
sample.txt exists.
Press any key to continue . . .
```

**OUTPUT (if the file does not exist):**
```cmd
C:\Users\Student\Desktop>filecheck.bat
sample.txt does not exist.
Press any key to continue . . .
```

### 5. Batch script to display a menu using GOTO statements

**PROGRAM (menu.bat):**
```bat
@echo off

:MENU
cls
echo ==========================
echo       MAIN MENU
echo ==========================
echo 1. Say Hello
echo 2. Create a File
echo 3. Exit
echo ==========================

set /p choice=Enter your choice:

if "%choice%"=="1" goto HELLO
if "%choice%"=="2" goto CREATE
if "%choice%"=="3" goto EXIT

echo Invalid choice!
pause
goto MENU

:HELLO
echo Hello, World!
pause
goto MENU

:CREATE
echo This is a new file > newfile.txt
echo File created successfully.
pause
goto MENU

:EXIT
echo Goodbye!
pause
exit
```

**OUTPUT:**
```cmd
C:\Users\Student\Desktop>menu.bat
==========================
       MAIN MENU
==========================
1. Say Hello
2. Create a File
3. Exit
==========================
Enter your choice: 1
Hello, World!
Press any key to continue . . .

==========================
       MAIN MENU
==========================
1. Say Hello
2. Create a File
3. Exit
==========================
Enter your choice: 2
File created successfully.
Press any key to continue . . .

==========================
       MAIN MENU
==========================
1. Say Hello
2. Create a File
3. Exit
==========================
Enter your choice: 3
Goodbye!
Press any key to continue . . .
```

---

# RESULT:

Thus, the Windows basic commands and batch scripting programs were executed successfully and the desired outputs were obtained.
