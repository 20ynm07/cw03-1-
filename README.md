# lab_6925833D: Compare files

This program compares two text files line by line.
The function `compare_files` reads lines from both files using `fgets` and checks for differences with `strcmp`.
Return values:
- Return 1: The files differ. The variable `*line_number` stores the number of the first different line.
- - Return 0: The two files are identical.
