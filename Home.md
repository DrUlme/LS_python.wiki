Welcome to the LS_python wiki!

# Datenbank erstellen, Rennen definieren und Excel für Ausschreibung erstellen
Definiere die Basisdaten in _LSglobal.py_ und erstelle dann die Datenbank:<br>
`python3 LS_sqlite_erzeugen.py`   erzeugt die Datenbank<br>
`python3 LS_define_Rennen.py`     setzt Rennen in die Datenbank<br>
Dann das Meldeformular in Excel schreiben und formatieren:<br>
`python3 LS_write_Excel_Meldeformular.py`<br>
<br>
# Meldungen der Vereine einlesen und Meldelisten schreiben
`python3 lese_Meldungen.py`                   liest alle Meldungen<br>
`python3 LS_write_HTML.py`                    schreibt für jedes stattfindende Rennen eine HTML-Datei<br>
`python3 LS_write_Meldeergebnis_tex.py`       schreibt ein LaTeX-file für das Melde-PDF<br>
`python3 LS_write_Excel_Startreihenfolge.py`  schreibt das Excel-file um die Startnummern und Startzeiten zu setzen <br>
<br>
`python3 lese_Startreihenfolge.py`            liest die so definierte Startreihenfolge wieder ein<br>
<br>
# Während des Rennens
`python3 LS_read_TRZ.py`                      liest die TriaZeiten ein und setzt die Ergebnis-Zeiten<br>
`python3 LS_write_HTML.py`                    schreibt für jedes stattfindende Rennen eine HTML-Datei<br>
<br>
`python3 LS_write_Excel_Endergebnis.py`       schreibt das Endergebnis in eine Excel-Datei für die Landestrainer<br>
`python3 LS_write_Endergebnis_tex.py`         schreibt ein LaTeX-file für das Endergebnis in PDF-Format<br>
<br>
# Zusätzliche Files:
`LS_clear_times.py`    löscht alle Zeiten<br>
          
