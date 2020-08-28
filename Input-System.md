Wir benutzen das [neue Input System vom Package Manager](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/index.html) mit der Version _1.0.0-preview.7_. Die Einbindung der einzelnen Aktion ist hier auf jeden Fall einfacher (siehe Bild unten). Allerdings gibt es noch einige Bugs. </br> 

<img src="https://user-images.githubusercontent.com/63291288/91614140-44a5f000-e981-11ea-9847-a2a7ff537f52.png" width="500" alt="Alt-Text" title="New Input System" >

## Probleme
Es gibt einige Sachen, die in der jetzigen Version nicht funktionieren (oder zumindest bei uns nicht funktioniert haben):

### Beide Input Manager
Im Editor bei den _Project Settings_ (unter _Edit_ aufrufbar) muss man beim Punkt _Player_ unter _Configuration > Active Input Handling_ immernoch _Both_ auswählen, wodurch der alte Input Manager in den Einstellungen immer noch aktiv bleibt.

### Action Maps
Man kann nicht zwischen den _Action Maps_ wechseln, wodurch man mehrere _Input Actions_ erstellen muss. Bei uns hat das zur Folge, dass wir für das Gameplay (_Input Master_) und für das Öffnen und Schließen (_Abort_) der _PlayerControlsUI_ (_TestMaster_) jeweils eins erstellen mussten.

### Das Host-Gamepad-Problem
Abgesehen davon, dass die Tastaturumbelegung nicht bei den Clients funktioniert, kann der Host, wenn er ein Gamepad verwendet, dass er alle Spieler steuern kann.