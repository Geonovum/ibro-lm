<section id="informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm" data-md-element="85b95135-0bb8-4941-b029-a2395c11625e" data-md-kind="Objecttype">
<h2>Scherm</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Scherm</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Scherm</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Lineaire constructie specifiek bedoeld om te reduceren.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/scherm">https://definities.geostandaarden.nl/ibro/id/begrip/scherm</a></td>
</tr>
<tr data-md-field="populatie">
<th>Populatie</th>
<td>Het betreft hier grotendeels de bestaande populatie scheidingen, Type geluidscherm zoals deze is opgenomen in de basisregistratie grootschalige topografie.</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tr data-md-field="indicatieAbstractObject">
<th>Indicatie abstract object</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>

<section class="notoc">
<h5>Details generalisaties van Scherm</h5>
<table id="informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm_generalisatie_constructie" data-md-element="389677f7-2a06-4a43-a3c7-e95d39f53cc1" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Scherm.generalisatie-Constructie</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm" data-md-ref="85b95135-0bb8-4941-b029-a2395c11625e">Scherm</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_kern_objecttype_constructie" data-md-ref="9df7f79a-5d4a-4913-a895-48c9c2b46a76">Constructie</a>
</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tr data-md-field="mixin">
<th>Mixin</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht attribuutsoorten van Scherm</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 25%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 18%"></colgroup>
<colgroup style="width: 7%"></colgroup>
<tbody>
<tr>
  <th>Naam</th>
  <th>Definitie</th>
  <th>Type</th>
  <th>Kard</th>
</tr>
<tr>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm_attribuutsoort_geometrie" data-md-ref="c97e4f55-f882-4fb5-93be-86f81132d3d2">geometrie</a>
</td>
<td>
Geometrische representatie van een object.</td>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Curve"> GM_Curve</a>
</td>
<td>
1</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Overzicht relaties van Scherm</h5>
<table data-md-summary style="width: 100%">
<colgroup style="width: 50%"></colgroup>
<colgroup style="width: 50%"></colgroup>
<tbody>
<tr>
  <th>Relatie</th>
  <th>Definitie</th>
</tr>
<tr>
<td>
Scherm <a class="link" href="#informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm_relatiesoort_heeft_functie" data-md-ref="cc2397a6-dcd4-4edd-adf4-f182dbbc67fa">heeftFunctie</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_functionele_ruimten_objecttype_reducering" data-md-ref="6935a7e6-3587-4d9b-80f9-fed4e3026289">Reducering</a>
[ 0..1 ]
</td>
<td>
Functie die dit object vervult.</td>
</tr>
<tr>
<td>
Scherm <a class="link" href="#informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm_generalisatie_constructie" data-md-ref="389677f7-2a06-4a43-a3c7-e95d39f53cc1">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_kern_objecttype_constructie" data-md-ref="9df7f79a-5d4a-4913-a895-48c9c2b46a76">Constructie</a>
</td>
<td>
Gebouwd object dat direct of indirect met de bodem is verbonden en bedoeld is om ter plaatse te functioneren.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details attribuutsoorten van Scherm</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm_attribuutsoort_geometrie" data-md-element="c97e4f55-f882-4fb5-93be-86f81132d3d2" data-md-kind="Attribuutsoort">
<h6>geometrie</h6>
<p><strong>Attribuutsoort geometrie van <a class="link" href="#informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm" data-md-ref="85b95135-0bb8-4941-b029-a2395c11625e">Scherm</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#geometrie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>geometrie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Geometrische representatie van een object.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Ja</td>
</tr>
<tr data-md-field="type">
<th>Type</th>
<td>
<a class="external-link" href="https://geonovum.github.io/iso-19107-datatypen/#global_class_ISO191072003Spatialschema_GM_Curve"> GM_Curve</a>
</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>1</td>
</tr>
<tr data-md-field="authentiek">
<th>Authentiek</th>
<td>Overig</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieClassificerend">
<th>Indicatie classificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="mogelijkGeenWaarde">
<th>Mogelijk geen waarde</th>
<td>Nee</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Scherm</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm_relatiesoort_heeft_functie" data-md-element="cc2397a6-dcd4-4edd-adf4-f182dbbc67fa" data-md-kind="Relatiesoort">
<h6>heeftFunctie</h6>
<p><strong>Relatiesoort heeftFunctie van <a class="link" href="#informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm" data-md-ref="85b95135-0bb8-4941-b029-a2395c11625e">Scherm</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#heeftFunctie</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>heeftFunctie</td>
</tr>
<tr data-md-field="alias">
<th>Alias</th>
<td>heeft functie</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Functie die dit object vervult.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>EMSO</td>
</tr>
<tr data-md-field="datumOpname" data-md-detail>
<th>Datum opname</th>
<td>2025-09-09</td>
</tr>
<tr data-md-field="identificerend">
<th>Identificerend</th>
<td>Nee</td>
</tr>
<tr data-md-field="indicatieMaterieleHistorie">
<th>Indicatie materiële historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="indicatieFormeleHistorie">
<th>Indicatie formele historie</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnGeldigheid">
<th>Heeft tijdlijn geldigheid</th>
<td>Ja</td>
</tr>
<tr data-md-field="heeftTijdlijnRegistratie">
<th>Heeft tijdlijn registratie</th>
<td>Ja</td>
</tr>
<tr data-md-field="kardinaliteit">
<th>Kardinaliteit</th>
<td>0..1</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..*</td>
</tr>
<tr data-md-field="unidirectioneel">
<th>Unidirectioneel</th>
<td>Ja</td>
</tr>
<tr data-md-field="aggregatietype">
<th>Aggregatietype</th>
<td>Geen</td>
</tr>
<tr data-md-field="authentiek">
<th>Authentiek</th>
<td>Overig</td>
</tr>
<tr data-md-field="indicatieAfleidbaar">
<th>Indicatie afleidbaar</th>
<td>Nee</td>
</tr>
<tr data-md-field="mogelijkGeenWaarde">
<th>Mogelijk geen waarde</th>
<td>Nee</td>
</tr>
<tr data-md-field="bron">
<th>Bron</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_overige_constructies_objecttype_scherm" data-md-ref="85b95135-0bb8-4941-b029-a2395c11625e">Scherm</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_functionele_ruimten_objecttype_reducering" data-md-ref="6935a7e6-3587-4d9b-80f9-fed4e3026289">Reducering</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
