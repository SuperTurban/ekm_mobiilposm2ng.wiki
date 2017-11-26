Team to review: [Kaitseväe Ühendatud Õppeasutuse esmaabi õppe veebikeskkond](https://bitbucket.org/tarkvaraprojektmilmed/tpmilmed/)
###  Installation test
* Could not find instructions on how to set up the application in localhost.
* Cloning the repository, installing needed programs and running it, the webpages was up and running and had similar functionalities as the live version but a lot of errors concerning MySQL and some functionalities
* Proposing adding some step-by-step instructions for installation and running.
### Acceptance test
Bugs:
* Admin: You can't add a question to a newly created test. I get an error saying that the newly created test already has 4 questions. But when I go to the adding answers page and choose my newly created test as test, then the questions dropdown is empty. On the second try it was possible to add a question but then it was impossible to add any further questions (error message says that there are already 4 questions). Seems, that it is possible to add only 4 questions for all tests together.
* When you go to delete questions page and delete while the questions dropdown is empty, I am referred to a blank page which contains a mysqli error: http://enekordl.hol.es/do_delete_question.php?option=Peer+rev+test
*
### Code review
* There's a lot of duplicate code in different files, for example:
   * The HTML code which creates the navigation ("nav" tags), is in almost every file which contains HTML. Maybe you could just keep that part of HTML in one file with head and footer tags as well? The files, for example questions.php, should only contain that part of HTML which creates the questions.
   * Connection with the DB + DB settings ( ... $servername = "mysql.hostinger.es"; $username = "u898386095_root" ... ;) could also be put into one file and then include the connection into files which perform SQL queries. Right now, the DB settings are defined in each file seperately which gets tricky when the DB settings change.

* It's usually advised to use prepared statements when performing DB queries. The aim is to avoid potential SQL injections and makes code more readable (sql query and inserted data are easy to distinguish). More help: http://php.net/manual/en/mysqli.quickstart.prepared-statements.php

* Maybe it's better if you put the text on the main page (Atm goes like "Some text about how the system works, EG...") into a text file and import it from there? That way it's easier to change and follow when the text gets more longer.

* In the file questions.php (or questions2.php?), there's a lot of repeating code. The same code is executed for each question. Maybe you could put the question number from the session into a variable and using that variable, you could perhaps do the same thing more effectively.

* The code in the files is mostly well structured and readable.

* The naming of the files is a little confusing. For example, what's the purpose of insert.php and insert_test.php? If one of them is for testing/debuging, then perhaps it should be in a seperate folder?