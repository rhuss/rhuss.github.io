---
post: "Three Hops Deep and No Browser in Sight"
language: de
hosts: mentor-newcomer
structure: walkthrough
host1: Orus
host2: Kore
generated: 2026-06-20
---

**Orus:** [freundlich] Heute reden wir ueber ein Problem, das auftaucht, wenn KI-Agenten auf deine Daten zugreifen muessen. Deinen Google Kalender, deine Mails, deine Dateien. Auf deinem Laptop funktioniert das problemlos. Aber es wird richtig kompliziert, wenn der Agent nicht mehr auf deinem Rechner laeuft.

**Kore:** [neugierig] Okay, Moment. Bevor wir da einsteigen: Wenn du sagst, ein Agent greift auf meinen Google Kalender zu, was heisst das eigentlich? Kennt der mein Passwort?

**Orus:** Nein, der sieht dein Passwort nie. Was passiert ist: Dein Computer oeffnet eine Seite von Google, auf der steht sowas wie "Diese App moechte deinen Kalender lesen. Erlauben oder ablehnen?" Und du klickst auf Erlauben. Google gibt der App dann einen digitalen Ausweis, ein sogenanntes Token. Die App zeigt dieses Token bei Google vor, jedes Mal wenn sie deinen Kalender lesen will. Google prueft das und sagt "ja, die Person hat das erlaubt."

**Kore:** Also ist das Token wie ein Besucherausweis? Den bekommt man am Empfang, und dann kann man sich im Gebaeude bewegen?

**Orus:** Genau. Und auf dem Ausweis stehen Regeln. Da koennte stehen "darf Kalender anschauen, aber keine Mails verschicken." Diese Regeln heissen Scopes.

**Kore:** Okay, das verstehe ich. Und was geht dann kaputt?

**Orus:** Auf deinem Laptop funktioniert alles, weil die App einfach deinen Browser oeffnen und dir diese Google-Seite zeigen kann. Du klickst auf Erlauben, das Token kommt zurueck, fertig. Aber jetzt stell dir vor, der Agent laeuft nicht auf deinem Laptop. Er laeuft auf einem Server irgendwo, in einem Rechenzentrum, vielleicht in einem Container. Da gibt es keinen Bildschirm. Keinen Browser. Niemand sitzt davor.

**Kore:** [verwirrt] Und wie fragt er mich dann um Erlaubnis, wenn es keinen Bildschirm gibt?

**Orus:** Das ist genau das Problem. Die Erlaubnis-Seite, die sogenannte Consent-Seite, braucht einen Browser und einen Menschen der draufschaut. Ohne Browser steckt der Agent fest. Er braucht den Besucherausweis von Google, aber er kann dich nicht zum Empfang bringen um einen zu holen.

**Kore:** Kann er mir nicht einfach einen Link schicken?

**Orus:** [schmunzelnd] Du bist der Sache schon auf der Spur. Das ist tatsaechlich einer der Ansaetze. Man schickt dem Nutzer einen Link per E-Mail oder Slack, der klickt drauf, macht die Freigabe im Browser, und das Token geht zurueck an den Server. Funktioniert, ist aber umstaendlich. Der Agent muss deine E-Mail oder deinen Slack-Namen kennen. Und was, wenn du die Nachricht eine Stunde nicht siehst? Der Agent sitzt da und wartet.

**Kore:** Das klingt nervig. Aber okay, fuer einen einzelnen Agenten geht es noch. Du hast aber was von "drei Hops tief" gesagt. Was bedeutet das?

**Orus:** Richtig. Hier wird es schwieriger. Sagen wir, du sagst deinem KI-Assistenten: "Organisier ein Meeting mit dem Team und haeng das neueste Design-Dokument an." Dein Assistent macht nicht alles selbst. Er ruft einen Planungs-Agenten. Der Planungs-Agent ruft einen Kalender-Agenten. Der Kalender-Agent ruft einen Google-Server um deinen Kalender zu lesen. Das sind drei Schritte, drei Hops. Der Google-Server am Ende dieser Kette braucht dein Token, aber er hat keine Ahnung wer du bist. Er hat nur eine Anfrage vom Kalender-Agenten bekommen, der seine Anfrage vom Planungs-Agenten hatte. Du, der Mensch mit dem Browser, bist drei Hops entfernt.

**Kore:** [ueberrascht] Oh. Also der Google-Server am Ende kann mich gar nicht um Erlaubnis fragen, weil er nicht mal weiss, dass es mich gibt?

**Orus:** Genau. Und selbst wenn er versuchen wuerde, eine Fehlermeldung zurueckzuschicken, muesste die durch den Kalender-Agenten, dann durch den Planungs-Agenten, dann zu deinem Assistenten, und erst dann zu dir. Jeder dieser Agenten ist eine KI. Die koennte den Fehler umformulieren, versuchen das Problem selbst zu loesen, oder die Nachricht einfach verlieren.

**Kore:** Das ist wie Stille Post, aber mit Robotern.

**Orus:** [lacht] Im Grunde ja. Und die Nachricht die hinten rauskommt sieht vielleicht ganz anders aus als das was vorne reinging.

**Kore:** Also was machen die Leute heute? Gibt es eine Loesung?

