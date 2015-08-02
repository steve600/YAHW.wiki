Neben der Überwachung einzelner Hardwareparameter bietet die Applikation die Möglichkeit einer Lüftersteuerung. Bei der implementierten Lösung gibt es jetzt drei unterschiedliche Modi für die Lüftersteuerung (die im folgenden genauer beschrieben werden):

* Default-Modus
* Manueller-Modus
* Erweiterter-Modus

**Default-Modus**

Im Default-Modus erfolgen keine softwareseitigen Eingriffe in die Steuerung der Lüfter. Hier wird die Steuerung der Lüfter dann vom Mainboard übernommen.

![Default-Modus](http://csharp-blog.de/wp-content/uploads/2015/08/FanControl_DefaultMode.png)

**Manueller-Modus**

Im manuellen Modus ist es möglich für den entsprechenden Lüfter die Spannung manuell einzustellen. Dies geschieht über einen Schieberegler. Innerhalb des Dialogs ist das wie folgt umgesetzt:

![Manueller-Modus](http://csharp-blog.de/wp-content/uploads/2015/08/FanControl_ManualMode.png)

**Erweiterter-Modus**

Im erweiterten Modus wird die Lüftersteuerung in Abhängigkeit zu einem parametrierten Temperatursensor gesteuert. Dabei erfolgt die Lüftersteuerung automatisch auf Basis einer hinterlegten Lüfterkurve (der aktuelle Werte wird dabei innerhalb eines Diagramms angezeigt). Momentan stehen die folgenden Lüfterkurven zu Auswahl:

* Standard
* Silent 
* Performance

Diese Lüfterkurven sind in einer XML-Datei hinterlegt und können bei Bedarf angepasst werden bzw. können auf diese Art und Weise einfach neue Lüfterkurven hinzugefügt werden. Dies muss aktuell noch manuell erledigt werden (in einer späteren Version können diese Lüfterkurven auch innerhalb der Applikation bearbeitet bzw. angelegt werden). Innerhalb des Dialogs sieht das dann wie folgt aus:

![Erweiterter-Modus](http://csharp-blog.de/wp-content/uploads/2015/08/FanControl_AdvancedMode.png)

**Hinweis:** Innerhalb dieses Dialogs können Einstellungen vorgenommen werden, die potentiell den Rechner beschädigen können. Alle Einstellungen erfolgen auf eigene Gefahr und sollten mit entsprechender Vorsicht vorgenommen werden!