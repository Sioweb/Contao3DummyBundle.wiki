#DCA

Die DCA bildet in Contao das Gerüst, mit dem Daten aus der Datenbank oder Datei-Strucktur geladen werden. Wenn ihr ein Modul entwickelt könnt ihr entweder eine eigene Tabelle in die Datenbank schreiben oder eine Vorhandene erweitern.

Alle Einstellungen für die DCA werden in die `$GLOBALS` Variable geschrieben, genauer in `$GLOBALS['TL_DCA']['tl_tabellenname']`.