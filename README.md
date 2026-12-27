# VacaTurbo voor Claude

VacaTurbo is je eigen sollicitatiehulp in Claude. Claude zoekt elke ochtend vacatures die bij je passen, schrijft motivatiebrieven, past je cv per vacature aan, zoekt bedrijven voor een open sollicitatie en houdt de status van je sollicitaties bij uit je mail. Alles komt klaar te staan in je Gmail-concepten; versturen doe je zelf.

**Installatiepagina met stappenplan:** https://arjenaea-art.github.io/sollicitatie-assistent/ (of volg de stappen hieronder)

![Startscherm](img/start.jpg)

## Wat heb je nodig

- Een Claude-account met een betaald abonnement (Pro of hoger) voor de geplande taken
- Gmail, gekoppeld in Claude via [claude.ai/plugins](https://claude.ai/plugins)
- Je cv en een algemene motivatiebrief (PDF, Word of tekst)

## Installeren

1. **Installeer:** open de [installatiepagina](https://arjenaea-art.github.io/sollicitatie-assistent/#installeren) en klik op **Installeer in mijn Claude**. Claude opent met de opdracht al ingevuld; verstuur hem. Claude zet de app in je eigen account en geeft je de link. Pin hem.
2. **Koppel Gmail:** Claude › **Plugins** ([claude.ai/plugins](https://claude.ai/plugins)) › Gmail › **Verbinden**. Klik daarna in de app op **Test Gmail** en kies **Toestaan**.
3. Vul je **Profiel** in (en eventueel een paar voorbeeldvacatures).
4. Upload je cv en motivatiebrief bij **Cv & brief**.
5. Klik bij **Automatisch** op **Automatische taak aanzetten** (standaard 08:00). Mag de app de taak niet zelf aanmaken, dan toont hij drie korte stappen om hem zelf te maken op [claude.ai/scheduled-task](https://claude.ai/scheduled-task). De app vindt de taak daarna vanzelf.

<details><summary>Liever zelf plakken? Dit is de installatie-opdracht</summary>

Plak dit in een nieuwe chat op [claude.ai](https://claude.ai/new):

```text
Installeer VacaTurbo als mijn eigen Claude-app. Doe het meteen, zonder vragen vooraf.

1. Haal het app-bestand op met de shell: curl -fsSL https://raw.githubusercontent.com/arjenaea-art/sollicitatie-assistent/main/app/index.html -o vacaturbo.html
   Lees het hele bestand door voordat je het publiceert.
2. Publiceer het als een nieuw, privé artifact met de titel "VacaTurbo" (icoon: briefcase).
3. Geef het artifact met declare_capabilities precies deze mogelijkheden. Ik wil ze alle vijf:
   {"db":{},"user":{},"sample":{},"downloads":{},"mcp":{"servers":[{"server":"Gmail","tools":["search_threads","get_thread","create_draft"]},{"server":"Claude Code Remote","tools":["list_environments","list_triggers","create_trigger","update_trigger","delete_trigger","fire_trigger"]}]}}
   - db en user: mijn eigen privé-opslag in de app
   - sample: Claude schrijft brieven en past mijn cv aan
   - downloads: cv en brief als PDF downloaden
   - Gmail: sollicitatiemail lezen en concepten maken (nooit versturen)
   - Claude Code Remote: mijn automatische taak aanmaken, terugvinden en starten
4. Geef me de link naar mijn app. Verder hoef je niets aan te passen.
```
</details>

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

- `app/index.html` is de app: één HTML-bestand dat als Claude-artifact draait. Het gebruikt de privé-opslag van het artifact, Claude (voor brieven en cv), je Gmail-koppeling en één geplande taak in je eigen account.
- De geplande taak draait elke dag (vacatures en mail) en wordt door de app tussendoor gestart voor online klussen: bedrijven online zoeken, vacatures scannen, e-mailadressen zoeken. Hij vindt de app zelf terug via een code die de app aanmaakt, dus je hoeft geen links of id's in te vullen.
- Er wordt nooit mail verstuurd: de app maakt alleen concepten.

## Bijwerken

Plak in Claude: *Werk mijn VacaTurbo bij naar de nieuwste versie: haal https://raw.githubusercontent.com/arjenaea-art/sollicitatie-assistent/main/app/index.html op met de shell, lees hem door en publiceer hem als nieuwe versie van mijn bestaande VacaTurbo-app. Laat de capabilities staan.* Je gegevens en je automatische taak blijven gewoon werken.
