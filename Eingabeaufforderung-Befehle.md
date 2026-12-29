# CMD-Befehle – Übersicht

Diese Liste enthält wichtige CMD-Befehle und administrative Windows-Befehle mit kurzer Beschreibung, logisch gruppiert für IT-Support, Diagnose und Administration.

---

## Schnellübersicht

### Benutzer, Anmeldung & Domäne

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| whoami /fqdn | Benutzer / Domäne | Gibt den vollqualifizierten Benutzerprinzipalnamen aus, z. B. `benutzername@contoso.local`. |
| echo %userdomain% | Benutzer / Domäne | Zeigt die Domäne an, zu der das aktuelle Benutzerkonto gehört. |
| echo %userdomain%\%username% | Benutzer / Domäne | Zeigt den vollständigen Anmeldenamen des aktuellen Benutzers. |
| netdom resetpwd | Benutzer / Domäne | Computerkonto-Kennwort zurücksetzen und die Vertrauensstellung zur AD-Domäne reparieren. |
| klist purge | Windows Active Directory-Domäne | Löscht alle zwischengespeicherten Kerberos-Tickets des aktuell angemeldeten Benutzers. |
| cmdkey /list | Benutzer-Anmeldeinformationen | Zeigt alle gespeicherten Windows-Anmeldeinformationen an, die über den Windows-Anmeldeinformations-Manager für den aktuell angemeldeten Benutzer hinterlegt sind. |

---

### Computername, System & Hardware

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| hostname | System | Zeigt den Namen des Computers an. |
| systeminfo | System | Zeigt detaillierte Systeminformationen wie Windows-Version, Hotfixes, RAM und BIOS-Daten an. |
| msinfo32 | System | Öffnet die grafische Systeminformationsübersicht von Windows. |
| ver | System | Zeigt die installierte Windows-Version an. |
| wmic | System | Zeigt Systeminformationen über die WMI-Schnittstelle an; veraltet, aber teils noch nützlich. |
| wmic bios get serialnumber | System / Hardware | Zeigt die Seriennummer des BIOS bzw. Geräts an. |
| driverquery | Treiber | Listet installierte Gerätetreiber und deren Status auf. |
| driverquery /v | Treiber | Zeigt detaillierte Informationen zu installierten Gerätetreibern an. |
| slmgr.vbs /rearm | Windows-Systemlizenzierung und Aktivierung | Setzt den Windows-Aktivierungs- bzw. Lizenzierungsstatus zurück und initialisiert die Aktivierungsfrist neu. |
| powercfg /batteryreport | Computername, System & Hardware | Erstellt einen HTML-Bericht über den Zustand des Laptop-Akkus. |
| sysdm.cpl | System / Computername | Öffnet die Systemeigenschaften zur Konfiguration von Computername, Domänenzugehörigkeit, Hardware und Remotezugriff. |
---

### Gruppenrichtlinien, Sicherheit & Registry

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| gpresult /r | Gruppenrichtlinien | Zeigt eine Zusammenfassung der angewendeten Gruppenrichtlinien für Benutzer und Computer an. |
| gpresult /h <Pfad\Dateiname.html> | HTML-Bericht über die angewendeten Gruppenrichtlinien | Erstellt einen vollständigen HTML-Bericht aller wirksamen Gruppenrichtlinien und speichert ihn unter C:\Cymos\result.html. Ideal zur Fehleranalyse in Active-Directory-Umgebungen. |
| secpol.msc | Sicherheit | Öffnet die lokale Sicherheitsrichtlinie, z. B. für Kennwortrichtlinien, Kontosperren und Benutzerrechte. |
| reg query | Registry | Liest Werte und Schlüssel aus der Windows-Registrierung aus. |
| reg query HKLM\SOFTWARE\Microsoft\Windows\CurrentVersion | Registry | Beispiel zum Auslesen eines Registry-Pfads unter `HKLM`. |
| gpupdate /force | Gruppenrichtlinien | Aktualisiert Gruppenrichtlinien (Group Policy) sofort für Computer und Benutzer. |
| manage-bde -status C: | Gruppenrichtlinien, Sicherheit & Registry | Zeigt den BitLocker-Verschlüsselungsstatus von Laufwerk C: an. |

