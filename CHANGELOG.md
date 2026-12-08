# Changelog

All notable changes to this project are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versionierung: [SemVer](https://semver.org/). Die Version leitet GitVersion aus
der Commit-Historie ab (ADR-0009).

Kategorien je Eintrag: **Added** · **Changed** · **Deprecated** · **Removed** ·
**Fixed** · **Security**.

## [Unreleased]

### Added

- **Neuer Fragetyp „Checkbox".** Eine einzelne Checkbox mit der Fragetext als
  Beschriftung — für Einwilligungen und Kenntnisnahmen. Der Typ ist beim
  Anlegen ein Pflichtfeld: Ohne Haken lässt sich das Formular nicht absenden;
  „Pflichtfeld" abgeschaltet macht daraus einen freiwilligen Haken. Gespeichert
  wird nur „angekreuzt" (der Export schreibt „Ja"), ein nicht gesetzter Haken
  ist keine Antwort. Als Quelle einer bedingten Anzeige nutzbar.

- **Tabelle: neue Spaltenart „Datum".** Die Zelle ist ein Datumsfeld (Auswahl
  des Browsers), gespeichert als `JJJJ-MM-TT` und im Export als `TT.MM.JJJJ` —
  wie bei der Frage „Datum". Ein unmögliches Datum (30. Februar) wird auch
  serverseitig abgewiesen.

- **Infotext: mehrzeilig, längere Texte, einfaches HTML.** Der Text steht jetzt
  in einem mehrzeiligen Feld (bis 20.000 Zeichen); Zeilenumbrüche bleiben
  erhalten. Erlaubt sind `<p>`, `<br>`, `<b>`/`<strong>`, `<i>`/`<em>`, `<u>`,
  `<ul>`, `<ol>`, `<li>`, `<h3>`, `<h4>`, `<blockquote>`, `<hr>` und Links
  (`http`, `https`, `mailto` oder eine eigene Adresse mit `/`). Alles andere
  wird **nicht angezeigt**: Skripte, Formatvorlagen, eingebettete Seiten,
  Bilder, Ereignis-Attribute und `javascript:`-Adressen kommen nie auf die
  Seite, weil der Text in einen Baum zerlegt und daraus gerendert wird — es
  gibt kein `innerHTML`. **Sichtbare Änderung:** Die Beschriftung des Infotexts
  steht jetzt als Titel fett über dem Text, nicht mehr in einer Zeile mit ihm.

- **Neuer Fragetyp „Zahlenliste".** Die abgespeckte Veranstaltung: je Zeile
  eine Bezeichnung und ein Zahlenfeld, sonst nichts — ohne Termin, Obergrenze,
  „Ausgebucht"-Hinweis und ohne Platzbuchung. Gedacht für Zähllisten wie
  „Füxe / Aktive Burschen / Inaktive Burschen", die bisher als Veranstaltung
  zweckentfremdet wurden. Anders als bei der Veranstaltung ist eine
  eingetragene **0** eine Antwort und wird gespeichert und exportiert; nur ein
  leeres Feld zählt als „nicht ausgefüllt". Der Export legt je Zeile eine
  Zahlenspalte an. Im Builder erscheint der Typ in der Palette als
  „Zahlenliste". Bestehende Veranstaltungen bleiben unverändert.

- **Datei-Upload nennt Datei und Größe, solange er läuft.** Statt „Wird
  hochgeladen…" steht in der Ausfüllmaske jetzt „„Lebenslauf.pdf" (8,1 MB)
  wird übertragen…". Bei einer schlechten Mobilverbindung ist damit erkennbar,
  *welche* Datei unterwegs ist — der Moment, in dem sonst zweimal getippt oder
  neu geladen wird. Ein echter Fortschrittsbalken ist das nicht und wird auch
  nicht nachgereicht: er würde einen zweiten Transportweg neben `fetch`
  brauchen. Die Entscheidung steht in ADR-0014.

- **Geteilte Umfrage-Links zeigen den Formulartitel.** WhatsApp, Signal,
  Teams und andere Messenger zeigten für jede öffentliche Adresse nur
  „Formsache". Jetzt erscheinen der Formulartitel, die Organisation und die
  Einleitung der ersten Seite. Das gilt nur für ausfüllbare Formulare.
  Entwürfe, gelöschte, abgelaufene und volle Formulare bleiben bei
  „Formsache"; hinter einem Zugangswort erscheint nur der Titel. Wirkt mit der
  mitgelieferten nginx-Haustür
  ([ADR-0033](docs/architecture/0033-link-vorschau-per-ssi.md)).

