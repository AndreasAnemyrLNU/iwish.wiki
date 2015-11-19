### Utvecklingsmiljö
####Vagrant
För ca ett och ett halvt år sedan kom jag i kontakt med [vagrant](vagrant.com) för första gången. Vid denna tidpunkt hade jag testa installationer med LAMP etc. Det fungerade bra så länge som man bara jobbade med endast en webbapplikation. Men när man simultant utvecklar olika webbplatser med olika beroenden för respektive applikation är det en enorm fördel om man har tillgång till separata system som inte inverkar på varandra. Vagrant är rena drömmen för oss som tidigare testat andra lösningar.
####Jetbrains PhpStrom
Som IDE för projektet valde jag Phpstrom. 
IDE:n har stora möjligheter att anpassa en effektiv utvecklingsmiljö som passar aktuella behov. Att arbeta via SSH-anslutning till lokal utvecklingsservern (Vagrant) är rätt simpelt och väldigt kraftfullt!
####Oderland
Oderland valde jag som webbhotell för publicering.
####phpDocumentor
[PhpDocumentor](http://phpdoc.org/) integrerades i arbetsflödet genom vagrant.
Först gjordes försök att integreara flödet för själva projektet direkt i Phpstrom. Men efter en massa testande kom jag fram till att det nog inte fanns något självklart syfte med det. Det var mycket effektivare att istället installera Pear och Phpdocumentor - och därefter igenom Vagrant SSH direkt kunna anropa script för filgeneringen. Output för dokumentation valde jag att lägga i projektet direkt däremot. Då finns den med i versionhistorik på github dessutom! 
[Dokumentation](https://github.com/AndreasAnemyrLNU/iwish/tree/master/documentation) för IWISH finns på github men bör sparas ned till ett lokalt arkiv. Arkivet består av statisk HTML.

####PlantUML
Phpstrom har en integrerad lösning för att generera klassdiagram. Tyvärr kunde jag inte använda mig av denna då den är alldeles för fattig i funktionaliteten. Efter lite sökningar på google hittade jag ett ett fantastisk plugin till phpStom som heter [plantUML](https://plugins.jetbrains.com/plugin/7017). Som jag uppfattat det så är det byggt på "dot-language" som verkar vara som ett tag-språk likt HTML. Man skriver ned sina taggar och så genereras diagram i plugin i utvecklingsmiljön. Filen som skapas får extension [puml](https://github.com/AndreasAnemyrLNU/iwish/blob/master/controller/controller.puml) Värt att notera är att plantUML har är beroende av [Graphviz](http://www.graphviz.org/) för den visuella rendreringen av diagram.

 
 

