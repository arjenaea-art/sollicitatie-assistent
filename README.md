# Sollicitatie-assistent voor Claude

Je eigen sollicitatie-assistent in Claude. Claude zoekt elke ochtend vacatures die bij je passen, schrijft motivatiebrieven, past je cv per vacature aan, zoekt bedrijven voor een open sollicitatie en houdt de status van je sollicitaties bij uit je mail. Alles komt klaar te staan in je Gmail-concepten; versturen doe je zelf.

**Installatiepagina met stappenplan:** https://arjenaea-art.github.io/sollicitatie-assistent/

![Startscherm](img/start.jpg)

## Wat heb je nodig

- Een Claude-account met een betaald abonnement (Pro of hoger) voor de geplande taken
- Gmail, gekoppeld in Claude via [claude.ai/plugins](https://claude.ai/plugins)
- Je cv en een algemene motivatiebrief (PDF, Word of tekst)

## Installeren

1. Open een nieuwe chat op [claude.ai](https://claude.ai/new) en plak de installatie-opdracht van de [installatiepagina](https://arjenaea-art.github.io/sollicitatie-assistent/#installeren). Claude zet de app als jouw eigen artifact klaar en geeft je de link.
2. Koppel Gmail: Claude › Plugins › Gmail › Verbinden. Klik daarna in de app op **Test Gmail**.
3. Vul je **Profiel** in (en eventueel een paar voorbeeldvacatures).
4. Upload je cv en motivatiebrief bij **Cv & brief**.
5. Zet bij **Automatisch** de dagelijkse check aan (standaard 08:00).

## Functies

- **Dagelijks vacatures** op basis van je profiel en voorbeeldvacatures, met een melding op je telefoon
- **Motivatiebrief schrijven** per vacature, op basis van je eigen algemene brief
- **Cv aanpassen** per vacature, subtiel en zonder dingen te verzinnen; je basis-cv pas je zelf aan of laat je Claude aanpassen
- **Bedrijven zoeken** met filters (afstand, type werkgever, grootte, sector), met uitleg per bedrijf
- **Vacatures scannen** bij een bedrijf
- **Open sollicitatie**: Claude zoekt het e-mailadres en zet de mail met je cv als bijlage in je Gmail-concepten
- **Status bijhouden** uit je verstuurde en ontvangen mail
- Cv en brief downloaden als PDF

## Hoe het werkt

- `app/index.html` is de app: één HTML-bestand dat als Claude-artifact draait. Het gebruikt de privé-opslag van het artifact, Claude (voor brieven en cv), je Gmail-koppeling en geplande taken in je eigen account.
- De app maakt twee geplande taken: **dagelijkse check** (vacatures en mail) en **online klussen** (bedrijven online zoeken, vacatures scannen, e-mailadressen zoeken). Die laatste start alleen als je in de app iets vraagt.
- Er wordt nooit mail verstuurd: de app maakt alleen concepten.

## Bijwerken

Plak in Claude: *Werk mijn Sollicitatie-assistent bij naar de nieuwste versie van https://github.com/arjenaea-art/sollicitatie-assistent: haal app/index.html opnieuw op, vervang `__SLUG__` en `__URL__` door de slug en link van mijn bestaande app, en publiceer het als nieuwe versie van die app. Laat de capabilities staan.* Je gegevens blijven bewaard.