---

### Systemreparatur, Integrität & Datenträger

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| bcdedit | Systemreparatur, Integrität & Datenträger | Windows-Startkonfiguration und Betriebssystempartition (osdevice) anzeigen. |
| bcdedit /enum all | Systemreparatur, Integrität & Datenträger | Zeigt alle Windows-Starteinträge und Boot-Einstellungen an. |
| bcdedit /store S:\EFI\Microsoft\Boot\BCD /enum all | Systemreparatur, Integrität & Datenträger | Liest die Boot-Konfiguration aus der angegebenen BCD-Datei. |
| bcdboot C:\Windows /s S: /f UEFI | Systemreparatur, Integrität & Datenträger | Erstellt die Windows-Startdateien auf der EFI-Partition S: neu. |
| sfc /scannow | Systemreparatur | Überprüft geschützte Systemdateien und repariert beschädigte Dateien automatisch. |
| dism /online /cleanup-image /restorehealth | Systemreparatur | Prüft und repariert das Windows-Komponentenstore-Abbild. |
| dism /image:E:\ /cleanup-image /revertpendingactions | Systemreparatur | ZMacht ausstehende Windows-Wartungsaktionen der Offline-Installation auf E: rückgängig. Zur Wiederherstellung bei Startproblemen. |
| chkdsk | Datenträger | Überprüft ein Laufwerk auf Dateisystemfehler. |
| chkdsk C: /f | Datenträger | Prüft Laufwerk `C:` und repariert gefundene Fehler. |
| diskpart | Datenträger | Startet die Verwaltung von Datenträgern und Partitionen. |
| list volume | Datenträger | Zeigt in DiskPart alle Volumes mit Laufwerksbuchstaben, Größe und Dateisystem. |
| exit | DiskPart / CMD | Beendet DiskPart. In der normalen Eingabeaufforderung schließt es das Fenster. |
| dir E:\Windows | Dateisystem | Zeigt den Inhalt des Windows-Ordners auf E:. Dient zur Prüfung des Installationspfads. |
| reagentc /info | Systemreparatur, Integrität & Datenträger | Zeigt den Status der Windows-Wiederherstellungsumgebung an. |





---

### Netzwerk – Grunddiagnose

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| ipconfig | Netzwerk | Zeigt die aktuelle IP-Konfiguration des Computers an. |
| ipconfig /all | Netzwerk | Zeigt detaillierte Netzwerkinformationen inklusive MAC-Adresse, DHCP und DNS an. |
| ipconfig /release | Netzwerk | Gibt die aktuelle vom DHCP vergebene IP-Adresse frei. |
| ipconfig /renew | Netzwerk | Fordert eine neue IP-Adresse vom DHCP-Server an. |
| ipconfig /flushdns | Netzwerk | Leert den lokalen DNS-Resolver-Cache. |
| ping <ziel> | Netzwerk | Prüft Erreichbarkeit und Antwortzeit eines Hosts per ICMP. |
| tracert <ziel> | Netzwerk | Zeigt die Route der Pakete zu einem Zielhost inklusive Hops an. |
| tracert -d 8.8.8.8 | Netzwerk | Zeigt den Netzwerkweg des Rechners bis zur IP-Adresse 8.8.8.8 (Google DNS) an. |
| pathping <ziel> | Netzwerk | Kombiniert `ping` und `tracert` und liefert zusätzliche Statistiken zu Paketverlusten. |
| nslookup <ziel> | DNS | Fragt DNS-Server ab, um Namen in IP-Adressen aufzulösen oder umgekehrt. |
| arp | Netzwerk | Zeigt oder löscht die ARP-Cache-Tabelle. |
| arp -a | Netzwerk | Listet alle bekannten IP-/MAC-Zuordnungen im ARP-Cache auf. |
| arp -d * | Netzwerk | Löscht den kompletten ARP-Cache des Windows-PCs. |
| route print | Netzwerk | Zeigt die lokale Routingtabelle und vorhandene Netzrouten an. |
| route print -4 | Netzwerk | Damit sieht man, über welche Netzwerkschnittstelle und welches Gateway Windows Daten zu bestimmten IPv4-Netzen sendet. |
| tnc | Test-NetConnection | Prüft, ob ein Netzwerkgerät erreichbar ist und ob ein bestimmter TCP-Port geöffnet ist. |
| curl -4 https://api.ipify.org | Netzwerkanalyse | Zeigt deine öffentliche IPv4-Adresse an. |
| nslookup myip.opendns.com resolver1.opendns.com | Netzwerkanalyse | Öffentliche IP-Adresse über OpenDNS abgefragt. |
| getmac /v | Netzwerk – Grunddiagnose | Zeigt MAC-Adressen und Informationen zu Netzwerkadaptern an. |
| netsh interface ipv4 show config | Netzwerk – Grunddiagnose | Zeigt die IPv4-Konfiguration aller Netzwerkadapter an. |
| nslookup -type=SRV _ldap._tcp.dc._msdcs.ad.dentteam.net 172.20.120.254 | Netzwerk–Grunddiagnose | Fragt gezielt bei einem DNS-Server die SRV-Einträge ab. |




