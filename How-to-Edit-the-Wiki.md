By Page Harrison and Max Dudek

To edit a Wiki page, you will first need to log into your GitHub account. If you do not have an account, you can sign up for one at https://github.com. 

If you do not have files to upload, please follow the directions for using the **MediaWiki** markup language. Otherwise, follow the directions for using the **Markup** language.

To help us maintain the documentation and tutorials, please do the following:

* If you see a typo, fix it!
* If an instruction can be more clear, clarify it!
* If information is outdated, you can update it if you have time, but if not, at least leave a note (like "-NEEDS UPDATING-") for your fellow Wiki users!

# Creating/Editing a Wiki Page using MediaWiki
1. Click on the white "Edit" button at the top of the page and select "MediaWiki" from the pull-down menu for the "Edit mode:"
1. Make changes in the text box and leave a short message in the "Edit Message" field at the bottom of the page. 
1. Click on the "Preview" tab above the text box to see how your newly-edited page will look before committing the changes. 
1. Click on the green "Save Page" button at the bottom of the page.
Once you learn how, editing a Wiki page takes seconds! We encourage you to get your feet wet with the following easy edits:

To familiarize yourself with the MediaWiki markup language, you can do so by looking at the [Formatting MediaWiki Formatting Help Page](http://www.mediawiki.org/wiki/Help). Another way is to learn by example: when you see formatted text on a page, click on the Edit button to see how it's done.

# Creating/Editing a Wiki Page using Markup
## To prepare files for uploading
1. Clone the wiki repository by clicking "Clone in Desktop" or doing a git clone operation on the following link: https://github.com/westpa/westpa.wiki.git using `git clone https://github.com/westpa/westpa.wiki.git`
1. Once the wiki repo is cloned, change your directory to "westpa.wiki" with `cd westpa.wiki`.
You will notice a folder in the wiki called "_static", this is where the attachments will be located. 
1. Copy your attachment to this folder and use `git add FILENAME` command to add your file to the repository. 
1. Similar to other Git repositories you will need to use `git commit -a` followed by a `git push` to push your file (don't forget to add a clear comment describing your change please!) to the wiki. Git push will ask for your Github username and password. 
## To create/edit the wiki page
1. Click on the white "Edit" button at the top of the page and select "Markup" from the pull-down menu for the "Edit mode:"
1. Make changes in the text box. To upload a file, you can link to the file directly from the wiki page using the following format: `[link text](_static/filename)`. As an example, "EXAMPLE.txt" is attached as mentioned and you can download this file from [here](_static/EXAMPLE.txt).
1. Leave a short message in the "Edit Message" field at the bottom of the page.
1. Click on the "Preview" tab above the text box to see how your newly-edited page will look before committing the changes. 
1. Click on the green "Save Page" button at the bottom of the page.




