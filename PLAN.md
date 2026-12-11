# HashHarness – Umsetzungsplan (iOS + Hub, Sideload)

## Kurzfassung

- Anforderung: bestehende **Abos** (Claude Pro/Max, ChatGPT Plus/Pro, weitere) nutzen, nicht nur API-Keys.
- Folge: Eine reine iOS-App ist dafür nicht machbar. Abo-Zugriff ist nur über die **offiziellen Clients der Anbieter** erlaubt (bei Anthropic: Claude.ai und die Claude-Code-CLI). Die CLIs laufen nicht auf iOS.
- Architektur deshalb zweiteilig:
  - **Hub** (TypeScript/Node) auf einem dauerhaft laufenden Rechner (Mac mini, Heimserver oder VPS). Er steuert die offiziellen CLIs (`claude`, `codex`, `gemini`) mit deinen Abo-Logins und verwaltet den gesamten Kontext.
  - **iOS-App** (SwiftUI, Sideload) als minimalistisches Chat-Frontend im Stil von ChatGPT, verbunden über Tailscale.
- So funktioniert vermutlich auch Turnstone: Das ist eine Mac-App, und die Agents laufen nur, solange der Mac an ist.
- API-Keys (OpenRouter u. a.) bleiben als Zusatz-Provider möglich.

## Rechtliche Lage der Abos (Stand Dez. 2026, aus Sekundärquellen)

| Anbieter | Abo in Dritt-Apps | Weg für uns | Risiko |
|---|---|---|---|
| Anthropic (Pro/Max) | Seit Feb. 2026 verboten (OAuth-Token nur in Claude Code/Claude.ai, auch nicht im Agent SDK) | Offizielle `claude`-CLI headless auf eigenem Rechner starten | Grauzone: die CLI aus eigener Software zu steuern ist nicht ausdrücklich geregelt; bei Verstoß droht Sperre |
| OpenAI (Plus/Pro) | Seit DevDay 2026 offizielles "Sign in with ChatGPT" für Partner-Tools | `codex`-CLI im Hub; prüfen, ob der Login auch direkt für eigene Apps freigegeben ist | gering bis mittel |
| Google (Gemini) | nicht geprüft | `gemini`-CLI im Hub | offen |
| Grok, Cursor u. a. | nicht geprüft | später | offen |

Vor dem Bau die Original-Bedingungen der Anbieter lesen, nicht nur Presseberichte.

## Architektur

```
iPhone (SwiftUI)                         Hub (Node/TS, Mac oder Linux)
 ├─ Sidebar / Chat / Projekte / Skills    ├─ REST + WebSocket API (Streaming)
 ├─ lokaler Cache (SwiftData)    ◄──────► ├─ SQLite: Projekte, Chats, Skills, Memory
 └─ Hub-Token im Keychain       Tailscale ├─ ContextBuilder
                                          ├─ Runner pro Anbieter
                                          │    ├─ ClaudeRunner  → claude -p --output-format stream-json
                                          │    ├─ CodexRunner   → codex exec --json
                                          │    ├─ GeminiRunner  → gemini -p
                                          │    └─ ApiRunner     → OpenRouter / API-Keys (optional)
                                          └─ Workspace je Projekt (Dateien, Skills, CLAUDE.md/AGENTS.md/GEMINI.md)
```

- **Hub ist die einzige Wahrheit.** Verlauf, Projekte, Skills und Memory liegen dort. Die App cacht nur.
- **CLIs im Chat-Modus:** Werkzeuge standardmäßig aus oder eingeschränkt. Pro Projekt optional freischaltbar, für echte Agent-Aufgaben.
- **Sessions:** Der Hub merkt sich die CLI-Session-ID pro Chat und Anbieter (z. B. `claude --resume`).
- **Modellwechsel mitten im Chat:** Der Hub speichert den Verlauf in einem eigenen Format. Beim Wechsel startet er eine neue CLI-Session und übergibt Verlauf und Kontext, bei langen Chats als Zusammenfassung plus letzte Nachrichten.
- **Erreichbarkeit:** Tailscale (keine offenen Ports). Zusätzlich ein Hub-Token zur Authentifizierung.
- **Warum Node/TS:** Die CLIs sind selbst npm-Pakete. Der Hub läuft gleich auf macOS und Linux und lässt sich in dieser Umgebung entwickeln und testen.

## Kontext-Management (Kernlogik im Hub)

Der Kontext wird nicht nur als Prompt übergeben, sondern auch in die nativen Mechanismen der CLIs geschrieben:

| Block | Claude | Codex | Gemini |
|---|---|---|---|
| Globale Anweisungen + Projekt-Systemprompt | `CLAUDE.md` im Projekt-Workspace / `--append-system-prompt` | `AGENTS.md` | `GEMINI.md` |
| Skills | `.claude/skills/<name>/SKILL.md` (nativ) | Skills-Verzeichnis (nativ) | Extension/Prompt-Injection |
| Projekt-Dateien | Workspace-Ordner | Workspace-Ordner | Workspace-Ordner |
| Memory | Abschnitt in der Kontextdatei | dito | dito |

