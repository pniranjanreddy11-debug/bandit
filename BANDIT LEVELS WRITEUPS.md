#-------------*****{Level 0}*****------------------#

In this level, I connected to the Bandit server using the ssh command on port 2220.

I used the username bandit0 and the password bandit0 given on the website.

The login worked and I got the command prompt of the game.

#-----***CODE I USED IN THIS LEVEL***-----#

ssh bandit0@bandit.labs.overthewire.org -p 2220 

#------------END OF LEVEL 0-------------#



#---------------*****{Level 0 - 1}*****-----------------#

After logging in, I used the ls command to see the files in the home directory.

I found a file named readme and opened it with the cat command.

The file showed the password for the next level.

#-------------***CODE I USED IN THIS LEVEL***-------------#

ls            

cat readme 

#------------END OF LEVEL 0 - 1 -------------#



#---------------*****{Level 1 - 2}*****------------------#

In this level, the file name was just a dash (-).

When I tried cat with only the dash, the terminal kept waiting for input.

So I used ./ before the name to tell Linux it was a file in the current folder, and the password appeared.

---------------***CODE I USED IN THIS LEVEL***-----------------

ls

cat ./-

#------------END OF LEVEL 1 - 2 -------------#



#-------------------*****{Level 2 - 3}*****-----------------#\

Here the file name had spaces in it, so a normal cat command did not work. 

I put the file name inside double quotes so that Linux read it as one name.

The file opened and showed the password.

-----------***CODE I USED IN THIS LEVEL***------------

ls

cat "spaces in this filename"

#------------END OF LEVEL 2 - 3 -------------#



#----------------*****{Level 3 - 4}*****--------------#

The password was in a hidden file inside the inhere folder.

I went into the folder with cd and used ls -a to show the hidden files, which start with a dot.

Then I opened the hidden file with cat and got the password.

----------------***CODE I USED IN THIS LEVEL***--------------------

cd inhere

ls -a        

cat .hidden

#------------END OF LEVEL 3 - 4 -------------#



#--------------------*****{Level 4 - 5}*****-----------------#

The inhere folder had many files with names starting with a dash. 

I used the file command to check the type of each file.

Only one file had human-readable text, so I opened it with cat and got the password.

---------------***CODE I USED IN THIS LEVEL***---------------------

cd inhere

file ./*      

cat ./-file07

#------------END OF LEVEL 4 - 5 -------------#



#------------------*****{Level 5 - 6}*****----------------------#

In this level, I had to find one file inside many folders with a given size and some other conditions.

I used the find command with the size 1033 bytes and the not-executable option.

It showed only one file, and I opened it with cat to get the password.

-----------------***CODE I USED IN THIS LEVEL***------------------

cd inhere

find . -type f -size 1033c ! -executable 

cat ./maybehere07/.file2 

#------------END OF LEVEL 5 - 6 -------------#



#-------------------*****{Level 6 - 7}*****------------------#

The password file was somewhere on the whole server.

It had the owner bandit7, the group bandit6 and a size of 33 bytes.

I used find from the root folder with these conditions and added 2>/dev/null to hide the error messages.

I opened the file it showed and got the password.

-------------------***CODE I USED IN THIS LEVEL***------------------------

find / -user bandit7 -group bandit6 -size 33c 2>/dev/null  

cat /var/lib/dpkg/info/bandit7.password

#------------END OF LEVEL 6 - 7 -------------#



#--------------*****{Level 7 - 8}*****---------------#

The password was in the file data.txt next to the word millionth.

The file was very big, so reading it by eye was not possible.

I used the grep command to search for the word, and it printed the line with the password.

--------------***CODE I USED IN THIS LEVEL***----------------

grep millionth data.txt 

#------------END OF LEVEL 7 - 8 -------------#



#-----------------*****{Level 8 - 9}*****------------------#

The password was the only line in data.txt that appeared one time, and all other lines were repeated.

I used the sort command first, because uniq only works on lines that are next to each other.

Then I used uniq -u to show the single line, which was the password.

---------------***CODE I USED IN THIS LEVEL***-------------------

sort data.txt | uniq -u

#------------END OF LEVEL 8 - 9 -------------#




#-------------------*****{Level 9 - 10}*****------------------#

The file data.txt had mostly unreadable data.

I used the strings command to take out only the readable text and used grep to find the lines with several equal signs.

The password was written after those signs.

------------***CODE I USED IN THIS LEVEL***-----------

strings data.txt | grep "=="

#------------END OF LEVEL 9 - 10 -------------#


















