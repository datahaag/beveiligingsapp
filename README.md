# Beveiligingsplatform met lokale AI

## Doel van deze documentatie

Dit document beschrijft de basisstructuur voor een zelfstandig beveiligingsplatform. De permanente bewaking draait op een Ubuntu-thin client; een Windows 11-pc wordt alleen gebruikt voor beheer, configuratie en rapportages. Het ontwerp gaat uit van 8 GB werkgeheugen en een SSD van 128 GB.

Deze map bevat uitsluitend ontwerpdocumentatie. Er wordt nog geen software, container, database of netwerkblokkade gebouwd.

## Uitgangspunten

1. **Modulair:** iedere beveiligingsfunctie heeft een duidelijke verantwoordelijkheid en kan afzonderlijk worden ontwikkeld en getest.
2. **Hardware-onafhankelijk:** onderdelen communiceren via vaste contracten, zodat de oplossing later naar krachtigere hardware kan verhuizen.
3. **Zelfstandig:** de thin client blijft bewaken wanneer de Windows-pc uitstaat of tijdelijk niet bereikbaar is.
4. **Lokaal en privacygericht:** telemetrie en AI-analyse blijven standaard binnen het eigen netwerk.
5. **Veilig bij storingen:** een storing in AI of dashboard mag de basisbewaking niet uitschakelen.

## Systeemgrenzen

| Onderdeel | Hoofdtaak | Blijft werken zonder Windows-pc |
| --- | --- | --- |
| Ubuntu Server LTS op thin client | Bewaking, analyse, besluitvorming, opslag en uitvoering | Ja |
| Windows 11-dashboard | Beheer, onderzoek, configuratie en rapportages | Niet van toepassing |
| Router, NAS, computers en servers | Bronnen van gebeurtenissen en mogelijke uitvoerpunten | Afhankelijk van de koppeling |
| Websites en internetdiensten | Externe controlepunten en dreigingsbronnen | Alleen met internetverbinding |

## Architectuur in één oogopslag

```mermaid
flowchart LR
    S[Netwerk- en systeembronnen] --> C[Collectors]
    C --> N[Normalisatie en eventbus]
    N --> R[Regelengine]
    N --> A[Lokale AI-analyse]
    A --> R
    R --> P[Beleids- en actie-engine]
    P --> X[Firewall en gekoppelde systemen]
    N --> D[(SQLite)]
    R --> D
    P --> D
    W[Windows 11 WPF-dashboard] <--> API[Beheer-API]
    API <--> D
    API <--> P
```

De regelengine blijft de primaire, voorspelbare beveiligingslaag. De AI levert een risicoscore en toelichting, maar voert nooit zelfstandig blokkades uit. Alleen de beleids- en actie-engine mag een toegestane actie starten.

## Voorgestelde documentatiestructuur

- [Architectuur](architecture.md): componenten, informatiestromen en technische grenzen.
- [Modules](modules.md): verantwoordelijkheden en onderlinge contracten.
- [Beveiligingsmodel](security-model.md): vertrouwen, bevoegdheden en veilige acties.
- [Implementatiefasen](roadmap.md): gefaseerde ontwikkeling zonder voortijdige complexiteit.
- [Besluiten en open vragen](decisions.md): gemaakte keuzes en onderwerpen die nog onderzocht moeten worden.

## Eerste functionele scope

Een eerste versie richt zich op:

- gebeurtenissen ontvangen van geselecteerde netwerk- en systeembronnen;
- gebeurtenissen normaliseren en lokaal bewaren;
- vaste detectieregels uitvoeren;
- afwijkingen door een verwisselbare lokale AI-engine laten beoordelen;
- een menselijke beheerder waarschuwingen laten onderzoeken;
- alleen vooraf toegestane, omkeerbare acties uitvoeren;
- alle besluiten, configuratiewijzigingen en acties controleerbaar vastleggen.

## Voorlopig buiten scope

- antivirus- of EDR-functionaliteit op eindpunten;
- automatisch malware verwijderen;
- zelfstandig offensief testen of actief scannen buiten het eigen netwerk;
- een cloudafhankelijk AI-model;
- ondersteuning voor meerdere organisaties of klanten;
- hoge beschikbaarheid met meerdere servers;
- volledig automatische blokkades zonder beleidsregels, controleerbaarheid en herstelpad.

## Voorgestelde technologiegrenzen

- **Besturingssysteem:** Ubuntu Server LTS.
- **Applicatielaag:** .NET 10 LTS en C#.
- **Isolatie:** Docker voor afzonderlijke diensten waar dat operationeel voordeel geeft.
- **Opslag:** SQLite als startpunt, achter een opslaginterface.
- **AI:** afzonderlijk proces of container met een modeladapter.
- **Beheer:** beveiligde API op de thin client en een C# WPF-dashboard op Windows 11.

De technologiekeuzes zijn richtinggevend. Definitieve versies, modellen en integraties worden pas gekozen na een hardwareproef en een dreigingsanalyse.

