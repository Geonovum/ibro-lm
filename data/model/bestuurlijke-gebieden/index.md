<h2 id="informatiemodel_imibro_logisch_domein_bestuurlijke_gebieden" data-md-element="e44405ab-68e8-486e-97e8-ead20621fe22" data-md-kind="Domein">Domein Bestuurlijke gebieden</h2>

<figure data-md-diagram="e9998b4a-7210-3f7f-ac14-50e851f83796">
<div data-include="data/model/bestuurlijke-gebieden/package-view.svg" data-include-format="html"><img src="data/model/bestuurlijke-gebieden/package-view.png" alt="Domein Bestuurlijke gebieden" loading="lazy"></div>
<figcaption>Domein Bestuurlijke gebieden</figcaption>
</figure>

### Objecttypen

<section id="informatiemodel_imibro_logisch_domein_bestuurlijke_gebieden_objecttype_gemeentegebied" data-md-element="51ab0be0-10b5-4462-bda3-d418b66c52a8" data-md-kind="Objecttype">
<h4>Gemeentegebied</h4>

<table style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gemeentegebied</td>
</tr>
<tr data-md-field="naam">
<th>Naam</th>
<td>Gemeentegebied</td>
</tr>
<tr data-md-field="herkomst" data-md-detail>
<th>Herkomst</th>
<td>EMSO</td>
</tr>
<tr data-md-field="definitie" data-md-definition>
<th>Definitie</th>
<td>Afgebakend gedeelte van het grondgebied van Nederland, onder zeggenschap van een openbaar lichaam met diverse bestuurlijke taken, ingesteld op basis van artikel 123 en 124 van de Grondwet, artikel 2:1 Burgerlijk Wetboek en artikel 3 van de Wet algemene regels herindeling.</td>
</tr>
<tr data-md-field="herkomstDefinitie" data-md-detail>
<th>Herkomst definitie</th>
<td>Grondwet en Gemeentewet</td>
</tr>
<tr data-md-field="begrip">
<th>Begrip</th>
<td>
<a href="http://begrippen.geostandaarden.nl/bg/id/begrip/gemeentegebied">http://begrippen.geostandaarden.nl/bg/id/begrip/gemeentegebied</a></td>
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
<h5>Details generalisaties van Gemeentegebied</h5>
<table id="informatiemodel_imibro_logisch_domein_bestuurlijke_gebieden_objecttype_gemeentegebied_generalisatie_object" data-md-element="bb2a5d3e-2693-4894-a26e-bebacfccb418" data-md-kind="Generalisatie" style="width: 100%">
<colgroup style="width: 30%"></colgroup>
<colgroup style="width: 70%"></colgroup>
<tr data-md-field="identificatie" data-md-detail>
<th>Identificatie</th>
<td>http://modellen.geostandaarden.nl/def/ibro#Gemeentegebied.generalisatie-Object</td>
</tr>
<tr data-md-field="subtype">
<th>Subtype</th>
<td>
<a class="link" href="#informatiemodel_imibro_logisch_domein_bestuurlijke_gebieden_objecttype_gemeentegebied" data-md-ref="51ab0be0-10b5-4462-bda3-d418b66c52a8">Gemeentegebied</a>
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
<h5>Overzicht relaties van Gemeentegebied</h5>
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
Gemeentegebied <a class="link" href="#informatiemodel_imibro_logisch_domein_bestuurlijke_gebieden_objecttype_gemeentegebied_generalisatie_object" data-md-ref="bb2a5d3e-2693-4894-a26e-bebacfccb418">is specialisatie van</a>
<a class="link" href="#informatiemodel_imibro_logisch_domein_kern_objecttype_object" data-md-ref="9690c259-daa2-4bb4-ae7d-c344a09aac90">Object</a>
</td>
<td>
Een fenomeen in de werkelijkheid dat direct of indirect is geassocieerd met een locatie relatief ten opzichte van de aarde.</td>
</tr>
</tbody>
</table>
</section>

</section>
