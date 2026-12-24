# Anleitung - Dekodierung vom PLB-Funksignal

## Einleitung
Jeder Berggänger, jede Berggängerin sollte in der Schweiz für das Absetzen von einem Notruf in einem Funkloch einen PLB griffbereit haben. Siehe: <https://de.wikipedia.org/wiki/Notruf#Notruf_per_Satellitenkommunikation>

Über die regulatorischen Anforderungen zum Einsatz eines PLB in der Schweiz informiert die Schweizer Funkbehörde BAKOM auf der Webseite: <https://www.bakom.admin.ch/de/notfunk-in-der-schweiz-161300-mhz-sowie-die-verwendung-von-plb>  
  
Jeder PLB mit einem GNSS-Empfänger unterstützt einen kurzen und einen langen Selbsttest. Beide Selbstests werden über eine Testtaste gestartet. Beim kurzen Selbsttest sendet der PLB ein Testsignal ohne Standortangabe. Beim langen Selbsttest (GNSS-Test) sendet der PLB ein Testsignal mit Standortangabe. Das Testsignal wird als Funksignal vom PLB im Frequenzbereich von 406.0 bis 406.1 MHz gesendet.

Am Ende vom Selbsttest meldet der PLB optisch, mit Blinksignalen, ob der Selbsttest erfolgreich war oder ob der PLB einen Defekt aufweist. Wer dieser Rückmeldung nicht traut, ist hier richtig: Diese Anleitung beschreibt, wie man das vom PLB auf der Frequenz von 406 MHz gesendete Funksignal aufzeichnet und dekodiert.  

Für die Aufzeichnung vom PLB-Signal wird ein Laptop, ein PlutoSDR (offizielle Bezeichnung: ADALM-PLUTO) und ein USB-Kabel zwischen Laptop und PlutoSDR benötigt. Einen Überblick über den PlutoSDR bietet die Webseite:     
  
https://www.analog.com/en/resources/evaluation-hardware-and-software/evaluation-boards-kits/adalm-pluto.html
  
Für die Einrichtung vom PlutoSDR wird ein Linux-Rechner benötigt. Für die Dekodierung vom PLB-Funksignal wird ein Linux-Rechner benötigt.   

Diese Anleitung wurde für SUSE Linux Enterprise Desktop 15 Service Pack 7 (SLED15 SP7) geschrieben.  

Diese Anleitung wurde für das PLB-Modell FastFind 220 vom Hersteller McMurdo geschrieben. Zum Schutz der Batterie darf beim McMurdo FastFind 220 der lange Selbsttest (GNSS-Test) nur maximal 10x gestartet werden. Der lange Selbsttest sollte bei diesem PLB-Modell einmal pro Jahr gestartet werden.   

Alle Angaben in dieser Anleitung zum PLB sollten auch sinngemäss auf alle EPIRB und ELT angewendet werden können.  
  
## Lesehinweise

``#`` => Befehlseingabe im Terminal (Bash) mit normalen Benutzerrechten (Benutzer: foo). Keine root-/Administratorrechte!  
``£``	=\> Befehlseingabe im Terminal (Bash) als Benutzer root. Mit Administratorrechten!  
``$`` =\> Befehlseingabe auf der Konsole vom PlutoSDR  
  
``~``	=\> Heimverzeichnis vom aktuellen Benutzer (/home/foo)  
``...``	=\> Keine relevanten Informationen

## Maia SDR
Maia SDR ist eine Funkspektrum-Analyser-Software, welche auf dem FPGA vom PlutoSDR läuft.  
  
<https://maia-sdr.org>  
  
Diese Anleitung ergänzt die offizielle Installationsanleitung von Maia SDR:  
  
<https://maia-sdr.org/installation/>  
  
### Installation von Maia SDR
#### Vorbereitung
- Neustes Firmware-ZIP-Archiv herunterladen (z.B. plutosdr-fw-maia-v0.8.0.zip)  
  
	<https://github.com/maia-sdr/plutosdr-fw>  
  
- ZIP-Archiv entpacken  
- PlutoSDR mit einem USB-Kabel direkt mit dem PC verbinden.  

