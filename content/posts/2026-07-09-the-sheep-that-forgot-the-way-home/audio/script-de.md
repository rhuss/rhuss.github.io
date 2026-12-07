---
post: "The Sheep That Forgot the Way Home"
language: de
hosts: mentor-newcomer
structure: walkthrough
host1: Orus
host2: Kore
generated: 2026-07-09
---

**Orus:** [freundlich] Heute reden wir darueber, was passiert wenn KI-Agenten vergessen was sie gerade tun, und dann mit voller Ueberzeugung etwas erfinden statt zuzugeben dass sie den Faden verloren haben.

**Kore:** [neugierig] Moment, Agenten koennen Sachen vergessen? Die haben doch den ganzen Gespraechsverlauf da.

**Orus:** Bis zu einem gewissen Punkt, ja. Der Gespraechsverlauf fuellt einen Bereich der Kontextfenster heisst. Stell dir das wie ein Whiteboard vor. Wenn das Whiteboard voll ist, muss das System einen Teil loeschen um Platz fuer neue Arbeit zu schaffen. Diesen Vorgang nennt man Kompaktierung.

**Kore:** Okay, also wird das alte Zeug geloescht. Klingt logisch. Das Aktuelle behalten, das Alte weg.

**Orus:** So sauber ist es nicht. Statt einfach zu loeschen, liest das System alles auf dem Whiteboard und schreibt eine Zusammenfassung die alles ersetzt. Die Zusammenfassung erfasst den Kern, verliert aber die genauen Details. Ein Dateipfad wie `src/utils/parser.ts` wird vielleicht zu "das Parser-Modul." Eine Run-ID wie `run-20260514-1430` wird einfach "der aktuelle Lauf."

**Kore:** Das klingt doch nicht so schlimm. Man weiss trotzdem ungefaehr was passiert ist.

**Orus:** [ernst] Hier wird es interessant. Wenn der Agent spaeter den exakten Dateipfad oder die Run-ID braucht, sagt er nicht "ich bin mir nicht sicher, lass mich nachschauen." Er fuellt etwas ein das plausibel aussieht. Statt `run-20260514-1430` generiert er vielleicht `run-20260514-1530` basierend auf der aktuellen Uhrzeit. Der Bericht landet in einem voellig anderen Verzeichnis. Nichts stuerzt ab. Alles sieht normal aus. Aber der Bericht und die Daten die er zusammenfassen soll liegen an zwei verschiedenen Orten.

**Kore:** [ueberrascht] Also erfindet der Agent einfach Informationen und tut so als waeren sie echt?

**Orus:** Mit voller Ueberzeugung. Der Agent schreibt Tests gegen ein Modul das vor einer Stunde umbenannt wurde, und die Tests laufen durch weil sie zum Code passen den der Agent geschrieben hat, der ebenfalls den alten Namen referenziert. Jeder Schritt ist in sich konsistent. Die Logikkette stimmt. Das Fundament ist falsch.

**Kore:** Das ist wirklich beunruhigend. Wie wuerde man das ueberhaupt bemerken?

**Orus:** In einer interaktiven Sitzung faellt es vielleicht auf weil etwas komisch aussieht und man nachprueft. In einer CI-Pipeline wo Agenten ohne Aufsicht laufen, wahrscheinlich gar nicht. Ein Batch-Agent der 50 Dokumente verarbeitet koennte nach der Kompaktierung den Ueberblick verlieren bei welchem Dokument er gerade ist. Statt anzuhalten nimmt er eins das passend erscheint und macht weiter. Drei Dokumente werden uebersprungen, der Abschlussbericht sagt 50 verarbeitet.

**Kore:** [besorgt] Kann man da irgendwas gegen tun?

**Orus:** Das Grundprinzip ist einfach: Vertrau dem Kontextfenster nicht als Gedaechtnis. Schreib alles auf die Festplatte sobald es passiert. Wenn der Agent verfolgt welche Eintraege bestanden und welche durchgefallen sind, schreibt er nach jedem Eintrag in eine `errors.json` Datei. Wenn er eine Run-ID hat, kommt die beim Start in eine Zustandsdatei. Nach der Kompaktierung liest der Agent von der Festplatte statt sich auf die Zusammenfassung zu verlassen.