- **Betriebsalarme lassen sich quittieren.** Eine Kennzahl, deren Ursache
  bekannt ist, meldete bisher bis zu ihrer Behebung alle sechs Stunden weiter —
  bei einer Platte, die erst am Freitag wächst, sind das zwölf Mails, die
  nichts Neues sagen. In *Systemverwaltung → Überwachung* steht neben jeder
  gerissenen Schwelle jetzt „Quittieren", mit einer Frist (24 Stunden, 7 oder
  30 Tage oder bis auf Weiteres) und einer kurzen Begründung. Die Ampel bleibt
  dabei rot: quittiert heißt stillgestellt, nicht behoben. Erholt sich die
  Kennzahl, verfällt die Quittierung — ein späterer Ausbruch ist ein neuer
  Vorfall und meldet sich wieder
  ([ADR-0016](docs/architecture/0016-betriebsueberwachung-und-alarmierung.md),
  Fortschreibung).

- **Bei Auswahl-Fragen lässt sich die Position von „Sonstiges" umschalten.**
  Die Option stand bisher immer am Ende der Liste. Ein neuer Schalter in den
  Fragen-Eigenschaften zeigt sie standardmäßig zuerst an, mit der Möglichkeit,
  auf „unten" zurückzuschalten — sichtbar nur, wenn „Sonstiges" überhaupt
  erlaubt ist.

### Changed

- **Versionierung auf GitVersion 7** (`gittools/actions` v5). Die Versionen
  bleiben dieselben (ADR-0009, Nachtrag).

- **Die Warteschlangen-Karte der Überwachung meldet jetzt auch gescheiterte
  Nachrichten.** Ihre Ampel hing allein am Alter der ältesten wartenden Zeile;
  über „Nachrichten scheitern" kam eine Mail, während die Karte grün blieb. Alle
  Ampeln der Ansicht kommen jetzt aus derselben Auswertung, die den Alarm
  verschickt. Die Alarmmail verweist außerdem auf „Überwachung" statt auf den
  Reiter „Betrieb", den es seit der Zusammenlegung nicht mehr gibt.

- **Benachrichtigungs-Vorlagen gehören jetzt der Organisation, nicht mehr der
  Installation.** Sie werden in den Organisationseinstellungen unter
  „Vorlagen" verwaltet statt in den Systemeinstellungen, und jede Organisation
  bearbeitet ihre eigenen unabhängig von allen anderen. Bestehende
  Organisationen haben beim Umstieg eine Kopie der bisherigen, gemeinsamen
  Vorlagen erhalten; neue Organisationen starten mit denselben Standardtexten.
  Die alte systemweite Verwaltung ist entfallen
  ([ADR-0032](docs/architecture/0032-benachrichtigungs-vorlagen-je-organisation.md)).

- **Die Anmeldeseite nennt die Organisation und wird ab zwei Angeboten zur
  Auswahl.** `oidcButtonLabel` ist wahlfrei und fiel für jede Organisation ohne
  eigene Beschriftung auf denselben Satz zurück — eine Installation mit
  mehreren solchen Organisationen zeigte wortgleiche Schaltflächen, die sich
  nur in ihrer Adresse unterschieden. Der Organisationsname stand bereits in
  der Antwort und führt die Schaltfläche jetzt an. Bei nur einer Organisation
  bleibt es bei der Schaltfläche; ab der zweiten treten eine Auswahlliste und
  eine einzelne Schaltfläche an ihre Stelle. Beides ist Anzeige: gewählt wird
  der `tenantId` der Startadresse, und ob eine Organisation SSO anbietet,
  entscheidet unverändert der Server.

- **Die Auswahl ist auf die Organisation dieser Adresse vorbelegt.** Führt eine
  Organisation eine eigene Basis-Adresse und wird die Anmeldeseite unter genau
  dieser aufgerufen, steht sie im Auswahlfeld schon vorn. Der Abgleich läuft
  serverseitig; es reist nur ein Ja/Nein je Organisation, keine Adresse. Tragen
  zwei Organisationen dieselbe Adresse — die Spalte hat keinen Unique-Index —,
  ist nichts vorbelegt: „zwei Treffer" beantwortet nicht, welche gemeint ist.
  Die Vorbelegung entscheidet nichts und ist frei änderbar.

