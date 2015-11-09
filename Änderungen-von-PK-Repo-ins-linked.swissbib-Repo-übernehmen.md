# Einleitung

Diese Seite beschreibt, wie wir Änderungen vom PK-Repo in dieses Repo übernehmen können. Allgemein gesprochen möchten wir ein cherry-pick auf ein remote repository durchführen. Annahme ist, dass wir auf der virtuellen Maschine arbeiten, welche wir auch den Studenten zur Verfügung gestellt haben.

# Einmalige Einrichtung

Auf der virtuellen Maschine wird ein neues sog. remote mit dem Namen `lsb` (zusätzlich zum bestehenden `origin`) konfiguriert:

    cd /usr/local/vufind/httpd
    git remote add lsb https://github.com/linked-swissbib/vufind.git

# Sich wiederholende Schritte