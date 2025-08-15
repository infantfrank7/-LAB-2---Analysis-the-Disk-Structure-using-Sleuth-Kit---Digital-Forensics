## Analysis-of-the-Disk-Structure-using-Sleuth-Kit

## Register Number : 24001856
## Name : Infant Jesus S
## Date : 15 - 08 -2025

## AIM:

To analyze the disk structure of a given disk image using Sleuth Kit tools in Kali Linux.

## REQUIREMENTS :

## Operating System - Windows 10/11 or Kali Linux

## Tools:

  The Sleuth Kit for Windows

  Optional GUI:  Autopsy Forensic Browser

   Test Data:  Disk image file (disk.dd, disk.img, .E01)

ARCHITECTURE DIAGRAM :

<img width="327" height="552" alt="Screenshot 2025-08-15 at 4 49 31 PM" src="https://github.com/user-attachments/assets/a0bf1d1a-9369-41a8-a05d-3f594e9dd157" />

## DESIGN STEPS:

## Step 1:

Obtain or create a disk image file (e.g., disk.dd) to analyze.
Open the terminal in Kali Linux.

## Step 2:

Use Sleuth Kit tools like:

mmls → Examine the partition layout.
fsstat → View file system details.
fls → Get file listing.
icat → Recover files using inode numbers.

## Step 3:

Interpret the output to understand:

Partition table layout
File system metadata (block size, creation time, etc.)
Deleted and allocated files
Inode-based file recovery
PROGRAM:

Sleuth Kit Disk Analysis Commands

## Partition Analysis
~~~
mmls disk.dd
~~~

## File System Metadata
~~~
fsstat -o 2048 disk.dd
~~~
## File Listing
~~~
fls -o 2048 disk.dd
~~~
## File Recovery
~~~
icat -o 2048 disk.dd 4 > recovered_file.txt
~~~
Recovers the file associated with inode 4.

## SAMPLE WORKFLOW (Windows)
~~~
# Step 1: View partitions
mmls.exe C:\forensics\disk.dd

# Step 2: View file system details
fsstat.exe -o 2048 C:\forensics\disk.dd

# Step 3: List files
fls.exe -r -o 2048 C:\forensics\disk.dd

# Step 4: Recover a file
icat.exe -o 2048 C:\forensics\disk.dd 6 > C:\forensics\image.jpg
~~~

## OUTPUT:

<img width="1920" height="937" alt="image" src="https://github.com/user-attachments/assets/482370aa-706e-41ca-97aa-913e5aaf224c" />

<img width="1920" height="937" alt="image" src="https://github.com/user-attachments/assets/514bc31d-7261-4d81-922a-c47ffd75c88c" />

## RESULT:

The analysis was performed successfully using Sleuth Kit, and the disk structure was understood in detail.