#### Maia SDR auf dem FPGA installieren
- Die Datei "pluto.frm" ins oberste Verzeichnis vom USB-Massenspeicher des PlutoSDR kopieren.  
- Einhängpfad vom USB-Massenspeichers des PlutoSDR feststellen:  
    
  ```
  £ lsblk
  ```
  
- USB-Massenspeicher vom PlutoSDR aushängen  
  
  ```
  £ eject /dev/sdb1
  ```
  
- Sofort nach dem Aushängen beginnt der PlutoSDR mit dem Firmware-Update. Das Firmware-Update kann bis zu 5 Minuten dauern.
  
  > Während dem Firmware-Update keinesfall das USB-Kabel ausziehen!
  
- Wenn das Firmware-Update abgeschlossen ist, wird der USB-Massenspeicher vom PlutoSDR wieder eingebunden. 
  
- Auf dem USB-Massenspeicher vom PlutoSDR befindet sich im obersten Verzeichnis die Datei ``info.html``. Diese HTML-Datei im Webbrowser öffnen und den Inhalt kontrollieren.

#### Konsolenzugriff auf den PlutoSDR
- Software für den Konsolenzugriff auf den PlutoSDR installieren:  
  
  ```
  # zypper install minicom-lang
  ``` 
  
- Benutzer zur Gruppe ``dialout`` hinzufügen.  
- Kontrollieren, ob der Konsolenzugriff auf den PlutoSDR möglich ist:
  
    ```  
	# groups
	users dialout

	# ls -alh /dev/ttyACM0
	crw-rw---- 1 root dialout 166, 0 12. Jan 21:50 /dev/ttyACM0
    ```
	
- Konsolenzugriff auf den PlutoSDR starten:
  
	```
    # minicom --noinit -b 115200 -D /dev/ttyACM0
    	  
	pluto login:  root  
	Password:     analog
    ```

#### Ethernet-Netzwerkanschluss vom PlutoSDR konfigurieren
Der vom PlutoSDR über das USB-Kabel bereit gestellte Ethernet-Netzwerkanschluss muss korrekt konfiguriert werden.  
  
Der Ethernet-Netzwerkanschluss vom PlutoSDR lässt sich über den USB-Massenspeicher vom PlutoSDR konfigurieren.   
   
Dazu muss im obersten Verzeichnis vom USB-Massenspeicher des PlutoSDR die Konfigurationsdatei ``config.txt`` mit einem Texteditor geöffnet und angepasst werden.  
  
Es sind die Konfigurationsblöcke ``[NETWORK]`` und ``[SYSTEM]`` für den Ethernet-Netzwerkanschluss anzupassen.  
  
Zum Beispiel:

```
# Analog Devices PlutoSDR Rev.B (Z7010-AD9363)
# Device Configuration File
#   1. Open with an Editor
#   2. Edit this file
#   3. Save this file on the device USB drive
#   4. Eject the device USB Drive
# Doc: https://wiki.analog.com/university/tools/pluto/users/customizing

[NETWORK]
hostname = pluto
ipaddr = 192.168.2.1
ipaddr_host = 192.168.2.10
netmask = 255.255.255.0

[WLAN]
ssid_wlan = 
pwd_wlan = 
ipaddr_wlan = 

[USB_ETHERNET]
ipaddr_eth = 
netmask_eth = 255.255.255.0

[SYSTEM]
xo_correction = 
udc_handle_suspend = 0
# USB Communication Device Class Compatibility Mode [rndis|ncm|ecm]
usb_ethernet_mode = ncm

[ACTIONS]
diagnostic_report = 0
dfu = 0
reset = 0
calibrate = 0
```

Im abgebildeten Beispiel wird dem PlutoSDR die IP-Adresse ``192.168.2.1`` vergeben. Der PC erhält die IP-Adresse ``192.168.2.10``. Eingesetzt wird das moderne, standardisierte Ethernet-über-USB-Kommunikationsprotokoll NCM.  
  
Nach dem Speichern der Ethernet-Netzwerkanschluss-Konfigurationsänderungen muss der USB-Massenspeicher ausgeworfen werden, damit die Änderungen übernommen werden:
  
- Einhängpfad vom USB-Massenspeichers des PlutoSDR feststellen:
  
  ```
  £ lsblk
  ```
  
