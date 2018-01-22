To edit a Wiki page, you will first need to log into your GitHub account. If you do not have an account, you can sign up for one at https://github.com.

# Four Steps to Editing a Wiki Page
1. Click on the white "Edit" button at the top of the page and select "MediaWiki" from the pull-down menu for the "Edit mode:"
1. Make changes in the text box and leave a short message in the "Edit Message" field at the bottom of the page. 
1. Click on the "Preview" tab above the text box to see how your newly-edited page will look before committing the changes. 
1. Click on the green "Save Page" button at the bottom of the page.
Once you learn how, editing a Wiki page takes seconds! We encourage you to get your feet wet with the following easy edits:
* If you see a typo, fix it!
* If an instruction can be more clear, clarify it!
* If information is outdated, you can update it if you have time, but if not, at least leave a note (like "-NEEDS UPDATING-") for your fellow Wiki users!

To familiarize yourself with the MediaWiki markup language, you can do so by looking at the [Formatting MediaWiki Formatting Help Page](http://www.mediawiki.org/wiki/Help). Another way is to learn by example: when you see formatted text on a page, click on the Edit button to see how it's done.

# How To Add A File
There are two main ways that we suggest that you use for linking to a file. First one is to host your files/tarball/etc. on a personal [Gist](https://gist.github.com/) which is essentially a small personal GitHub repository meant for small tasks. Second option involves cloning the wiki repository and internally linking the file using Markdown instead of MediaWiki. 
* Unfortunately there is no web interface to add attachments to the wiki and the linking only works in Markdown mode (you will see the modes once you start editing, on top of the page and by default it will be `Edit mode: MediaWiki`)
* Attachments are only possible through the command line or Git repository software. 
* First you will need to clone the wiki repository, you can do so by clicking "Clone in Desktop" or doing a git clone operation on the following link: https://github.com/westpa/westpa.wiki.git using `git clone https://github.com/westpa/westpa.wiki.git`
* Once the wiki repo is cloned in change your directory to "westpa.wiki" with `cd westpa.wiki`
you will notice a folder in the wiki called "_static", this is where the attachments will be located. 
* Copy your attachment to this folder and use `git add FILENAME` command to add your file to the repository. 
* Similar to other Git repositories you will need to do `git commit -a` followed by a `git push` to push your file (don't forget to add a clear comment describing your change please!) to the wiki. Git push will ask your Github username and password. 
* Once the file is attached you can link to the file directly from wiki pages using the following format:
`[link text](_static/filename)`
* As an example, "EXAMPLE.txt" is attached as mentioned and you can download this file from [here](_static/EXAMPLE.txt)
