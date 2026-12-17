# Implementatiefasen

## Werkwijze

Iedere fase eindigt met aantoonbare acceptatiecriteria. Functionaliteit wordt eerst in observeerstand getest. Automatische acties volgen pas wanneer detectiekwaliteit, audit en herstel voldoende betrouwbaar zijn.

## Fase 0: ontwerp valideren

- hardware van de thin client inventariseren;
- bronnen, netwerkzones en gewenste acties inventariseren;
- dreigingsanalyse uitvoeren;
- resourcebudget en retentiebeleid bepalen;
- API- en eventcontracten vastleggen;
- keuze maken voor implementatie op host of in container per dienst.

**Gereed wanneer:** scope, vertrouwen, gegevensstromen en eerste acceptatiecriteria schriftelijk zijn goedgekeurd.

## Fase 1: fundament en waarneming

- beveiligingskern als zelfstandige dienst;
- één veilige collector;
- genormaliseerd eventmodel;
- SQLite-opslag met migratie- en back-upstrategie;
- healthstatus en auditlog;
- alleen observeren, nog geen blokkades.

**Gereed wanneer:** de thin client zelfstandig events verwerkt, herstarten overleeft en opslaglimieten respecteert.

## Fase 2: deterministische detectie

- versieerbare regelengine;
- bevindingen, ernst en bewijs;
- deduplicatie en correlatie;
- testset met normale en verdachte scenario's;
- rapportage van foutpositieven en gemiste detecties.

**Gereed wanneer:** regels reproduceerbaar dezelfde uitkomst geven en iedere bevinding naar bewijs herleidbaar is.

## Fase 3: Windows-beheer

- beveiligde beheer-API;
- WPF-dashboard voor status en bevindingen;
- rollen en authenticatie;
- configuratiewijzigingen met audit en versiebeheer;
- rapportages zonder de primaire database naar Windows te verplaatsen.

**Gereed wanneer:** uitschakelen van de Windows-pc geen effect heeft op de bewaking.

## Fase 4: lokale AI in observeerstand

- verwisselbare AI-adapter;
- één passend lokaal model na hardwaremeting;
- gestructureerde uitkomsten met modelversie en onzekerheid;
- vergelijking met vaste regels en menselijke beoordeling;
- resourcebegrenzing en afhandeling bij modeluitval.

**Gereed wanneer:** de meerwaarde en foutmarge meetbaar zijn en AI-uitval de kern niet beïnvloedt.

## Fase 5: begrensde respons

- allowlist van acties;
- beleidsengine en goedkeuringsstappen;
- één omkeerbare integratie, bijvoorbeeld een tijdelijke blokkade;
- automatische verlooptijd, verificatie en rollback;
- noodstop en herstelprocedure.

**Gereed wanneer:** acties veilig, herhaalbaar, controleerbaar en aantoonbaar terug te draaien zijn.

## Fase 6: verbreding en hardening

- extra bronnen en integraties;
- back-up- en herstelproeven;
- update- en sleutelrotatieproces;
- prestatietesten en langdurige duurtest;
- beveiligingsreview van host, containers, API en dashboard;
- plan voor migratie naar krachtigere hardware of andere database.

## Kwaliteitscriteria voor alle fasen

- unit- en integratietests per module;
- contracttests tussen processen;
- vaste testdata zonder echte geheimen;
- meetbare CPU-, RAM- en opslaglimieten;
- duidelijke foutmeldingen en healthchecks;
- geen actie zonder auditspoor;
- documentatie wordt tegelijk met het ontwerp bijgewerkt.

