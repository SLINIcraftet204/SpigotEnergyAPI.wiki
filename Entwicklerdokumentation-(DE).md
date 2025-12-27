## 1. Ziel der API
Die **SpigotEnergyAPI** ist eine modulare Infrastruktur-API für Paper / Spigot / Bukkit.
Sie stellt keine fertigen Maschinen oder Pipes bereit, sondern eine einheitliche Basis,
auf der andere Plugins (Module) aufbauen können.

Ziel ist es, dass mehrere unabhängige Plugins auf demselben Server
automatisch miteinander kompatible Netzwerke aufbauen können
(z. B. Steam-Pipes aus Plugin A → Maschine aus Plugin B).

Die API kümmert sich um:
- Persistente Blockdaten
- Block-Typing
- Netzwerkverbindungen
- Pfadsuche
- Transfer-Ticks

Die Module kümmern sich um:
- Blöcke, Items, Rezepte
- Gameplay-Logik
- Effekte, GUIs, Interaktionen

---

## 2. Grundkonzept

### 2.1 Alles ist ein normaler Block
Die API arbeitet mit normalen Minecraft-Blöcken, die über CustomBlockData
zusätzliche Metadaten erhalten.

Ein Block wird zu einem Modul-Block, indem ihm eine BlockType-ID zugewiesen wird:

```
fluxpipes:steam_pipe
fluxpipes:boiler
artifacts:scrubber
```

---

## 3. Module-System

### 3.1 Was ist ein Modul?
Ein Modul ist ein eigenes Plugin, das diese API nutzt und beim Start
seine Blocktypen registriert.

### 3.2 ApiModule Interface
```java
public interface ApiModule {
    String getModuleId();
    void onEnable(ModuleContext context);
    void onDisable();
}
```

### 3.3 Registrierung
```java
SpigotEnergyAPI.getInstance()
    .getModuleRegistry()
    .register(this, new FluxPipesModule());
```

---

## 4. Blocktypen & Registry

### 4.1 BlockTypeDescriptor
```java
BlockTypeDescriptor descriptor = BlockTypeDescriptor.builder()
    .id("fluxpipes:steam_pipe")
    .medium(NetworkMedium.STEAM)
    .role(NodeRole.PIPE)
    .capacity(0)
    .maxTransferPerTick(50)
    .connectFaces(Set.of(
        BlockFace.NORTH, BlockFace.SOUTH,
        BlockFace.EAST, BlockFace.WEST
    ))
    .build();
```

### 4.2 Registrierung
```java
context.getBlockTypeRegistry().register(descriptor);
```

---

## 5. CustomBlockApi
```java
CustomBlockApi.setType(block, "fluxpipes:steam_pipe");
```

Abfragen:
```java
CustomBlockApi.getType(block);
CustomBlockApi.getDescriptor(block);
```

---

## 6. Steam Storage
```java
SteamApi.setStoredSteam(block, 100);
SteamApi.addSteam(block, 25);
SteamApi.removeSteam(block, 10);
double steam = SteamApi.getStoredSteam(block);
```

---

## 7. Netzwerk & Transfer
Die SteamNetworkEngine:
- findet Producer
- sucht erreichbare Consumer/Storage per Pathfinder
- transferiert Steam über verbundene Pipes

Optional nutzbarer Pathfinder:
```java
SteamNetworkEngine.findPath(start, goal, maxNodes);
```

---

## 8. Plugin-übergreifende Kompatibilität
Alle Plugins verbinden sich automatisch,
wenn sie dasselbe Medium nutzen und kompatible Faces definieren.

---

## 9. Was diese API bewusst nicht macht
- Keine Items oder Rezepte
- Keine GUIs
- Kein Gameplay-Balancing
