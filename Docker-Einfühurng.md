# Einführung in Docker und Praxistipps

## Einleitung

## Installation

Skript von [https://get.docker.com/](https://get.docker.com/) ausführen:

    curl -fsSL https://get.docker.com/ | sh

Docker wird über den Paketmanager deiner Distribution installiert und als Dienst eingerichtet. Den Hinweis des Skripts sich der Docker-Gruppe hinzuzufügen sollte man befolgen.

Wenn Docker korrekt installiert ist, sollte

    docker info

ein paar Informationen ausgeben. Stehen am Ende Warnings wie

    WARNING: No memory limit support
    WARNING: No swap limit support

fehlen ein paar Kernelfunktionen für spezielle Features. Dies kann man ignorieren oder sich drum kümmern. Fehlenden memory und swap limit support kann man bei debian/ubuntu durch Hinzufügen oder Erweitern der ``GRUB_CMDLINE_LINUX`` in der ``/etc/default/grub`` erreichen:

    GRUB_CMDLINE_LINUX="cgroup_enable=memory swapaccount=1"

Anschließend

    sudo update-grub2

ausführen und neustarten. Die Funktion ist oft nicht per Default aktiviert, weil sie ein wenig Performance kostet.

Docker läuft als Daemon. Als Schnittstelle dient das Unix Socket ``/var/run/docker.sock``. Es kann aber auch zusätzlich TCP mit TLS konfiguriert werden. Dies wird benötigt, wenn man auf Docker remote zugreifen möchte. ~~Als Client dient das gleiche Go Binary wie für den Server.~~

## Images

Um Docker nutzen zu können, benötigt man Images, die man ausführen kann. Entweder zieht man sich fertige Images aus dem Internet oder erzeugt selbst welche. Die Hauptquelle für Images ist [hub.docker.com](https://hub.docker.com/explore/). Diese Registry ist in Docker vorkonfiguriert. Ein einfaches

    docker pull debian:stretch-slim

zieht das neueste [Debian Stretch Image](https://hub.docker.com/_/debian/) von Docker Hub auf deinen Rechner oder Server. Mit

    docker images

kann man alle verfügbaren Images auflisten.

Das ``debian:stretch-slim`` Image könnte man jetzt schon mit

    docker run --rm -ti debian:stretch-slim /bin/bash

ausführen und eine Shell öffnen. Aber dazu später mehr. Jetzt geht es erstmal darum wie man eigene Images erzeugt.

## Wie werden Images erzeugt?

In der Regel werden Images skriptgesteuert durch ein "``Dockerfile``" erzeugt.

Ein Beispiel (Dockerfile):

    FROM debian:stretch-slim
    RUN apt-get update && apt-get install -y lolcat sysvbanner && \
        rm -r /var/lib/apt/lists/*
    COPY readme.txt /
    ENV PATH /usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games
    CMD banner `cat /readme.txt` | lolcat

Das neue Image baut auf dem Image ``debian:stretch-slim`` auf. Es wird ``lolcat`` und ``sysvbanner`` installiert, die Datei ``readme.txt`` in das Rootverzeichnis kopiert und die Umgebungsvariable ``PATH`` gesetzt. Außerdem wird mit ``CMD`` definiert welcher Befehl per default ausgeführt wird, wenn beim Start nichts weiter angegeben wird.

Liegt das ``Dockerfile`` und eine ``readme.txt`` im aktuellen Verzeichnis so kann der Build mit folgendem Befehl angestoßen werden.

    docker build --force-rm --tag demo1 .

``--force-rm`` sorgt dafür, dass falls beim Build ein Fehler auftritt, die Hilfscontainer gelöscht werden und nicht auf Platte liegen bleiben. Im Normalfall sollte man diese Option immer angeben, außer man will bewusst die Container liegen lassen damit man den Fehler analysieren kann. Die Container kann man später immer noch mit ``docker rm`` löschen. Dazu später mehr.

``--tag ...`` setzt ein Tag auf das Image. Hat schon ein anderes Image dieses Tag wird es dem Image weggenommen. Lässt man das Tag weg wird ein namenloses Image "``<none>`` erzeugt, dass man aber immer noch durch seine eindeutige Image ID identifizieren kann.

Zu Beginn des Builds werden alle Dateien inklusive Unterverzeichnis in dem sich das ``Dockerfile`` befindet zum Daemon übertragen. Sollen bestimmte Dateien ausgeschlossen werden, so kann man eine [``.dockerignore``](https://docs.docker.com/engine/reference/builder/#dockerignore-file) Datei anlegen. Das ist besonders wichtig, wenn der Transfer über das Netzwerk geht.

    docker images

sollte jetzt das Image listen.

Das Image kann mit

    docker run --rm demo1

ausgeführt werden. ``--rm`` sorgt dafür, dass der erzeugte Container nach dem Beenden gleich wieder gelöscht wird. Dazu und warum die Ausgabe nicht bunt ist später mehr.

## Layer

Mit jedem Befehl im Dockerfile der Dateioperationen ausführt, wird ein Datei Layer erzeugt.

Mit dive kann man sich die Layer von Images ansehen:

```bash
docker run --rm -it \
    -v /var/run/docker.sock:/var/run/docker.sock \
    wagoodman/dive:latest php:7.3-apache
```

Da das PHP Image auf dem Debian Image basiert, haben sie ein gemeinsames Layer. Gemeinsame Layer verbrauchen auch nur einmal Platz auf der Festplatte.

Mit jedem Layer vergrößert sich das Image. Es ist wichtig zu verstehen, dass man die Imagegröße nicht durch löschen von Dateien aus geerbten Layern verkleinert werden kann. Temporäre Dateien muss man immer im gleichen Arbeitsschritt aufräumen. Darum werden z.B. oben nach dem ``apt-get update``mit ``rm -r /var/lib/apt/lists/*`` die Paketlisten gleich im selben Schritt wieder gelöscht.

Layer schaffen außerdem die Möglichkeit Buildschritte zu cachen. Führt man den gleichen Build zweimal hintereinander aus, so wird man feststellen, dass der zweite Build sehr schnell durchläuft. Docker erkennt, dass der Build auf dem gleichen Baseimage, Quelldateien und Buildschritten besteht. Ändert man eine Zeile im ``Dockerfile``, so muss nur ab dieser Stelle der nächste Build ausgeführt werden, den Rest holt Docker aus dem Cache.
Das Wissen darum kann beim Schreiben neuer Dockerfiles viel Zeit sparen. Lang andauernde Buildschritte wie ``apt-get install ...`` lässt man möglichst am Anfang ausführen und macht Änderungen erst danach. Dateien kopiert man erst in das Image vor den Schritten von denen sie benötigt werden.

## Schnittstellen

Schnittstellen zur Außenwelt sind in erste Linie das Netzwerk und das Filesystem.

Soll im Image ein Netzwerkserver laufen, so kann man im ``Dockerfile`` mit dem ``EXPOSE`` Befehl einen oder mehrere Ports angeben auf dem der Dienst lauscht.

Benötigt der Dienst Zugriff auf das Dateisystem um Daten persistent zu halten, so sollten die benötigten Verzeichnisse "Volumes" werden. Mit dem ``VOLUME`` Befehl im ``Dockerfile`` kann dies erreicht werden.

Ein Beispiel für ``EXPOSE``und ``VOLUME`` sieht man im ``Dockerfile`` des offiziellen MySQL auf [github:mysql:5.7/Dockerfile](https://github.com/docker-library/mysql/blob/master/5.7/Dockerfile)

    EXPOSE 3306
    VOLUME /var/lib/mysql

MySQL läuft auf Port ``3306`` und speichert die Daten im Verzeichnis ``/var/lib/mysql``

Auf den Buildvorgang haben ``EXPOSE``und ``VOLUME`` keine Auswirkung. Es entstehen dadurch nur Metainformationen, die später beim Starten des Images als Container relevant sind. Dazu später mehr.

Diese Informationen kann man von dem fertigen Image auch abfragen:

    docker inspect --type image \
        -f "Ports: {{json .ContainerConfig.ExposedPorts }} 
            Volumes: {{json .ContainerConfig.Volumes }}" mysql:5.7

## Startinformationen

Vielleicht hast du im MySQL ``Dockerfile`` auch schon den neuen Befehl ``ENTRYPOINT`` gesehen:

    COPY docker-entrypoint.sh /usr/local/bin/
    ENTRYPOINT ["docker-entrypoint.sh"]
    CMD ["mysqld"]

Oben wurde schon angedeutet, dass mit ``CMD`` das Standardkommando definieren werden kann, das beim Start des Images ausgeführt wird. Oft ist es so, dass man beim Start sehr grundlegende Initalisierungen vornehmen will. Mit dem ``ENTRYPOINT`` kann man ein Skript oder Programm definieren, welches noch vor dem ``CMD`` ausgeführt wird. Das ``CMD`` selbst ist dann nur noch ein Parameter des ``ENTRYPOINT``-Skripts. Das Skript kann das ``CMD`` ignorieren oder verarbeiten. Wie man diesen Mechanismus nutzt ist freigestellt.

Beispiele:

* MySQL: [docker-entrypoint.sh](https://github.com/docker-library/mysql/blob/master/5.7/docker-entrypoint.sh)

# Container

Startet man ein Image mit ``docker run IMAGE``, so entsteht ein Container. Das zu Grunde liegende Filesystem besteht aus den Layern des Images plus einem weiteren Layer für den Container. Alle Schreiboperationen zur Laufzeit des Containers landen in diesem Layer.

## ``docker run`` Beispiele

Nocheinmal das Beispiel von oben:

    docker run --rm demo1

Das Image ``demo1`` wird ausgeführt. Da kein Daemon-Prozess gestartet wird, beendet sich der Container nach der Ausgabe durch ``lolcat``. ``--rm`` sorgt dafür, dass der Container gleich wieder inklusive des "Zusatzlayers" gelöscht wird. Die Ausgabe ist nicht farbig, weil ``lolcat`` kein pseudo-TTY vorfindet. Mit dem Parameter ``--tty`` (``-t``) können wir das aber bereitstellen:

    docker run --tty --rm demo1

Sollen Container gestartet werden bei denen Eingaben möglich sein sollen, wird ``--interactive`` (``-i``) angegeben:

    docker run --tty --interactive --rm demo1 /bin/bash

Hier wird nicht ``lolcat`` ausgeführt, sondern das angegebene Kommando ``/bin/bash``. Wir erhalten damit eine interaktive Shell. Alles was wir innerhalb dieser Shell machen geht beim Beenden verloren, da wir ``--rm`` angegeben haben.

    docker run --tty --interactive --name demo1 demo1 /bin/bash

Hier haben wir ``--rm`` weggelassen und dafür mit ``--name demo1`` dem Container einen Namen gegeben. Nach dem Beenden ist der Container weiterhin vorhanden. Mit ``docker ps --all`` können wir alle Container auflisten. ``demo1`` sollte dabei sein. Mit

    docker start --interactive demo1

können wir den Container neustarten. Änderungen die wir zuvor gemacht haben, sollten sichtbar sein.

Den Container samt Layer können wir so löschen:

    docker rm demo1

Das Image löschen wir mit

    docker rmi demo1

Nun zum Thema **Volumes**:

    docker run --rm --volume "$PWD:/workdir" debian:stretch-slim \
        /bin/bash -c "echo Hello World >> /workdir/foobar.txt"

Mit ``--volume "$PWD:/workdir"`` mounten wir das aktuelle lokale Verzeichnis in den Container als Verzeichnis ``/workdir``. Wir starten ein ``debian:stretch-slim`` Image und benutzten die ``bash`` um in die Datei ``/workdir/foobar.txt`` zu schreiben. Nach Ausführung liegt die Datei im Verzeichnis und gehört dem User ``root``, da per default alle Prozesse als root gestartet werden.

Mit Volumes haben wir also die Möglichkeit Daten in einen Container einzublenden und über die Laufzeit das Containers hinaus persistent zu halten.

Ein wichtiger Aspekt, den man jetzt noch nicht erkennt, ist die Performance. Schreiboperationen in Verzeichnisse, die als Volume gemountet sind erfolgen ungebremst. Im Gegensatz dazu sind Schreiboperationen in alle anderen Verzeichnisse - also dem Layer des Containers - bedingt durch das [Copy on write des storage drivers](https://docs.docker.com/storage/storagedriver/) langsam.
Viel IO außerhalb von Volumes ist besonders im Produktiveinsatz ein Fehler - da Ressourcenverschwendung. Der Buildprozess von Docker Images ist darum auch sehr IO intensiv. Läuft dieser auf einem Produktivserver sollte man darauf ein Auge haben. Belastet es den Server zu stark kann man mit Buildparametern ``--cpu-period``, ``-cpu-quota``, ``--memory`` und weiteren den Prozess zügeln.

Oben haben wir das Schlüsselwort ``VOLUME`` auch schon im [``Dockerfile``](https://github.com/docker-library/mysql/blob/master/5.7/Dockerfile) von MySQL gesehen. Starten wir MySQL als im Hintergrund laufenden Daemon mit:

    docker run --detach --env "MYSQL_ROOT_PASSWORD=root" --name demo-mysql mysql:5.7

So wird das Verzeichnis ``/var/lib/mysql`` automatisch zum Volume, obwohl wir hier den ``--volume`` Parameter weggelassen haben. Mit ``docker inspect`` können wir dies überprüfen:

    docker inspect -f "{{json .Mounts }}" demo-mysql

Unter ``/var/lib/docker/volumes/`` wird automatisch ein Verzeichnis dafür angelegt. Wollen wir nicht dass der Name des Volumes ein zufällig generierter Name ist, müssen wir doch den ``--volume`` Parameter angeben. Wir löschen den Container und das Volume wieder:

    docker stop demo-mysql
    VOLUME=$(docker inspect -f '{{(index .Mounts 0).Name}}' demo-mysql)
    docker rm demo-mysql
    docker volume rm $VOLUME

Beginnt der erste Teil des Volume Parameters nicht mit einem ``/`` so wird Docker unter ``/var/lib/docker/volumes/`` ein neues Volume anlegen oder wiederverwenden, wenn es schon existiert:

    docker run --detach --volume "demo-mysql-data:/var/lib/mysql" \
        --env "MYSQL_ROOT_PASSWORD=root" --name demo-mysql mysql:5.7

    docker inspect -f "{{json .Mounts }}" demo-mysql

Es ist sinnvoll seinen Volumes Namen zu geben, allein schon damit man den Überblick behält. Außerdem vereinfacht es den Umgang mit Containern. Angenommen es gab ein Update von MySQL, so kann der bestehende Container bedenkenlos gelöscht werden, da alle Daten sicher im Volume sind. Ein Update mit einer kurzen Downtime des MySQL könnte so aussehen:

    docker pull mysql:8.0 && \
    docker stop demo-mysql && \
    docker rm demo-mysql && \
    docker run --detach --volume "demo-mysql-data:/var/lib/mysql" \
        --name demo-mysql mysql:8.0 \
        --env "MYSQL_ROOT_PASSWORD=root" \
        mysqld --default-authentication-plugin=mysql_native_password

Zuerst pullen wir das neueste MySQL Image, dann stoppen und löschen wir den Container. Dann starten wir das neue Image mit dem alten Volume.

### Wie können wir auf MySQL zugreifen?

Die Auflistung der laufenden Container

    docker ps

    CONTAINER ID        IMAGE            ...      PORTS           NAMES
    b36e60015e04        mysql:8.0        ...      3306/tcp        demo-mysql
    ...                 ...              ...      ...             ...

zeigt uns in der Spalte ``PORTS`` dass MySQL auf dem TCP-Port 3306 lauscht. Eine Möglichkeit des Zugriffs ist, andere Container daran zu linken:

    docker run --rm --link demo-mysql:mysql mysql:8.0 \
        bash -c "echo 'show databases \\G' | mysql -h mysql -u root -p\${MYSQL_ENV_MYSQL_ROOT_PASSWORD}"

(Achtung: [--link](https://docs.docker.com/network/links/) ist ein legacy feature und sollte nicht mehr benutzt werden!) Wir starten ein MySQL Image, lassen es aber nicht als Server laufen, sondern übergeben ein Kommando, das wir ausführen wollen. Mit dem Parameter ``--link demo-mysql:mysql`` sagen wir Docker, dass der Container ``demo-mysql`` über das Netzwerk durch den Hostnamen ``mysql`` verfügbar sein soll. Als Beispiel führen wir hier den MySQL Client aus und listen alle Datenbanken auf. Eine Besonderheit ist die Benutzung der Umgebungsvariable ``${MYSQL_ENV_MYSQL_ROOT_PASSWORD}``. Beim Start des MySQL Containers ``demo-mysql`` haben wir mit ``--env "MYSQL_ROOT_PASSWORD=root"`` dem Container als Umgebungsvariable das root Passwort mitgegeben. Bei der Verwendung von ``--link`` werden diese Variablen automatisch übergeben. (Namenskonvention: ``[HOSTNAME]_ENV_[VARIABLE]``) Stehen in den Umgebungsvariablen sicherheitskritische Daten ist das zu beachten.

Besser ist es Container über Netzwerke zu verbinden:

    # Netzwerk erzeugen
    docker network create demo-mysql
    docker network ls

    # mysql container neu erzeugen und mit Netzwerk verbinden
    docker stop demo-mysql
    docker rm demo-mysql
    docker run --detach --volume "demo-mysql-data:/var/lib/mysql" \
        --network=demo-mysql \
        --name demo-mysql mysql:8.0 \
        mysqld --default-authentication-plugin=mysql_native_password

    # Verbinden mit einem anderen Container
    docker run --rm -ti --network=demo-mysql mysql:8.0 mysql -h demo-mysql -u root -proot

Spätestens hier setzt man Tools wie docker-compose ein um das Container Setup zu verwalten. Dazu mehr in weiterführenden Vorträgen.

Eine andere Möglichkeit sich mit MySQL zu verbinden ist, den Port im Netzwerk zu öffnen. Dazu muss man beim Start den ``--publish`` (``-p``) Parameter angeben. Wir löschen und starten den Container neu:

    docker stop demo-mysql && \
    docker rm demo-mysql && \
    docker run --publish "127.0.0.1:13306:3306" \
        --detach --volume "demo-mysql-data:/var/lib/mysql" \
        --name demo-mysql mysql:8.0 \
        mysqld --default-authentication-plugin=mysql_native_password

    docker ps

    CONTAINER ID     IMAGE          ...     PORTS                          NAMES
    b4027074848d     mysql:8.0      ...     127.0.0.1:13306->3306/tcp      demo-mysql
    ...              ...            ...     ...                            ...

``docker ps`` zeigt uns jetzt in der Spalte Ports an, dass der Container lokal (``127.0.0.1``) unter Port ``13306`` verfügbar ist. Mit MySQL Workbench oder anderen Tools sollte jetzt die Verbindung möglich sein. (Die Zugangsdaten sind root/root.)

Soll der Dienst im gesamten Netzwerk verfügbar sein, kann die IP-Adresse weggelassen oder ``0.0.0.0`` angegeben werden: ``--publish "0.0.0.0:13306:3306"``, ``-p 13306:3306``. Wird die Portnummer nicht angegeben wird ein zufälliger freier Port geöffnet.