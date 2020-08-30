Geplant war, dass wir das [neue Input System vom Package Manager](https://docs.unity3d.com/Packages/com.unity.inputsystem@1.0/manual/index.html) mit der Version _1.0.0-preview.7_ benutzen. Allerdings gibt es noch einige Bugs, da dies noch eine sehr frühe Version des neuen Input Systems ist. Da nicht alles reibungslos funktioniert hat, benutzen wir daher leider noch das alte Input System. Unseren Versuch mit dem neuen Input-System kann man sich in [dem entsprechenden Branch](https://github.com/thm-mni-ii/SWT-P_SS20_Overcooked/issues/79) genauer anschauen.<br/>
Dabei haben wir die [_Rebind Action UI_ vom Unity-Entwickler René Damm](https://github.com/Unity-Technologies/InputSystem/pull/993) verwendet.

## Funktionsweise
Das Einbinden der einzelnen Aktionen mit dem neuen Inputsystem ist recht einfach gestrickt und übersichtlich. Man erstellt eine _Action Map_ und kann da verschiedene _Actions_ hinzufügen. Dieser kann man dann mehrere _Binding_'s geben. Zudem gibt es verschiedene _Control Schemes_: in unserem Fall einmal für das Keyboard und ein anderes für das Gamepad. </br> 

<img src="https://user-images.githubusercontent.com/63291288/91614140-44a5f000-e981-11ea-9847-a2a7ff537f52.png" width="500" alt="Alt-Text" title="New Input System" ></br> 

Hat man ein _Input Actions_ erstellt, generiert Unity eine C#-Datei mit JSON-Code. In dieser sind dann Interfaces der zuvor erstellten _Actions_, also bei uns _OnMovement_ und _OnInteraction_. Diese Methoden sind in anderen Skripten verwendbar.

## Probleme
Es gibt einige Sachen, die in der jetzigen Version nicht funktionieren (bzw. bei uns nicht funktioniert haben):

### Aktivieren beider Input-System von Nöten
Im Editor unter den _Project Settings_ (unter _Edit_ aufrufbar) muss man beim Punkt _Player_ unter _Configuration > Active Input Handling_ immer noch _Both_ auswählen, wodurch der alte Input Manager in den Einstellungen immer noch aktiv bleibt. Dies muss eingestellt sein, um etwaige Fehlermeldungen zu umgehen.

### Action Maps
Man kann nicht zwischen den _Action Maps_ wechseln, wodurch mehrere _Input Actions_ erstellbar sein sollten. Bei uns hatte das zur Folge, dass wir für das Gameplay (_Input Master_) und für das Öffnen und Schließen (_Abort_) der _PlayerControlsUI_ (_TestMaster_) jeweils eine erstellen mussten.

### Das Host- und Gamepad-Problem
Das eingebaute System zum Umbelegen der Tasten funktioniert momentan nur als Host. Außerdem steuert man alle Spieler gleichzeitig, wenn das Gamepad im Einsatz ist.
