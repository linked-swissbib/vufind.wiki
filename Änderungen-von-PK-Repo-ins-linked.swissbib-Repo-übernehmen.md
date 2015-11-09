# Einleitung

Diese Seite beschreibt, wie wir Änderungen vom PK-Repo in dieses Repo übernehmen können. Allgemein gesprochen möchten wir ein cherry-pick auf ein remote repository durchführen. Annahme ist, dass wir auf der virtuellen Maschine arbeiten, welche wir auch den Studenten zur Verfügung gestellt haben.

# Einmalige Einrichtung

## remote hinzufügen

Auf der virtuellen Maschine wird ein neues sog. remote mit dem Namen `lsb` (zusätzlich zum bestehenden `origin`) konfiguriert. Dieses entspricht dem linked-swissbib/vufind Repo:

    cd /usr/local/vufind/httpd
    git remote add lsb https://github.com/linked-swissbib/vufind.git

## Branches von lsb herunterladen

    git fetch lsb

## Neuen Branch `upstream` anlegen, welcher verknüpft ist mit linked-swissbib Branch `vfsb/linked`:

    git branch upstream lsb/vfsb/linked

# Sich wiederholende Schritte

## Verzeichnis wechseln

Ins richtige Verzeichnis wechseln:

    cd /usr/local/vufind/httpd

## Branch der Studenten auswählen:

    git checkout vfsb/linked

## Neueste Änderungen vom PK-Repo herunterladen:

    git pull

## Commit-Hash bestimmen

Commit-Hash bestimmen, welcher übernommen werden soll: Über https://github.com/htw-pk15/vufind/commits/vfsb/linked oder mit

    git log

bzw.

    git show

(Sollen mehrere Commits übernommen werden, alle notieren und im weiteren Verlauf mit dem ältesten Commit beginnen.)

## Zum Branch `upstream` wechseln

    git checkout upstream

## Neuste Änderungen vom linked-swissbib/vufind Repo beziehen

    git pull

## Cherry-picken

    git cherry-pick 1111111 # ältester commit
    git cherry-pick 2222222 # neuerer commit


    