## Team
* Jakub Rinkes, A13N0124P, rinkesj@students.zcu.cz
* Jan Moulis, A13N0118P, jmoulis@students.zcu.cz
* Václav Rajtmajer, A13N0122P, vaclav.rajtmajer@gmail.com
* Kamil Rendl, A13N0123P, rendlk@students.zcu.cz

## Schuzka
* zabezpeceni urcitych stranek. proc na ne ma pristup jen admin kdyz si tam pak rika uzivatel o odber novinek z ruznych vyzkumnych skupin kde jsem member ???
* proc muzou pridavat komentare jen group admin a experimenter a ne i member ???

## TO DO
* odebrat role u history page..zrusit readera.

## Nasazeni
* pro nasazeni zmen z branche kivjet2014 je nutne pustit hibernate v modu update.
* hibernate.hbm2ddl.auto=update
* hibernate prida 1 sloupec do tabulky Person a jeden do tabulky ResearchGroup a pro existujici zaznamy vyplni pocatecni hodnoty.

## Zadani
### modul Articles - clanky: 
* prepis puvodni funkcnosti a vzhledu z Spring MVC + JSP do Wicket framework.

***

* **All Articles**
* otestovano, DONE
* opraveno: nefunkcni zmena nadpisu dle zobrazeni obsahu stranky.
* upraveno: page navigation styl prozatim upraven ( pracovni verze ).
* pridano: potvrzeni smazani artiklu uzivatelem.
* <a href='http://postimg.org/image/xrf34lojf/' target='_blank'><img src='http://s25.postimg.org/xrf34lojf/Screenshot_2014_03_03_21_06_28.jpg' border='0' alt="Screenshot 2014 03 03 21 06 28" /></a>

***

* **Article Settings** 
* testovano, DONE
* <a href='http://postimg.org/image/r28jol37f/' target='_blank'><img src='http://s25.postimg.org/r28jol37f/Screenshot_2014_03_03_21_06_37.jpg' border='0' alt="Screenshot 2014 03 03 21 06 37" /></a>

***

* **Add new Article** 
* Add/edit page, otestovano. DONE
* <a href='http://postimg.org/image/lfc6r40or/' target='_blank'><img src='http://s25.postimg.org/lfc6r40or/Screenshot_2014_03_03_21_06_44.jpg' border='0' alt="Screenshot 2014 03 03 21 06 44" /></a>

***

* **View Article**
* otestovano, DONE
* nahled clanku, prace s komentari, pridavani komentaru
* upraveno: vazby v hibernate pro clanky a komentare, pridany order by annotace a eager fetch pro zanoreny komentare. komentare primo v artiklu jsou lazy ale maji order by.
* <a href='http://postimg.org/image/k1kjvt1ff/' target='_blank'><img src='http://s25.postimg.org/k1kjvt1ff/Screenshot_2014_03_03_21_37_04.jpg' border='0' alt="Screenshot 2014 03 03 21 37 04" /></a>
* !!! bug: public article link comment ale nejde commentovat ikdyz je public.

***

* **Add Article Comment** 
* otestovano, DONE
* <a href='http://postimg.org/image/jq33j1kzf/' target='_blank'><img src='http://s25.postimg.org/jq33j1kzf/Screenshot_2014_03_03_21_36_56.jpg' border='0' alt="Screenshot 2014 03 03 21 36 56" /></a>

### modul History - historie cinnosti na portale: 
* prepis puvodni funkcnosti a vzhledu z Spring MVC + JSP do Wicket framework.

***

* **Daily History** 
* <a href='http://postimg.org/image/b6f47jn97/' target='_blank'><img src='http://s25.postimg.org/b6f47jn97/Screenshot_2014_03_03_21_04_56.jpg' border='0' alt="Screenshot 2014 03 03 21 04 56" /></a>

***

* **Weekly History** 
* <a href='http://postimg.org/image/wjwjyn917/' target='_blank'><img src='http://s25.postimg.org/wjwjyn917/Screenshot_2014_03_03_21_05_08.jpg' border='0' alt="Screenshot 2014 03 03 21 05 08" /></a>

