# zproot-android

Android-Frontend für [zproot](https://github.com/zproot/zproot) — Linux auf Android ohne Root oder Termux.

Der ptrace-Tracer ist in Zig geschrieben und befindet sich im [zproot](https://github.com/zproot/zproot)-Repository. Dieses Repository enthält nur die Android-App.

## Was es macht

- Installieren und Ausführen von Linux-Distributionen (Alpine, Debian, Ubuntu und mehr...) auf jedem Android-Gerät
- Kein Root, kein Termux, kein separater X11-Server
- Sideload- und F-Droid-freundlich, kein Play Store erforderlich
- MIT-lizenziert

## Status

In Arbeit. Die M9/M10-Implementierung ist vorhanden: Die Alpine-Installation wird im app-privaten Speicher bereitgestellt und validiert, und der PT_INTERP-Loader wird für Android gebaut. Die End-to-End-Verifizierung des aktualisierten Installers und der dynamisch gelinkten Gastausführung auf einem Gerät oder Emulator steht noch aus. Das Umschreiben von Pfaden wurde zuvor End-to-End verifiziert.

| Komponente | Status |
|-----------|--------|
| APK-Gerüst | erledigt |
| Vordergrunddienst | nicht gestartet |
| Alpine-Download und -Extraktion (M9) | implementiert; Geräteüberprüfung ausstehend |
| Statische BusyBox-Shell | im Alpine-Basisystem vorhanden; temporär bis zur zyx-Integration |
| Dynamisch gelinkte Binärdateien (M10) | implementiert; Geräteüberprüfung ausstehend |
| Terminal-UI | nicht gestartet |
| Multi-Distro-Registrierung | nicht gestartet |
| Wayland-Compositor | geplant |

Erwarten Sie noch keinen nutzbaren Linux-Container. Wenn Sie heute etwas Nutzbares benötigen, verwenden Sie [pr](https://github.com/oonid/pr) oder [Termux](https://github.com/termux/termux-app).

## Wie es funktioniert

Die App bündelt eine native aarch64-Binärdatei (`libzproot.so`), die aus [zproot](https://github.com/zproot/zproot) gebaut wurde. Diese Binärdatei verwendet das Linux-`ptrace()`, um Systemaufrufe abzufangen und Dateisystempfade zu übersetzen, wodurch ein virtuelles Root-Dateisystem ohne Root-Rechte erstellt wird.

Wenn ein Gastprogramm `openat("/etc/passwd")` aufruft, schreibt der Tracer das Systemaufruf-Argument so um, dass es auf `/data/data/com.zproot/files/rootfs/etc/passwd` zeigt. Der Kernel öffnet die echte Datei. Der Gast sieht `/etc/passwd`.

## Build

Die Tracer-Binärdatei ist nicht eingecheckt. Sie wird entweder von einem Release heruntergeladen oder von der CI gebaut.

### Über GitHub Actions

Jeder Push auf dieses Repository löst einen Workflow aus, der:

1. `zproot/zproot` klont
2. `zproot` und den PT_INTERP-Loader für `aarch64-linux-android` baut
3. Sie als `libzproot.so` und `libzproot-loader.so` in `app/src/main/jniLibs/arm64-v8a/` paketiert
4. Android-Unit-Tests und `./gradlew assembleRelease` ausführt
5. Die APK als Artefakt hochlädt

Laden Sie die APK über den [Actions-Tab](https://github.com/zproot/zproot-android/actions) herunter.

### Lokal

Voraussetzungen:

- ***JDK 17***
- ***Android SDK*** mit Build-Tools und Platform-Tools
- ***Zig 0.16.0*** (nur wenn Sie den Tracer selbst bauen)

## Installation

```bash
git clone https://github.com/zproot/zproot-android
cd zproot-android

# Option A: fetch a prebuilt tracer
./scripts/fetch-binary.sh

# Option B: build the tracer from source
git clone https://github.com/zproot/zproot ../zproot
cd ../zproot && zig build -Dtarget=aarch64-linux-android -Doptimize=ReleaseSafe
cp zig-out/bin/zproot ../zproot-android/app/src/main/jniLibs/arm64-v8a/libzproot.so
cp zig-out/bin/zproot-loader ../zproot-android/app/src/main/jniLibs/arm64-v8a/libzproot-loader.so

# Build the APK
cd ../zproot-android
./gradlew assembleRelease
```

## Die APK befindet sich unter:

```
app/build/outputs/apk/release/app-release.apk
```

## Installieren mit:

```bash
adb install -r app/build/outputs/apk/release/app-release.apk
```

## Projektstruktur

```
zproot-android/
├── app/                       Android-Anwendungsmodul
│   ├── build.gradle.kts
│   └── src/main/
│       ├── AndroidManifest.xml
│       ├── java/com/zproot/
│       │   ├── ZActivity.kt           Compose-UI
│       │   └── RootfsManager.kt       Herunterladen, Extrahieren, Symlink
│       └── jniLibs/arm64-v8a/
│           ├── libzproot.so           Tracer (nicht eingecheckt)
│           └── libzproot-loader.so    PT_INTERP-Loader (nicht eingecheckt)
├── core/                      Shared-Library-Modul (geplant)
├── feature/                   Feature-Module (geplant)
├── native/                    Native-Build-Bereitstellung
├── rootfs/                    Rezepte pro Distribution
├── service/                   Vordergrunddienst (geplant)
├── compositor/                Wayland-Compositor (geplant)
├── scripts/                   Build- und Fetch-Skripte
├── docs/                      Architektur- und Designnotizen
├── test/                      Unit- und instrumentierte Tests
├── tools/                     Entwickler-Dienstprogramme
├── distribution/              F-Droid-Metadaten
├── third-party/               Gebündelte Abhängigkeiten und Lizenzen
├── translations/              strings.xml pro Sprache
├── configs/                   Editor- und Linter-Konfigurationen
├── assets/                    Laufzeit-Assets
├── build-logic/               Gradle-Konventions-Plugins
├── gradle/                    Wrapper und Versionskatalog
├── releases/                  Versionshinweise
├── patches/                   Abhängigkeits-Patches
├── dist/                      Build-Ausgabe-Bereitstellung
├── .github/                   Workflows und Issue-Vorlagen
├── build.gradle.kts
├── settings.gradle.kts
├── gradle.properties
├── gradlew
├── gradlew.bat
├── LICENSE
└── README.md
```

## Hinweise zur Android-Kompatibilität

Android erzwingt Einschränkungen für App-Prozesse, die ein `ptrace-`Tracer umgehen muss:

- ***W^X (Write-XOR-Execute)***: Verhindert die Ausführung von Dateien in app-schreibbaren Verzeichnissen. Der Tracer und der Loader befinden sich in `nativeLibraryDir` und heißen `lib*.so`.
- ***SELinux***: Blockiert bestimmte Dateisystemoperationen. Die App greift auf nichts außerhalb ihres eigenen `filesDir` zu.
- ***Zygote seccomp***: Blockiert 18+ `Systemaufrufe` über einen `BPF-Filter`. Der Tracer fängt `SIGSYS` ab und gibt `-ENOSYS` zurück, damit Aufrufer auf ältere `Systemaufruf-`Varianten zurückgreifen.
- ***Phantom Process Killer (Android 12+)***: Tötet abgezweigte Kindprozesse, die im Hintergrund zu viel CPU verbrauchen. Ein Vordergrunddienst mit einer permanenten Benachrichtigung ist die einzige Nicht-Root-Gegenmaßnahme.

## Datenpersistenz

Das Rootfs befindet sich in `/data/data/com.zproot/files/rootfs/`. Es überlebt App-Neustarts, Neustarts des Geräts und Updates. Es wird nur gelöscht, wenn der Benutzer die App deinstalliert oder ihre Daten löscht.

Die Installation einer Distribution extrahiert ein Tarball in dieses Verzeichnis. Das Entfernen einer Distribution ist ein `rm -rf` auf das Unterverzeichnis. Kein Dateisystem, kein Mount, keine Image-Datei.

## Bauen für andere ABIs

> Derzeit wird nur arm64-v8a unterstützt.

| ABI | Tracer | Loader | Status |
|-----|--------|--------|--------|
| arm64-v8a | ja | ja | unterstützt |
| x86_64 ja | teilweise | M10-Überprüfung | ausstehend |
| armeabi-v7a | nein | nein | nicht | gestartet |
| x86 | nein | nein | nicht | gestartet |

32-Bit-Ziele benötigen separate Register`-Structs`, `Systemaufruf-`Tabellen und `_start`-Assembler. Siehe [docs/architecture/architecture.md](docs/architecture/architecture.md) im Tracer-Repository.

## Lizenz

[MIT](LICENSE)

## Hinweis

Der Tracer ist eine Clean-Room-Neuimplementierung. Es wurde kein Quellcode von [proot](https://github.com/proot-me/proot), [termux-proot](https://github.com/termux/proot) oder [proot-distro](https://github.com/termux/proot-distro) gelesen, kopiert oder übersetzt. Siehe [docs/clean-room.md](docs/clean-room.md) im Tracer-Repository.

## Verwandte Repositories

- [zproot/zproot](https://github.com/zproot/zproot) — Tracer-Kern, geschrieben in Zig
- [zproot/.github](https://github.com/zproot/.github) — Organisationsprofil
