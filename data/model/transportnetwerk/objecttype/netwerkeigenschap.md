<section id="informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_netwerkeigenschap" data-md-element="8028c4a8-4d64-497b-9c90-4b51dae579bc" data-md-kind="Objecttype">
<h2>Netwerkeigenschap</h2>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Netwerkeigenschap</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Netwerkeigenschap</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Type dat verschijnselen voorstelt die zich op of langs een netwerkelement bevinden. Dit type verschaft algemene eigenschappen om netwerkgerelateerde verschijnselen (netwerkeigenschappen) te associëren met de netwerkelementen.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="https://definities.geostandaarden.nl/ibro/id/begrip/netwerkeigenschap">https://definities.geostandaarden.nl/ibro/id/begrip/netwerkeigenschap</a></td>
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
<h5>Details generalisaties van Netwerkeigenschap</h5>
<table id="informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_netwerkeigenschap_generalisatie_object" data-md-element="7ecccab4-f5d3-4f74-81e2-bdab742dbd07" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Netwerkeigenschap.generalisatie-Object</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_netwerkeigenschap" data-md-ref="8028c4a8-4d64-497b-9c90-4b51dae579bc">Netwerkeigenschap</a>
</td>
</tr>
<tr data-md-field="supertype">
<th>Supertype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_kern_objecttype_object" data-md-ref="9690c259-daa2-4bb4-ae7d-c344a09aac90">Object</a>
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
<h5>Overzicht relaties van Netwerkeigenschap</h5>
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
Netwerkeigenschap <a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_netwerkeigenschap_relatiesoort_netwerkverwijzing" data-md-ref="7e97d080-8cc6-431c-b7e5-2af9531eb50f">netwerkverwijzing</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_verbindingsverwijzing" data-md-ref="2a65ab89-2e03-41bd-8f40-085749986cea">Verbindingsverwijzing</a>
[ 1..* ]
</td>
<td>
Ruimtelijke verwijzing van de netwerkgerelateerde eigenschap.</td>
</tr>
<tr>
<td>
Netwerkeigenschap <a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_netwerkeigenschap_generalisatie_object" data-md-ref="7ecccab4-f5d3-4f74-81e2-bdab742dbd07">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_kern_objecttype_object" data-md-ref="9690c259-daa2-4bb4-ae7d-c344a09aac90">Object</a>
</td>
<td>
Een fenomeen in de werkelijkheid dat direct of indirect is geassocieerd met een locatie relatief ten opzichte van de aarde.</td>
</tr>
</tbody>
</table>
</section>

<section class="notoc">
<h5>Details Relatiesoorten van Netwerkeigenschap</h5>
<section class="notoc" id="informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_netwerkeigenschap_relatiesoort_netwerkverwijzing" data-md-element="7e97d080-8cc6-431c-b7e5-2af9531eb50f" data-md-kind="Relatiesoort">
<h6>netwerkverwijzing</h6>
<p><strong>Relatiesoort netwerkverwijzing van <a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_netwerkeigenschap" data-md-ref="8028c4a8-4d64-497b-9c90-4b51dae579bc">Netwerkeigenschap</a></strong></p><table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#netwerkverwijzing</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>netwerkverwijzing</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Ruimtelijke verwijzing van de netwerkgerelateerde eigenschap.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>D2.10.1 INSPIRE Data Specifications – Base Models – Generic Network Model</td>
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
<td>1..*</td>
</tr>
<tr data-md-field="kardinaliteitRelatieBron">
<th>Kardinaliteit relatie bron</th>
<td>0..1</td>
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
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_netwerkeigenschap" data-md-ref="8028c4a8-4d64-497b-9c90-4b51dae579bc">Netwerkeigenschap</a>
</td>
</tr>
<tr data-md-field="doel">
<th>Doel</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_transportnetwerk_objecttype_verbindingsverwijzing" data-md-ref="2a65ab89-2e03-41bd-8f40-085749986cea">Verbindingsverwijzing</a>
</td>
</tr>
<tbody>
</tbody>
</table>
</section>
</section>

</section>
