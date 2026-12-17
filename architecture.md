# Architectuur

## Ontwerpdoel

De thin client vormt één zelfstandig beveiligingsknooppunt. De kernfuncties mogen niet afhankelijk zijn van het Windows-dashboard, een cloudplatform of de beschikbaarheid van het AI-model.

## Logische lagen

### 1. Inname

Collectors ontvangen gebeurtenissen van goedgekeurde bronnen, bijvoorbeeld routerlogs, firewallmeldingen, NAS-auditlogs en statusinformatie van eigen servers. Iedere collector heeft minimale leesrechten en levert gebeurtenissen in hetzelfde interne formaat aan.

### 2. Normalisatie en distributie

De normalisatielaag zet brongebonden berichten om naar een gemeenschappelijk beveiligingsevent. Een lichte interne eventbus verdeelt deze events over opslag, detectie en analyse. De precieze techniek wordt later gekozen; de architectuur mag niet van één broker afhankelijk zijn.

### 3. Detectie en AI-analyse

De regelengine controleert herkenbare patronen deterministisch. De AI-engine beoordeelt aanvullende context en afwijkend gedrag. Beide produceren bevindingen; geen van beide mag rechtstreeks een firewall of eindpunt wijzigen.

### 4. Beleid en besluitvorming

De beleidsengine combineert bevindingen met expliciete regels, risicodrempels, uitzonderingen en de actuele systeemmodus. Zij maakt een actievoorstel of een toegestaan actieverzoek.

### 5. Uitvoering

Actie-adapters voeren uitsluitend acties uit die op een allowlist staan. Iedere actie heeft een doel, geldigheidsduur, reden, initiatiefnemer en herstelactie. Een mislukte of verlopen actie wordt zichtbaar in het auditlog.

### 6. Beheer

Een lokale beheer-API levert alleen geautoriseerde gegevens en opdrachten aan het Windows-dashboard. Het dashboard bevat geen noodzakelijke bewakingslogica en bewaart geen primaire beveiligingsdatabase.

## Belangrijkste informatiestroom

1. Een collector ontvangt een bronbericht.
2. De normalisatielaag valideert het bericht en maakt een beveiligingsevent.
3. Het event wordt opgeslagen en aangeboden aan de regelengine.
4. Relevante events gaan daarnaast naar de AI-engine.
5. Detecties worden samengevoegd tot een bevinding met ernst, bewijs en betrouwbaarheid.
6. De beleidsengine bepaalt of alleen een waarschuwing, menselijke goedkeuring of een automatische actie is toegestaan.
7. Een actie-adapter voert de goedgekeurde actie uit en rapporteert het resultaat.
8. Event, bevinding, besluit en resultaat blijven via één correlatie-ID herleidbaar.

## Beschikbaarheidsregels

- Zonder Windows-dashboard blijft de volledige bewakingsketen actief.
- Zonder AI-engine blijven collectors, vaste regels, opslag en toegestane basisacties actief.
- Zonder internet blijven lokale detectie, beheer binnen het LAN en lokale acties actief.
- Bij een volle of beschadigde database schakelt het systeem niet stilzwijgend door; het meldt de storing en beperkt niet-essentiële opslag.
- Na een herstart worden tijdelijke acties en hun verlooptijden gecontroleerd voordat ze opnieuw worden toegepast.

## Hardwarebudget

Het ontwerp gebruikt budgetten om te voorkomen dat één onderdeel de thin client overbelast.

| Middel | Richting voor eerste ontwerp |
| --- | --- |
| Werkgeheugen | Reserveer ongeveer 2 GB voor Ubuntu en basisdiensten; geef AI een vaste bovengrens; laat altijd veiligheidsmarge vrij. |
| Opslag | Gebruik retentie, rotatie en samenvatting; bewaar geen onbeperkte ruwe logs. |
| CPU | Geef permanente bewaking voorrang boven rapportages en AI-batchanalyse. |
| AI-model | Kies pas na meting; quantisatie en beperkte context zijn waarschijnlijk nodig op 8 GB RAM. |
| Containers | Stel per dienst CPU-, geheugen- en loglimieten in. |

Dit zijn ontwerpgrenzen, geen definitieve instellingen. De werkelijke waarden volgen uit een proef op de gekozen thin client.

## Opslagmodel op hoofdlijnen

De eerste database bevat logisch gescheiden gegevens voor:

- bronnen en apparaten;
- genormaliseerde events;
- bevindingen en bijbehorend bewijs;
- beleidsbesluiten;
- uitgevoerde en teruggedraaide acties;
- configuratieversies;
- gebruikers, rollen en sessies;
- auditregistraties;
- systeemstatus en capaciteitsmetingen.

SQLite wordt achter een repository- of opslaginterface geplaatst. Daardoor kan een latere migratie naar PostgreSQL plaatsvinden zonder detectie- en beleidslogica opnieuw te ontwerpen.

## Communicatiegrenzen

- Interne componenten gebruiken versieerbare berichten en contracten.
- De beheer-API is standaard alleen bereikbaar vanaf het beheernetwerk.
- Transport tussen Windows en Ubuntu wordt versleuteld en wederzijds geauthenticeerd.
- Geheimen staan niet in configuratiebestanden, container-images of de database in leesbare vorm.
- Externe integraties krijgen afzonderlijke adapters, time-outs en foutafhandeling.

