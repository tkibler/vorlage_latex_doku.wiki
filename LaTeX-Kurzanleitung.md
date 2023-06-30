Hier finden Sie LaTeX-Code-Beispiele, um die Installation zu testen und Tips für die ersten Schritte beim Arbeiten mit LaTeX

# Erster LaTeX-Test

1. Legen Sie sich auf Ihrem Rechner lokal einen Ordner für Ihre LaTeX-Dokumente an und entpacken Sie dorthin das Archiv ErsterTest.zip. Behalten die Ordnerstruktur bei und prüfen, ob Sie vollständige Zugriffsrechte auf alle Dateien und Ordner haben.

> [Download Archiv ErsterTest.zip](https://github.com/tkibler/vorlage_latex_doku/wiki/ErsterTest.zip)

2. Das Archiv ErsterTest.zip beinhaltet folgende Ordner und Dateien, prüfen Sie bitte, ob Sie alle Dateien lokal verfügbar haben:
 > * ErsterTest\ErsterTest.tex
 > * ErsterTest\images\testbild.png
 > * ErsterTest\literature\literatur1.bib

3. Doppelklicken Sie auf "ErsterTest.tex". Es sollte sich TeXstudio mit dem Inhalt des Dokuments "ErsterTest.tex" öffnen.
4. Im Menue das Symbol mit den zwei grünen, nach rechts weisenden Pfeilen (Erstellen und Anzeigen) anklicken. Nach einer kurzen Zeit sollte auf der rechten Seite des Editors das übersetzte pdf-Dokument sichtbar sein. Wenn nicht, dann hilft ggf. ein Klick auf das Symbol mit der Lupe (drei Symbole neben "Erstellen und Anzeigen").
5. Versuchen Sie die Aufgaben im Dokument zu bearbeiten. Wenn Sie sehen möchten, wie sich Änderungen auswirken, müssen Sie immer wieder neu übersetzen. Sollten Fehler beim Übersetzen passieren, so stellen Sie den Zustand der letzten lauffähigen Version wieder her. Sicherungskopien helfen, einen lauffähigen Stand zu bewahren.
6. LaTeX erzeugt ein pdf als Ziel-Dokument. Die pdf-Datei finden Sie im selben Ordner, unter welchem Sie die Datei "ErsterTest.tex" abgelegt haben. Achtung: Wenn Sie die pdf-Datei mit einem weiteren Editor öffnen, werden Sie beim nächsten Versuch, das tex-Dokument zu übersetzen, eine Fehlermeldung bekommen. Schließen Sie dann den externen pdf-Editor wieder, damit der Schreibzugriff auf die pdf-Datei wieder freigegeben ist.

Sollten Sie Probleme mit der Installation haben, z.B. weil Sie keine Administrationsrechte auf Ihrem Computer haben, können Sie auch zum Einstieg in LaTeX die Online-LaTeX-Distribution Overleaf benutzen. Ich habe damit aber wenig Erfahrung und kann Ihnen hierfür keinen Support bieten. Außerdem kenne ich die Datenschutz-Richtlinien nicht genau. Für erst Versuche ist die Verwendung sicher kein Problem. Für Dokumentationen von Arbeiten in Firmen dürfte die Nutzung eher kritisch sein.

# Weitere Anmerkungen zum Einstieg

* Wem die oben stehenden Erläuterungen zu knapp sind, der wird im Internet fündig.
* Als gutes Buch zur Latex-Einführung kann ich z.B. das Buch "Wissenschaftliche Arbeiten schreiben mit Latex" von Joachim Schlosser empfehlen. Mehr zu diesem Autor findet man unter [https://www.schlosser.info](https://www.schlosser.info).
* Seien Sie experimentierfreudig. Sie finden im Internet zu jedem erdenklichen Problem beim Erstellen eines Dokuments mit LaTeX ein Code-Beispiel (z.B. Listen, Bilder, Tabellen, Fußnoten, etc.). Oft müssen Sie weitere Pakete in die Präambel (das ist der Teil vor \begin{document}), einbinden, damit Sie neue Befehle nutzen können.
* Sollte sich ein LaTeX-Projekt nicht kompilieren lassen, obwohl alles korrekt erscheint, kann das Löschen der Hilfsdateien hilfreich sein. In TeXstudio finden Sie diesen Befehl unter Tools - Hilfsdateien aufräumen.