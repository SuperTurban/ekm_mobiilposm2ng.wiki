Team to review: [Kaitseväe Ühendatud Õppeasutuse esmaabi õppe veebikeskkond](https://bitbucket.org/tarkvaraprojektmilmed/tpmilmed/)
###  Installation test
* Ei leidnud mitte kuskilt tutoriali, kuidas rakendus enda arvutis st localhostis püsti panna.
### Acceptance test
Bugs:
* You can't add a question to a newly created test. I get an error saying that the newly created test already has 4 questions. But when I go to the adding answers page and choose my newly created test as test, then the questions dropdown is empty.
* When you go to delete questions page and delete while the questions dropdown is empty, I am referred to a blank page which contains a mysqli error: http://enekordl.hol.es/do_delete_question.php?option=Peer+rev+test
*
### Code review
* There's a lot of duplicate code in different files, for example:
   * The HTML code which creates the navigation ("nav" tags), is in almost every file which contains HTML. Maybe you could just keep that part of HTML in one file with head and footer tags as well? The files, for example questions.php, should only contain that part of HTML which creates the questions.
   * Connection with the DB + DB settings ( ... $servername = "mysql.hostinger.es"; $username = "u898386095_root" ... ;) could also be put into one file and then include the connection into files which perform SQL queries. Right now, the DB settings are defined in each file seperately which gets tricky when the DB settings change.

* It's usually advised to use prepared statements when performing DB queries. The aim is to avoid potential SQL injections and makes code more readable (sql query and inserted data are easy to distinguish). More help: http://php.net/manual/en/mysqli.quickstart.prepared-statements.php

* Pealehel oleva teksti "Some text about how the system works, EG..." võiks importida tekstifailist, see peaks PHP'ga lihtsasti tehtav olema. Teksti on siis lihtsam muuta ja jälgida, kuna praegunegi avalehe tekst on juba üpris mahukas.

* Kas failis questions.php (või questions2.php, emba kumba te kasutate) poleks parem, kui "if(isset($_SESSION['myquestion'])" kontrollitakse ainult ühe korra ja selle if'i sees panna "$_SESSION['myquestion']" tulemus muutujasse ja kuidagi selle järgi luua HTML? Hetkel tehakse täpselt sama asja 4 korda, lihtsalt erineva muutujaga. Samas failis tehakse 4 korda täpselt sama asja ka SQL päringute poolel. 

* Kood on failides hästi struktureeritud ja loetav. Veidike raske on aru saada, milleks on mõningaid faile 2 tükki. Näiteks miks on insert.php ja insert_test.php? Kui üks on ainult debugimiseks, siis kas see ei võiks eraldi kaustas olla koos teiste _test.php failidega?