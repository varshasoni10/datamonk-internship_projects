# 01_linux: Reflect on This

## 1. Getting Help
man opens the full manual, --help gives a short summary, and help is for shell built-ins like cd.

## 2. Searching Files
ls | grep only checks the current folder. find searches all subfolders and can filter by type, size and date.

## 3. Piping to grep
history | grep tar shows only the commands I ran that contain tar.

## 4. Archiving
I would send a .tar.gz to a Linux user because it keeps permissions and compresses well. An unknown archive may contain malicious files, so I list it first with tar -tzf and extract it in an empty folder.

## Project: Log Analysis
![auth_service output](screenshots/auth_service.png)
![archive check](screenshots/archive_check.png)
