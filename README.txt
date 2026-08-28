CSE 321: Operating Systems

============================================================
1. GROUP INFORMATION
============================================================
Group: 9
section: 8

1. Saima Rashid Labonno      - 22201029
2. Somanur Binte Sohid Smita - 23101540 
3. Maliha Tabassum Bint Asad - 22141003


============================================================
2. PROJECT DESCRIPTION
============================================================

This project implements a small educational file system named
SimpleFS using the C programming language.

SimpleFS uses a 256 KiB binary file as a simulated disk. The
file system contains a superblock, inode bitmap, data bitmap,
inode table, root directory, and data blocks.

The project contains two main programs:

1. simplefs_builder.c
   Creates and initializes an empty SimpleFS image. It initializes
   the superblock, allocation bitmaps, root inode, and the "." and
   ".." root-directory entries.

2. simplefs_adder.c
   Adds a regular file from the current working directory to an
   existing SimpleFS image. It performs first-fit inode and
   data-block allocation, copies the file contents into the image,
   creates a new inode and directory entry, and updates the
   required metadata.


============================================================
3. COMPILATION
============================================================

Compile simplefs_builder:

gcc -Wall -Wextra -std=c11 simplefs_builder.c -o simplefs_builder

Compile simplefs_adder:

gcc -Wall -Wextra -std=c11 simplefs_adder.c -o simplefs_adder


============================================================
4. EXECUTION EXAMPLES
============================================================

Create a new SimpleFS image:

./simplefs_builder --image disk.img

Example successful output:

SimpleFS image created successfully: disk.img


Add a file to the image:

./simplefs_adder --input disk.img --file test1.txt

Example successful output:

test1.txt added successfully to disk.img


Add additional files:

./simplefs_adder --input disk.img --file test2.txt
./simplefs_adder --input disk.img --file test3.txt

Example commands used to inspect the image:

ls -l disk.img

xxd -l 128 disk.img

xxd -s 4096 -l 16 disk.img

xxd -s 8192 -l 16 disk.img

xxd -s 16384 -l 128 disk.img



============================================================
5. IMPLEMENTATION SUMMARY
============================================================

The SimpleFS image consists of 64 blocks, where each block is
4096 bytes. The total image size is therefore 262144 bytes.

The layout is:

Block 0      - Superblock
Block 1      - Inode bitmap
Block 2      - Data bitmap
Block 3      - Inode table
Blocks 4-63  - Data region

The root directory uses inode 1 and data block 4.

The builder program first creates a zero-filled image and then
initializes the superblock, inode bitmap, data bitmap, root inode,
and the "." and ".." directory entries.

The adder program validates the image and source file, determines
the required number of blocks, finds the first available inode and
data blocks using first-fit allocation, copies the source data into
the allocated blocks, creates the corresponding inode, updates the
inode and data bitmaps, creates a root-directory entry, and updates
the size of the root directory.

Each regular-file inode can contain at most three direct data-block
pointers. Therefore, the maximum supported regular-file size is
12288 bytes.



============================================================
6. GROUP MEMBER CONTRIBUTIONS
============================================================
Member 1 - Saima Rashid Labonno - 22201029

Root-directory verification, documentation, and release validation.

Responsibilities:
- Reviewed and verified initialization of the "." and ".."
  root-directory entries.
- Verified creation and initial structure of the file-system image.
- Inspected root-directory contents using xxd.
- Verified compilation and execution commands.
- Assisted with README documentation and final project review.
- Verified that required source files were included in the final
  submission package and that executables were excluded.
- Performed final execution and output checks before submission.

---------------------------------------------------------------------

Member 2 - Somanur Binte Sohid Smita - 23101540

Directory validation and testing.

Responsibilities:
- Reviewed and verified root-directory filename lookup logic.
- Reviewed and verified free directory-entry selection.
- Verified duplicate-file detection.
- Tested multiple-file insertion.
- Tested missing source-file and missing-image handling.
- Tested oversized-file rejection and other edge cases.
- Verified inode and data bitmap changes during testing.
- Reviewed first-fit allocation behavior.

---------------------------------------------------------------------

Member 3 - Maliha Tabassum Bint Asad - 22141003

Primary implementation and integration.

Responsibilities:
- Implemented the main SimpleFS file-system logic.
- Implemented superblock initialization.
- Implemented inode and data bitmap initialization.
- Implemented root inode initialization.
- Implemented first-fit inode and data-block allocation logic.
- Implemented calculation and allocation of required file blocks.
- Implemented copying of source-file contents into allocated
  SimpleFS data blocks.
- Implemented regular-file inode initialization and direct-block
  pointer assignment.
- Implemented inode and data bitmap updates.
- Implemented creation of regular-file directory entries.
- Implemented root-directory metadata updates.
- Integrated the builder and adder programs.
- Performed overall debugging and final implementation review.




============================================================
7. TESTING AND VALIDATION
============================================================

The implementation was tested using both the provided test files
and additional generated files.

The following conditions were checked:

- Correct 262144-byte image creation.
- Correct superblock initialization.
- Initial inode bitmap value.
- Initial data bitmap value.
- Correct "." and ".." root-directory entries.
- Addition of a one-block file.
- Addition of a two-block file.
- Addition of a three-block file.
- Multiple-file insertion.
- First-fit inode allocation.
- First-fit data-block allocation.
- Duplicate-file rejection.
- Missing-source-file handling.
- Missing-image handling.
- Maximum-size file handling.
- Oversized-file rejection.
- Verification of actual file contents inside allocated blocks.



============================================================
8. KNOWN LIMITATIONS
============================================================

The implementation follows the limitations defined by the SimpleFS
project specification.

SimpleFS supports only the root directory and does not implement:

- Subdirectories
- Indirect block pointers
- File deletion
- File renaming
- Hard links or symbolic links
- Permissions
- Journaling
- Checksums
- File-system mounting
- Caching
- Multi-level directory traversal

Regular files are limited to three direct blocks, giving a maximum
file size of 12288 bytes.

File names are limited to 58 characters.

Source files are expected to be in the current working directory.



============================================================
9. SUBMISSION FILES
============================================================

The final ZIP file contains:

simplefs.h
simplefs_builder.c
simplefs_adder.c
README.txt

Compiled executable files are not included.

=============================================================================================================


SimpleFS Lab Term Project - Student Starter Files

FILES
1. simplefs.h          - fixed constants and structures; do not modify unless instructed.
2. simplefs_builder.c  - complete TODO 1 through TODO 6.
3. simplefs_adder.c    - complete TODO 1 through TODO 11.
4. test1.txt, test2.txt, test3.txt - simple sample input files.

COMPILE
gcc -Wall -Wextra -std=c11 simplefs_builder.c -o simplefs_builder
gcc -Wall -Wextra -std=c11 simplefs_adder.c -o simplefs_adder

RUN
./simplefs_builder --image disk.img
./simplefs_adder --input disk.img --file test1.txt

IMPORTANT
- Follow the official project specification for the exact layout and expected behavior.
- Source files must be in the current working directory.
- Maximum regular-file size is 12288 bytes.
- Implement only the clearly marked TODO sections.
