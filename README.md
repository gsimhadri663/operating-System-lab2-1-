# Operating Systems Lab: Experiment 02(1)

## Linux File Permissions

**Name:** Gadugu Simhadri  
**Roll No:** 25MVCSER0382  
**Year & Semester:** II-II  
**Section:** B  
**College:** Malla Reddy Technical Campus, Department of CSE

## Aim

To practise Linux commands for file permissions, ownership and umask.

## Commands

| Command | Purpose |
|---|---|
| `touch simhadri1.txt` | Create the file, or update its timestamp |
| `ls -l simhadri1.txt` | Show permissions and owner |
| `chmod u+x simhadri1.txt` | Give the owner execute permission |
| `chmod u-x simhadri1.txt` | Remove the owner's execute permission |
| `chmod g+w simhadri1.txt` | Give the group write permission |
| `chmod o-r simhadri1.txt` | Remove read permission from others |
| `chmod 777 simhadri1.txt` | Read, write and execute for everyone (rwxrwxrwx) |
| `chmod 555 simhadri1.txt` | Read and execute for everyone (r-xr-xr-x) |
| `chmod 644 simhadri1.txt` | Owner read and write, others read only (rw-r--r--) |
| `whoami` | Show the current username |
| `sudo chown $USER simhadri1.txt` | Make the current user the file owner |
| `umask` | Show the default permission mask |
| `umask 022` | Set the mask to 022 |

## Permission Values

| Permission | Value |
|---|---|
| Read (r) | 4 |
| Write (w) | 2 |
| Execute (x) | 1 |

## Result

File permissions, ownership and umask commands were executed and verified successfully.
