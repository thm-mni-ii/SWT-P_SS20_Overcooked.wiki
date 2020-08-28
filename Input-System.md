Wir benutzen das [neue Input System vom Package Manager](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/index.html) mit der Version _1.0.0-preview.7_. Das Einbinden der einzelnen Aktionen mit dem neuen Inputsystem ist recht einfach gestrickt und übersichtlich (siehe Bild unten). Allerdings gibt es noch einige Bugs, da dies noch eine sehr frühe Version des Input Systems ist. </br> 

<img src="https://user-images.githubusercontent.com/63291288/91614140-44a5f000-e981-11ea-9847-a2a7ff537f52.png" width="500" alt="Alt-Text" title="New Input System" >

## Probleme
Es gibt einige Sachen, die in der jetzigen Version nicht funktionieren (bzw. bei uns nicht funktioniert haben):

### Aktivieren beider Input-System von Nöten
Im Editor unter den _Project Settings_ (unter _Edit_ aufrufbar) muss man beim Punkt _Player_ unter _Configuration > Active Input Handling_ immernoch _Both_ auswählen, wodurch der alte Input Manager in den Einstellungen immer noch aktiv bleibt. Dies muss eingestellt sein, um etwaige Fehlermeldungen zu umgehen.

### Action Maps
Man kann nicht zwischen den _Action Maps_ wechseln, wodurch man mehrere _Input Actions_ erstellen sollte. Bei uns hat das zur Folge, dass wir für das Gameplay (_Input Master_) und für das Öffnen und Schließen (_Abort_) der _PlayerControlsUI_ (_TestMaster_) jeweils eine erstellen mussten.

### Das Host- und Gamepad-Problem
Das eingebaute System zum Umbelegen der Tasten funktioniert momentan nur als Host. Außerdem steuert man alle Spieler gleichzeitig, wenn das Gamepad im Einsatz ist.