- Ein Format für Skills und Projekte, der Hub erzeugt daraus die anbieterspezifischen Dateien.
- Ansicht "Was wird gesendet?" in der App: zeigt die erzeugten Dateien und Prompt-Blöcke.

## Skills-Sektion

- Skills im SKILL.md-Format (Frontmatter `name`, `description` + Markdown-Body), kompatibel mit Claude- und Codex-Skills.
- Modus pro Skill: `always` (wird immer in die Kontextdatei geschrieben), `available` (nativ, Modell lädt bei Bedarf), `manual` (Aufruf per `/name`).
- Scope: global oder pro Projekt; projektbezogene Skills überschreiben globale mit gleichem Namen.
- Import aus Ordner oder Git-Repo.

## Datenmodell (Hub, SQLite)

- `Project`: name, systemPrompt, defaultProvider/model, toolsEnabled, workspacePath
- `Skill`: name, description, body, scope, mode
- `ProjectSkill`: project, skill, mode-Override
- `Chat`: title, project?, createdAt
- `Message`: chat, role, content, provider, model, usage, createdAt
- `ProviderSession`: chat, provider, cliSessionId
- `MemoryItem`: project?, text, source

## iOS-App (minimalistisch, ChatGPT-ähnlich)

- **Sidebar:** Suche, "Neuer Chat", Projekte (aufklappbar), lose Chats, Einstellungen.
- **Chat:** Anbieter/Modell-Picker als Titel, Markdown + Code, ein Eingabefeld mit Senden/Stopp, Streaming über WebSocket.
- **Projekt-Ansicht:** Anweisungen, Dateien, Memory, aktive Skills, Standardmodell, Werkzeuge an/aus.
- **Skills-Ansicht:** Liste, Editor, Toggle `always`, Scope.
- **Einstellungen:** Hub-Adresse + Token, Anbieterstatus (eingeloggt? Limit erreicht?).
- Monochrom, Systemschrift, Dark/Light.

## Sideloading

- GitHub Actions (`macos-latest`) baut ein unsigniertes `.ipa` (`CODE_SIGNING_ALLOWED=NO`).
- Installation über SideStore/AltStore (kostenlose Apple-ID, 7 Tage gültig) oder Sideloadly; mit bezahltem Developer-Account 1 Jahr gültig.
- Projekt über XcodeGen (`project.yml`), damit es ohne Xcode im Repo pflegbar ist.

## Repo-Struktur

```
/hub        Node/TS: API, Runner, ContextBuilder, SQLite
/ios        SwiftUI-App, project.yml (XcodeGen)
/shared     API-Schema (OpenAPI/JSON), aus dem Swift- und TS-Typen entstehen
/.github    Workflows: Hub-Tests (Linux), iOS-Build (macOS)
```

## Meilensteine

1. **M0 – Machbarkeit (1–2 Tage):** Hub-Prototyp startet `claude -p` und `codex exec` headless, Streaming-JSON wird geparst, Session-Resume funktioniert. Entscheidet, ob der Ansatz trägt.
2. **M1 – Hub-Kern (3 Tage):** SQLite, REST/WebSocket-API, Chats, Wechsel zwischen Anbietern mit Verlaufsübergabe.
3. **M2 – iOS-Grundgerüst (2–3 Tage):** XcodeGen, Sidebar + Chat, Verbindung zum Hub, CI-Build, Sideload-Test.
4. **M3 – Projekte (2–3 Tage):** Workspaces, Systemprompt, Dateien-Upload, Erzeugung der Kontextdateien.
5. **M4 – Skills (2 Tage):** Skill-Verwaltung, Modi, Generierung pro CLI, Slash-Aufruf.
6. **M5 – Memory & Transparenz (2 Tage):** Memory, Ansicht "Was wird gesendet?", Anzeige von Status und Limits.
7. **M6 – Ausbau:** Gemini, API-Fallback (OpenRouter), Bilder, Suche, Export, Werkzeuge pro Projekt.

## Risiken

- **Anbieterbedingungen:** Ändert ein Anbieter seine Regeln, fällt der Zugang weg. Das ist das Kernrisiko des Produkts.
- **Erreichbarkeit:** Ohne laufenden Hub keine App. Mit Mac mini/VPS lösbar, aber Pflicht.
- **CLIs sind keine Chat-APIs:** Höhere Latenz, Formate können sich mit Updates ändern. Versionen pinnen, Parser testen.
- **Limits:** Abo-Limits gelten gemeinsam mit Claude.ai/ChatGPT.
- **Produkt vs. Eigennutzung:** Für dich allein überschaubar. Als Produkt (wie Turnstone) müsste jeder Nutzer seinen eigenen Hub betreiben. Das ist mehr Supportaufwand, und die Bedingungen der Anbieter müssen ausdrücklich passen.

## Offene Fragen

1. Wo läuft der Hub: eigener Mac, Mac mini oder Linux-VPS?
2. Welche Abos hast du konkret (Claude Pro/Max, ChatGPT Plus/Pro, Gemini, Grok)?
3. Reicht im Chat reiner Text, oder sollen die Agents auch Werkzeuge nutzen (Dateien, Web, Code)?
4. Kostenlose Apple-ID oder bezahlter Developer-Account?
