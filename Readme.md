# MySafe — Windows Password Protection Tool

## Overview
MySafe lets you protect files and folders with a password on Windows. When a file or folder is secured, it becomes a `.mysafe` item that only MySafe can open with the correct password.

This README is written for public users who want to understand and use the app from a GitHub repository.

## What MySafe can do

* Protect any file or folder with a password
* Create a `.mysafe` protected file
* Open protected files only with the correct password
* Prevent normal opening by simply changing the file extension

## Included files

* `secure_mysafe.exe` — main app for opening and decrypting protected items
* `install_context_menu.exe` — adds a Windows Explorer right-click menu for protection
* `install_file_association.exe` — makes `.mysafe` files open with MySafe by double-clicking
* `uninstall_all.exe` — removes MySafe integration from Windows
* `README.md` — this usage guide

## Getting started

1. Download or extract the MySafe folder to a location such as:

```text
C:\MySafe
```

2. Run `install_context_menu.exe` as administrator.
3. Run `install_file_association.exe` as administrator.

After running both installers, MySafe is integrated into Explorer and `.mysafe` files can open automatically.

## Protect a file or folder

1. Right-click the file or folder you want to protect.
2. Choose **Protect with MySafe** from the context menu.
3. Enter a password and confirm it.
4. Click **OK**.

The file or folder will be converted to a protected `.mysafe` item.

## Open a protected file

1. Double-click the `.mysafe` file.
2. Enter the correct password.
3. Click **OK**.

If the password is valid, MySafe will restore or open the original content.

## Remove MySafe integration

1. Right-click `uninstall_all.exe`.
2. Choose **Run as administrator**.

This removes the Explorer context menu and `.mysafe` file association.

## Important notes

* Keep `secure_mysafe.exe` in the same folder after installation.
* If you move or delete the EXE files, protected `.mysafe` files may not open.
* Changing `.mysafe` to `.pdf`, `.jpg`, `.docx`, or another extension will not decrypt the file.

## Troubleshooting

* If an EXE file is blocked or deleted by Windows Defender, add the MySafe folder to exclusions.
* If `.mysafe` files do not open, re-run `install_context_menu.exe` and `install_file_association.exe` as administrator.
* Run the installer files as administrator to ensure shell integration is installed correctly.

## Notes for repository owners

This repository is best presented as a public binary distribution that demonstrates app usage. If you want to keep source code private, do not include `.py` files, `.spec` files, or build folders in the public repo.

### Example `.gitignore`

```gitignore
*.py
*.spec
build/
dist/
```


## Use:

* Right click any file/folder → Protect with MySafe
* Double click `.mysafe` → Enter password to open

## Uninstall:

* Run `uninstall_all.exe` as Administrator

---

# Done

MySafe is now ready to use.
