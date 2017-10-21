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
3. Hindernis auf der Strecke
    1. versuche Hindernis zu überfrahren (bzw. nach Seite zu schieben)
    2. ist einer von den Motoren abgewürgt (istStalled) 
          1. ja => versuche um es herumzufahren; Objekt ist eine Wand (kann nicht verschoben sein)
          2. nein => fortfahren
4. Brücke
    1. fahre Rampe hoch
    2. vermeide das herrunterfallen
    3. fahre Rampe runter
5. finde farbige Fläche auf dem Boden