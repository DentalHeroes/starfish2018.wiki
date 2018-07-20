#LINUX COMMANDS

#DIRECTORY NAVIGATION
# To go up one level of the directory tree.  (Change into the parent directory.)
cd ..

# Go to the $HOME directory
cd

# Change to the /etc directory
cd /etc


#FILE AND DIRECTORY COMMANDS
# List all files in a long listing (detailed) format
ls -al

# Display the present working directory
pwd

# Create a directory
mkdir directory

# Remove (delete) file
rm file

# Remove the directory and its contents recursively
rm -r directory

# Force removal of file without prompting for confirmation
rm -f file

# Forcefully remove directory recursively
rm -rf directory

# Copy file1 to file2
cp file1 file2

# Copy source_directory recursively to destination. If destination exists, copy source_directory into destination, otherwise create destination with the contents of source_directory.
cp -r source_directory destination

# Rename or move file1 to file2. If file2 is an existing directory, move file1 into directory file2
mv file1 file2


#NETWORKING
# Display all network interfaces and ip address
ifconfig -a


#PYTHON COMMANDS
#run a python program
python file.python

#kill all background python processes
pkill -9 python


#GENERAL
# to break out of a current running processes
press ctrl - C on keyboard


#GIT COMMANDS

#add all changes to repository
git add --all

# commit changes 
git commit -m "enter description of changes here"

# push changes to git server, replace branch with branch name
git push origin branch

# changes branches, replace branch with Branch name
git checkout branch

# pull down latest changes from current branch
git pull

# pull down latest changes from specified branch, replace branch with Branch name
git pull origin branch



#EXAMPLES

# change to repository folder
$  cd src/starfish2018/

# pull latest changes
$ git pull origin working

# run hardware test
$ $ python tests/testHardware.py

