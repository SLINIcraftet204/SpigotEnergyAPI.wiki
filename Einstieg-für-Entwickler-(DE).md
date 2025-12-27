## Ziel dieser Seite
Diese Seite richtet sich an Entwickler, die **Module / Plugins** auf Basis der
**SpigotEnergyAPI** bauen möchten, ohne den kompletten API-Sourcecode lesen zu müssen.

Nach dieser Seite solltest du verstehen:
- wie ein Modul aufgebaut ist
- wie eigene Blocktypen registriert werden
- wie Netzwerke automatisch entstehen
- wie Steam / Energy transferiert wird

---

## 1. Voraussetzungen

- Paper / Spigot / Bukkit (Paper empfohlen)
- Java 17 oder höher
- Grundkenntnisse in Bukkit-Plugin-Entwicklung
- SpigotEnergyAPI als **Jar-Dependency**  
  (entweder aus den GitHub-Releases oder selbst gebaut)

Die API wird im Plugin-Ordner des Servers installiert und von Modulen über
`depend:` in der `plugin.yml` eingebunden.

---

## 2. Grundidee der API (wichtig!)

> **Die API verwaltet Netzwerke – dein Plugin verwaltet Gameplay**

Dein Plugin:
- platziert Blöcke
- weist Blocktypen zu
- erzeugt oder verbraucht Steam / Energy

Die API:
- erkennt Verbindungen
- sucht Pfade
- transferiert Medien
- verbindet verschiedene Plugins automatisch

---

## 3. Ein Modul erstellen (Minimal)

### 3.1 plugin.yml

```yaml
name: FluxPipes
version: 1.0.0
main: com.example.fluxpipes.FluxPipesPlugin
depend: [SpigotEnergyAPI]
```

---

## 4. ApiModule implementieren

```java
public class FluxPipesModule implements ApiModule {

    @Override
    public String getModuleId() {
        return "fluxpipes";
    }

    @Override
    public void onEnable(ModuleContext context) {
        registerBlocks(context);
    }

    @Override
    public void onDisable() {
        // optional cleanup
    }
}
```

---

## 5. Modul registrieren

Im `onEnable()` deines Plugins:

```java
SpigotEnergyAPI.getInstance()
    .getModuleRegistry()
    .register(this, new FluxPipesModule());
```

Ab diesem Zeitpunkt ist dein Modul bei der API bekannt.

---

## 6. Blocktypen registrieren (zentrales Konzept)

### 6.1 Beispiel: Steam Pipe

```java
BlockTypeDescriptor steamPipe = BlockTypeDescriptor.builder()
    .id("fluxpipes:steam_pipe")
    .medium(NetworkMedium.STEAM)
    .role(NodeRole.PIPE)
    .capacity(0)
    .maxTransferPerTick(50)
    .connectFaces(Set.of(
        BlockFace.NORTH,
        BlockFace.SOUTH,
        BlockFace.EAST,
        BlockFace.WEST
    ))
    .build();

context.getBlockTypeRegistry().register(steamPipe);
```

Die API weiß nun:
- dass dieser Block Steam transportiert
- wie er sich mit Nachbarblöcken verbindet
- wie viel pro Tick transferiert werden darf

---

## 7. Block beim Platzieren aktivieren

Beim `BlockPlaceEvent`:

```java
CustomBlockApi.setType(block, "fluxpipes:steam_pipe");
```

Mehr ist nicht nötig.
Der Block ist nun Teil des Netzwerks.

---

## 8. Steam erzeugen & verbrauchen

### 8.1 Producer (z. B. Boiler)

```java
SteamApi.addSteam(block, 20);
```

### 8.2 Consumer (z. B. Maschine)

```java
SteamApi.removeSteam(block, 10);
```

Die API übernimmt automatisch:
- Pfadsuche
- Verteilung
- Transferbegrenzungen

---

## 9. Plugin-übergreifende Verbindung

Wenn mehrere Plugins:
- dasselbe Medium (`STEAM`) nutzen
- kompatible `connectFaces` definieren

--> verbinden sich alle Blöcke automatisch,
ohne dass die Plugins voneinander wissen müssen.

---

## 10. Häufige Fehler

- BlockType nicht registriert → Block wird ignoriert
- CustomBlockApi nicht gesetzt → Block ist „normal“
- Unterschiedliche Medien → keine Verbindung
- Keine kompatiblen Faces → kein Pfad

---

## 11. Best Practices

- Verwende immer `modulename:blockname`
- Registriere Blocktypen nur im Modul-Enable
- Nutze die Storage-APIs der API
- Überlasse Routing & Transfer der API
