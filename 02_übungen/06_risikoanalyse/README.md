# Risikoanalyse

_M182 Auftrag: Risikoanalyse in einem fiktiven Unternehmensumfeld_

Ich bin IT-Sicherheitsbeauftragter in einer Firma mit etwa 50 Leuten. Ich schaue mir drei Systeme an: den Webserver mit dem Onlineshop, den Datenbankserver mit den Kundendaten und das Notebook eines Support-Mitarbeiters mit VPN.

**Kurze Legende:**

- Wahrscheinlichkeit: unvorstellbar / unwahrscheinlich / entfernt vorstellbar / gelegentlich / wahrscheinlich / häufig
- Schweregrad: unwesentlich / geringfügig / kritisch / katastrophal
- Schutzziele: C = Vertraulichkeit, I = Integrität, A = Verfügbarkeit
- Bewertung: inakzeptabel / ALARP / akzeptabel (ALARP = so tief, wie vernünftig machbar)

---

## Aufgabe 1: Risikoanalyse für drei Systeme
<img width="846" height="693" alt="image" src="https://github.com/user-attachments/assets/7dd98550-fe0b-417f-92fa-a7e692e7eb1b" />


| System | Bedrohung | Schwachstelle | Wahrscheinlichkeit | Schweregrad | Schutzziele | Bewertung |
|--------|-----------|---------------|--------------------|-------------|-------------|-----------|
| Webserver | Angriff aus dem Internet (z. B. SQL-Injection) auf den Shop | Veraltete, ungepatchte Software, fehlende Eingabeprüfung | wahrscheinlich | kritisch | C, I, A | inakzeptabel |
| Webserver | DDoS-Angriff legt den Shop lahm | Kein DDoS-Schutz, begrenzte Bandbreite | gelegentlich | kritisch | A | ALARP |
| Datenbankserver | Unbefugter Zugriff / Diebstahl von Kundendaten | Zu weit gefasste Zugriffsrechte, schwache Authentisierung | gelegentlich | katastrophal | C, I | inakzeptabel |
| Datenbankserver | Datenverlust durch Ransomware oder Ausfall | Keine oder ungetestete Backups | entfernt vorstellbar | katastrophal | A, I | inakzeptabel |
| Notebook | Verlust oder Diebstahl des Geräts | Keine Festplattenverschlüsselung, gespeicherte Zugangsdaten | gelegentlich | kritisch | C | inakzeptabel |
| Notebook | Schadsoftware (z. B. über Phishing) gelangt per VPN ins interne Netz | Fehlende Endpoint-Security, zu wenig Awareness | wahrscheinlich | kritisch | C, I, A | inakzeptabel |

---

## Aufgabe 2: Massnahmen für zwei kritische Risiken

| System | Identifiziertes Risiko | Schutzmassnahme | Erwartete Wirkung |
|--------|------------------------|-----------------|-------------------|
| Webserver | Angriff über ungepatchte Software (SQL-Injection) | Regelmässig updaten und patchen, Web Application Firewall, Eingaben prüfen | Weniger wahrscheinlich, weil bekannte Lücken zu sind |
| Datenbankserver | Diebstahl von Kundendaten | Nur nötige Zugriffsrechte, Daten verschlüsseln, Login mit MFA | Weniger wahrscheinlich, und bei Diebstahl sind verschlüsselte Daten kaum brauchbar |

---

## Aufgabe 3: Diskussion

**1. Bei welchem System ist der grösste Handlungsbedarf?**

Beim Datenbankserver. Dort liegen die Kundendaten. Wenn die geklaut werden oder weg sind, ist der Schaden am grössten: Ärger mit dem Datenschutz, schlechter Ruf, rechtliche Folgen. Der Webserver wird zwar am meisten angegriffen, aber oft nur, um an die Daten zu kommen. Darum schütze ich zuerst die Daten.

**2. Wie verändert sich das Risiko, wenn die Schwachstelle behoben ist, die Bedrohung aber bleibt?**

Die Bedrohung ist noch da, aber ohne Schwachstelle kann sie kaum etwas anrichten. Darum sinkt das Risiko, zum Beispiel von inakzeptabel auf ALARP oder akzeptabel. Ganz weg ist es nie, weil später neue Lücken kommen können. Ein Risiko gibt es nur, wenn Bedrohung und Schwachstelle zusammenkommen.

**3. Warum auch organisatorische Massnahmen, nicht nur technische?**

Weil viele Angriffe auf die Menschen zielen, zum Beispiel Phishing oder schwache Passwörter. Da nützt die beste Technik wenig, wenn die Leute nicht geschult sind oder klare Abläufe fehlen, etwa für Updates oder Backups. Technik und Organisation gehören zusammen, erst beide zusammen geben einen guten Schutz.

---
