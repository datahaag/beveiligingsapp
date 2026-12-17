# Beveiligingsmodel

## Kernregel

AI adviseert, beleid beslist en een begrensde adapter voert uit. Geen enkele bronmelding of modeluitvoer mag rechtstreeks een commando worden.

## Vertrouwensgrenzen

Alle gegevens van netwerkapparaten, logbronnen, websites en AI-uitvoer worden als onbetrouwbare invoer behandeld. Ook het Windows-dashboard is geen vertrouwde snelweg naar systeemrechten: iedere opdracht wordt op de server geauthenticeerd, geautoriseerd, gevalideerd en gelogd.

## Rollen

| Rol | Voorlopige bevoegdheden |
| --- | --- |
| Lezer | Status, bevindingen en rapporten bekijken |
| Analist | Bevindingen beoordelen en annoteren |
| Beheerder | Bronnen, regels, modellen en integraties configureren |
| Actiebevoegde | Ingrijpende acties expliciet goedkeuren of terugdraaien |
| Systeemdienst | Alleen de minimaal vereiste machinebevoegdheid per module |

In een kleine installatie kan één persoon meerdere rollen hebben, maar het systeem houdt de bevoegdheden logisch gescheiden.

## Actieniveaus

1. **Observeren:** alleen event en bevinding registreren.
2. **Waarschuwen:** melding tonen of versturen zonder systeemwijziging.
3. **Voorstellen:** actie gereedzetten voor menselijke goedkeuring.
4. **Tijdelijk begrenzen:** vooraf toegestane, omkeerbare actie met automatische verlooptijd.
5. **Blokkeren:** alleen voor expliciet goedgekeurde scenario's met controle en herstelpad.

De standaardmodus voor nieuwe detecties is observeren of waarschuwen. Automatisering wordt per regel en per actie geactiveerd, niet als algemene schakelaar.

## Eisen aan acties

Een uitvoerbare actie moet:

- op een expliciete allowlist staan;
- aan een nauwkeurig doel gebonden zijn;
- een maximale duur hebben, tenzij permanent handelen bewust is goedgekeurd;
- veilig opnieuw uitvoerbaar zijn of dubbele uitvoering herkennen;
- een controle na uitvoering hebben;
- terug te draaien zijn waar de techniek dat toelaat;
- met reden, actor en resultaat in het auditlog komen.

## Bescherming van beheer en geheimen

- Geen standaardwachtwoorden of gedeelde beheeraccounts.
- Sterke authenticatie voor dashboardgebruikers.
- Wederzijdse authenticatie tussen dashboard en beheer-API.
- Geheimen in een daarvoor geschikte lokale secret store, niet in broncode of logs.
- Afzonderlijke service-identiteiten per integratie.
- Beheer-API alleen via een beperkt netwerksegment of VPN bereikbaar.
- Configuratiewijzigingen zijn versieerbaar en terug te draaien.

## Audit en privacy

Het auditlog legt vast wie of welke dienst een wijziging of actie startte, welke beleidsversie gold en wat het resultaat was. Logs bevatten zo min mogelijk persoonsgegevens en geheimen. Retentie verschilt per datatype; ruwe events hoeven niet even lang bewaard te blijven als besluiten en acties.

## Veilige foutmodi

- Een onbereikbaar AI-model levert de status `analyse niet beschikbaar`, geen kunstmatige lage risicoscore.
- Een onbereikbare integratie veroorzaakt geen eindeloze uitvoerlus.
- Bij onduidelijk doel of ontbrekend beleid wordt een actie geweigerd.
- Tijdelijke blokkades verlopen ook wanneer het dashboard uitstaat.
- Na herstel van een storing worden gemiste en dubbele events herkenbaar verwerkt.
- Een noodstop kan automatische acties uitschakelen zonder waarneming en logging uit te zetten.

## Nog uit te voeren dreigingsanalyse

Voor implementatie wordt per gegevensstroom onderzocht:

- welke aanvaller of foutbron relevant is;
- welke gegevens of functies beschermd moeten worden;
- hoe invoer kan worden vervalst of misbruikt;
- welke rechten een gecompromitteerde module heeft;
- hoe detectie, beperking en herstel plaatsvinden;
- welk restrisico bewust wordt geaccepteerd.

