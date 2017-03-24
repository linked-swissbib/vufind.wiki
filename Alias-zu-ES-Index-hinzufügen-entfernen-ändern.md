# **!!! Diese Seite wurde als Hilfsseite während der Entwicklung erstellt und enthält gegebenfalls veraltete Angaben! !!!**

# Alias zu ES Index hinzufügen/entfernen/ändern
```
curl -XPOST 'http://sb-s2.swissbib.unibas.ch:8080/_aliases' -d '{
    "actions" : [
    	{ "remove" : { "index" : "lsb", "alias" : "testsb" } },
	{ "add" : { "index" : "lsbtest2", "alias" : "testsb" } }
    ]}'

```