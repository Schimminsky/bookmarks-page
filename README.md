# bookmarks-page
Little side project to create a bookmarks page based on clojure.

## Entwicklungsumgebung

### Die Teile und wie sie zusammenhängen

```
Terminal                              Neovim
┌──────────────────────────┐          ┌───────────────────────────┐
│ lein repl                │  nREPL   │ Conjure (Plugin)          │
│ = laufendes Clojure      │◄─────────│ schickt Code zur REPL,    │
│   mit allen Bibliotheken │  Port in │ zeigt das Ergebnis an     │
│   aus project.clj        │ .nrepl-  │                           │
│                          │  port    │ clojure-lsp / clj-kondo   │
│                          │          │ (Fehler, Sprung zur       │
│                          │          │  Definition; ohne REPL)   │
└──────────────────────────┘          └───────────────────────────┘
```

- **Leiningen** liest `project.clj`, lädt die Bibliotheken herunter und startet Clojure.
- **`lein repl`** ist das eigentliche Clojure, das deinen Code ausführt. Es öffnet einen
  nREPL-Server und schreibt dessen Port in die Datei `.nrepl-port` im Projektordner.
- **Conjure** führt selbst keinen Clojure-Code aus. Es liest `.nrepl-port`, verbindet sich
  mit der REPL und schickt ihr den Code, den du auswertest.
- **Babashka-Notfall-REPL:** Findet Conjure beim Öffnen einer `.clj`-Datei keine
  `.nrepl-port`, startet es selbst eine kleine Babashka-REPL. Die kennt die Bibliotheken
  aus `project.clj` nicht (Compojure, Ring, …). Für dieses Projekt brauchst du `lein repl`.
  Sobald Conjure sich mit `lein repl` verbindet, beendet es die Babashka-REPL von selbst.
  Es gibt also keinen Konflikt.

### Ablauf beim Arbeiten

1. Im Projektordner in einem eigenen Terminal `lein repl` starten und **laufen lassen**,
   solange du Code aus Neovim auswerten willst.
2. Neovim öffnen. Conjure verbindet sich automatisch.
   War Neovim schon offen, in einer `.clj`-Datei `,cf` drücken (Verbindung über `.nrepl-port`).
3. Code auswerten:
   - `,ee`: die Form unter dem Cursor
   - `,er`: die äußerste Form, z. B. ein ganzes `defn`
   - `,eb`: die ganze Datei
   - `,lv`: das Conjure-Log daneben öffnen
4. Den Webserver aus der REPL starten und stoppen: Dafür kommt am Ende von `core.clj` ein
   `(comment …)`-Block (Abschnitt „Running interactively“ der Web-Anleitung). Darin die Form
   `(def server …)` bzw. `(.stop server)` mit `,ee` auswerten.
   Geänderte Funktionen wertest du einfach neu aus. Der Server muss dafür nicht neu starten.

**Nach einer Änderung an `project.clj`** (neue Bibliothek): `lein repl` beenden
(`Ctrl-d`), neu starten, dann in Neovim `,cf`.

**Typischer Fehler:** `Could not locate … on classpath` für eine Bibliothek, die in
`project.clj` steht, heißt meist: Die REPL wurde vor der Änderung gestartet, oder Conjure
hängt noch an der Babashka-REPL. Lösung wie oben: `lein repl` neu starten, `,cf`.

### Ohne REPL

- `lein run`: startet die Seite als eigenes Programm (Port 3000). Änderungen am Code
  wirken erst nach einem Neustart. Nicht gleichzeitig mit einem Server aus der REPL
  laufen lassen, beide wollen Port 3000.
- `lein test`: alle Tests ausführen.
