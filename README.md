# Selenium op een Linux-server

## Wat doet dit project?

Deze repository richt een Linux-server zo in dat geüploade afbeeldingen **automatisch worden omgezet naar een anamorfose-afbeelding** en vervolgens worden geüpload naar landingpad.me.

Een anamorfose is een sterk vervormde afbeelding die pas herkenbaar wordt als je hem vanuit een bepaalde hoek bekijkt of via een spiegel of cilinder — in dit geval bedoeld om als strandtekening (anamorfose) te gebruiken.

De keten werkt zo:

1. Iemand uploadt een afbeelding via een eenvoudige Nederlandstalige uploadpagina op de server.
2. Een bewakingsprogramma (`waakhond.py`) merkt het nieuwe bestand op in de uploadmap.
3. Het programma bewerkt de afbeelding: vervagen, omzetten naar zwart-wit en een perspectieftransformatie naar een anamorfose van 646 × 1200 pixels.
4. Het resultaat wordt opgeslagen in de map `converted/` met een bestandsnaam die begint met `Z_A2000_80_`.
5. Daarna logt het programma automatisch in op landingpad.me (met een headless Chrome-browser via Selenium) en uploadt de omgezette afbeelding daar.

## Voor wie?

Voor de eigenaar van de server: dit is een persoonlijke setup voor één specifiek doel (anamorfose-afbeeldingen klaarmaken en uploaden), geen kant-en-klare installer voor algemeen gebruik.

## Bestanden

| Bestand | Wat het doet |
|---|---|
| `start` | Startpunt: haalt het installatiescript (`iniitalize.sh`) op en voert het uit. |
| `iniitalize.sh` | Maakt een gebruiker aan op de server en haalt het hoofdinstallatiescript (`strand1.sh`) op. |
| `strand1.sh` | Hoofdinstallatie: installeert onder meer Python met Selenium, Chrome en ChromeDriver, Apache met PHP en Python-bibliotheken voor beeldverwerking; plaatst de uploadpagina en de waakhond en registreert die als systemd-service. Tijdens de installatie wordt gevraagd naar de inloggegevens voor landingpad.me. |
| `upload.php` | Nederlandstalige webpagina waarmee je meerdere bestanden tegelijk kunt uploaden naar de map `uploads/`. |
| `waakhond.py` | Bewaakt de uploadmap, zet nieuwe afbeeldingen om naar een anamorfose en uploadt het resultaat automatisch naar landingpad.me. |
| `waakhond.service` | Systemd-service die `waakhond.py` automatisch start en herstart. |
| `Newer linux` | Korte aantekeningen voor een nieuwere aanpak met een Python virtual environment en chromium-chromedriver. |

## Installatie

Voer het bestand `start` uit op een (verse) Linux-server. Het installatiescript doorloopt daarna de installatie en vraagt onderweg om de inloggegevens voor landingpad.me, die op de server worden bewaard voor de automatische login.

## Let op

- De inloggegevens voor landingpad.me worden in een tekstbestand op de server bewaard. Deel de server dus niet met anderen en bewaar geen onnodige kopieën van die gegevens.
- In de installatiescripts staan vaste versies (onder meer van Chrome). Die kunnen inmiddels verouderd zijn; controleer ze als de installatie niet meer werkt.
- De uploadpagina heeft geen inlogscherm: iedereen die de pagina kan bereiken, kan bestanden uploaden. Zet de server dus niet zomaar open op internet.