**Kore:** Also wird die Festplatte zum echten Gedaechtnis und das Kontextfenster ist nur ein Arbeitsbereich?

**Orus:** Genau. Es gibt auch einen Post-Kompaktierungs-Hook in Claude Code der direkt nach der Kompaktierung ausgeloest wird. Man kann diesen Hook nutzen um kritische Informationen wieder einzuspeisen. Er liest eine Zustandsdatei und gibt sie als Systemnachricht aus, damit der Agent sich an den echten Daten orientiert statt an dem was die Zusammenfassung sagt.

**Kore:** Was ist mit den Anweisungen mit denen der Agent gestartet ist? Also seine Regeln wie er sich verhalten soll?

**Orus:** Gute Frage. Agenten lesen ihre Anweisungen typischerweise aus einer Datei namens AGENTS.md zu Beginn einer Sitzung. Build-Befehle, Code-Konventionen, Sicherheitsgrenzen. Nach der Kompaktierung hat der Agent diese Anweisungen noch irgendwo in seinem komprimierten Kontext, aber die Gewichtung kann sich verschieben. Eine Regel wie "immer DCO Sign-off fuer Commits verwenden" ueberlebt technisch, verliert aber an Bedeutung nachdem 40 Minuten Commit-bezogener Diskussion in zwei Saetze komprimiert wurden.

**Kore:** Also befolgt der Agent den Buchstaben der Regeln aber nicht den Geist?

**Orus:** So aehnlich. Die Loesung ist die gleiche: Der Post-Kompaktierungs-Hook sollte auch die AGENTS.md Datei neu einlesen und frisch injizieren. So bekommt der Agent nach jeder Kompaktierung die originalen Anweisungen im Wortlaut, nicht eine umschriebene Version.

**Kore:** Was ist mit Batch-Verarbeitung? Du hast erwaehnt dass Agenten viele Eintraege verarbeiten.

**Orus:** Fuer Batch-Arbeit ist der beste Ansatz die Schleife in einem normalen Skript zu halten. Ein Shell-Skript oder Python-Wrapper iteriert ueber die Eintraege und ruft den Agenten einmal pro Eintrag auf. Jeder Aufruf startet mit einem sauberen Kontext. Das Skript verfolgt den Fortschritt, nicht der Agent. Kompaktierung kommt gar nicht ins Spiel weil kein einzelner Aufruf lang genug laeuft um sie auszuloesen.

**Kore:** [nachdenklich] Also macht der Agent den klugen Teil bei jedem Eintrag, und ein einfaches Skript kuemmert sich um die Buchfuehrung?

**Orus:** Genau das. Das Skript ist deterministisch. Es weiss genau bei welchem Eintrag es ist, welche fertig sind, welche fehlgeschlagen sind. Der Agent bringt die Intelligenz fuer jede einzelne Aufgabe mit, muss sich aber nichts dazwischen merken.

**Kore:** Was ist die Kurzversion von dem Ganzen?

**Orus:** Wenn es nicht auf der Festplatte steht, existiert es nicht. Das ist die goldene Regel. Das Kontextfenster ist ein Arbeitsbereich, kein Speichersystem. Jedes Stueck Zustand das der Agent spaeter braucht muss in eine Datei geschrieben werden sobald es bekannt ist. Alles andere ist eine Wette darauf dass der Zusammenfasser es richtig hinbekommt.

**Kore:** Die Nebel-Metapher aus dem Blogpost ergibt jetzt viel Sinn. Das Leitschaf fuehrt alle mit voller Ueberzeugung zum falschen Stall.

**Orus:** Und alle folgen weil es noch nie falsch lag. Das ist der gefaehrliche Teil. Die Ueberzeugung wankt nicht, selbst wenn sich das Fundament verschiebt.