---

### Netzwerk – Verbindungen, Ports & Freigaben

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| ncpa.cpl | Netzwerk – Verbindungen, Ports & Freigaben | Netzwerkverbindungen öffnen und Netzwerkadapter konfigurieren (IP-Adresse, DNS, DHCP). |
| netstat | Netzwerk | Zeigt aktive Netzwerkverbindungen und offene Ports an. |
| netstat -ano | Netzwerk | Zeigt alle Verbindungen inklusive PID zur Prozesszuordnung an. |
| net share | Freigaben | Zeigt freigegebene Ordner des Computers an und unterstützt deren Verwaltung. |
| net use | Freigaben | Zeigt verbundene Netzlaufwerke oder verbindet neue Netzwerkressourcen. |
| net use Z: \\Server\Freigabe | Freigaben | Verbindet das Netzlaufwerk `Z:` mit einer Freigabe. |
| net session | Freigaben | Zeigt aktive SMB-Sitzungen zu deinem Rechner an. |
| net view | Freigaben / Netzwerk | Zeigt andere Computer im Netzwerk oder Freigaben eines bestimmten Rechners an. |
| net time | Netzwerk / Zeit | Zeigt die aktuelle Uhrzeit eines entfernten Computers oder synchronisiert die Zeit. |
| net time \\server01 | Netzwerk / Zeit | Zeigt die Uhrzeit des Servers `server01` an. |
| netsh advfirewall set allprofiles state on | Windows Defender Firewall | Aktiviert die Windows Defender Firewall für alle Netzwerkprofile (Domäne, Privat und Öffentlich). |
| netsh advfirewall set allprofiles state off | Windows Defender Firewall | Deaktiviert die Windows Defender Firewall für alle Netzwerkprofile (Domäne, Privat und Öffentlich). |
| net stop dhcpserver | DHCP-Lease | DHCP-Dienst beenden |
| net start dhcpserver | DHCP-Lease | DHCP-Dienst starten |
| net stop dhcp | DHCP-Clientdienst | DHCP-Clientdienst stopen |
| net start dhcp | DHCP-Clientdienst | DHCP-Clientdienst starten |
| net config workstation | Netzwerk – Verbindungen, Ports & Freigaben | Zeigt die Konfiguration des Windows-Arbeitsstationsdienstes an. |

---

### Benutzer, Gruppen & Kontenverwaltung

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| net user | Benutzer | Listet lokale Benutzerkonten auf oder verwaltet Benutzer. |
| net user testuser /add | Benutzer | Erstellt einen neuen lokalen Benutzer mit dem Namen `testuser`. |
| net group | Gruppen / Domäne | Verwaltet globale Domänengruppen in Active Directory. |
| net localgroup | Gruppen | Verwaltet lokale Gruppen und zeigt deren Mitglieder an. |
| net user BU02 /domain | Benutzer, Gruppen & Kontenverwaltung | Zeigt Kontoinformationen eines Domänenbenutzers an. |
---

