# benzine-verbruik

**Tankboek**: houd per tankbeurt bij hoeveel liter je tankt, hoeveel km je gereden hebt en (optioneel) de literprijs.

Open `index.html` in je browser. Je ziet dan:

- bovenaan het formulier voor een nieuwe tankbeurt, met snelkeuzeknoppen voor je tankstation (Makro Duiven staat er altijd, daarna je meest gebruikte stations) en de literprijs van de vorige keer bij dat station
- verbruik per tankbeurt in L/100 km en "1 op X"
- gemiddeld verbruik, laatste tankbeurt en het gemiddelde van de laatste 5
- een grafiek met het lopend gemiddelde (je "equity curve") voor verbruik, literprijs of kosten per 100 km
- kosten per 100 km en totaal uitgegeven als je literprijzen invult

- een oliecheck: het Tankboek telt de kilometers van je tankbeurten en waarschuwt als het tijd is om het oliepeil te controleren (standaard na 1.500 km, zelf aan te passen)
- olie verversen: houdt de laatste verversing bij en waarschuwt na een instelbaar aantal kilometers of maanden, wat het eerst komt (standaard 15.000 km of 12 maanden)
- vloeistoffen: koelvloeistof, remvloeistof en ruitensproeiervloeistof, elk met een eigen waarschuwing na een instelbaar aantal kilometers en/of maanden (een veld op 0 zet dat deel uit)
- tabblad **Reiskosten**: vul de kilometers in, of zoek de afstand op tussen twee plaatsen, en zie wat een enkele reis en een retour kosten, op basis van je eigen verbruik en literprijs. Bij het typen krijg je suggesties (bijvoorbeeld Amsterdam Centraal, Zuid of Sloterdijk); er wordt alleen in Europa gezocht. Het opzoeken gebruikt Photon (OpenStreetMap) en OSRM en werkt alleen in de losse versie op GitHub Pages
- gemaakt voor de telefoon: tabbladen onderaan binnen duimbereik, grote knoppen en velden, onderhoud dat inklapt en vanzelf opent als er iets moet, een logboek met de laatste 5 tankbeurten en een bevestiging na het opslaan
- tank je een keer niet vol (bijvoorbeeld om in Duitsland bij te tanken), haal dan het vinkje "Tank helemaal vol" weg: die liters en kilometers tellen mee bij je volgende volle tank
- tabblad **Prijzen**: actuele prijzen van Duitse tankstations in de buurt (via Tankerkönig, gratis sleutel nodig), met de netto besparing tegenover je laatste literprijs na aftrek van het omrijden. Voor Nederland is er geen gratis bron met actuele prijzen
- vul bij een tankbeurt de dagteller in, of de kilometerstand van je teller: dan rekent het Tankboek zelf uit hoeveel je sinds de vorige tankbeurt gereden hebt, en de stand bij eerdere tankbeurten terug
- notities: leg vast wanneer je bijvoorbeeld je banden oppompt of winterbanden laat zetten. Ze staan in het logboek en als oranje streepje in de grafiek, zodat je kunt zien of je verbruik daarna verandert
- banden wisselen: herinnering voor winterbanden vanaf 1 oktober en zomerbanden vanaf Pasen (van O tot O), met de kilometers per set; een wissel komt ook als notitie in het logboek
- foto lezen: maak een foto van je bon of het pompscherm (liters, literprijs, datum, station) of van je kilometerteller (stand en dagteller). De foto wordt op je telefoon gelezen met Tesseract en niet bewaard; jij controleert de oranje velden en slaat op
- liters per tankbeurt: gemiddeld, minste en meeste, met wat dat kostte
- zoeken in het logboek op datum, station, liters, prijs, kilometerstand of notitie (meerdere woorden tegelijk)
- verbruik uitgelegd: bij een afwijkende laatste tank zoekt het Tankboek aanwijzingen in je gegevens (meetfout door een niet volle tank, seizoen, banden en bandenspanning, kilometers per dag, station, trend, oliecheck) en toont het patronen als seizoensverschil

In deze losse versie worden je tankbeurten in je browser bewaard (localStorage).

