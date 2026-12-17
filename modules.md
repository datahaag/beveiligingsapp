# Modules en verantwoordelijkheden

## Module-indeling

| Module | Verantwoordelijkheid | Mag niet |
| --- | --- | --- |
| Collector Host | Collectors starten, bewaken en begrenzen | Zelf detecties of blokkades bepalen |
| Source Adapters | Brondata ophalen of ontvangen | Meer bronrechten gebruiken dan noodzakelijk |
| Event Normalizer | Valideren en omzetten naar het interne eventmodel | Brondata stilzwijgend wijzigen zonder spoor |
| Event Router | Events betrouwbaar naar afnemers sturen | Beveiligingsbeleid interpreteren |
| Rule Engine | Vaste, testbare detectieregels uitvoeren | Rechtstreeks acties uitvoeren |
| AI Adapter | Model laden en een uniforme analyse-interface aanbieden | Zelf beleid of acties bepalen |
| Finding Correlator | Gerelateerde signalen samenvoegen en bewijs koppelen | Bewijs verwijderen omdat een AI-score laag is |
| Policy Engine | Bepalen welke reactie is toegestaan | Een niet-geregistreerde actie starten |
| Action Orchestrator | Acties plannen, uitvoeren, laten verlopen en terugdraaien | Onbegrensde of niet-omkeerbare opdrachten toelaten |
| Integration Adapters | Router, firewall, NAS en andere systemen aansturen | Algemene beheeraccounts delen |
| Storage Service | Dataopslag, retentie en migraties beheren | Domeinbesluiten nemen |
| Audit Service | Kritieke handelingen onveranderbaar navolgbaar maken | Gevoelige inhoud onnodig dupliceren |
| Management API | Geautoriseerde bediening en uitlezing aanbieden | De enige plaats voor bewakingslogica zijn |
| Windows WPF Dashboard | Waarschuwingen, configuratie en rapporten tonen | Vereist zijn voor continue bewaking |
| Health Monitor | Capaciteit, storingen en afhankelijkheden bewaken | Beveiligingsincidenten verbergen als gewone storing |

## Gemeenschappelijke contracten

De exacte C#-typen worden later vastgelegd. Elk contract bevat minimaal:

### SecurityEvent

- unieke event-ID en correlatie-ID;
- bron en tijdstip van bron en ontvangst;
- eventtype en genormaliseerde kenmerken;
- classificatie van gevoelige gegevens;
- verwijzing naar ruwe brondata indien die bewaard mag worden;
- versie van het eventschema.

### Finding

- unieke bevinding-ID;
- gekoppelde events en bewijs;
- detectiebron: regel, AI of combinatie;
- ernst, betrouwbaarheid en status;
- begrijpelijke reden;
- gebruikte regel- of modelversie.

### ActionRequest

- gewenste actie en exact doel;
- aanleiding en gekoppelde bevinding;
- beleidsbesluit en vereiste goedkeuring;
- begin- en verlooptijd;
- herstelactie;
- idempotentiesleutel om dubbele uitvoering te voorkomen.

### ActionResult

- uitvoeringsstatus en tijdstippen;
- adapter en doel;
- controleerbare uitkomst;
- foutcategorie zonder geheimen te lekken;
- status van de herstelactie.

## AI-engine als verwisselbaar onderdeel

De AI-engine krijgt een smalle interface: context ontvangen en een gestructureerde analyse teruggeven. De rest van het systeem kent geen modelspecifieke prompts, bestandsformaten of runtime-details.

Een AI-resultaat bevat minimaal:

- risicoscore binnen een vast bereik;
- voorgestelde classificatie;
- korte reden op basis van aangeleverd bewijs;
- onzekerheid of betrouwbaarheid;
- modelnaam, modelversie en analysetijd;
- expliciete melding wanneer analyse niet mogelijk was.

Vrije tekst van een model wordt nooit rechtstreeks vertaald naar een systeemopdracht.

## Proces- en containergrenzen

Een eerste indeling kan bestaan uit:

1. beveiligingskern: normalisatie, regels, correlatie en beleid;
2. AI-service: modelruntime en modeladapter;
3. integratieservice: actie-adapters met beperkte rechten;
4. beheer-API;
5. opslag en onderhoud, waarbij SQLite als lokaal bestand wordt beheerd;
6. health- en auditvoorzieningen.

Niet iedere C#-module hoeft een aparte container te worden. Scheiding is vooral nodig wanneer rechten, resources, updatecyclus of storingsimpact verschillen.

