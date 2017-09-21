Code was committed almost daily, with a strong focus on satisfying each requirement while also maintaining documentation

Timeline
     
     Days 1-4:   Planning, thinking, discussing how the code should look
     
     Days 5-9:   Getting a sort of skeleton code going
    
     Day 10:     Received answers on many requirements
     
     Days 11-14: Finished code


Original Notes:

Each File has two variables attached to it once a search/sort is executed

     ifAppears (bool):  if the desired keyword or character appears, this is marked true
     numAppearances (int): if ifAppears==true, store the number of times it appears in file

If user has a folder of text files and wants to sort by files containing special characters, execution is as follows:

1. User is prompted for folder location

2. Folder is found, opened, and contents are stored as string values

3. Using RegEx, computer searches each file for #@!^ and .com/.edu/etc...

4. Presents the keys (titles) of all files where ifAppears is true