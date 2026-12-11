# HashHarness – Umsetzungsplan (iOS, Sideload)

## Kurzfassung

- Native iOS-App (SwiftUI, iOS 17+), lokal-first, kein eigenes Backend in v1.
- Ein Chat-Interface für mehrere Anbieter (Anthropic, OpenAI, Google, OpenRouter, optional lokal via Ollama/LM Studio im LAN).
- Kern-Differenzierung: **Projekte** (eigener Kontext, Dateien, Memory, Standardmodell) und **Skills** (wiederverwendbare Anweisungsblöcke, global oder pro Projekt "immer aktiv").
- Design: minimalistisch, ChatGPT-ähnlich (Sidebar + Chat, ein Eingabefeld, Modell-Picker oben).
- Build über GitHub Actions (macOS-Runner) → unsigniertes `.ipa` → Signieren/Installieren via SideStore/AltStore oder Sideloadly.

## Kritischer Punkt vorab: "Alle Abos nutzen"

Consumer-Abos (ChatGPT Plus, Claude Pro/Max, Gemini Advanced) haben **keine offizielle API**. Optionen:

| Weg | Status | Risiko |
|---|---|---|
| API-Keys (BYOK, Pay-per-Token) | offiziell, stabil | Kosten zusätzlich zum Abo |
| OpenRouter (ein Key, alle Modelle) | offiziell | kleiner Aufschlag |
| OAuth-Token aus Abo (z. B. Claude-Code-/Codex-Login) wiederverwenden | inoffiziell / teils explizit verboten | Account-Sperre, bricht jederzeit |
| Web-Session-Scraping | AGB-Verstoß | hoch, wartungsintensiv |

Empfehlung: v1 strikt **BYOK + OpenRouter**. Abo-Nutzung nur, wo ein Anbieter es offiziell für Drittclients erlaubt – vorher pro Anbieter prüfen. Für ein späteres Produkt (nicht nur Sideload) ist das ein Business-Risiko, kein Feature.

## Architektur

```
SwiftUI Views
   │
ViewModels (@Observable)
   │
ChatService ──► ContextBuilder ──► ProviderRouter ──► Provider-Adapter (Anthropic / OpenAI / Gemini / OpenAI-kompatibel)
   │                 │                                      │
SwiftData-Store   Projekte, Skills, Memory, Dateien        SSE-Streaming via URLSession.bytes
Keychain (API-Keys)
```

- **Persistenz:** SwiftData (Projekte, Chats, Nachrichten, Skills, Memory-Einträge, Dateien-Metadaten). Dateien im App-Container.
- **Secrets:** API-Keys ausschließlich im Keychain.
- **Provider-Abstraktion:** ein Protokoll `LLMProvider` mit `stream(request) -> AsyncThrowingStream<Delta>`; einheitliches internes Nachrichtenformat, Adapter übersetzen.
- **Modellwechsel mitten im Chat:** möglich, da Verlauf im internen Format liegt; Adapter konvertiert.
- **Sync (später):** CloudKit (mit Sideload/Free-Account nicht verfügbar → erst mit bezahltem Developer-Account) oder eigenes Backend (Supabase).

## Datenmodell (v1)

- `Project`: name, icon/farbe, systemPrompt, defaultModel, activeSkills[], files[], memory[]
- `Chat`: title, project?, model, createdAt, messages[]
- `Message`: role, content (Text + Anhänge), model, tokenUsage, createdAt
- `Skill`: name, beschreibung, instructions (Markdown), scope (global/projekt), mode (`always` | `manual` | `auto`)
- `MemoryItem`: text, project?, source (manuell/aus Chat extrahiert)
- `ProviderConfig`: provider, baseURL, keyRef (Keychain), aktivierte Modelle

## Kontext-Management (Kernlogik)

Reihenfolge, die `ContextBuilder` pro Anfrage zusammensetzt:

1. Globale Basis-Anweisung (Nutzerprofil, Sprache, Stil)
2. Globale Skills mit `mode = always`
3. Projekt-Systemprompt
4. Projekt-Skills mit `mode = always` + manuell per `/skill` aktivierte
5. Projekt-Memory (kurze Fakten)
6. Projekt-Dateien (v1: vollständig, wenn klein; v2: Retrieval/Embeddings)
7. Chat-Verlauf (gekürzt, wenn Kontextfenster knapp; ältere Teile zusammenfassen)

