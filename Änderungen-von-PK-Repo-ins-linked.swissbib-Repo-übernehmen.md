# Einleitung

Diese Seite beschreibt, wie wir Änderungen vom PK-Repo in dieses Repo übernehmen können. Allgemein gesprochen möchten wir ein cherry-pick auf ein remote repository durchführen. Annahme ist, dass wir auf der virtuellen Maschine arbeiten, welche wir auch den Studenten zur Verfügung gestellt haben.

Die Anleitung ist unterteilt in zwei Schritte:

1. Einmalige Einrichtung: Diese müssen nur einmal pro VM durchgeführt werden.
2. Sich wiederholende Schritte: Diese müssen für jede Änderung, welche übernommen werden soll, wiederholt werden.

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

    git cherry-pick -n -x 1111111 # ältester commit zuerst

- `-n` : Commit nicht sofort ausführen
- `-x` : Commit-Hash, welcher cherry-picked wurde, in der Commit-Nachricht notieren

Falls eine Fehlermeldung im Stil von `error: could not apply 1111111...` auftritt, konnte der cherry-pick nicht fehlerfrei durchgeführt werden, da eine oder mehrere Dateien bereits im linked-swissbib/vufind Repo geändert wurden. In diesem Fall müssen Merge-Konflikte (gemäss separater Anleitung) aufgelöst werden.

Mit dem Befehl

    git status

werden unter `both modified:` die betroffenen Dateien aufgelistet.

Alternativ kann der cherry-pick abgebrochen werden mit:

    git cherry-pick --abort

Dateien, welche durch den cherry-pick Versuch geändert wurden, können mit

    git reset HEAD dateiname

zurückgesetzt werden. Welche Dateien betroffen sind, zeigt der folgende Befehl:

git status

## Änderungen committen

    git commit

## Änderungen pushen

    git push lsb HEAD:vfsb/linked

## Cherry-Picken weiterer Commits

Sofern mehr als ein Commit cherry-picked werden soll, nochmals zum Befehl `git cherry-pick` zurückkehren und die Schritte wiederholen.

## Wechsel zum vfsb/linked Branch

    git checkout