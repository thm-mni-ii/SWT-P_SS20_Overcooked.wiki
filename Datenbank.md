## Planung
Lange war geplant, dass wir in der [SWTP-SoSe20-Datenbank](https://console.firebase.google.com/project/swt-p-ss20-profcollector/database) die Level Settings abspeichern und man (bzw. der Professor) später einstellen kann, welche und wie viele Rezepte eingeflogen werden sollen und wie lange man dafür Zeit hat. Zudem hatten wir angedacht, Achievements einzufügen. Die Datenbank sah deshalb erst so aus:<br/>
<img src="https://user-images.githubusercontent.com/63291288/84687303-ce771d00-af3d-11ea-84b7-97f803b89fc6.png" width="400" alt="Alt-Text" title="Datenbank-Skizze" ><br />
Allerdings haben wir diese Idee wieder verworfen, da die Level ein bestimmtes Layout haben und die Schwierigkeit sich dabei jeweils erhöht. Ein generierter Levelaufbau mit zufälligen Laborgeräten, Anzahl der Rezepte und Spielzeit ist daher nicht individuell anpassbar.<br/>
Das Spiel soll in Zukunft als ein Modul innerhalb des [Frameworks](https://github.com/thm-mni-ii/SWT-P_SS20_Framework) funktionieren, sprich man geht in der Spielwelt (THM-Gelände) auf eine rote, funkelnde Fläche und kommt von dort in eine Underconnected-Lobby. Da können sich dann bis zu vier Spieler einfinden, bevor das Spiel gestartet wird.

## Ergebnis
Unser Eintrag in der Datenbank sieht nun so aus:<br />
<img src="https://user-images.githubusercontent.com/63291288/91676006-aa8ba680-eb3e-11ea-9300-deb4d6c23fbb.png" width="350" alt="Alt-Text" title="Datenbankeintrag"><br />
Dieser Aufbau entspricht der Erstellung eines Minispiels im _[Unity Framework 3.0](https://youtu.be/U71ITH78-GU)_. Da man Underconnected nicht gegeneinander spielen kann, gibt es auch keine Möglichkeit, Karten als Wetteinsatz einzusetzen. Eine Levelauswahl gibt es bisher auch nicht, weil man diese Schritt für Schritt schaffen soll.