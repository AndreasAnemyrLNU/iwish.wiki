##Lite tankar, idéer och så vidare....

####Use-Cases (från idé till genomförande)
Att skriva ned ett krav är enkelt. Att lära sig skriva kod som enkelt kan läsa i en controller tar lite tid att behärska på ett effektivt sätt. Jag känner att jag blivit bättre och bättre ju mer kod som skrivits. För min del var det svårt att förstå hur kopplingen från en klients förfrågan ska mottas av systemet. Erfarenheten jag tar med mig från detta projekt att det bästa sättet att lära sig är att koda, koda och åter att koda. Innan har jag konsumerat mycket tid på föreläsningar men inser mer och mer att det är totala tiden man kodar som gör att man blir bättre. I och med detta projekt har jag fått ett väldigt effektivt sätt att ersätta ett usecase till en enkel if-sast som svar ja om förfrågan motsvarar vad det är use-caset eftersträvar att uppfylla. Fördelen med att översätta ett usecase till en if-sast till controller är att man har ett bra sätt att påbörja sin algoritm med. Man har fått en kraftigt begränsad acceptabla lösningar för problemet mans ska lösa.

####Testprocess för projekt
Tesprocessen för projektet var till en början att ständigt commita och publicera min kod för att se om man får en HTTP-REQUEST 200 OK. Det är på sätt och vis en bra process i sig men något som inte alls räcker till om man ska jobba professionellt. När jag kom längre in i projektet kände jag ett ökat behov att komplettera min kod med fler asserts och exceptions. I fortsättningen kommer jag vara mycket hårdare när jag gör mina modellklasser. Vet jag om att en parameter måste vara av en specifik typ kommer jag använda mig av assert och try/catch i en mycket större omfattning. Fördelen detta medför är att man får mycket snabbare respons från systemet om vad det är som är fel. I slutfasen av projekttiden fick jag en rejäl kick när jag efter mycket strulande fick igång phpDocumentor på min vagrant. Ett fantastiskt verktyg om man skriver sina TODO:s på ett bra sätt och framförallt lär sig skriva valida phpDOCs. Även att min första generering typ gav mig 600 errors så var detta att jag hade metoder utan deklarerade förklaringar för metoderna. För min del kan jag tänka mig att phpDocumentor kommer att vara en oerhört kritisk och viktig del för både detta och kommande projekt i php för min del. Framförallt kände jag att jag själv förstod min kode. Vad jag höll på med och mest av allt vad som måste göras för att komma vidare. Dokumentationen såsom phpDocumentor fungerar kan vid ett felfritt förfarande återge den perfekta ögonblicksbilden av kodstatus för projektet vid ett speciellt till fälle. Jag låter nog lite väl positiv nu, ungefär som när jag testade Vagrant första gången. Idag uppskattar jag Vagrant mer än nånsin....
#####Felkoder på Exceptions
Tidigare i kursen har jag testat en del skräddarsydda exceptions. Detta projekt borde också ha dessa. Men eftersom jag noterat att Exceptions har en metod som kan hämta kod för ett genererat fel valde jag att istället utforska denna möjlighet om tex systemet misslyckades med att läsa ett innehåll. Var så fallet genereras ett std Exception med en viss felkod. Felkoden finns deklarerad som en konstant i en klass som ligger utnaför något namespace. Klassen heter AssertHnadler och har som till uppgift att matcha felkoder och även kunna svar med en spcifik getMetod för specifik kod som återfinns i undantaget som kastats. En intressant metod som jag tar med mig!

  

####Code-Quality

####Säkerhet

####Klassdiagram
Klassdiagrammet är skapat i phpStorm med plantUML och dess scriptspråk.
plantUML bygger på ett riktigt intressant språk i botten som kan visualisera olika saker, Många nya idéer dök upp här kan jag lova. Man måste inte göra klassdiagram. Klassdiagrammet per 2015-11-19. 
