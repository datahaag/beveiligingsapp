# Besluiten en open vragen

## Voorlopige architectuurbesluiten

| Nummer | Besluit | Reden | Status |
| --- | --- | --- | --- |
| ADR-001 | De thin client bevat alle noodzakelijke bewakingslogica. | Bewaking mag niet van de Windows-pc afhangen. | Aangenomen |
| ADR-002 | AI is een verwisselbare adviesdienst. | Modellen en hardware-eisen veranderen; AI mag geen onbeperkte bevoegdheid krijgen. | Aangenomen |
| ADR-003 | De regelengine en beleidsengine blijven gescheiden. | Detecteren en toestemming geven zijn verschillende verantwoordelijkheden. | Aangenomen |
| ADR-004 | SQLite is de eerste database achter een abstractie. | Eenvoudig voor één knooppunt, zonder een latere migratie onmogelijk te maken. | Aangenomen |
| ADR-005 | Het WPF-dashboard gebruikt een beveiligde API en geen directe databaseverbinding. | Rechten, validatie en audit blijven op de server afdwingbaar. | Aangenomen |
| ADR-006 | Nieuwe detecties starten in observeerstand. | Foutpositieven mogen niet direct tot verstorende acties leiden. | Aangenomen |
| ADR-007 | Acties zijn standaard tijdelijk en omkeerbaar. | Dit beperkt schade door fouten of misclassificatie. | Aangenomen |

## Open vragen vóór implementatie

### Hardware

- Welke processor en instructieset heeft de thin client?
- Is uitbreiding van RAM of SSD mogelijk?
- Is hardwareversnelling voor een lokaal model beschikbaar?
- Hoeveel gelijktijdige events worden verwacht?

### Netwerk en bronnen

- Welke router, firewall, NAS en servers moeten worden gekoppeld?
- Welke logprotocollen en API's ondersteunen deze apparaten?
- Zijn VLAN's of een apart beheernetwerk aanwezig?
- Welke systemen mogen daadwerkelijk door de app worden gewijzigd?

### Beleid

- Welke gebeurtenissen gelden als incident?
- Welke acties mogen automatisch, welke vereisen goedkeuring?
- Hoe lang mogen events, bevindingen en auditgegevens worden bewaard?
- Wie krijgt welke rol en hoe vindt hersteltoegang plaats?

### AI

- Voor welke concrete analyses is AI beter geschikt dan een vaste regel?
- Welke maximale analysetijd en geheugendruk zijn acceptabel?
- Welke taal en context moet het model begrijpen?
- Hoe worden modelupdates getest en teruggedraaid?

### Operationeel beheer

- Hoe worden Ubuntu, containers en applicaties veilig bijgewerkt?
- Waar komt een versleutelde back-up en hoe wordt herstel getest?
- Hoe worden certificaten en secrets uitgegeven en vervangen?
- Hoe ontvangt de beheerder een kritieke melding als het dashboard gesloten is?

## Besluitprocedure

Een nieuw architectuurbesluit krijgt een nummer, context, gekozen optie, alternatieven, gevolgen en status. Een aangenomen besluit wordt niet stilzwijgend gewijzigd; een opvolgend besluit vervangt het met een verwijzing en motivatie.