## Synchroniseren met GitHub

Open je Tankboek op GitHub Pages en klap onderaan **Synchroniseren met GitHub** open.

1. Maak een lege, **privé** repository aan voor je gegevens, bijvoorbeeld `benzine-gegevens`.
2. Maak een fine-grained token met alleen toegang tot die repository en **Contents: Read and write**.
3. Vul de repository en de token in het Tankboek in.

Je tankbeurten staan dan in `data/tankbeurten.json` in die privé-repository en zijn op al je apparaten hetzelfde.

- De token blijft alleen in de browser staan waarin je hem plakt.
- Elke wijziging maakt een commit in de gegevens-repository. Wijzigen en verwijderen werken ook tussen apparaten.
- Gebruik geen openbare repository voor de gegevens: daar kan iedereen het bestand lezen.

## Versies

Het versienummer staat bovenaan de pagina, onder de naam van de auto. Zo zie je of GitHub Pages de nieuwste versie toont.

- **1.22** (29 nov 2026): fout in "Per week en maand" hersteld: het verbruik per week en maand klopte niet als er een deeltank in zat (bijvoorbeeld 3,9 en 12,9 in plaats van ongeveer 7,6)
- **1.21** (29 nov 2026): "Verbruik uitgelegd": zoekt aanwijzingen in je eigen gegevens waarom je laatste tank meer of minder verbruikte, en patronen (seizoen, kilometers per dag, station)
- **1.20** (19 nov 2026): liters per tankbeurt (gemiddeld, minste, meeste, met kosten) en zoeken in het logboek
- **1.19** (18 nov 2026): foto van bon, pompscherm of kilometerteller vult de velden vooraf in (gratis tekstherkenning op je telefoon)
- **1.18** (11 nov 2026): notities zichtbaar in het verloop: tik op een oranje streepje, of lees de laatste notities onder de grafiek; het uitlegwolkje blijft op de telefoon staan tot je ergens anders tikt
- **1.17** (8 nov 2026): blok Banden wisselen met herinnering van O tot O (oktober tot Pasen) en kilometers per set
- **1.16** (8 nov 2026): notities in het logboek (bijvoorbeeld "banden opgepompt"), met een streepje in de grafiek en uitleg bij de tankbeurt erna
- **1.15** (8 nov 2026): in het kostenblok staat nu "Totaal uitgegeven" op een eigen regel
- **1.14** (8 nov 2026): kilometerstand invullen in plaats van de dagteller; het Tankboek rekent de gereden km uit en de stand bij eerdere tankbeurten terug
- **1.13** (6 nov 2026): bij Prijzen staat "Ik tank ongeveer" standaard op je gemiddelde aantal liters per tankbeurt
- **1.12** (6 nov 2026): aantal tankbeurten per week en per maand
- **1.11** (6 nov 2026): deeltank (niet volgetankt) telt mee bij de volgende volle tank; tabblad Prijzen met actuele Duitse tankprijzen via Tankerkönig en de netto besparing tegenover je laatste prijs
- **1.10** (6 nov 2026): overzicht per week en per maand met kilometers, kosten en verbruik
- **1.9** (6 nov 2026): onder de kerncijfers wat een volle, halve en kwart tank (45 L) kost en hoe ver je ermee komt
- **1.8** (30 okt 2026): datumvelden passen weer binnen het formulier op iPhone en iPad
- **1.7** (30 okt 2026): suggesties bij Van en Naar, alleen zoeken in Europa, route meteen opzoeken na het kiezen
- **1.6** (30 okt 2026): versienummer op de pagina
- **1.5** (30 okt 2026): formulier bovenaan, snelkeuze tankstation, tabblad Reiskosten, telefoonvriendelijk
- **1.4** (17 okt 2026): vloeistoffen (koel-, rem- en ruitensproeiervloeistof)
- **1.3** (17 okt 2026): olie verversen
- **1.2** (17 okt 2026): oliecheck
- **1.1** (14 okt 2026): synchroniseren met GitHub
- **1.0** (14 okt 2026): eerste versie van het Tankboek
