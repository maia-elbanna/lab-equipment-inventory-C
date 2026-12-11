# LabVault: Lab Equipment Inventory Management System

A console program in C for tracking lab equipment: check-in and check-out, requests, inventory status and reports. Data is stored in plain text files. Group assignment for CT108-3-1-ICP Introduction to C Programming.

## Roles

Admin, Lab Technician, Student and Department Head, each with its own login and menu.

## Build and run

Requires a C compiler such as GCC.

```bash
gcc main.c -o leims
./leims
```

On Windows, run `leims.exe`. Run it from the project folder, because it reads and writes the text files there.

## Demo logins

All names and passwords in this repository are sample data.

| Role | Username | Password |
|---|---|---|
| Admin | `admin1` | `$AdM1n#Secure!2023` |
| Lab Technician | `tech1` | `T3chN!c1@nL@b001` |
| Student | `student1` | `StuD3nt@Basic#001` |
| Department Head | `depthead1` | `D3ptH3@d!Ultra1` |

## Known issues

- Typing text where a menu expects a number makes the menu repeat endlessly. Press Ctrl+C to stop.
- Passwords are stored as plain text, so this is for learning only.

## Team

- Abdelrahman Aly Elsayed Abdelfattah Abdelwareth Nassar
- Abdelrahman Ibrahim Mohamed Khairat Ibrahim Saleh
- Maia Mohamed Ahmed Taha Elbanna
- Osama Saber Khalaf Abdelrahman
