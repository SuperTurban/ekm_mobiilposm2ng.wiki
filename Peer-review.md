Team to review: [Kaitseväe Ühendatud Õppeasutuse esmaabi õppe veebikeskkond](https://bitbucket.org/tarkvaraprojektmilmed/tpmilmed/)
###  Installation test
* Ei leidnud mitte kuskilt tutoriali, kuidas rakendus enda arvutis st localhostis püsti panna.
### Acceptance test
Bugid:
* Kui lisada täiesti uus test, siis ei saa sellele küsimusi lisada. Saan errori, et küsimused on juba lisatud. Kuigi kui ma lähen vastuse lisamise lehele ja valin sealt minu lisatud testi, siis küsimuste dropdown on tühi.
* Kui minna küsimuste kustutamise lehele, siis valida test ja küsimuse dropdown on tühi, ning peale seda klikkida "Kustuta", siis viiakse sellisele tühjale lehele, kus on mysqli error: http://enekordl.hol.es/do_delete_question.php?option=Peer+rev+test
*
### Code review
* Kas korduvaid koodi osasid ei saaks vähendada? 
   * Nav tag'ide vahele jääv HTML kood kordub näiteks failides: pealeht.php, questions.php, insert.php jne. Äkki saaks kuidagi nii, et see nav tag'ide vahele jääv osa on ainult ühes failis (nt pealeht.php failis?) ja ülejäänud failides on ainult see HTML, mis on omane ainult sellele failile.
   * Andmebaasiga ühenduse loomine + muutujate väärtustamine ( ... $servername = "mysql.hostinger.es"; $username = "u898386095_root" ... ;) PHPs kordub ka mitmes failis. Kui ühel hetkel peaks ühenduse seadetes midagi muutuma, kas siis peaks eraldi hakkama igas failis ühenduse seadeid muutma? test_connection.php failis luuakse mingine ühendus, aga 
* Soovitaks kasutada prepared statement'e SQL päringute tegemisel. See aitab ära hoida võimalikke sql injectioneid + teeb koodi loetavamaks. Selle kohta saab infot nt siit: http://php.net/manual/en/mysqli.quickstart.prepared-statements.php

* Pealehel oleva teksti "Some text about how the system works, EG..." võiks importida tekstifailist, see peaks PHP'ga lihtsasti tehtav olema. Teksti on siis lihtsam muuta ja jälgida, kuna praegunegi avalehe tekst on juba üpris mahukas.

* Kas failis questions.php (või questions2.php, emba kumba te kasutate) poleks parem, kui "if(isset($_SESSION['myquestion'])" kontrollitakse ainult ühe korra ja selle if'i sees panna "$_SESSION['myquestion']" tulemus muutujasse ja kuidagi selle järgi luua HTML? Hetkel tehakse täpselt sama asja 4 korda, lihtsalt erineva muutujaga. Samas failis tehakse 4 korda täpselt sama asja ka SQL päringute poolel. 

* Kood on failides hästi struktureeritud ja loetav. Veidike raske on aru saada, milleks on mõningaid faile 2 tükki. Näiteks miks on insert.php ja insert_test.php? Kui üks on ainult debugimiseks, siis kas see ei võiks eraldi kaustas olla koos teiste _test.php failidega?