- USB-Massenspeicher vom PlutoSDR aushängen:
  
  ```
  £ eject /dev/sdb1
  ```

- Nachdem der USB-Massenspeicher vom PlutoSDR wieder eingehängt ist, muss auf dem PC kontrolliert werden, ob die Vergabe der Gerätenummer für den Ethernet-Netzwerkanschluss vom PlutoSDR korrekt erfolgt:  
  
  ```
  # ip link show
  => eth1:
  ```
  
- Allenfalls muss auf dem PC in der Konfigurationsdatei ``/etc/udev/rules.d/70-persistent-net.rules`` die Vergabe der Gerätenummer für die MAC-Adresse vom PlutoSDR korrigiert werden. Zum Beispiel:  
  
  ```	
  # USB device 0xaaaa:0xbbbb (usb)
  SUBSYSTEM=="net", ACTION=="add", DRIVERS=="?*", ATTR{address}=="AA:BB:CC:DD:EE:FF", ATTR{dev_id}=="0x0", ATTR{type}=="1", KERNEL=="eth*", NAME="eth1"
  ```
  
- IP-Adresse vom PlutoSDR (auf dem PlutoSDR) kontrollieren:  
  
  ```
  $ ip addr show
  => usb0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc pfifo_fast qlen 1000
    link/ether 00:05:f7:2e:fc:0e brd ff:ff:ff:ff:ff:ff
    inet 192.168.2.1/24 scope global usb0
  ```

- IP-Adresse vom PC (für die USB-Ethernet-Netzwerkverbindung) kontrollieren:
  
  ```
  # ip addr show
  => eth1: ... mtu 1500 ... state UP ...
    link/ether 00:e0:22:44:4a:93 brd ff:ff:ff:ff:ff:ff
    altname ...
    inet 192.168.2.10/24 brd 192.168.2.255 scope global dynamic noprefixroute eth1
  ```

#### Linux-Kernel vorbereiten für Maia SDR
Für Maia SDR wird das Kernelmodul uio_pdrv_genirq benötigt. Damit der Linux-Kernel dieses Kernelmodul automatisch lädt, müssen die Bootparametern angepasst werden:  
  
- Bootparametern anpassen (Befehl von hinten nach vorne markieren und dann mit ``<Copy-Paste>`` ins PlutoSDR-Konsolenfenster übernehmen):

  ```  
  $ fw_setenv ramboot_verbose 'adi_hwref;echo Copying Linux from DFU to RAM... && run dfu_ram;if run adi_loadvals; then echo Loaded AD936x refclk frequency and model into devicetree; fi; envversion;setenv bootargs console=ttyPS0,115200 maxcpus=${maxcpus} rootfstype=ramfs root=/dev/ram0 rw earlyprintk clk_ignore_unused uio_pdrv_genirq.of_id=uio_pdrv_genirq uboot="${uboot-version}" && bootm ${fit_load_address}#${fit_config}'
  
  $ fw_setenv qspiboot_verbose 'adi_hwref;echo Copying Linux from QSPI flash to RAM... && run read_sf && if run adi_loadvals; then echo Loaded AD936x refclk frequency and model into devicetree; fi; envversion;setenv bootargs console=ttyPS0,115200 maxcpus=${maxcpus} rootfstype=ramfs root=/dev/ram0 rw earlyprintk clk_ignore_unused uio_pdrv_genirq.of_id=uio_pdrv_genirq uboot="${uboot-version}" && bootm ${fit_load_address}#${fit_config} || echo BOOT failed entering DFU mode ... && run dfu_sf'
  
  $ fw_setenv qspiboot 'set stdout nulldev;adi_hwref;test -n $PlutoRevA || gpio input 14 && set stdout serial@e0001000 && sf probe && sf protect lock 0 100000 && run dfu_sf;  set stdout serial@e0001000;itest *f8000258 == 480003 && run clear_reset_cause && run dfu_sf; itest *f8000258 == 480007 && run clear_reset_cause && run ramboot_verbose; itest *f8000258 == 480006 && run clear_reset_cause && run qspiboot_verbose; itest *f8000258 == 480002 && run clear_reset_cause && exit; echo Booting silently && set stdout nulldev; run read_sf && run adi_loadvals; envversion;setenv bootargs console=ttyPS0,115200 maxcpus=${maxcpus} rootfstype=ramfs root=/dev/ram0 rw quiet loglevel=4 clk_ignore_unused uio_pdrv_genirq.of_id=uio_pdrv_genirq uboot="${uboot-version}" && bootm ${fit_load_address}#${fit_config} || set stdout serial@e0001000;echo BOOT failed entering DFU mode ... && sf protect lock 0 100000 && run dfu_sf'
  ```
  
