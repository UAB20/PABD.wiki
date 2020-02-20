# Introducere:
Ne interesează git, atât teorie cât și practică (utilizare în linie de comandă). Repositoriul PABD este proiect comun bazat pe Symfony (PHP framework) - toți veți contribui cu cod în același repository Se recomandă utilizarea Linux ca sistem de operare și apoi utilizarea git direct în terminal. Și în cazul Symfony este util terminalul - va fi nevoie de instalarea unor pachete specifice de PHP și de lansarea unor scripturi (instalare librării, lansare server local etc).
Vom folosi versiunea de Symfony 4.4. https://symfony.com/doc/4.4/setup.html

# Cerințe prealabile (de instalat)
Pentru lucru la proiect avem nevoie de
* PHP > 7.2 cu extensiile: Ctype, iconv, JSON, PCRE, Session, SimpleXML și Tokenizer;
* managerul de pachete php Composer;
* git instalat în linie de comandă.

## Instalare PHP 
Pe sistemele linux de tip .deb (Ubuntu, Mint) ar trebui să fie suficient `apt-get install php` în terminal.
Caută pe internet modalitatea pentru sistemul tău.
Nu uita că trebuie să ai și varianta CLi de PHP, pentru a putea folosi php în terminal.
Pentru a verifica ce versiune este instalată, poți folosi `php -v` în terminal.

## Composer
Instalează cu comenzile următoare, în terminal:
`php -r "copy('https://getcomposer.org/installer', 'composer-setup.php');"`
`php -r "if (hash_file('sha384', 'composer-setup.php') === 'e0012edf3e80b6978849f5eff0d4b4e4c79ff1609dd1e613307e16318854d24ae64f26d17af3ef0bf7cfb710ca74755a') { echo 'Installer verified'; } else { echo 'Installer corrupt'; unlink('composer-setup.php'); } echo PHP_EOL;"`
`php composer-setup.php --filename=composer`
`sudo mv composer.phar /usr/local/bin/composer`

detalii: https://getcomposer.org/download/

# Etape
## Prima rulare: (indicații pentru Linux) 
Obiectiv: să avem o copie a proiectului pe un sistem local (PC din laborator sau laptop personal).

1. Creați cont personal pe github, trimiteți userul pe e-mail la ccucu@uab.ro (veți fi adăugat la echipă și la repository-ul pabd)
2. După ce aveți acces la repository, faceți din contul github un FORK (buton dreapta sus)
3. Pe calculatorul local, asigurați-vă că aveți terminalul pregătit. Pe sistemul local, creați o clona a repositoryului principal: Rulați în terminal comanda git clone https://github.com/uab20/PABD
4. Comanda va crea, în folderul în care rulează, un folder PABD, cu proiectul de pe GitHub. Intrați în acest folder (cd PABD) și rulați composer install pentru a instala libăriile Symfony.
5. Verificați dacă nu ați avut erori. Dacă ați avut erori la 4, căutați cu atenție în textul erorilor ce pachete extra trebuie instalate, apoi repetați pasul 4 (până nu mai aveți erori).
6. Din folderul PABD, rulați comanda `composer require server`, apoi `php bin/console server:run` Dacă totul funcționează, ar trebui să aveți un mesaj că serverul local rulează și să puteți accesa un link unde să vedeți proiectul.