### Dienste, Prozesse & Taskverwaltung

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| tasklist | Prozesse | Listet alle aktuell laufenden Prozesse auf. |
| taskkill /PID <id> /F | Prozesse | Beendet einen Prozess anhand seiner PID; `/F` erzwingt das Beenden. |
| taskmgr | Prozesse | Öffnet direkt den Windows-Task-Manager. |
| sc query | Dienste | Zeigt den Status eines Windows-Dienstes an. |
| sc query spooler | Dienste | Zeigt den Status des Druckerspooler-Dienstes an. |
| net start | Dienste | Listet laufende Dienste auf oder startet einen bestimmten Dienst. |
| net start spooler | Dienste | Startet den Druckerspooler-Dienst. |
| net stop | Dienste | Stoppt einen Windows-Dienst. |
| net stop spooler | Dienste | Stoppt den Druckerspooler-Dienst. |

---

### Remote, Sitzungen & Terminalserver

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| query user | Remote / Sitzungen | Zeigt alle angemeldeten Benutzer auf dem System oder Server an. |
| qwinsta | Remote / Sitzungen | Zeigt RDP- bzw. Terminalserver-Sitzungen mit Status wie aktiv oder getrennt an. |
| logoff <ID> | Remote / Sitzungen | Rennt eine Benutzersitzung (z. B. RDP) auf einem lokalen oder entfernten System. |

---

### Windows-Verwaltung & grafische Systemtools

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| control | Verwaltung | Öffnet die klassische Windows-Systemsteuerung. |
| control printers | Drucker | Öffnet direkt die Druckerverwaltung bzw. Druckerübersicht. |
| printmanagement.msc | Drucker | Öffnet die erweiterte Druckerverwaltung in Windows. |
| sysdm.cpl | System | Öffnet die Systemeigenschaften, z. B. Computername, Hardware, Erweitert, Systemschutz und Remote. |
| systempropertiesadvanced | System | Öffnet direkt den Reiter **Erweitert** in den Systemeigenschaften. |
| ncpa.cpl | Netzwerk | Öffnet die Übersicht aller Netzwerkverbindungen. |
| perfmon | Monitoring | Öffnet den Leistungsmonitor zur Analyse von Systemleistung und Ressourcen. |
| control folders | Windows-Explorer | Ordneroptionen (Datei-Explorer-Optionen) öffnen. |
| slmgr /dli | Systemlizenzierung | Kurze Lizenzinformationen anzeigen |
| slmgr /dlv | Systemlizenzierung | Zeigt detaillierte Informationen zur Windows-Lizenz |
| slmgr /xrp | Systemlizenzierung | Zeigt, ob Windows dauerhaft aktiviert ist |
| slmgr /ato | Systemlizenzierung | Aktiviert Windows online |
| slmgr /ipk <Product-Key> | Systemlizenzierung | Installiert einen neuen Product Key |
| slmgr /upk | Systemlizenzierung | Deinstalliert den Product Key |
| slmgr /cpky | Systemlizenzierung | Entfernt den Product Key aus der Registry |
| wevtutil qe System /c:20 /rd:true /f:text | Windows-Verwaltung & grafische Systemtools | Zeigt die letzten 20 Einträge des Windows-Systemprotokolls an. |
| wevtutil qe Application /c:20 /rd:true /f:text | Windows-Verwaltung & grafische Systemtools | Zeigt die letzten 20 Einträge des Windows-Anwendungsprotokolls an. |
| dism /online /add-capability | Windows-Verwaltung & grafische Systemtools | Der Befehl installiert optionale Windows-Komponenten |
| DISM.exe /Online /Add-Capability /CapabilityName:Print.Management.Console~~~~0.0.1.0| Windows-Verwaltung & grafische Systemtools | Der Befehl installiert optionale Windows-Komponenten, in diesem Fall die Druckverwaltung (Print Management Console). |




---

### Herunterfahren, Neustart & Systemaktionen

| Befehl | Bereich | Kurzbeschreibung |
|--------|--------|-----------------|
| shutdown | Systemaktion | Fährt den Computer herunter, startet ihn neu oder meldet Benutzer ab. |
| shutdown /r /t 0 | Systemaktion | Startet den PC sofort neu. |
| shutdown /s /t 60 | Systemaktion | Fährt den PC in 60 Sekunden herunter. |
| wpeutil reboot | Neustart / Wiederherstellung | Startet den PC aus der Windows-PE- oder Wiederherstellungsumgebung neu. |