- Damit die neuen Bootparametern übernommen werden, muss der PlutoSDR neu gestartet werden:
  
  ```
  $ reboot
  ```
  
- Übernahme der neuen Bootparametern kontrollieren:
  
  ```
  $ fw_printenv |grep -i uio
	ramboot_verbose=...
	qspiboot_verbose=...
	qspiboot=...
  ```
	
#### Konfiguration des Analog-Digital-Wandlers (ADC)
PlutoSDR ist mit 2 verschiedenen Modellen vom Analog-Digital-Wandler (ADC) erhältlich:  
  
- AD9363 mit 20 MHz Bandbreite und einem Funkspektrum von 325 bis 3800 MHz  
- AD9364 mit 56 MHz Bandbreite und einem Funkspektrum von  70 bis 6000 MHz  
  
Welcher Analog-Digital-Wandler tatsächlich im PlutoSDR verbaut ist, lässt sich nur mit einem Öffnen des Gehäuses feststellen.  

Wenn der AD9363 verbaut ist, muss folgende Konfiguration vom PlutoSDR übernommen
werden:  
  
  ```
  $ fw_setenv attr_name
  $ fw_setenv attr_val
  $ fw_setenv mode 1r1t
  $ fw_setenv compatible ad9363
  ```
  
Wenn der AD9364 verbaut ist, muss folgende Konfiguration vom PlutoSDR übernommen werden:    
  
  ```
  $ fw_setenv attr_name compatible
  $ fw_setenv attr_val ad9364
  $ fw_setenv mode 1r1t	
  $ fw_setenv compatible ad9364
  ```
	
Nach dem Setzen der neuen Konfigurationsparameter muss der PlutoSDR neu gestartet werden:  
  
  ```
  $ reboot
  ```
  	
Danach sind die neuen Konfigurationsparameter zu kontrollieren:  
  
  ```
  $ fw_printenv attr_name attr_val mode compatible
  ```

### Aufzeichnen vom PLB-Funksignal
--------------------------------------------------------------------------------
Während dem Selbsttest sendet der PLB ein Testsignal aus. Dieses Testsignal ist mit dem PlutoSDR und der Spezialfirmware MAIA-SDR aufzuzeichnen.  
  
Im Webbrowser (Firefox ESR) die Spektrumanalyser-Webseite von Maia-SDR aufrufen:  
  
<http://192.168.2.1:8000>

Zur Erinnerung: 
> Die maximale Samplingrate vom AD9362 und AD9364 beträgt 61.44 MSPS.   
> Die Auflösung vom AD9362 und AD9364 beträgt 12 Bit.  
>   
> Der AD9362 unterstützt den Funksignalempfang von 325 MHz bis 3800 MHz.  
> Der AD9364 unterstützt den Funksignalempfang von  70 MHz bis 6000 MHz.  

Für die Aufzeichnung vom PLB-Funksignal muss der PlutoSDR in Maia-SDR wie folgt konfiguriert sein:

RX freq:		``406.05 MHz`` 		(Mittenfrequenz)  
Sampling freq:	  ``2.2  Msps``		(2.2 Millionen Abtastungen pro Sekunde)  
RX bandwidth:	  ``4    MHz``		(Grenzfrequenz vom analogen Filter)  
  
Settings > Register "Recording" > Mode auf ``16 bit IQ`` setzen.

Aufzeichnen mit dem Knopf ``Record`` starten und die Aufzeichnung mit dem Knopf ``Stop`` beenden.  
  
