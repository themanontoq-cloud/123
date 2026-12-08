# Pay Effects (Fabric, Minecraft 1.21.11)

Das hier ist der Quellcode. Er muss einmal zu einer .jar gebaut werden.

## Bauen im Browser (kostenlos, nichts installieren)
1. Auf github.com anmelden und ein neues Repository erstellen.
2. ZIP entpacken und den INHALT des Ordners "PayEffects" hochladen ("uploading an existing file").
3. Der Ordner ".github" ist oft versteckt. Falls er fehlt: "Add file" > "Create new file",
   Name `.github/workflows/build.yml`, Inhalt aus der gleichnamigen Datei einfügen.
4. Tab "Actions" > "Mod bauen" abwarten.
5. Unten "PayEffects-Mod" herunterladen und entpacken.

## Installieren
In den mods-Ordner: payeffects-1.0.0.jar (nicht die "sources"-Datei), Fabric API und Mod Menu.
Fabric Loader für 1.21.11 muss installiert sein.

## Benutzen
- Einstellungen: Mods > Pay Effects > Einstellungen-Symbol
- Testen: /paytest 100b
- Ab 100M Funken, 1B Feuerwerk, 10B Blitz, 100B Atombombe. Darunter nichts.

## Wenn bei echtem Geld nichts passiert
Dein Server schreibt die Nachricht anders. Das Muster steht in config/payeffects.json unter "patterns".

## Wenn der Build rot ist
Die Fehlermeldung kopieren und im Chat schicken.
