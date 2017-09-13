Each File has two variables attatched to it once a search/sort is executed

     ifAppears (bool):  if the desired keyword or character appears, this is marked true
     numAppearances (int): if ifAppears==true, then store the number of times it appears in the file

If user has a folder of text files and wants to sort by files containing special characters, execution is as follows:

1. User is prompted for folder location

2. Folder is found, opened, and contents are stored as string values

3. Using RegEx, computer searches each file for #@!^ and .com/.edu/etc...

4. Presents the keys (titles) of all files where ifAppears is true