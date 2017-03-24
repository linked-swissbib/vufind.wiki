# Multisearch (Elasticsearch)
[Multisearch](https://www.elastic.co/guide/en/elasticsearch/reference/2.3/search-multi-search.html) wurde implementiert, welche es erlaubt, mit einer einzigen Abfrage in mehreren "Datentypen" (also z.B. Werk und Person und Thema) nach dem gleichen Suchparameter (z.B. einer ID) zu suchen. So können zum Beispiel im Falle der Autorenseite anhand der Autoren-ID auch verknüpfte Daten abgerufen werden (z.B. Bild, Lebensdaten, Kurzbiografie).

**Wichtigste Files**
* /usr/local/vufind/httpd/module/LinkedSwissbib/src/LinkedSwissbib/Backend/Elasticsearch/DSLBuilder/Query/MultisearchQuery.php 

# Twitter typeahead (Autocomplete)
Für die Autocomplete-Funktion wird  die [Bibliothek typeahead.js von Twitter](https://twitter.github.io/typeahead.js/) verwendet.

**Wichtigste Files**
* /usr/local/vufind/httpd/themes/linkedswissbib/js/linkedswissbib/typeahead.js
* /usr/local/vufind/httpd/themes/linkedswissbib/js/jquery-ui.noautocomplete.js (angepasste jquery-ui Version ohne autocomplete wegen Konflikte zwischen twitter autocomplete und jquery-ui autocomplete)
* /usr/local/vufind/httpd/module/LinkedSwissbib/config/module.config.php

# AJAX
Ein AJAX-Controller wurde in linked.swissbib integriert, welcher es ermöglicht, Daten ohne einen kompletten Page Reload nachzuladen. Anwendung findet dieser beispielsweise in der Knowledge Card.

**Wichtige Files**
* /usr/local/vufind/httpd/module/LinkedSwissbib/src/LinkedSwissbib/Controller/AjaxController.php
* /usr/local/vufind/httpd/module/LinkedSwissbib/src/LinkedSwissbib/Backend/Elasticsearch/ESQueryBuilder.php
* /usr/local/vufind/httpd/themes/linkedswissbib/js/authordetails.js (Javascript Code ersetzt die URI durch ein Literal (Namen))

## Ajax für Autocomplete
**Bibliographic Resources (Solr)**
* Beispiel: http://193.5.58.96/sbrd/AJAX/JSON?q=goet&method=getACSuggestions&searcher=Solr&type=Title

**Person / Thema (Elasticsearch)**
* Beispiel: http://193.5.58.96/sbrd/AJAX/JSON?q=theme&method=getACSuggestions&searcher=Elasticsearch

## AJAX für Refinement

**Infos über einen Autor und seine Werke = getAuthor (deprecated)**
* Beispiel: Keine

**Infos über mehrere Autoren und ihre Werke = getAuthorMulti**
* Beispiel: http://193.5.58.96/sbrd/Ajax/Json?lookfor=http://data.swissbib.ch/person/aa23c630-97bd-358f-88eb-c1b4fb1fc629&method=getAuthorMulti&searcher=Elasticsearch

**Infos über mehrere Themen = getSubjectMulti**
* Beispiel: http://193.5.58.96/sbrd/Ajax/Json?lookfor=http://d-nb.info/gnd/807888-9,http://d-nb.info/gnd/807892-0&method=getSubjectMulti&searcher=Elasticsearch