- Transparenz: Ansicht "Was wird gesendet?" mit Token-Schätzung pro Block.
- Prompt-Caching (Anthropic/OpenAI) für die statischen Blöcke 1–6 nutzen → spart Kosten.

## Skills-Sektion

- Liste aller Skills, Editor (Markdown), Toggle "immer nutzen", Scope global/Projekt.
- Import im SKILL.md-Format (Frontmatter `name`, `description` + Body) → kompatibel mit bestehenden Claude-Skills.
- `auto`-Modus (v2): nur `description` wird gesendet, Modell lädt Skill-Inhalt bei Bedarf per Tool-Call nach – spart Kontext.
- Aufruf im Chat per `/skillname`.

## UI (minimalistisch, ChatGPT-ähnlich)

- **Sidebar:** Suche, "Neuer Chat", Projekte (aufklappbar mit ihren Chats), lose Chats, unten Einstellungen.
- **Chat:** Modell-Picker als Titel oben, Nachrichten ohne Bubbles für Assistent, Markdown + Codeblöcke, ein Eingabefeld unten (Anhang, Senden/Stopp).
- **Projekt-Ansicht:** Anweisungen, Dateien, Memory, aktive Skills, Standardmodell.
- **Einstellungen:** Anbieter & Keys, Skills, Profil/Basis-Anweisung, Export.
- Monochrom, Systemschrift, Dark/Light, keine Deko.

## Sideloading

- Kein Mac nötig zum Bauen: GitHub Actions `macos-latest` baut unsigniertes `.ipa` (`xcodebuild archive` mit `CODE_SIGNING_ALLOWED=NO`), Artefakt zum Download.
- Installation:
  - **SideStore/AltStore** (kostenlose Apple-ID): 7-Tage-Signatur, max. 3 Apps, Auto-Refresh.
  - **Bezahlter Developer-Account (99 USD/Jahr):** 1 Jahr gültig, CloudKit/Push möglich, TestFlight als Alternative zum Sideload.
- Projekt-Setup mit **XcodeGen** (`project.yml`) statt `.xcodeproj` im Repo → in Linux-Umgebung editierbar, auf CI generiert.

## Meilensteine

1. **M0 – Gerüst (1–2 Tage):** XcodeGen-Projekt, SwiftUI-Shell (Sidebar + Chat), CI-Workflow baut `.ipa`, Sideload-Test auf Gerät.
2. **M1 – Chat (2–3 Tage):** Provider-Protokoll, Anthropic + OpenAI-kompatibel (deckt OpenRouter, Ollama ab), Streaming, Keychain, Modell-Picker, SwiftData-Verlauf.
3. **M2 – Projekte (2–3 Tage):** Projekt-CRUD, Systemprompt, Standardmodell, Dateien (Text/PDF-Extraktion), ContextBuilder.
4. **M3 – Skills (2 Tage):** Skill-Verwaltung, `always`/`manual`, Slash-Aufruf, SKILL.md-Import.
5. **M4 – Memory & Transparenz (2 Tage):** Memory-Einträge, "Was wird gesendet"-Ansicht, Token-/Kostenanzeige.
6. **M5 – Feinschliff:** Gemini-Adapter, Bilder-Input, Suche, Export/Import (JSON), Verlaufs-Zusammenfassung.
7. **Später:** Sync (CloudKit/Supabase), `auto`-Skills via Tool-Calls, MCP-Client, Embeddings-Retrieval.

## Risiken

- Abo-Nutzung (siehe oben) – größtes Risiko für das Produktversprechen.
- iOS-Build ohne Mac: Debugging nur über CI-Logs und Gerät; Simulator-Tests nur auf CI.
- 7-Tage-Signatur mit kostenloser Apple-ID nervt im Alltag.
- Wettbewerb: TypingMind, Msty, BoltAI, Chatbox, OpenRouter-Chat bieten BYOK-Multimodell bereits; Differenzierung muss über Projekte/Skills/Kontext-Qualität laufen.

## Offene Fragen

1. Abo-Frage: BYOK/OpenRouter für v1 ok?
2. Hast du Zugriff auf einen Mac oder sollen wir komplett über GitHub Actions bauen?
3. Kostenlose Apple-ID (7 Tage) oder bezahlter Developer-Account?
4. Welche Anbieter zuerst (Vorschlag: Anthropic, OpenAI, OpenRouter)?
5. Reine Eigennutzung oder später als Produkt (beeinflusst Backend/Sync-Entscheidung)?
