Gothic Free Aim bietet mehr als nur freies Zielen und kommt mit einer Vielzahl an verwandten Sub-Features. Diese sind hier aufgeführt und erklärt, in­wie­weit sie die Spielmechanik ändern.  
An dieser Stelle wird nicht auf die hohen Konfigurationsmöglichkeiten von jedem Feature eingegangen. [[Hier|Features-and-Configuration#wiki-wrapper]] gibt es dazu mehr Informationen.

## Liste der Features
- [Freies Zielen](#freies-zielen)
    - [Freies Zielen für Fernkampf](#fernkampf)
    - [Freies Zielen für Zauber](#zauber)
- [Wiederverwendbare Projektile](#wiederverwendbare-projektile)
- [Angepasste Kollisionen](#angepasste-kollisionen)
- [Kritische Treffer](#kritische-treffer)

Diese Features sind vielseitig konfigurierbar und können unabhängig von einander an- oder ausgeschaltet werden. Dazu gibt es [[hier|Features-and-Configuration#wiki-wrapper]] weitere Informationen.

----

## Freies Zielen

Die Kernmechanik erlaubt freie Mausbewegungen während dem Zielen und das Schiessen in die Richtung eines angezeigten Fadenkreuzes. Währenddessen kann sich der Spieler auch bewegen.

### Fernkampf

Freies Zielen für Fernkampf enthält die meisten Sub-Features. Hier ist eine unsortierte Liste davon.
- **Variierende Schwerkraft und Schaden von Projektilen**  
  Die Zeit, wie lang ein Bogen gespannt wird, beeinflusst die Schwerkraft und den Schaden des Schusses. Je kürzer die
  Spannzeit, desto schneller fällt der Pfeil ab und desto weniger Schaden verursacht er.  
  Da Armbrüste mechanisch ist, ist dort die Schwerkraft und der Schaden nicht nach Spannzeit, sondern mit ruhigem
  Zielen verbunden. Je kürzer die letzte Mausbewegung zurückliegt, desto schneller fällt der Bolzen ab und desto
  weniger Schade verursacht er.  
  Diese Effekte werden durch Animation des Fadenkreuzes veranschaulicht.
- **Variierender Waffenrückstoss**  
  Da Armbrüste mechanisch sind, geben sie einen Rückstoss (Kamerabewegung nach oben zum Zeitpunk des Schiessens). Je
  weniger Stärke der Spieler hat, desto stärker ist der Rückstoss; mit mehr Stärke wird der Rückstoss schwächer.
- **Trefferchance nach Streuung**  
  Anstatt der Gothic-Standard-Trefferchance, nach der nur ein Bruchteil der Schüsse auf einen NPC tatsächlich Schaden
  anrichten, wird hier die Trefferchance durch tatsächliche Streuung der Schüsse bestimmt. Die Treffergenauigkeit ist
  in Gothic 2 mit dem Waffentalent skaliert und in Gothic 1 mit der Geschicklichkeit, wobei jeweils ein Wert von 100
  eine Treffergenauigkeit von 100% bedeutet, was einer Streuung von 0% entspricht.

Diese Sub-Features sind vielseitig [[anpassbar|Ranged-Combat#wiki-wrapper]]. Die oben stehenden Details zeigen die Beispielkonfiguration, die standardmässig benutzt wird.

### Zauber

Freies Zielen für Zauber erlaubt zaubern in jegliche Richtungen, in die das Fadenkreuz zeigt. Zauber fliegen dabei genau auf das Fadenkreuz zu und sind nicht von Schwerkraft oder Streuung betroffen (so wie das für [[freies Zielen für Fernkampf|#fernkampf]] der Fall ist).

Nicht alle Zauber erlauben freies Zielen und somit die Anzeige eines Fadenkreuzes und das Bewegen während dem Zaubern. Nur Zauber, die auf einen Fokus wirken, aber keinen erfordern, unterstützen freies Zielen. Schlaf, z.B., erfordert zum Zaubern einen festen Fokus und ist deshalb nicht unterstützt. Genauso wenig werden Beschörungs-, Teleport-, Heil-, Licht- und Flächenzauber unterstützt. Diese bleiben in der Mechanik grösstenteils unverändert. Zauber, wie Feuerball, Untote vernichten oder Eisblock und die grosse Anzahl der verbleibenden Zauber erlauben freies Zielen.

Es gibt keine weiteren Anpassungsmöglichkeiten für freies Zielen mit Zaubern, neben Anpassungen vom Fadenkreuz.

## Wiederverwendbare Projektile

Standardmässig, verschwinden Pfeile und Bolzen nachdem sie eine Oberfläche getroffen haben sowohl in Gothic 1 als auch in Gothic 2. Mit diesem Feature bleiben sie allerdings in der Welt und können wieder eingesammelt und wiederverwendet werden, egal ob sie in einer hölzernen Oberfläche stecken bleiben oder von Stein abprallen. Zusätzlich können sie aus dem Inventar abgeschossener NPCs zurückgewonnen ("ausgeweidet") werden.

Die Details dieses Features sind [[anpassbar|Re-usable-Projectiles#wiki-wrapper]], z.B. wann ein Projektil wieder aufsammelbar ist und ob es durch ein "benutztes" Projektil ersetzt wird.

> Zu Beachten ist, dass dieses Feature ein Re-balancing der Anzahl der Projektile in der Welt erfordert. Standardmässig würden es sonst zu viele sein, da eine grosse Anzahl wieder verwendet werden kann.

## Angepasste Kollisionen

Standardmässig verschwinden Pfeile und Bolzen nach dem Aufschlag in Gothic 1 sofort. In Gothic 2 prallen sie allerdings von bestimmten Oberflächen ab, oder bleiben in hölzernen Oberflächen stecken. Dieses Feature tut standardmässig einmal nichts anderes als dieses Verhalten in Gothic 1 zu implementieren.

Die Kraft dieses Features (für sowohl Gothic 1 als auch Gothic 2) entfaltet sich jedoch erst in den hohen [[Anpassungsmöglichkeiten|Custom-Collisions#wiki-wrapper]]. Es ist möglich verschiedene Kollisionsverhaltensregeln nach Oberflächenmaterialien und -Texturen zu erstellen und die Trefferregistrierung mit NPCs zu manipulieren.

## Kritische Treffer

Standardmässig skaliert das das Waffentalent die Wahrscheinlichkeit von kritischen Treffen im Fernkampf in Gothic 1, während es in Gothic 2 überhaupt keine kritischen Treffer im Fernkampf gibt.

Mit der Fähigkeit vom freien Zielen, ist es auch möglich kritische Treffer auf Grund von Treffern auf Körperteile zu ermitteln. In der Standardkonfiguration dieses Features, gibt es einen Schadensmultiplikator für Kopfschüsse.  
Dabei hängt in Gothic 2 ein kritischer Treffer nur davon ab, ob der Schuss die Schwachstelle trifft. In Gothic 1 muss man kritische Treffer erst erlernen (Waffentalent). Dabei werden in Stufe 0 keine kritischen Treffer registriert, in Stufe 1 nur 50% der getroffenen kritischen Schüsse und in Stufe 2 alle getroffenen kritischen Schüsse (wie in Gothic 2 der Fall). Dies soll in Gothic 1 den Anreiz bewahren, Fernkampfwaffentalente zu lernen.

Kritische Trefferzonen (oder Schwachstellen) lassen sich individuell für alle NPCs [[definieren und anpassen|Critical-Hits#wiki-wrapper]].