Die Situationen mit denen der Roboter umgehen können soll lassen sich wie folgt grob unterteilen:

1. folge der Linie
    1. folge einer 2cm breiten weißen Linie
    2. überwinde Bereich auf dem die Linie fehlt (~20cm)
    3. umfahre ggf. ein Hindernis
    4. fahre Kurven
        1. kontinuierliche Kruven
        2. abgeknickte Kurve Beispiel => |_
    5. behandle Sackgassensituation
2. ungleichmäßiger und beweglicher Untergrund
    (Annahme: wir benutzen den Gyroscope )
      1. Fallst wir uns auf einer Platform, mit Steigung != 0 uns befinden, dann langsamer fahren.
3. Hindernis auf der Strecke
    1. versuche Hindernis zu überfrahren (bzw. nach Seite zu schieben)
    2. ist einer von den Motoren abgewürgt (istStalled) 
          1. ja => versuche um es herumzufahren; Objekt ist z.B. eine Wand (kann nicht verschoben sein)
          2. nein => fortfahren
4. Brücke
    1. fahre Rampe hoch
    2. vermeide das herrunterfallen
    3. fahre Rampe runter
5. finde farbige Fläche auf dem Boden. Nehme an, dass diese Anfang von dem Labyrinth ist. Nehme an, dass Labyrinth ohne Schleifen ist. Benutze  [let hand on wall](https://en.wikipedia.org/wiki/Maze_solving_algorithm#Wall_follower).
    1. bei jeder Kreuzeung fahre links
    2. bei einer Dead-end, geh zurück und bei der Kreuzung 
    3. merke die Abbiegungen
    

