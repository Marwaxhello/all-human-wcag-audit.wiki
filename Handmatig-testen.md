### Keyboard test:

De keyboard test wordt uitgevoerd door de website volledig te proberen navigeren door alleen gebruik te maken van het toetsenbord. Op Vinimini.nl begin je hier met een focus op het bovenste balk, de Logo en daarna door de verschillende kopjes van de header.

<img width="1000" alt="Screenshot 2022-11-03 at 07 21 46" src="https://user-images.githubusercontent.com/112861555/199658555-6aeda042-475b-4352-9fa7-2badc401db97.png">

Hier lopen we meteen tegen een probleem aan, de focus begint al bij een plek waar niemand op kan kliken (er gebeurd niks als je daar klikt). Ook een probleem als je bij een pepaalde pagina wilt blijven moet je door all de hoofdkopjes eerst daarna naar de winkelwagen en profiel voordat je weer naar beneden gaat. Als jeeindelijk bj een pagina komt te staan en je blijft drukken gaat het wel naar verschillende dingen maar het scrollt niet naar beneden dus er gebeurt niks. Wat hier gebeurt is dat de focus door de verschillende verstopte kopjes door het pagian heen gaat. Het probleem hiermee is dat de meer knop initieel niet correct gefocust wordt waardoor iemand met een beperking geen idee heeft wat er aan de hand is.

<img width="800" alt="Screenshot 2022-11-03 at 07 26 57" src="https://user-images.githubusercontent.com/112861555/199659294-92b6716a-e402-4665-8f1d-4d78e7552854.png">

<img width="400" alt="Screenshot 2022-11-03 at 07 33 04" src="https://user-images.githubusercontent.com/112861555/199659802-35105d0d-d812-4b89-92b5-09a7d86365bd.png">

### Heading:
Er wordt netjes headings gebruikt.
Gebruik twee h1-element per pagina of weergave. (Bij het hoofdkopje ne beneden bij het Nieuwsbrief)

<img width="700" alt="Screenshot 2022-11-03 at 07 47 43" src="https://user-images.githubusercontent.com/112861555/199661544-467742cd-8d1a-41c1-84a5-692e35781fb2.png">

### Algemene code:

<img width="1000" alt="Screenshot 2022-11-03 at 07 50 14" src="https://user-images.githubusercontent.com/112861555/199661842-173e39c7-634b-42c0-87c9-39d2d107cb05.png">

**Gebruik een lang attribuut op het html-element.**

De website maakt gebruik van het lang attribuut. De website gebruikt de taal nl.

**Geef elke pagina of weergave een unieke titel.**

De website bevat duidelijke en goede paginatitels.(zie afbeelding bovenaan)

**Gebruik oriëntatiepunten om belangrijke inhoudsgebieden aan te geven.**

Er wordt geen nav gebruikt maar een header. Ik moet met de screenreader testen, hoe het menu wordt genoemd of het duidelijk benaming heeft en weet welke menu je zit.

### Inhoud:

**Gebruik duidelijke taal en vermijd stijlfiguren, uitdrukkingen en ingewikkelde metaforen.**

De website gebruikt duidelijke Nederlandse taal. Alle tekst is duidelijk beschreven. Je weet gelijk al aan de titel waarover het gaat. Je kan Duidelijk lezen dat het over het Vini Mini en hun producten gaat.


<img width="1236" alt="Screenshot 2022-11-03 at 07 58 23" src="https://user-images.githubusercontent.com/112861555/199662887-7b2a4fd4-979e-408c-9b60-e4356bde24e9.png">

**Zorg ervoor dat de inhoud van de knop-, a- en labelelementen uniek en beschrijvend is.**

Er is duidelijke tekst aangeven aan de buttons en labels. Je kunt duidelijk lezen wat erop de button staat. Ik moet alleen nog checken met de screenreader of de code is goed beschreven.

**Gebruik links uitgelijnde tekst voor links-naar-rechts (LTR)-talen en rechts uitgelijnde tekst voor rechts-naar-links (RTL)-talen.**

De tekst is niet goed uigelijnd van links-naar-rechts, bij epaalde wel maar bij andere paginas is alles gecentreerd. (maakt het rommelig)

<img width="500" alt="Screenshot 2022-11-03 at 08 06 56" src="https://user-images.githubusercontent.com/112861555/199664108-ebfe61ff-6760-4ddb-8a39-72f5b6ceb457.png">

<img width="500" alt="Screenshot 2022-11-03 at 08 04 37" src="https://user-images.githubusercontent.com/112861555/199663743-c1867812-9dba-4613-9bd9-8e03028846b1.png">

### Lists:

**Gebruik lijstelementen (ol-, ul- en dl-elementen) voor lijstinhoud.**

De website maakt gebruik van list.

<img width="500" alt="Screenshot 2022-11-03 at 08 04 19" src="https://user-images.githubusercontent.com/112861555/199664052-9c6ef1c0-8502-422a-ba0c-9288a0efc0db.png">



### Screenreader test:

De Screenreader test verliep redelijk goed buiten de al genoemde punten van de keyboard test. Hier was het grootste probleem vooral het verstopte kopjes maar dit werd best slim opgelost door de screen reader. Ook al is de focus niet te weergeven, las de screenreader dit voor als: list with x children, list item x en list item intern x. Dit zorgde ervoor dat met alleen geluid de opzet van het menu duidelijk werd en navigatie mogelijk was. Het was vooral duidelijk dat bepaalde images geen goede alt tag hadden aangezien deze werden voorgelezen als een volledige link in plaats van een duidelijke titel. Verder was het wel goed hoe alle content op de pagina te weergeven was met de screen reader in een duidelijke volgorde buiten de bovengenoemde problemen.

### Headings en landmarks test:

De headings op de pagina zijn goed gebruikt in een logische volgorde. De HTML is opgebouwt uit een rotzooi van divs in elkaar met geen duidelijke landmarks om door de pagina te springen. Er is schaars gebruik gemaakt van de aria-roles om functies een label te geven. Dit kan zijn omdat deze role in de js is beschreven of in 1 van de verschillende div's maar dit was niet duidelijk terug te vinden.

### Interactive elements test:
Omdat Nu.nl een voorpagina van een nieuws site is, is de meeste content op deze pagina een link. Dit wordt duidelijk weergeven op desktop met een underline voor de tekst als je hier overheen hovert. Dit wordt bij foto's aangepakt door de cursor te veranderen om aan te geven dat het een klikbaar element is. Hier bestaan wel wat uitzonderingen voor, vooral de footer waar er wel gebruik gemaakt wordt van tekst links maar deze krijgen geen outline als je hier overheen hovert. Dit neemt ook plaats bij de inloggen knop waar wederom gebruik wordt gemaakt van een tekst link maar er geen outline is bij een hover. Helaas is er op bijv. mobiel geen duidelijke manier om links te onderscheiden. Dit is over het algemeen geen probleem omdat er een bepaalde verwachting bestaat als je een nieuws site bezoekt.


