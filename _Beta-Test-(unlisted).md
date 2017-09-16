This page is not meant for the general public.

----

# Beta-Test

Vielen Dank, dass du am Beta-Test von Gothic Free Aim teilnimmst! Hier findest du einige Informationen zur Testphase. Bitte nimm dir die Zeit und lies diese Seite. Vieles kannst du überspringen, je nach dem, worauf du dich beim Testen fokussierst.

# Inhalt

- [Eckdaten](#eckdaten)
- [Informationen zu GFA](#informationen-zu-gfa)
- [Vorgehensweise](#vorgehensweise)
- [Featuretests](#featuretests)
- [Installation](#installation)
- [Bug Reports](#bug-reports)

---

# Eckdaten

<table width="100%">
 <tr><td>Startdatum</td><td>15. September 2017</td></tr>
 <tr><td>Enddatum</td><td>Offen (Angesetzte Dauer ca. drei Wochen)</td></tr>
 <tr><td valign="top">Plattform</td>
  <td>
   &bull; Gothic 1<br/>
   &bull; Gothic 2: Die Nacht des Raben
  </td>
 </tr>
 <tr><td valign="top">Medium</td>
  <td>
   &bull; Skriptbasiert<br/>
   &bull; Verpackte Erweiterungsmod
  </td>
 </tr>
 <tr><td valign="top">Ziele</td>
  <td>
   &bull; Überprüfen, ob alle Features technisch einwandfrei laufen<br/>
   &bull; Überprüfen, ob grosse Balancingprobleme auftauchen<br/>
   &bull; Überprüfen, ob sich ein gutes Spielgefühl entwickelt
  </td>
 </tr>
 <tr><td>Bug Reports</td><td>Lieber immer wieder sofort wenn Bugs auftreten, anstatt am Ende</td></tr>
 <tr><td>Bug Fixes</td><td>Sofort und fortlaufend während der Beta-Phase</td></tr>
</table>

# Informationen zu GFA

Damit so ein Test gut von statten gehen kann, ist es wichtig zu wissen, was sich alles durch das Skriptpakt in Gothic ändert. Dazu bitte ich den [[Feature-Überblick|Features]] im Wiki zu lesen. Diese Seite ist auf Englisch, daher [[hier |_DE:Features-(unlisted)#wiki-wrapper]] eine sporadische deutsche Übersetzung.

Zu den einzelnen Features gibt es [hier](#featuretests) weiter unten genauere Informationen worauf dort jeweils beim Testen geachtet werden kann/sollte.

Nicht wundern, wenn hier manchmal von Skriptpaket und dann wieder von Erweiterungsmodifikationen die Rede ist. Diese Informationsseite geht an alle Beta-Tester, von denen einige das Skriptpaket und andere die Erweiterungsmods verwenden. Auch Gothic 1 und Gothic 2 ist beides vertreten. Beachte einfach die für dich relevanten Informationen.

# Vorgehensweise

Bei den Testern denke ich an zwei Typen:
1. Den [gezielten Stresstester](#typ-1-gezielte-stresstests), der versucht fast böswillig jeden technischen Fehler zu finden oder zu provozieren.
2. Den [entspannten Storyspieler](#typ-2-story-fokussierte-tests), der beim Durchspielen von Gothic auf das generelle Spielgefühl und Ungereimtheiten achtet.

Das sollen die zwei Extreme sein. Vermutlich findest du dich irgendwo in der Mitte. Wie du testest, soll aber ganz dir überlassen sein.  
Nachfolgend findest du zu den beiden Typen einige Anhaltspunkte, worauf geachtet werden kann.

Zuvor noch einige generelle Hilfestellungen. Das Skriptpaket (und auch die Erweiterungsmods) kommen mit Konsolenbefehlen, die einige Informationen zum Debuggen liefern können. Standardmässig sind alle Debugging-Informationen, die an den zSpy geschickt werden können ausgeschaltet. Diese lassen sich per Konsolenbefehl aber aktivieren. Dazu hier eine [[Referenz mit allen Befehlen und Debugging-Ausgaben auf dem zSpy|Debugging-and-Console-Commands#wiki-wrapper]].

Bedenke, dass (hoffentlich) jeder Tester diese Seite liest, und du nicht alles testen musst/sollst. Nimm dir lieber einige Sachen heraus, die dich interessieren und prüfe sie ins Detail - oder - wenn du den Spass verlierst konzentriere dich auf ein anderes Feature. Dabei wäre es dann für mich hilfreich, abschliessend von dir zu wissen, was du inwiefern getestet hast, damit ich am Ende der Beta-Phase noch mögliche Lücken selbst schliessen kann.

## Typ 1: Gezielte Stresstests

Für gezielte, eher technische Tests, kannst du dir entweder die Erweiterungsmod nehmen und per Marvin-Mode und Debugging-Ausgaben testen, oder du installierst dir das Skriptpaket und manipulierst hier sogar die [[Konfiguration|Features-and-Configuration#wiki-wrapper]] um noch gezielter zu testen.

Sich der Konfiguration anzunehmen wäre ein extremer Bonus für den ich natürlich sehr dankbar wäre, allerdings möchte ich das von keinem erwarten. Falls du allerdings darauf Lust hast, dich etwas mit der Konfiguration auseinander zu setzen, wäre ich gespannt was du von der Dokumentation und der Benutzerfreundlichkeit sagst. Um sich einen Überblick zu verschaffen, sollte das Wiki [[hier|Features-and-Configuration#wiki-wrapper]] etwas weiter helfen, sowie auch das [[Diagramm zur Projektarchitektur|Project-Architecture#wiki-wrapper]], die alle Funktionen miteinander in Verbindung setzt. (Derzeit ist die Dokumentation über die Konfiguration nur teilweise im Wiki, allerdings findet sich im Grunde alles in den [config-Dateien](../blob/master/_work/data/Scripts/Content/GFA/config), bis das Wiki vervollständigt ist.)

Bei den gezielten technischen Tests geht es vor allem auch um Ausnahmesituationen, z.B. Weltenwechsel, Spielladen, Fallen, Schwimmen. Diese habe schon ausgiebig abgeklappert, aber vielleicht habe etwas übersehen. Vor allem sind Ideen und Tests, die darüber hinaus gehen wichtig.

[Hier](#featuretests) findest du zu jedem Feature einige Stichpunkte, was Untersuchung bedarf.

## Typ 2: Story-fokussierte Tests

Ziel des Testens ist es hier nichts explizit zu testen, sondern die Erweiterungsmod "normal" durch- oder anzuspielen und dabei auf das generelle Spielgefühl, Balancing und Ungereimtheiten zu achten.

Hier bietet sich am besten an, die verpackte Erweiterungsmod zu installieren und einfach Gothic 1 oder Gothic 2 damit zu spielen (komplett durchspielen sollte nicht notwendig sein). Dabei ist interessant, dass man nicht zwingend mit einem neuen Spiel anfangen muss. Spielstände von den originalen Gothic-Teilen sind mit der Erweiterungsmod kompatibel, sodass man von einem beliebigen Spielstand starten kann (im World of Gothic Forum sollten einige Speicherstände zu Verfügung stehen).

> Nebenbemerkung: Speicherstände sind nur in einer Richtung kompatibel, da in der Erweiterungsmod einmalig die Anzahl der Pfeile und Bolzen reduziert werden, was natürlich nur in eine Richtung funktioniert. Ebenso wenig ist die Gothic 2 Erweiterungsmod mit einer älteren Version der Mod kompatibel!

[Nachfolgend](#featuretests) findest du zu jedem Feature einige Stichpunkte, was Untersuchung bedarf.

Zusätzlich sind folgende Fragen zum Spielgefühl für diese Art von Tester interessant:
- Kann man das Spiel normal spielen, oder fallen dir Nachteile auf?
- Treten Ungereimtheiten im Storyverlauf auf?
- Stehen die Features irgendwie im Konflikt mit Quests?
- Fördert oder hemmt es das Spielgefühl, dass man in der Gothic 2 Steuerung bei Zaubern anders läuft?
- Gibt es im Laufe der Story eine Pfeil/Bolzen-Knappheit, oder im Gegenteil, immer noch zu viele?

# Featuretests

Hier sind einige Informationen zu jedem Feature, welche man unter die Lupe nehmen kann. Dabei handelt es sich nur um Ansätze. Nimm diese Informationen also nur als unvollständige Referenz auf. Ich würde mich freuen, wenn die Features darüber hinaus noch in Wegen getestet werden, die ich noch nicht bedacht habe.

- Freies Zielen testen
    - Wie ist die Maussteuerung?
    - Balancing zwischen freiem Zielen an/aus: Bringt eins wahnsinnig mehr Vorteile dem anderen gegenüber?
    - Balancing zwischen Gothic 1 Steuerung und Gothic 2 Steuerung: Fühlen sie sich ähnlich an, oder funktioniert das
      eine schlechter als das andere?
    - Balancing zwischen Bogen und Armbrust: [[Hier|_DE:Features-(unlisted)#fernkampf]] sind die Unterschiede
      erklärt. Ist nun plötzlich eines der beiden overpowered, oder sehr benachteiligt?
    - Bewegen während des Zielens:  
      *Die Animationen nenne ich "erste Iteration" und gehe davon aus, dass es davon noch weitere Iterationen geben wird, bis es nichts mehr zu verbessern gibt. Bitte also nichts zurückhalten, wenn sie irgendwo schöner sein könnten.*
        - Sehen die Animationen realistisch aus? Wenn nein, kannst du fest machen, woran das genau liegt (was soll ich genau verbessern)?
        - Ist die Schnelligkeit der Bewegungen in Ordnung?
        - Sehen die Animationen für alle Zauber gut aus (während dem Aufladen verändert sich bei manchen Zaubern die Pose des Spielers)?
        - Vor allem Meinungen zu den Animationen der Armbrust Stufe 2 interessieren mich.
        - Mit der Gothic 2 Steuerung läuft der Spieler bei Zaubern nach vorn normal (nach hinten und seitlich langsam
          mit den neuen Animationen). Erst sobald und solange man dabei einen Zauber aufläd, werden auch die
          Animationen nach vorn aktiviert.
          Eine Alternative wäre, dass man mit Gothic 2 Steuerung während des Zauberns **immer** mit den langsameren
          Zielanimatinonen läuft, müsste deshalb Zauber immer wegstecken wenn man schneller laufen will.  
          Welche der beiden Optionen gefällt dir besser (die erste kannst du ja testen, sie ist zur Zeit
          implementiert)?
    - Ist die Schwerkraft in der Flugbahn von Projektilen realistisch?
    - Kommt es immer noch vor, dass man NPCs im Fernkampf bewusstlos schiessen kann (anstatt dass sie direkt sterben)?
    - Ist es (auf Entfernung) viel zu schwer/leicht Gegner zu treffen?
    - Ist die Streuung realistisch und spiegelt sie die Trefferwahrscheinlichkeit wieder?
- Wieder aufsammeln von Projektilen testen
    - Kann man Pfeile immer aufsammeln (egal ob nach Weltenwechsel, Speichern/Laden, Neustarten, etc.)?
- Kollisionen testen  
  *Diese Tests sind gerade für Gothic 1 wichtig, da dort das Kollisionensverhalten neu implementiert ist.*
    - Sieht es unnatürlich aus, wie die Pfeile auf dem Boden liegen-/im Holz stecken bleiben?
    - *Gothic 1:* Wirken die Kollisionssounds realisitisch (neu implementiert, existierten vorher nicht).
- Kritische Treffer testen
    - Sind kritische Treffer (standardmässig Kopfschüsse) zu einfach/schwer?
    - Wer es auf sich nehmen will, kann *ALLE* NPC-Typen einmal abschiessen. Dort sollten keine Fehlermeldungen mehr
      auftreten.
- Immer Augen nach Bugs und Crashes offen zu halten.

# Installation

Wenn du dich hier genug informiert hast, kann es nun los gehen.
- **Erweiterungsmods zu Gothic und Gothic 2**  
  Für die verpackten Mods schalte ich dich bei [[Spine|http://forum.worldofplayers.de/forum/threads/1493485]] frei.
  Spine bietet den Vorteil, dass ich Änderungen sofort vornehmen kann, die bei jedem Tester ein automatisches Update
  triggern. Um dich für die Beta-Phase frei zu schalten benötige ich deinen Benutzernamen bei Spine.  
  Wenn du vorziehst ohne Spine zu testen, schicke ich dir die Installation direkt zu. Beachte, dass ich im Falle von
  Bugfixes nicht versichern kann, dir jedes Mal einen Installer zu erstellen und ihn dir zu schicken. (Dieser Aufwand
  ist für mich einer der Hauptgründe, Spine für den Beta-Test zu verwenden).
  > Für Gothic 1 ist es sehr empfehlenswert das Systempack zu benutzen, um die Maussteuerung angenehmer zu machen.
- **Skriptseitig**  
  Um die Skripte zu testen, befolge einfach die [[Anleitung hier im Wiki|Installation-and-Requirements]]. Diese ist in
  Englisch. Sollte es dazu Schwierigkeiten geben, melde dich bitte. Dass die Installationsanleitung verständlich ist,
  kann auch Teil des Beta-Tests sein.
  Bugfixes während der Beta-Phase kannst du hier direkt mitverfolgen und dir immer die neuste Version vom Repo klonen
  oder herunterladen.

# Bug Reports

Auf welchem Weg du Bugs reportest, ist nicht wichtig. Du kannst sie mir [PN über WoG](http://forum.worldofplayers.de/forum/private.php?do=newpm&u=25960) schicken oder hier im Issuetracker von GitHub ein [Ticket öffnen](../issues/new?title=Kurze+Bug-Beschreibung&body=So+viele+Details+wie+möglich&labels=bug,beta-test).

Hier ist eine Übersicht aller [während der Beta berichteten Bugs](../issues?q=label%3Abeta-test).

Es versteht sich von allein, dass ein Bug Report möglichst viele Informationen enthalten sollte. Stresse dich aber bitte nicht zu sehr mir einen umfangreichen Bericht zu schreiben. Schick mir am besten so schnell wie möglich die ersten Informationen, nachtragen kannst du später immer noch mehr (falls überhaupt notwendig). Je schneller ich von den Bugs weiss, desto schneller werden sie noch während der Beta-Phase gefixt, wodurch möglicherweise andere erst sichtbar werden.

Auch ist es nicht schlimm, wenn du dir nicht sicher bist, ob etwas ein Bug sein könnte, oder falls du denkst mir könnte das schon bekannt sein. Lieber einige falsch-positive als einen falsch-negativ, der dann die Beta-Phase überlebt. Lass mich einfach all deine Gedanken zu Gothic Free Aim oder den Erweiterungsmods wissen.

Ich möchte das ganze möglichst offen gestalten. Ich freue mich also auch immer, wenn du mir zwischendurch jegliche Rückmeldungen geben willst (ob positiv oder negativ). Das ist aber nicht notwendig.