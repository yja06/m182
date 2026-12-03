# M182 Auftrag: Monitoring der Endpunkte mit Wazuh

## Inhalt

1. [Ausgangslage](#1-ausgangslage)
2. [Lab-Umgebung](#2-lab-umgebung)
3. [Installation von Wazuh](#3-installation-von-wazuh)
4. [Endpunkt anbinden (Agent)](#4-endpunkt-anbinden-agent)
5. [Härtung des Endpunkts](#5-härtung-des-endpunkts)
6. [Was Wazuh zeigt](#6-was-wazuh-zeigt)
7. [Fazit](#7-fazit)
8. [Quellen](#8-quellen)

---

## 1. Ausgangslage

Wazuh ist eine kostenlose, quelloffene SIEM- und XDR-Plattform. Sie sammelt Logs und Sicherheitsereignisse von sogenannten Endpunkten (Server, PCs, Container) und wertet sie zentral aus. Dafür läuft auf dem Endpunkt ein kleiner Agent, der seine Daten an einen zentralen Manager schickt. Im Dashboard sieht man dann an einem Ort, was auf allen überwachten Systemen passiert.

Ziel in diesem Auftrag: Wazuh installieren, den Container `hardeninglab` als Endpunkt überwachen, ihn härten und zeigen, wie Wazuh die Härtung sichtbar macht.

## 2. Lab-Umgebung

Alles läuft lokal in Docker, im selben Setup wie die früheren Übungen.

| Rolle | Was | Details |
|-------|-----|---------|
| Wazuh zentral | Manager, Indexer, Dashboard | Single-Node-Stack aus `wazuh-docker` v4.14.7, drei Container |
| Überwachter Endpunkt | `hardeninglab` | Ubuntu 22.04, mit installiertem Wazuh-Agent v4.14 |
| Zugriff | Wazuh Dashboard | https://localhost (Login admin / SecretPassword) |

## 3. Installation von Wazuh

Wazuh gibt es als fertiges Docker-Setup. Die Installation läuft in vier Schritten.

**Schritt 1: Kernel-Einstellung setzen**

Der Wazuh-Indexer baut auf OpenSearch auf und braucht einen höheren Wert für `vm.max_map_count`.

```bash
docker run --rm --privileged --pid=host alpine sysctl -w vm.max_map_count=262144
```

**Schritt 2: Offizielles Repo klonen**

```bash
git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.7
cd wazuh-docker/single-node
```

**Schritt 3: Zertifikate erzeugen**

Die Komponenten reden verschlüsselt miteinander, dafür werden zuerst Zertifikate generiert.

```bash
docker compose -f generate-indexer-certs.yml run --rm generator
```

**Schritt 4: Stack starten**

```bash
docker compose up -d
```

Das lädt mehrere GB an Images und startet die drei Container (Manager, Indexer, Dashboard).

![Wazuh-Container laufen](images/01_wazuh_stack.png)

Danach ist das Dashboard unter https://localhost erreichbar. Nach dem Login mit `admin / SecretPassword` sieht man die Übersicht. Zu Beginn steht dort korrekt, dass noch kein Agent angemeldet ist.

![Wazuh Dashboard](images/02_wazuh_dashboard.png)

## 4. Endpunkt anbinden (Agent)

Damit Wazuh den Container `hardeninglab` überwachen kann, muss dort der Wazuh-Agent laufen und den Manager kennen.

Vorgehen:

1. Den Container `hardeninglab` mit dem Docker-Netz des Wazuh-Managers verbinden, damit er den Manager erreicht.
2. Im Container den Wazuh-Agent über das offizielle apt-Repo installieren.
3. Beim Installieren die Manager-Adresse mitgeben (`WAZUH_MANAGER`), damit sich der Agent automatisch anmeldet.
4. Den Agent starten (im Container ohne systemd mit `/var/ossec/bin/wazuh-control`).

Die wichtigsten Befehle im Container:

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  > /etc/apt/sources.list.d/wazuh.list
apt-get update
WAZUH_MANAGER="<manager-ip>" apt-get install -y wazuh-agent
/var/ossec/bin/wazuh-control start
```

Hinweis: Beim ersten Versuch war im Container der apt-Cache defekt ("Hash Sum mismatch"), darum liessen sich `curl` und `gnupg` nicht installieren. Mit `apt-get clean` und Löschen von `/var/lib/apt/lists/*` und einem neuen `apt-get update` liess sich das beheben.

Danach erscheint der Endpunkt im Dashboard als aktiver Agent.

![Agent aktiv](images/03_agent_active.png)

Wazuh zieht sofort ein Inventar vom Endpunkt: Betriebssystem, installierte Pakete, laufende Prozesse und Hardware.

![IT Hygiene / Inventar](images/05_it_hygiene.png)

## 5. Härtung des Endpunkts

Wazuh bewertet den Endpunkt automatisch nach dem CIS-Benchmark (Security Configuration Assessment, SCA). Das ist eine Liste von Härtungs-Checks. Vor der Härtung war der Stand so:

Policy CIS Ubuntu Linux 22.04 LTS Benchmark v2.0.0: **Passed 88, Failed 96, Score 47%**.

![SCA vor der Härtung](images/06_sca_before.png)

### Durchgeführte Härtungsmassnahmen

Am Container `hardeninglab` wurden folgende Massnahmen umgesetzt:

1. **Firewall aktiviert**: `ufw` installiert, eingehender Verkehr standardmässig blockiert.
2. **Passwort-Richtlinien** in `/etc/login.defs`: maximale Gültigkeit 90 Tage, minimal 1 Tag, Warnung 7 Tage vorher.
3. **Dateirechte gehärtet**: `/etc/passwd` auf 644, `/etc/shadow` auf 640, korrekte Eigentümer.
4. **SSH gehärtet**: kein Root-Login (`PermitRootLogin no`), keine leeren Passwörter, `X11Forwarding` aus, `MaxAuthTries 4`.
5. **Unsicheren Dienst entfernt**: telnet-Client deinstalliert.
6. **Prüfung auf leere Passwörter**: keine Konten ohne Passwort gefunden.

### Ergebnis nach der Härtung

Nach dem erneuten SCA-Scan: **Passed 89, Failed 95, Score 48%**.

![SCA nach der Härtung](images/07_sca_after.png)

Wichtiger als die eine Prozent im Gesamtscore sind die konkret neu bestandenen Checks. Diese waren vorher offen und sind durch die Härtung jetzt grün:

- Ensure telnet client is not installed (passed)
- Ensure ufw is installed (passed)
- Ensure sshd PermitRootLogin is disabled (passed)
- Ensure permissions on /etc/passwd are configured (passed)
- Ensure permissions on /etc/shadow are configured (passed)
- Ensure /etc/shadow password fields are not empty (passed)

Warum der Gesamtscore trotzdem nur wenig steigt: Sehr viele CIS-Checks betreffen Dinge, die in einem Container gar nicht erfüllbar sind, zum Beispiel eigene Partitionen für `/tmp` und `/var` oder Kernel-Module. Ausserdem bringen neu installierte Dienste eigene Checks mit. Als ich `ufw` installiert habe, kam zum Beispiel der Check "Ensure ufw service is enabled" dazu, der im Container ohne vollen Kernel-Zugriff nicht erfüllbar ist. Das ist eine gute Lektion: Härten ist nicht einfach ein Knopf, es hängt stark von der Umgebung ab.

Zusätzlich hat Wazuh die Änderungen an den Konfigurationsdateien über File Integrity Monitoring erfasst, weil die Dateien in `/etc` verändert wurden.

## 6. Was Wazuh zeigt

Über den einen Agent liefert Wazuh schon eine Menge an Sicht:

- **Configuration Assessment (SCA)**: Härtungsgrad nach CIS-Benchmark mit jedem einzelnen Check.
- **Vulnerability Detection**: bekannte Schwachstellen in den installierten Paketen (im Test 0 kritische, 8 hohe, 28 mittlere, 16 tiefe).
- **File Integrity Monitoring**: Änderungen an wichtigen Dateien.
- **Inventar / IT Hygiene**: Pakete, Prozesse, Netzwerk, Hardware des Endpunkts.
- **Compliance-Zuordnung**: die Ereignisse sind auf Standards wie PCI DSS und MITRE ATT&CK gemappt.

## 7. Fazit

Wazuh hat mich beeindruckt. Für eine kostenlose, quelloffene Lösung bekommt man extrem viel: zentrale Überwachung, Schwachstellen-Erkennung, Härtungs-Bewertung und Dateiüberwachung, alles in einem Dashboard. Man sieht sofort, wie ein Endpunkt sicherheitstechnisch dasteht.

Der Preis dafür ist, dass Wazuh schwer ist. Die Installation braucht viel RAM und Zeit, der Download ist gross, und der Indexer verlangt eine extra Kernel-Einstellung. Das ist nichts, was man mal eben nebenbei aufsetzt.

Gelernt habe ich vor allem drei Dinge. Erstens, wie ein SIEM grundsätzlich funktioniert: Agent auf dem Endpunkt, zentraler Manager, Auswertung im Dashboard. Zweitens, was ein CIS-Benchmark ist und wie man den Härtungsgrad eines Systems messen kann, statt nur zu raten. Und drittens, dass Härten stark von der Umgebung abhängt. Ein Container lässt sich nicht gleich weit härten wie ein vollwertiges System, weil viele Massnahmen auf Partitionen, Kernel oder echte Dienste zielen. Genau das sichtbar zu machen, ist die Stärke von Wazuh.

## 8. Quellen

- Wazuh Docker Deployment (offizielle Doku): https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html
- Wazuh Security Configuration Assessment (SCA): https://documentation.wazuh.com/current/user-manual/capabilities/sec-config-assessment/index.html
- Wazuh Agent Installation: https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html
- CIS Ubuntu Linux 22.04 LTS Benchmark: https://www.cisecurity.org/benchmark/ubuntu_linux
