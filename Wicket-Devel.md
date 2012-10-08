#Wicket development page - a tady si budu povidat ja sam se sebou.

##GIT
 * ze by mi prisel zrovna peknej se rict neda. po 2 hodinach snahy rozchodit nakej plugin je prikazova radka muj nejvetsi kamarad.



##EEG old
* zeptat se copa delaj ty webservice a mozna si nechat trosku povysvetlit strukturu.
* formatovani kodu. vypada to ze tabulator mam jinak dlouhej nez maji kluci. Bylo by asi dobry to srovnat.

##BUGS
* captcha v old projektu kravne a teda vubec ne malo. v java 1.7 uz nejsou tyhle tridy. Vzhledem k tomu ze mam 1.7 instalnutou a prebouchat celej book na 1.6 neni sranda captcha disabled. Stejne pouziju jinou.

##Wicket
* potvrzeni registrace po emailu ala wicket story: myslenka tu: (http://www.mail-archive.com/wicket-user@lists.sourceforge.net/msg06211.html)
* CSS
 * dodat feedback css pro zpravy.

## Progress
* projekt tak trosku zbouchlej dohromady. Commitit to nebudu zatim. Pocitam ze po nakem navrhu postupu asi dojde k razantni zmene projektu ve wicket branch. 
* vytvorena zakladni predek pro stranku ktera obsahuje hlavicku paticku a jen se meni telo. Upraven layout podle puvodni verze. Pridany klicky do properties.

* vytvorena sada stranek kterou obsahuje i puvodni portal. Zatim jsou prazdne. Pozdeji budou dodelany ale zatim budou pouzity pro testy Spring Security.


## Project structure

* cz.zcu.kiv.eegdatabase - project package.
 * wui - Wicket base package.
  * app - EEGDatabaseApplication - hlavni trida projektu + soubory s preklady.
   * test - TestPage - quick example. nic vic.
  * components - base package pro univerzalni componenty pro Wicket.
   * feedback - vse okolo feedback zprav a panelu.
   * menu - definice pro enum reprezentujici menu a base menu pro aplikaci(prozatim zde).
    * ddm - componenty pro vznik drop down menu na stranku.
   * page - predci pro stranky. BasePage pro jakoukoliv stranku. MenuPage pro stranku ktera obsahuje menu.
   * utils - pomocne tridy pro praci s resource, pageparametres atd...
  * ui - base package pro specificke stranky aplikace.

## Screens

![Monday 08/10/2012](http://imageshack.us/a/img201/852/pondeli.jpg)