> Der PLB sendet auf der Frequenz 406.037 MHz ein 16 kHz breites BPSK-Signal aus.    
>   
> Aufzeichnung vom Funksignal während dem GNSS-Test (langer Selbsttest) erst starten, wenn der kurze Selbsttest schon durchgelaufen ist (PLB blinkt regelmässig für über 30 Sekunden).  
  
Das mit Maia-SDR aufgezeichnete Funksignal im Dateiformat SigMF auf dem PC speichern.  
  
### Mittenfrequenz vom aufgezeichneten PLB-Funksignal bestimmen
Die Anforderungen an die Frequenzstabilität vom PLB sind hoch. Das Funksignal vom McMurdo FastFind 220 auf der Frequenz 406.037 MHz darf eine maximale Frequenzabweichung von ±1.0 kHz aufweisen.  
  
Leider ist die Frequenzstabilität vom PlutoSDR sehr schlecht (±25 ppm). Eine Frequenzstabilität von ±25 ppm kann bei einer Mittenfrequenz von 406.050 MHz eine maximale Frequenzabweichung von ±10.15 kHz verursachen. 
  
Deshalb muss immer händisch die Mittenfrequenz vom aufgezeichneten PLB-Funksignal bestimmt werden:  
  
Direkt nach dem Speichern vom aufgezeichneten Funksignal in das Modul IQEngine vom Maia-SDR wechseln. Dort die Mittenfrequenz vom aufgezeichneten PLB-Funksignal bestimmen und notieren.    
  
IQEngine kann auch über die Webseite:  
  
<https://www.iqengine.org/>  
  
gestartet werden. Hier wird das Vorgehen beschrieben, wenn diese Webseite für den Start von IQEngine verwendet wird.   
  
Über "Local File Pair" die beiden SIGMF-Dateien der Aufzeichnungen vom PLB-Funksignal laden. Wichtig: Im "Datei hochladen"-Dialogfenster beide SIGMF-Dateien (``*.sigmf-data`` und ``*sigmf-meta``) markieren und den "Öffnen"-Knopf betätigen.  
  
Alternativ findet man "Local File Pair" auch über:  
  
About > Start Browsing  
  
In der Aufzeichnung vom PLB-Funksignal zur Darstellung ``Spectrogram`` wechseln.  
  
In der Frequenzachse die Darstellung der Frequenz einschalten:  
  
``Display RF Freq`` auf ``Ein`` stellen.  
  
Auf der Zeitachse zum Startphase des Testsignals wechseln.  
  
Danach zur Darstellung ``Frequency`` wechseln. Die Spitze der Mittenfrequenz vom PLB-Funksignal stark vergrössern und die Differenz zwischen Mittenfrequenz vom PLB-Funksignal und der Mittenfrequenz vom PLB notieren.  
  
Die Differenz zwischen der Mittenfrequenz vom PLB-Signal und dem PlutoSDR muss dec406 als Parameter ``-f`` übergeben werden:    
  
```    
Mittenfrequenz PLB-Funksignal:    406037 kHz  
Mittenfrequenz PlutoSDR:        - 406050 kHz  
----------------------------------------------------  
dec406-Parameter "-f":              - 13 kHz  
                               ===============

Vorzeichen beachten!
```  
  
Damit das Maia-SDR interne Modul IQEngine auch ohne Internetanschluss funktioniert, muss vorgängig im Webbrowser Firefox ESR die interne Webseite ``about:config`` aufgerufen werden und der Konfigurationsparameter:  
  
```
network.manage-offline-status
```
	  
auf ``false`` gesetzt werden.  
     
Auf zum Finale: Mit dec406 die im Dateiformat SigMF vorliegende IQ-Aufzeichnung vom PLB-Funksignal dekodieren.  
  
## dec406
Dec406 ermöglicht die Dekodierung vom PLB-Funksignal aus den IQ-Aufzeichnungen. Dec406 unterstützt die Dekodierung vom Funksignal von PLB's der ersten und zweiten Generation.  
  
Homepage:  <https://radiotelescopelavillette.wordpress.com/decodage-balises-sarsat/>  
Sourcecode:  <https://github.com/moricef/dec406>
  
### Installation von dec406
```
# git clone https://github.com/moricef/dec406.git  
# git checkout v10.4
```

