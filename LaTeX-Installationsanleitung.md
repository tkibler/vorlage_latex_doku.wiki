Diese Anleitung erlaubt eine schnelle Einrichtung einer Umgebung, um Dokumente mit LaTeX erzeugen zu können. Es sei an dieser Stelle angemerkt, dass es einige andere mögliche Vorgehensweisen gibt. Die hier gewählte Variante ist mit der Vorlage in diesem Repository getestet.

# 1. Installation der LaTeX Distribution:

## Installation unter Windows

Zu finden unter: `http://miktex.org/download`
* Vor der Installation sollte ein PDF-Viewer (Adobe Acrobat, Foxit, etc.) installiert sein.
* Laden Sie das komplette Paket vom Internet und führen Sie eine vollständige Installation aller Pakete aus. Das ist sehr wichtig, weil die Erfahrung zeigt, dass andere Varianten nicht in jedem Fall funktionieren.
* Stabile Internet-Verbindung und eine Installation "am Stück“ ist Bedingung für eine erfolgreiche Installation.
* Auf der Downloadseite von Miktex nicht den Standard-Download-Link benutzen, sondern unter "All Downloads“ den „Net Installer“ herunterladen, beschrieben mit "...This installer allows you download all packages and install a complete TeX/LaTeX system.“
* Laden Sie sich immer die neueste Version herunter, die unten angegebene Version ist nur exemplarisch zu sehen.

<a href="images/getting_miktex.png"><img src="images/getting_miktex.png" height="480"></a>

Die Installation besteht aus zwei Teilen:
a) Zunächst werden alle Installationsdateien heruntergeladen. Diese müssen auf dem Rechner auch nach der anschließenden Installation verbleiben, da MikTeX nicht  sämtliche Packages installiert, sondern manche Packages  erst nach Bedarf aus dem Downloadarchiv entpackt und installiert.
b) Die eigentliche Installation von MikTeX

Zu a)

setup-5.6.1+3f4a6a7-x64.exe ausführen

<a href="images/copyingconditions.png"><img src="images/copyingconditions.png" height="240"></a>

<a href="images/downloadmiktex.png"><img src="images/downloadmiktex.png" height="240"></a>

Wichtig ist, die Option, "Complete MiKTeX" auszuwählen:

<a href="images/completemiktex.png"><img src="images/completemiktex.png" height="240"></a>

Mit dem Server der Uni Erlangen mache ich bisher die besten Erfahrungen:

<a href="images/erlangen.png"><img src="images/erlangen.png" height="240"></a>

<a href="images/downloadsistribution.png"><img src="images/downloadsistribution.png" height="240"></a>

<a href="images/miktexsetupwizard.png"><img src="images/miktexsetupwizard.png" height="240"></a>

Mit „Start“ den Download starten…

<a href="images/downloading.png"><img src="images/downloading.png" height="240"></a>

<a href="images/downloadend.png"><img src="images/downloadend.png" height="240"></a>

… und abshließend den Downloadprozess mit "Close" schließen.

<a href="images/downloadend.png"><img src="images/complete1.png" height="240"></a>

Zu b)

Nachdem der Download beendet ist, wird das Setup erneut durchgeführt, um die eigentliche Installation vorzunehmen: setup-5.6.1+3f4a6a7-x64.exe erneut ausführen

<a href="images/copyingconditions.png"><img src="images/copyingconditions.png" height="240"></a>

<a href="images/installmiktex.png"><img src="images/installmiktex.png" height="240"></a>

"Complete MiKTeX" auswählen

<a href="images/installcomplete.png"><img src="images/installcomplete.png" height="240"></a>

Installation nur für den eigenen User (only for me):

<a href="images/onlyme.png"><img src="images/onlyme.png" height="240"></a>

Nachfolgend wird angegeben, wo sich die Installationsdateien befinden, welche man zuvor heruntergeladen hat – also, in diesem Beispiel:

<a href="images/localdirectory.png"><img src="images/localdirectory.png" height="240"></a>

Installationsverzeichnis auswählen:

<a href="images/progdirectory.png"><img src="images/progdirectory.png" height="240"></a>

In der folgenden Abfrage unbedingt „Yes“ bei „Install missing packages on-the-fly“auswählen. Ggf. sind die Schreibrechte in das Installationsverzeichnis für die Benutzer zu prüfen.

<a href="images/settings.png"><img src="images/settings.png" height="240"></a>

<a href="images/review.png"><img src="images/review.png" height="240"></a>

Installation mit „Start“ bestätigen

<a href="images/installing.png"><img src="images/installing.png" height="240"></a>

<a href="images/installend.png"><img src="images/installend.png" height="240"></a>

Das Installationsprogramm prüft nach Installation nochmals, ob es bereits Updates gibt:

<a href="images/checkupdates.png"><img src="images/checkupdates.png" height="240"></a>

<a href="images/installcomplete.png"><img src="images/installcomplete.png" height="240"></a>

Installation ist abgeschlossen.

## Anmerkungen zur Installation unter MacOS

Unter MacOS kann es vor allem auf neueren Macs mit M-Prozessoren zu Problemen bei der Installation von MikTex kommen, da MikTex aktuell nur für X86-basierte Prozessoren verfügbar ist. 

Wenn man einen Mac benutzen möchte empfehle ich die MacTeX Latex Distribution welche Sie hier finden: 
[https://www.tug.org/mactex/](https://www.tug.org/mactex/)

Diese kann sowohl auf alten Intel Macs als auch auf den neuen Arm basierten Macs installiert werden. 

**TexStudio unter MacOS**
Da TexStudio nicht von Apple verifiziert werden kann bzw. die Entwickler keinen Apple Developer Account haben, wird die Ausführung von TexStudio blockiert. Sie können aber in den Einstellungen unter Datenschutz & Sicherheit im Bereich Sicherheit mit "Dennoch öffnen" das öffnen von TexStudio erzwingen. 

<img width="807" alt="TexStudio" src="https://github.com/tkibler/vorlage_latex_doku/assets/99406160/d1c06834-c292-4c2c-8ac9-7609cf560ae1">

# 2. Installation LaTeX Editor TeXstudio:

Zu finden unter: `http://www.texstudio.org/`

<a href="images/downloadtesstudio.png"><img src="images/downloadtesstudio.png" height="240"></a>

Setupdatei ausführen: texstudio-2.12.16-win-qt5.exe

<a href="images/texstudioinstallfolder.png"><img src="images/texstudioinstallfolder.png" height="240"></a>

Installation starten…

<a href="images/texstudiostartinstallation.png"><img src="images/texstudiostartinstallation.png" height="240"></a>

Close…

Das war’s für die Installation, auf der folgenden Seite ist eine erste Prüfung der Installation beschrieben.

# 3. Überprüfung der Installation:

Texstudio öffnen

Im Menu „Optionen“-„TeXstudio konfigurieren“ – „Befehle“ auswählen. Es erscheint eine Liste von LaTeX-Befehlen, welche bei korrekter Installation auf die richtigen Programme / Verzeichnisse verweist. Z.B.:

* PdfLaTeX			pdflatex.exe…
* DVI-Betrachter		C:\MikTex\miktex\bin…		(Ort des MikTex-Programms)
* Externer PDF-Betrachter	̎C:\Program Files (x86)\Adobe…	(Ort der Adobe Acrobat Inst.)

<a href="images/texstudiocheck.png"><img src="images/texstudiocheck.png" height="480"></a>




