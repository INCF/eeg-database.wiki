## Team
* Jakub Rinkes, A13N0124P, rinkesj@students.zcu.cz
* Jan Moulis, A13N0118P, jmoulis@students.zcu.cz
* Václav Rajtmajer, A13N0122P, vaclav.rajtmajer@gmail.com
* Kamil Rendl, A13N0123P, rendlk@students.zcu.cz


## Zadani
### modul Articles - clanky: 
* prepis puvodni funkcnosti a vzhledu z Spring MVC + JSP do Wicket framework.
* All Articles
* <a href='http://postimg.org/image/xrf34lojf/' target='_blank'><img src='http://s25.postimg.org/xrf34lojf/Screenshot_2014_03_03_21_06_28.jpg' border='0' alt="Screenshot 2014 03 03 21 06 28" /></a>

* Article Settings 
* <a href='http://postimg.org/image/r28jol37f/' target='_blank'><img src='http://s25.postimg.org/r28jol37f/Screenshot_2014_03_03_21_06_37.jpg' border='0' alt="Screenshot 2014 03 03 21 06 37" /></a>

* Add new Article 
* <a href='http://postimg.org/image/lfc6r40or/' target='_blank'><img src='http://s25.postimg.org/lfc6r40or/Screenshot_2014_03_03_21_06_44.jpg' border='0' alt="Screenshot 2014 03 03 21 06 44" /></a>

* View Article 
* <a href='http://postimg.org/image/k1kjvt1ff/' target='_blank'><img src='http://s25.postimg.org/k1kjvt1ff/Screenshot_2014_03_03_21_37_04.jpg' border='0' alt="Screenshot 2014 03 03 21 37 04" /></a>

* Add Article Comment 
* <a href='http://postimage.org/' target='_blank'><img src='http://s25.postimg.org/5jncnta4f/Screenshot_2014_03_03_21_36_56.png' border='0' alt="Screenshot 2014 03 03 21 36 56" /></a><br /><a target='_blank' href='http://postimage.org/app.php'>screenshot studio</a><br /><br />

### modul History - historie cinnosti na portale: 
* prepis puvodni funkcnosti a vzhledu z Spring MVC + JSP do Wicket framework.
* Daily History 
* <a href='http://postimg.org/image/b6f47jn97/' target='_blank'><img src='http://s25.postimg.org/b6f47jn97/Screenshot_2014_03_03_21_04_56.jpg' border='0' alt="Screenshot 2014 03 03 21 04 56" /></a>

* Weekly History 
* <a href='http://postimg.org/image/wjwjyn917/' target='_blank'><img src='http://s25.postimg.org/wjwjyn917/Screenshot_2014_03_03_21_05_08.jpg' border='0' alt="Screenshot 2014 03 03 21 05 08" /></a>

* Monthly History 
* <a href='http://postimg.org/image/lo9rh1dh7/' target='_blank'><img src='http://s25.postimg.org/lo9rh1dh7/Screenshot_2014_03_03_21_05_18.jpg' border='0' alt="Screenshot 2014 03 03 21 05 18" /></a>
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