***

* **Monthly History** 
* <a href='http://postimg.org/image/lo9rh1dh7/' target='_blank'><img src='http://s25.postimg.org/lo9rh1dh7/Screenshot_2014_03_03_21_05_18.jpg' border='0' alt="Screenshot 2014 03 03 21 05 18" /></a>

***

### modul Admin - administrativni sekce
* uzamknout/odemknout uzivatelsky ucet
* uzamknout/odemknout vyzkumnou skupinu
* editace uzivatele i s heslem
* editace roli uzivatele vzhledem k systemu nebo vyzkumne skupine

## GIT 
* branch kivjet2014
* pull branch : git clone -b kivjet2014 git@github.com:INCF/eeg-database.git
* git log : zabrazi jednotlive commity
* git checkout -b "branch" : prepina branche - nebude potreba
* git pull --rebase : stahne zmeny na lokal a provede merge
* git push origin kivjet2014 : nahraje zmeny na repo do branche, melo by fungovat i bez specifikace branche
* git commit -m "message" : commit se zpravou
* magic rebase trick: git rebase -s recursive -X theirs BRANCH
* po rebase vsichni ostatni: git checkout master; git branch -D kivjet2014; git fetch; git checkout kivjet2014;

## GIT navod
* stazeni projektu z repositare se dela pomoci prikazu: "git clone url", kde url je ssh nebo http url na projekt. Projekt je stazen do aktualniho adresare ze ktereho je prikaz spusten a vytvori slozku s projektem.
* zobrazeni zmen v projektu a seznam commitu: "git log".
* pro stazeni aktualnich zmen ze serveru do lokalniho projektu: "git pull --rebase".
* "git status" zobrazuje necommitnute zmeny.
* pred commitem je nutne pridat soubory do commitu, obvykly postup je zobrazit si soubory pres "git status" a pak pres prikaz "git add file" pridat jednotlive file nebo slozky do commitu.
* commit se provadi prikazem 'git commit -m "zprava"' kde zprava je popis commitu. Po tomto prikazu jsou uz zmeny commitnute ale jen lokalne.
* pro ulozeni lokalnich commitu na server je nutne je tam pushnout prikazem "git push origin master". Master je oznaceni zakladni branche. Jine branche asi pouzivat nebudem.
* pokud chceme odstranit soubor z repositare nebo prejmenovat obvykle to ve statusu pak vypada ze jsme jeden vytvorili a druhej odstranili. ten co se tvari ze je odstranenej smazeme prikazem "git rm file", kde file je url k souboru. Soubor se s gitu odstrani a uz se prejmenovani nebo presun tvari jako presun. Nebo se soubor odstrani z repositare.
* pokud potrebujeme vzit nejake nase zmeny v souboru zpet nebo se vratit na verzi souboru pred zmenami co jsme provedli. Provadi se to pres "git checkout file" a lokalni zmena v souboru bude odstranena a soubor se vrati do puvodniho stavu po poslednim commitu.
* mergovani zmen ktere neprovede sam git. Obcas se stane ze sam git neprovede zmeny spravne nebo si nevi rady a je na uzivateli aby rozhodl co je co. Obvykle to v tom souboru pak vypada ze v tom souboru jsou obe zmeny oznacene ktera je ze serveru a ktera je lokalni a uzivatel vybere ktera zmena plati nebo jak to ma byt spravne a pak je nutne tento merge kdyz je hotovy commitnout.
* **cela prace s gitem je trosku tricky a obcas az moc slozita. snad nebudem mit naky problem. Kdyby byl problem s necim tak mi pisnete. At s tim moc nevalcite.** 

## Dulezite
Commituji se jen funkcni prirustky ktere je mozne pres maven spustit a aplikace bezi a tak nak funguje. Zadny ze zapnu maven a nenabehne mi aplikace jen protoze mate neco rozdelano.

## Spusteni portalu
* mvn jetty:run-war > nastartuje jetty a pobezi na url http://localhost:8080/home-page