**Orus:** Es gibt ungefaehr fuenf Ansaetze. Keiner funktioniert richtig. Der einfachste: Man gibt dem Server ein einziges Master-Konto fuer Google. Alle Anfragen laufen ueber dasselbe Konto. Einfach einzurichten, furchtbar fuer die Sicherheit. Wenn das eine Konto gehackt wird, sind alle betroffen. Und man kann nicht nachvollziehen, wer was gemacht hat.

**Kore:** Das ist so, als wuerde man allen im Buero den gleichen Schluessel geben.

**Orus:** Genau. Ein anderer Ansatz: Du holst dir selbst ein Google-Token, ausserhalb des Systems, und gibst es dem Server. Aber der Server kann nicht pruefen, ob das Token ordentlich erworben wurde. Als wuerde dir jemand einen Besucherausweis geben, den er auf dem Boden gefunden hat.

**Kore:** [besorgt] Das klingt unsicher. Was ist mit den anderen Ansaetzen?

**Orus:** Es gibt SSO-Foederation. Da wird das Login-System deiner Firma, zum Beispiel Keycloak, so eingerichtet, dass es mit Google fuer dich spricht. Wenn du dein Google-Konto schon mit dem Firmen-Login verknuepft hast, kann das ohne Browser funktionieren. Die Firma speichert die Google-Tokens. Aber der Haken: Die Scopes, also die Regeln auf dem Ausweis, werden bei der Einrichtung festgelegt. Wenn ein neuer Agent eine Berechtigung braucht, die niemand vorhergesehen hat, muss jemand das System umkonfigurieren.

**Kore:** Man muss also die Zukunft vorhersagen? Im Voraus wissen, was die Agenten jemals brauchen werden?

**Orus:** Genau das Problem. Man nennt das Pre-flight Consent. Man fragt alles im Voraus an und hofft, dass es reicht. Nutzer bekommen eine lange Liste von Berechtigungen und klicken einfach auf Erlauben ohne zu lesen. Womit der ganze Sinn verloren geht.

**Kore:** [nachdenklich] Das erinnert mich an diese Cookie-Banner. Jeder klickt einfach auf Alle akzeptieren.

**Orus:** Gleiches Muster, gleiches Problem. Es gibt aber einen Vorschlag, den ich wirklich spannend finde. Er heisst AAuth und kommt von Dick Hardt, der Person die OAuth 2.0 erfunden hat. Statt einmal alle Berechtigungen abzufragen, fuehrt AAuth einen sogenannten Person Server ein. Stell dir den vor wie deinen persoenlichen Tuersteher.

**Kore:** Einen Tuersteher? Wie vor einer Bar?

**Orus:** [amuesiert] So aehnlich. Der Person Server weiss wer du bist und was du freigegeben hast. Wenn ein Agent etwas in deinem Namen tun will, haelt er nicht dein Token. Stattdessen geht er zum Person Server und sagt "diese Person moechte, dass ich ihren Kalender lese." Der Person Server prueft: Hat die Person das genehmigt? Passt es zu dem, worum sie den Agenten gebeten hat? Wenn ja, gibt er eine kurzlebige Freigabe. Wenn nein, kann er dich fragen.

**Kore:** Also wird jede einzelne Anfrage geprueft?

**Orus:** Das ist die Idee. Und es gibt das Konzept einer "Mission." Du sagst dem Agenten "organisier ein Meeting mit dem Team und haeng das Design-Dokument an." Das wird zur Mission. Jede Anfrage des Agenten wird gegen diese Mission geprueft. Kalender lesen um freie Termine zu finden? Im Rahmen, automatisch genehmigt. Eine Mail an jemanden schicken der nicht im Team ist? Ausserhalb des Rahmens, abgelehnt oder an dich weitergeleitet.

**Kore:** [begeistert] Oh, das ist clever! Der Agent kann also nur das tun, worum ich ihn tatsaechlich gebeten habe?

**Orus:** In der Theorie, ja. Der Haken: AAuth ist noch ganz neu. Ein frueher IETF-Entwurf. Und es funktioniert nur, wenn Google, Microsoft und die anderen grossen Anbieter sich darauf einlassen, das AAuth-Protokoll zu sprechen. Heute akzeptiert Google nur Google-Tokens. Von AAuth weiss es nichts.

**Kore:** Also ein Henne-Ei-Problem? Die Loesung existiert, aber niemand unterstuetzt sie?

**Orus:** Vorerst. Das grosse Bild ist: Die Technik fuer den Transport von Tokens haben wir im Griff. Das schwierige Problem ist die Zustimmung. Dich, den Menschen, dazu zu bringen, die richtige Entscheidung ueber die richtige Berechtigung zum richtigen Zeitpunkt zu treffen, wenn der Agent der fragt drei Hops tief steckt und deinen Browser nicht erreichen kann.

**Kore:** [nachdenklich] Und bis das geloest ist, leben wir mit Notloesungen.

**Orus:** [ehrlich] So ist es. Auf deinem Laptop spielt das alles keine Rolle. Drei Hops tief und kein Browser in Sicht, das ist das ganze Problem.

**Kore:** Naja, jetzt verstehe ich wenigstens warum das so schwer ist. Danke fuers Durchgehen, Orus.

**Orus:** Gerne. Und wer die ganzen Details zu den fuenf Ansaetzen und AAuth will, der Blogpost hat alles drin.
