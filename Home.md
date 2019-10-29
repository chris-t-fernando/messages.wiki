This report holds a little web app to help me search through & catalogue text messages quickly and efficiently, given how poor Apple's search feature is for Messages.

**Current state**
* Controls up/down of RDS MySQL DB to minimise costs, rather than go always on
* Imports csv of text messages into an RDS MySQL DB.  It will not re-import lines that have already been imported
* Searching via the UI works.  Some work needs to be put in to query conditions (dates etc)

**To do:**
* Credential handling needs to be improved
* Interface needs to be finished
* Settle on a language - time pressure meant reusing code from previous projects, so there's some ugly system calls back and forth between PHP and Python
* Ability to tag messages
* Ability to search on tags
* Ability to walk messages - scroll backward/forward from search results
* Improve the import workflow without disabling encryption on iPhone backups/using a 3rd party GUI tool to extract texts
* Work out how to import unicode properly - some special characters get chewed up and emojis are dropped - fixing this is probably tied up with the import workflow issue
* Logins