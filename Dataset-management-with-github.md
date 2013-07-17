This page contains a step-by-step instructions on how to manage a interaction dataset in the eol-globi-data project.

There are roughly three ways to add or update datasets to GloBI:

1. Using git client / github
2. Using github web editor
3. Using github issues

Please see the steps below to get more familiar with how to do this.

# Use Git Client
## Step 1 - Get Access 
You have to be granted permission to add / update datasets to this repository.  Simply open an issue to request this.

## Step 2 - Download GitHub Client 
If you are not familiar with github, download [GitHub for windows](http://windows.github.com) or [GitHub for mac](http://mac.github.com)

## Step 3 - Clone eol-globi-data Repository
Search for repository jhpoelen/eol-globi-data and clone it.

## Step 4 - Sync
Ensure to get the latest version of the repository by synching.

## Step 5 - Make Changes in Datasets
You should now have a local version of the eol-gloib-data repository.  The interaction datasets now sit on your local computer, ready to be edited.  Go to directory ```eol-globi-data-tool/src/main/resources/org/eol/globi/data/``` to access the root of the datasets.  The folders are organized by last name of contributor, or project name.  Use your favorite editor to make changes.  

## Step 6 - Commit and Sync 
Now that changes are made and you'd like to upload them to github: commit and sync. 

## Step 7 - Verify
Go to https://github.com/jhpoelen/eol-globi-data/commits/master and verify that the changes you have committed actually made it all the way to github.com

# Using Github Web Editor

## Step 1 - Get Access 
You have to be granted permission to add / update datasets to this repository.  Simply open an issue to request this.

## Step 2 - Login
Login to http://github.com using your credentials

## Step 3 - Navigate to Dataset
Most datasets are available at this location: https://github.com/jhpoelen/eol-globi-data/tree/master/eol-globi-data-tool/src/main/resources/org/eol/globi/data/ . Simply click on the link and find the dataset you'd like to update (e.g. [GoMexSI King Mackerel Dataset](https://github.com/jhpoelen/eol-globi-data/tree/master/eol-globi-data-tool/src/main/resources/org/eol/globi/data/gomexsi_km))

## Step 4 - Select the data file, and open editor.
Click on file you'd like to change.  Now click "edit" to open the web editor.

## Step 5 - Make changes, enter comment and commit
Apply your changes in the web editor.  Once you are done, provide a comment to describe why you made the change.  After this, click on "commit" to save your changes.

# Using GitHub Issues

If you are hesitant to use the methods about, you might want to submit an issue here: http://github.com/jhpoelen/eol-globi-data/issues/new .  Describe the changes you'd like to make and attach data files if possible.