Mit root-Rechten die für die Kompilierung erforderlichen Abhängigkeiten installieren:

```
$ zypper install fftw3-devel
```

Im Texteditor das Makefile im obersten Verzeichnis anpassen:
  
``CC = gcc-15`` -\> Aktuellster Compiler eintragen    
``ARCH\_FLAGS ?= -march=x86-64-v3`` -\> Zielarchitektur-Angaben präzisieren    
   
Alle Zeilen entfernen, welche wegen fehlender SDR-Hardwareansteuerung die Kompilierung blockieren  

```
# make clean  
# make
```

Wenn die Kompilierung erfolgreich durchlief, befinden sich im Verzeichnis "build" die zwei Programmdateien:
  
``dec406_fgb_iq`` -\> Dekodierung vom Funksignal eines PLB der ersten Generation (first generation Beacon -\> FGB)            
``dec406_iq`` -\> Dekodierung vom Funksignal eines PLB der zweiten Generation (second generation beacon -\> SGB)
  
Diese beiden Programmdateien ermöglichen die Dekodierung vom PLB-Funksignal aus den IQ-Aufzeichnungen. Beide Programmdateien laufen ohne nennenswerte Abhängigkeiten zu einer "shared library". Einzig libfftw3 muss für die Dekodierung vom Funksignal eines PLB der zweiten Generation vorhanden sein:  
    
```
$ zypper install fftw3
```

### Dekodierung einer IQ-Aufzeichnung von einem PLB der ersten Generation (FGB)
--------------------------------------------------------------------------------
Für die Dekodierung einer IQ-Aufzeichnung von einem PLB der ersten Generation (FGB) ist ```dec406_fgb_ig``` zuständig. 

```
# dec406_fgb_iq -s 2200000 -f -13000 -i *.sigmf-data
```

Hilfestellung:
```
# dec406_fgb_iq
Usage: dec406_fgb_iq <file> [-s rate] [-f freq] [-u] [-i] [-I]
  -s  Sample rate (default 2457600)
  -f  Fixed frequency offset in Hz (skips estimation)
  -u  RTL-SDR uint8 input
  -i  int16 input
  -I  int32 input (SDRangel ci32_le)
```

Ausgabe von einem kurzen Selbsttest (anonymisiert):
```
FGB offline decoder — JJJJ-MM-TT-HH-MM-SS_plb_fgb.sigmf-data @ 2200000 Hz
channels: -13.0 kHz  

[3.910 s] BURST  -13.0 kHz  dur 0.45 s  pk/med 1160.3
<7>[fgb_iq] CW freq est: -3248.9 Hz (n=785)
<7>[fgb_iq] burst=1 preamble=15/15 fsync=9/9 ph=45° 
<7>[fgb_iq] burst=1 BCH OK (BCH-1 corrected 0, BCH-2 corrected 2)
<7>BCH: BCH-1=OK BCH-2=OK
Warning: Invalid Standard Location coordinates (127.44667, 256.28000)

=== 406 MHz BEACON DECODE (1G LONG) ===
Protocol: 7 (Standard Location)
Country: 269 (Switzerland)
Hex ID: <HEX-Code vom PLB>
Identification: Type Approval: <Typ>, Serial: <Seriennummer>
Test Protocol: Active
[HH:MM:SS] 1G decoding completed

=== 1 burst(s): 1 decoded, 0 BCH fail, 0 no frame ===
```

Ausgabe von einem langen Selbsttest (mit GNSS-Empfängertest; anonymisiert):

> Achtung:  Der vom PLB im Format PDF-1 an den Satelliten übermittelte Standort kann einen Positionsfehler von bis zu 86 Meter aufweisen (ohne Berücksichtigung der GNSS-Messgenauigkeit).

