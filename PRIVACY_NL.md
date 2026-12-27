# Privacybeleid voor sBikeBridge

Laatst bijgewerkt: 2026-12-09

## Samenvatting

sBikeBridge werkt op je Mac. Er zijn geen accounts, geen cloudverbinding, geen analysediensten en geen reclame. Je tochten, routes en instellingen blijven op je Mac. De app gaat maar voor drie dingen online: de kaartweergave met Apple Kaarten, het laden van hoogtegegevens en – alleen als je die inschakelt – de plaatszoekfunctie van Apple voor routenamen. Met je eigen offline kaarten en zonder hoogtegegevens van internet verlaat niets je Mac. Dit alles wordt hieronder beschreven.

## Welke gegevens de app verwerkt

- **Tochten van je fietscomputer.** Verschijnt je Garmin- of Bryton-apparaat via USB als schijf en heb je er eenmalig toegang toe gegeven in het dialoogvenster voor openen, dan leest de app de opnamen (route, tijden, hoogte, hartslag, cadans, vermogen) en kopieert ze naar je tochtenbibliotheek.
- **Bestanden die je importeert** (FIT, GPX, TCX en andere) en **foto’s** die je aan een tocht koppelt. Zonder jouw keuze opent de app geen enkel bestand; macOS dwingt dat af via de App Sandbox.
- **GPS-gegevens voor foto’s.** Wijs je foto’s de positie uit een tocht toe, dan schrijft de app positie, hoogte en GPS-tijd in kopieën van de foto’s – in de originelen alleen als je daarvoor kiest.
- **Wat je invult bij ‘Mijn profiel’ en ‘Mijn fietsen’** (bijv. gewicht, geboortejaar, fietsen). Dit dient alleen voor de analyse op je Mac, zoals het geschatte vermogen.

## Wat de app op je Mac bewaart

- **De tochtenbibliotheek** in de map die je ervoor hebt gekozen: de tochten, hun notities, trefwoorden en bijlagen, je fietsen, vergelijkingen en de herkende bekende routes. Zolang de bibliotheek geopend is, bevat ze bovendien een klein vergrendelingsbestand met de naam van je computer, zodat niet twee computers tegelijk naar dezelfde bibliotheek schrijven.
- **Instellingen, reservekopieën van apparaatinstellingen en caches** in de beveiligde container van de app. De caches (vereenvoudigde routes voor vergelijken en zoeken) kunnen op elk moment opnieuw worden aangemaakt.
- **Hoogtegegevens**, als je ze laadt, in de map die je ervoor hebt gekozen.
- **De toestemming van macOS om je bibliotheek, kaarten en apparaten bij de volgende start opnieuw te openen.** Er worden mappaden bewaard, geen inhoud.

Dit alles wordt verwijderd als je de app, haar container en je bibliotheek verwijdert.

## Internetverbindingen

**Kaartweergave met Apple Kaarten.** Met Apple Kaarten als kaartbron laadt de app kaarttegels voor het gebied dat je bekijkt. Apple ontvangt daarbij het verzoek voor dat gebied – niet je tocht als geheel en geen informatie over welke routes je rijdt. Kies je in de instellingen je eigen **offline kaarten**, dan worden er geen kaarten van internet geladen.

**Hoogtegegevens.** Voor de hoogtecorrectie en voor foto’s naast het spoor kan de app een hoogtemodel gebruiken. Ontbrekende delen laadt ze uit de vrij bruikbare ‘Terrain Tiles’ bij Amazon Web Services. Daarbij wordt alleen de naam van een tegel verzonden – een vak van 1° × 1°, ongeveer 100 × 100 km –, niet de plaatsen van je tochten of foto’s. Er wordt alleen geladen als je een map voor het hoogtemodel hebt gekozen, en dan
- bij het toewijzen van GPS-gegevens aan foto’s en bij de hoogtecorrectie van een tocht, telkens nadat je dat is gevraagd,
- in ‘Instellingen’ › ‘Kaart’ met een druk op de knop,
- zonder te vragen alleen als je de hoogtecorrectie bij het importeren hebt ingeschakeld en daarbij ‘Ontbrekende tegels hiervoor automatisch laden’.

Daarna werkt het hoogtemodel zonder internet.

**Naamsuggesties voor routes.** In ‘Instellingen’ › ‘Algemeen’ kies je waar de namen voor je bekende routes vandaan komen: alleen handmatig, uit de offline kaarten (beide zonder internet) of uit de offline kaarten en daarbuiten via de plaatszoekfunctie van Apple. Alleen bij de derde keuze stuurt de app voor een route zonder naam **afzonderlijke punten** naar Apple – het keerpunt en zo nodig start, finish en het hoogste punt – en ontvangt ze plaatsnamen terug. Sporen, tijden en andere gegevens worden niet verzonden; elke suggestie wordt pas na jouw bevestiging overgenomen. Zijn offline kaarten als kaartbron gekozen, dan vraagt de app Apple nooit iets.

Voor Apple Kaarten en de plaatszoekfunctie geldt het privacybeleid van Apple; volgens Apple worden zulke verzoeken niet gekoppeld aan je Apple ID. Voor de hoogtegegevens geldt de privacyverklaring van Amazon Web Services. Zoals bij elke internetverbinding ziet de betreffende dienst het IP-adres van je verbinding.

## Toegangsrechten

- **Bestanden en mappen die je kiest** – bibliotheek, imports, foto’s, kaarten, hoogtegegevens en je fietscomputer als schijf. Tot andere bestanden heeft de app geen toegang.
- **Netwerktoegang (uitgaand)** – alleen voor de hierboven beschreven verbindingen. De app benadert geen andere adressen en meldt niets.

## Geen delen, geen analyse

Er is geen reclame, er zijn geen analysediensten, geen crashrapporten aan derden en geen accounts. De app deelt je tochten met niemand; alleen als je zelf exporteert, ontstaat er een bestand waarover jij beschikt.

## Contact

Andreas Heiligtag · support@swiftappsbavaria.com
