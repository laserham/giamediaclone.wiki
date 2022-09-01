**test topic**

### Step 1. Create Local Git Files ###

1. Create your Git Directory - Initialize the repository. The goal here is to create the directory that you will be pushing into Github. This is different from your working directory that will contain all of your changes in real time. When you push your changes, it will alter this directory to match your working director and then you will commit these changes to Github (where one may pull the changes from). 

``cd /the giamedia directory/``

``git init``
>this initializes the empty repository where all of your Git information will be stored
>for more information, run the command ``git help init``

2.  Get your files into the repository.

type ``git status`` to see all of the files that are not yet added to the repository - those listed in red.

``git add.`` will add all of those files to the repository. you can type ``git status`` again and the prior files should be green. 

3. Commit the repository to git.
finally, commit this with ``git commit -m initial commit``

>troubleshoot any error messages.


### Step 2. Create a remote, empty folder/repository on Github. ### 

    Login to your Github account.

    At the top right of any Github page, you should see a '+' icon. Click that, then select 'New Repository'.

    Give your repository a name--ideally the same name as your local project. You need the connection to be clear when you are revisiting this in the future.

    Click 'Create Repository'. The next screen you see will be important, so don't close it.

### Step 3. Connect Local Files to Github ###
The screen you should be seeing now on Github is titled 'Quick setup — if you’ve done this kind of thing before'.

    Copy the link in the input right beneath the title, it should look something like this: https://github.com/yourname/yourproject.git
    This is the web address that your local folder will use to push its contents to the remote folder on Github.

    Go back to your project in the terminal/command line.

    In your terminal/command line, type git remote add origin [copied web address] Example: git remote add origin https://github.com/yourname/yourproject.git

    Push your branch to Github: git push -u origin main

    Go back to the folder/repository screen on Github that you just left, and refresh it. The title 'Quick setup — if you’ve done this kind of thing before' should disappear, and you should see your files there.

### Creating Login Tokens ###
Login tokens act as a temporary password - you simply create one, give it the appropriate permissions, and then save it in a word document. The token lasts a set amount of time and can be copied and pasted into the command shell when you are asked to provide a password. 

To create one, go to your profile icon, right click, and select settings. 

From there, go to the bottom of the list of options on the left hand side and find <>Developer Settings. From there, follow the instructions to Generate a new PAT. Ensure that you save the token in a word document (if you forget, you can simply generate a new one next time).