```
FGB offline decoder — PLB_FGB_GNSS-Test_JJJJMMTT.sigmf-data @ 2200000 Hz
channels: -13.0 kHz  

[32.670 s] BURST  -13.0 kHz  dur 0.53 s  pk/med 937.6
<7>[fgb_iq] CW freq est: -3761.6 Hz (n=785)
<7>[fgb_iq] burst=1 preamble=15/15 fsync=9/9 ph=0° 
<7>[fgb_iq] burst=1 BCH OK (BCH-1 corrected 0, BCH-2 corrected 0)
<7>BCH: BCH-1=OK BCH-2=OK

=== 406 MHz BEACON DECODE (1G LONG) ===
Protocol: 7 (Standard Location)
Country: 269 (Switzerland)
Hex ID: <HEX-Code vom PLB>
Identification: Type Approval: <Typ>, Serial: <Seriennummer>
Test Protocol: Active
Position (PDF-1): xxx.xxxxx N, yyy.yyyyy E
Latitude offset: +zz min bb sec
Longitude offset: +zz min bb sec
Composite position: xxx.xxxxx N, yyy.yyyyy E
OpenStreetMap: https://www.openstreetmap.org/?mlat=xxx.xxxxxx&mlon=yyy.yyyyyy#map=aa/bb.bbbbbb/c.cccccc
[HH:MM:SS] 1G decoding completed

=== 1 burst(s): 1 decoded, 0 BCH fail, 0 no frame ===
```

### Dekodierung einer IQ-Aufzeichnung von einem PLB der zweiten Generation (SGB)
--------------------------------------------------------------------------------
Für die Dekodierung einer IQ-Aufzeichnung von einem PLB der zweiten Generation (SGB) ist ```dec406_ig``` zuständig. 

> Heute (2026) sind im Fachhandel noch keine PLB der zweiten Generation (SGB) erhältlich. Bis 2026 senden alle handelsüblichen PLB ein Funksignal der ersten Generation aus. 

Hilfestellung:
```
# dec406_iq
Usage: dec406_iq <file> [-s rate] [-f freq] [-u] [-i] [-I]
  -s  Sample rate (default 2457600)
  -f  Frequency offset in Hz
  -u  RTL-SDR uint8 input
  -i  int16 input
  -I  int32 input (SDRangel ci32_le)
```

```
# dec406_iq -i sgb_firmin_20261026T211313Z_127s.sigmf-data
	=> Mehrere Minuten warten!
```

Ausgabe:
```
Rate: 2457600 Hz  SPS: 64.000
File: 29.5 MB, 7372800 samples (3.0 s)
...

1 windows synced — decoding best (z=86.8)

=== Demodulated bits (hex, 63 chars) ===
3FFFE1A738C95C7BE00BD8BE00000000001FFFF0FFFF7FFFEF0470400A448FD

=== FRAME DECODING ===
Starting 2G decoding...

=== 406 MHz SECOND GENERATION BEACON (SGB) ===
[IDENTIFICATION]
 Frame Mode: Normal
 23 Hex ID: 9C77FFFE1A7F00000000000
 Corrected 250 bits: 3FFFE1A738C95C7BE00BD8BE00000000001FFFF0FFFF7FFFEF0470400A448FD
 TAC Number: 65535 (0xFFFF)
 Serial Number: 8615 (0x21A7)
 Country Code: 227 (France)
 Type: System Beacon
 Vessel ID: Reserved Type

[STATUS]
 Homing Device: Not Available/Disabled
 RLS Capability: Disabled
 Test Protocol: Active (Non-operational)

[ENCODED GNSS LOCATION]
 Position: 43.56049°N, 1.48080°E
 Coordinates: 43.56049°N, 1.48080°E
 Resolution: ~3.4 meters maximum
https://www.openstreetmap.org/?mlat=43.56049&mlon=1.48080#map=18/43.56049/1.48080


[ROTATING FIELD 0]
 Type: G.008 Objective Requirements
 Elapsed time: 63 hours
 Last position: 2046 minutes ago
 Altitude: Not available
 HDOP: DOP not available
 VDOP: DOP not available
 Battery: Battery capacity not available
 GNSS Status: No fix

[COMPLIANCE]
 Standard: COSPAS-SARSAT T.018 Second Generation Beacon
 BCH Error Correction: BCH(250,202) - 48 bits
 Data Rate: 300 bps, Spread Spectrum: DSSS-OQPSK
====================================================

╔════════════════════════════════════════════════════════════════╗
║                    DEMODULATION COMPLETE                      ║
╚════════════════════════════════════════════════════════════════╝
```
