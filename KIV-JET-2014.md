## Team
* Jakub Rinkes, A13N0124P, rinkesj@students.zcu.cz
* Jan Moulis, A13N0118P, jmoulis@students.zcu.cz
* Václav Rajtmajer, A13N0122P, vaclav.rajtmajer@gmail.com
* Kamil Rendl, A13N0123P, rendlk@students.zcu.cz


## Zadani
### modul Articles - clanky: 
* prepis puvodni funkcnosti a vzhledu z Spring MVC + JSP do Wicket framework.

### modul History - historie cinnosti na portale: 
* prepis puvodni funkcnosti a vzhledu z Spring MVC + JSP do Wicket framework.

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

## Dulezite
Commituji se jen funkcni prirustky ktere je mozne pres maven spustit a aplikace bezi a tak nak funguje. Zadny ze zapnu maven a nenabehne mi aplikace jen protoze mate neco rozdelano.

## Spusteni portalu
* mvn jetty:run-war > nastartuje jetty a pobezi na url http://localhost:8080/home-page