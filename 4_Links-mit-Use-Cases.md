# **!!! Diese Seite wurde als Hilfsseite während der Entwicklung erstellt und enthält gegebenfalls veraltete Angaben! !!!**

Die aktuellen Use Cases bzw. Seiten und Elemente sind im Abschnitt "[Aufbau Prototyp](https://github.com/linked-swissbib/vufind/wiki/1_Aufbau-Prototyp)" aufgeführt.

# Startseite

- http://localhost/sbrd
- http://193.5.58.96/sbrd

# Autorenseite/Personenseite  = AuthorDetails
**inkl. Knowledge Card = knowledgeCard <br>
inkl. Zusatzmodule (unter Trefferliste) = similarAuthors**

- http://localhost/sbrd/Exploration/AuthorDetails?lookfor=http://data.swissbib.ch/person/51119347-fb51-37d9-ba90-af15b9b8aeff&type=AuthorForId
- http://193.5.58.96/sbrd/Exploration/AuthorDetails?lookfor=http://data.swissbib.ch/person/51119347-fb51-37d9-ba90-af15b9b8aeff&type=AuthorForId

# Themenseite = SubjectDetails 
**inkl. Knowledge Card = knowledgeCard <br>
inkl. Zusatzmodule (unter Trefferliste) = authors with similar subjects**

- http://localhost/sbrd/Exploration/subjectDetails?lookfor=http://d-nb.info/gnd/4134955-6&type=SubjectById
- http://193.5.58.96/sbrd/Exploration/subjectDetails?lookfor=http://d-nb.info/gnd/4134955-6&type=SubjectById 

# Trefferseite (in progress)

- Tabbed Search Box analog http://baselbern.swissbib.ch/
- http://localhost/sbrd/Elasticsearch/Results?lookfor=lily+braun&limit=20&sort=relevance

# Ajax für Autocomplete

## Bibliographic Resources

- http://localhost/sbrd/AJAX/JSON?q=goet&method=getACSuggestions&searcher=Solr&type=Title
- http://193.5.58.96/sbrd/AJAX/JSON?q=goet&method=getACSuggestions&searcher=Solr&type=Title

## Person / Thema

- http://localhost/sbrd/AJAX/JSON?q=theme&method=getACSuggestions&searcher=Elasticsearch
- http://193.5.58.96/sbrd/AJAX/JSON?q=theme&method=getACSuggestions&searcher=Elasticsearch

# Ajax für Refinement

## ~~Infos über einen Autor und seine Werke = getAuthor~~ (deprecated)

- http://localhost/sbrd/Ajax/Json?lookfor=http://data.swissbib.ch/person/0bac9e1d-fb46-36db-80e5-a918ab485f6f&method=getAuthor&searcher=Elasticsearch
- http://193.5.58.96/sbrd/Ajax/Json?lookfor=http://data.swissbib.ch/person/0bac9e1d-fb46-36db-80e5-a918ab485f6f&method=getAuthor&searcher=Elasticsearch

## Infos über mehrere Autoren und ihre Werke = getAuthorMulti

- http://localhost/sbrd/Ajax/Json?lookfor=http://data.swissbib.ch/person/02c3db24-5293-35a7-bd6d-c8232ad227c6&method=getAuthorMulti&searcher=Elasticsearch
- http://193.5.58.96/sbrd/Ajax/Json?lookfor=http://data.swissbib.ch/person/02c3db24-5293-35a7-bd6d-c8232ad227c6&method=getAuthorMulti&searcher=Elasticsearch
- ~~http://localhost/sbrd/Ajax/Json?lookfor=http://data.swissbib.ch/person/0bac9e1d-fb46-36db-80e5-a918ab485f6f&method=getAuthorMulti&searcher=Elasticsearch~~
- ~~http://193.5.58.96/sbrd/Ajax/Json?lookfor=http://data.swissbib.ch/person/0bac9e1d-fb46-36db-80e5-a918ab485f6f&method=getAuthorMulti&searcher=Elasticsearch~~



## Infos über mehrere Themen = getSubjectMulti

- http://localhost/sbrd/Ajax/Json?lookfor=http://d-nb.info/gnd/807888-9,http://d-nb.info/gnd/807892-0&method=getSubjectMulti&searcher=Elasticsearch
- http://193.5.58.96/sbrd/Ajax/Json?lookfor=http://d-nb.info/gnd/807888-9,http://d-nb.info/gnd/807892-0&method=getSubjectMulti&searcher=Elasticsearch