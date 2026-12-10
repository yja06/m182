# M182 Auftrag: Monitoring der Endpunkte mit Wazuh

## Inhalt

1. [Worum geht es](#1-worum-geht-es)
2. [Lab-Umgebung](#2-lab-umgebung)
3. [Wazuh installieren](#3-wazuh-installieren)
4. [Agent anbinden](#4-agent-anbinden)
5. [Härtung](#5-härtung)
6. [Fazit](#6-fazit)
7. [Quellen](#7-quellen)

---
*
## 1. Worum geht es

Wazuh ist ein gratis SIEM. Auf dem System, das man überwachen will, läuft ein kleiner Agent, der seine Daten an einen zentralen Manager schickt. Im Dashboard sieht man dann an einem Ort, was auf dem System los ist.

Ich habe Wazuh aufgesetzt, den Container `hardeninglab` als Endpunkt überwacht und ihn danach gehärtet.

## 2. Lab-Umgebung

Alles läuft lokal in Docker.

| Rolle | Was |
|-------|-----|
| Wazuh zentral | Manager, Indexer, Dashboard (wazuh-docker v4.14.7) |
| Endpunkt | `hardeninglab`, Ubuntu 22.04, mit Wazuh-Agent |
| Dashboard | https://localhost, Login admin / SecretPassword |

## 3. Wazuh installieren

Wazuh gibt es fertig für Docker. Ich habe das offizielle Repo genommen.

```bash
# Kernel-Einstellung, die der Indexer braucht
docker run --rm --privileged --pid=host alpine sysctl -w vm.max_map_count=262144

# Repo holen
git clone https://github.com/wazuh/wazuh-docker.git -b v4.14.7
cd wazuh-docker/single-node

# Zertifikate erzeugen und starten
docker compose -f generate-indexer-certs.yml run --rm generator
docker compose up -d
```

Der Download ist mehrere GB gross und der Start dauert ein paar Minuten. Danach laufen drei Container und das Dashboard ist unter https://localhost erreichbar. Am Anfang steht dort, dass noch kein Agent angemeldet ist.

![Wazuh Dashboard](images/02_wazuh_dashboard.png)

## 4. Agent anbinden

Damit Wazuh den Container überwacht, muss dort der Agent laufen und den Manager kennen. Ich habe `hardeninglab` mit dem Docker-Netz des Managers verbunden und dann den Agent installiert:

```bash
curl -s https://packages.wazuh.com/key/GPG-KEY-WAZUH | gpg --no-default-keyring \
  --keyring gnupg-ring:/usr/share/keyrings/wazuh.gpg --import
echo "deb [signed-by=/usr/share/keyrings/wazuh.gpg] https://packages.wazuh.com/4.x/apt/ stable main" \
  > /etc/apt/sources.list.d/wazuh.list
apt-get update
WAZUH_MANAGER="<manager-ip>" apt-get install -y wazuh-agent
/var/ossec/bin/wazuh-control start
```

Beim ersten Versuch war der apt-Cache im Container kaputt (Hash Sum mismatch). Mit `apt-get clean`, Löschen von `/var/lib/apt/lists/*` und neuem `apt-get update` ging es.

Danach taucht der Endpunkt im Dashboard als aktiver Agent auf und Wazuh zieht gleich das Inventar (Pakete, Prozesse, Hardware).

![Agent aktiv](images/03_agent_active.png)

## 5. Härtung

Wazuh bewertet den Endpunkt automatisch nach dem CIS-Benchmark (Security Configuration Assessment). Vorher: Score **47%** (88 bestanden, 96 nicht).

![SCA vorher](images/06_sca_before.png)

Dann habe ich am Container folgende Sachen gehärtet:

1. Firewall `ufw` installiert und eingehenden Verkehr blockiert
2. Passwort-Richtlinien in `/etc/login.defs` (max 90 Tage)
3. Dateirechte auf `/etc/passwd` (644) und `/etc/shadow` (640)
4. SSH gehärtet: kein Root-Login, keine leeren Passwörter, MaxAuthTries 4
5. telnet-Client entfernt
6. geprüft, dass kein Konto ein leeres Passwort hat

Nachher: Score **48%** (89 bestanden, 95 nicht). Konkret neu bestanden sind zum Beispiel:

- telnet nicht installiert
- ufw installiert
- SSH Root-Login deaktiviert
- Rechte auf /etc/passwd und /etc/shadow
- keine leeren Passwörter in /etc/shadow

![SCA nachher](images/07_sca_after.png)

Der Gesamtscore steigt nur wenig, und das hat einen Grund: viele CIS-Checks betreffen Dinge, die es in einem Container gar nicht gibt, zum Beispiel eigene Partitionen für `/tmp` und `/var` oder Kernel-Module. Die kann man nicht erfüllen. Dazu kommt, dass neu installierte Dienste eigene Checks mitbringen. Als ich `ufw` installiert habe, kam der Check "ufw service enabled" dazu, der im Container nicht erfüllbar ist. Die einzelnen Massnahmen greifen also, nur der Prozentwert sagt wenig aus.

## 6. Fazit

Wazuh finde ich gut. Man bekommt für gratis sehr viel in einem Dashboard: Überwachung, Schwachstellen, Härtungs-Bewertung und Dateiüberwachung. Man sieht schnell, wie ein System dasteht.

Der Nachteil ist, dass es schwer ist. Die Installation braucht viel RAM und Zeit und der Indexer will extra eine Kernel-Einstellung. Das setzt man nicht mal eben nebenbei auf.

Gelernt habe ich, wie ein SIEM aufgebaut ist (Agent auf dem Endpunkt, zentraler Manager, Dashboard), was ein CIS-Benchmark ist und wie man den Härtungsgrad messen kann. Und dass Härten stark von der Umgebung abhängt. Ein Container lässt sich nicht so weit härten wie ein richtiges System.

## 7. Quellen

- Wazuh Docker Deployment: https://documentation.wazuh.com/current/deployment-options/docker/wazuh-container.html
- Wazuh Agent Installation: https://documentation.wazuh.com/current/installation-guide/wazuh-agent/index.html
- CIS Ubuntu 22.04 Benchmark: https://www.cisecurity.org/benchmark/ubuntu_linux
