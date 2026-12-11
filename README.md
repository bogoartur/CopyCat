![Clipurr · macOS clipboard history](art/cover.svg)

# Clipurr

A menu-bar clipboard history for macOS 26. Copy a screenshot of a whiteboard, copy something else, then find the screenshot by typing a word from the board. Apple Vision recognizes the text on your Mac.

**[Try the browser demo](https://www.arturbogo.dev/en-us/projects/clipurr/#lab-title)** · [See the native screens](https://www.arturbogo.dev/en-us/projects/clipurr/) · [Em português](https://www.arturbogo.dev/projects/clipurr/)

## Find the workshop notes

![Native Clipurr sample history and the result of searching for React](art/native.png)

Search for `React` in the demo. The image turns up because the word is in the workshop notes. The browser example uses sample OCR text. The screenshots above show the native app with sample content.

## Where a copy goes

![Pasteboard to extraction and history, with image recognition running separately and feeding the same search](art/flow.svg)

The monitor reads text, images and Finder references. The store removes duplicates and saves a local JSON history. An image appears immediately. When recognition finishes, its text is attached by item ID. If OCR fails, the image remains available.

Pin an item to keep it through automatic age and count limits. Explicit deletion still removes it. Re-copy rich or plain text from the list, or use Cmd+1 through Cmd+9 for recent entries. The monitor recognizes the app’s own writes.

## Build from source

Requires **macOS 26, Swift 6.2 and full Xcode 26 or newer with a compatible macOS SDK**. Command Line Tools alone are insufficient for the current dependencies.

```sh
git clone https://github.com/bogoartur/Clipurr.git
cd Clipurr
swift build
swift test
swift run Clipurr
```

Verified on October 3, 2026 with full Xcode: debug/release builds, 36 Swift Testing tests, and the XCTest serialization property test pass. Coverage includes rich/plain re-copy on a private pasteboard, pin retention, persistence and real Apple Vision OCR. A temporary app bundle was launched and image search was verified in the native interface. No signed release is published.

For synthetic sample content without monitoring the system clipboard:

```sh
swift run Clipurr --demo
```

Demo history uses a separate temporary directory. `CLIPURR_DATA_DIRECTORY` can also select a disposable storage directory for tests. Demo mode still permits manual re-copy; avoid clicking items if you want to preserve the system clipboard.

## Storage and permissions

History is written to `~/Library/Application Support/Clipurr/history.json`; OCR uses Apple Vision. The app does not encrypt the history file. There are no per-app exclusions or secret-detection filters. Optional auto-paste uses Accessibility permission to send Cmd+V. Launch-at-login and auto-paste still need end-to-end verification; they were not enabled during the demo.

## Source map

- `Sources/Clipurr/Domain`: monitoring, extraction, storage, OCR and preferences.
- `Sources/Clipurr/AppKit`: menu-bar popover and application wiring.
- `Sources/Clipurr/Views`: list, search, preview and settings.
- `Tests/ClipurrTests`: serialization and history-store tests.

## Em português

O Clipurr mantém no Mac um histórico de textos, imagens e referências de arquivos. Busque por `React` na demonstração para encontrar uma captura pelo texto dentro dela. No app nativo, o Apple Vision faz o reconhecimento localmente. O histórico fica em um arquivo JSON sem criptografia. O modo de demonstração usa exemplos e permite copiar itens manualmente.

[Artur Bogo](https://www.arturbogo.dev/) · [Estudo de caso](https://www.arturbogo.dev/projects/clipurr/)