- **Das Release-Modell steht fest:** jeder Push auf `main`, der die Pipeline
  grün durchläuft, ist eine stabile Fassung, und die Pipeline schreibt sie als
  Tag `vX.Y.Z` zurück. Vorher war mangels Versionsquelle jede Fassung eine
  Vorabfassung (`1.0.0-2`) — die rollenden Marken `latest`, `x` und `x.y`
  entstanden nie, obwohl `docker-compose.prod.yml` auf `latest` zurückfällt
  ([ADR-0009](docs/architecture/0009-ci-versioning-and-images.md),
  [Betrieb](docs/kb/09-betrieb.md#woher-eine-fassung-kommt)).

### Fixed

- **Barrierefreiheit: Sprachsteuerung erreicht Bedienelemente über ihren
  sichtbaren Text** (WCAG 2.5.3 „Beschriftung im Namen"). An fünf Stellen
  ersetzte der Screenreader-Name den sichtbaren Text; „Klick Weiter" oder
  „Klick Text" traf dort nichts. Die Namen beginnen jetzt mit dem, was zu
  sehen ist, und behalten den Zusatz:
  - Marke in der Kopfzeile: „Formsache Musterstadt, zum Dashboard" (vorher
    „Zum Dashboard von Musterstadt")
  - Fragetyp-Knopf im Builder: „Text – Frage 1 bearbeiten"
  - Seitenzeile im Builder: „Seite 2: Titel, 3 Fragen, von 3 Seiten" (die
    sichtbare Nummer steht vorn; eine Seite ohne Titel heißt „Seite 2:
    3 Fragen, von 3 Seiten" statt „Ohne Titel, …")
  - Blättern im Dashboard: „Zurück: vorherige Seite der Formularliste" /
    „Weiter: nächste Seite der Formularliste"
  - Superadmins: „Ernennung zurücknehmen: Name"

  Sichtbare Texte ändern sich nicht. Die a11y-Prüfung läuft mit
  `@axe-core/playwright` 4.14.1, das diese Regel prüft.

- **KI-Formularentwurf: Die Zeitgrenze greift verlässlich.** Beide
  KI-Anbindungen setzen die eigene Frist jetzt selbst durch, statt sich darauf
  zu verlassen, dass das Abbruchsignal durch das Anbieter-SDK hindurch
  ankommt. Mit dem Mistral-SDK 3.5 konnte eine Speicherbereinigung zur falschen
  Zeit die Verbindung kappen; die Anfrage wartete dann unbegrenzt statt nach
  der Frist mit „Zeitüberschreitung" zu enden. Ein Test erzwingt diese
  Speicherbereinigung für beide Anbieter.

- **Veranstaltung: langer Text bricht um, statt das Zahlenfeld zu verdrängen.**
  Bei einem langen Namen rutschte das Eingabefeld in der Ausfüllmaske auf eine
  eigene Zeile, auch auf breiten Bildschirmen. Jetzt wird der Text umbrochen
  und das Feld bleibt neben ihm; erst auf sehr schmalen Bildschirmen rückt es
  darunter.

- **e2e: „ohne Anmeldung"-Zusicherungen wurden von einer angemeldeten Person
  gemessen.** `browser.newContext()` ohne Argument übernimmt den
  `storageState` der Datei; der „Gast" war damit der Bearbeiter. 53 Stellen
  in 14 Dateien und der geteilte Helfer `redeemInvitation` nutzen jetzt
  `newGuestContext(browser)`, der den leeren Zustand ausdrücklich übergibt; ein
  Fall in `core-flow.spec.ts` misst über `/api/auth/me` (200 geerbt, 401 Gast).
  Betrifft nur die Testsuite, nicht die Anwendung.

- **Der Panel-Knopf des Builders auf schmalen Bildschirmen heißt nach seinem
  Inhalt.** Unterhalb von 1180 px stand dort immer „Eigenschaften", auch wenn
  keine Frage ausgewählt war und das Sheet die Fragetyp-Auswahl zeigte. Ohne
  Auswahl heißen Knopf und Sheet jetzt „Frage hinzufügen", mit Auswahl weiter
  „Eigenschaften".

- **Bei „Veranstaltung"-Fragen lässt sich die Teilnehmerzahl wieder auf leer
  zurücksetzen.** Der Zahlen-Stepper und die Pfeiltasten konnten wegen der
  unteren Grenze des Eingabefelds nicht bis 0 herunter — wer aus Versehen
  einmal hochgestellt hatte, kam über das Feld selbst nicht mehr zurück auf
  „keine Anmeldung". 0 zählt weiterhin nicht als Antwort, nur der Weg dorthin
  war blockiert.

- **Der Hinweistext unter „Adresse zu Ihrer Antwort" ist entfernt.** Er
  stimmte in der Sache nicht und war neben der Überschrift ohnehin
  überflüssig.
