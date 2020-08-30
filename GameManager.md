Der **GameManager** ist für die Gameplay-Elemente zuständig. <br/>

Durch ihn werden die [[Rezepte|Reaktionsliste]] in der DemandQueue angezeigt. Jedes Demand in der Warteschleife hat einen eigenen Timer, der allerdings nicht vom GameManager gemanagt wird. Wenn der Spieler ein Rezept fertig hat, überprüft der GameManager, ob es das richtige ist, wenn ja sorgt er dafür, dass es vom Bildschirm verschwindet und die Punktezahl korrigiert wird.<br/>

Zudem wird es zum Starten und Beenden des Levels benötigt. Bei letzerem werden die [[erzielten Punkte|Punktesystem]] angezeigt.