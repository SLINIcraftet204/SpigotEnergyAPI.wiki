## 1. Purpose of the API
SpigotEnergyAPI is a modular infrastructure API for Paper / Spigot / Bukkit.
It does not provide finished machines or pipes, but a shared foundation
that other plugins (modules) can build upon.

The goal is that multiple independent plugins on the same server
automatically form compatible networks
(e.g. Steam pipes from Plugin A → machine from Plugin B).

The API handles:
- Persistent block data
- Block typing
- Network connections
- Pathfinding
- Transfer ticks

Modules handle:
- Blocks, items, recipes
- Gameplay logic
- Effects, GUIs, interactions

---

## 2. Core Concept

### 2.1 Everything is a normal block
The API works with vanilla blocks extended via CustomBlockData.

A block becomes a module block by assigning a BlockType ID:

```
fluxpipes:steam_pipe
fluxpipes:boiler
artifacts:scrubber
```

---

## 3. Module System

### 3.1 What is a module?
A module is a separate plugin that uses this API and registers
its block types on startup.

### 3.2 ApiModule Interface
```java
public interface ApiModule {
    String getModuleId();
    void onEnable(ModuleContext context);
    void onDisable();
}
```

### 3.3 Registration
```java
SpigotEnergyAPI.getInstance()
    .getModuleRegistry()
    .register(this, new FluxPipesModule());
```

---

## 4. Block Types & Registry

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

### 4.2 Registration
```java
context.getBlockTypeRegistry().register(descriptor);
```

---

## 5. CustomBlockApi
```java
CustomBlockApi.setType(block, "fluxpipes:steam_pipe");
```

Querying:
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

## 7. Network & Transfer
The SteamNetworkEngine:
- finds producers
- searches reachable consumers/storage via pathfinding
- transfers steam through connected pipes

Optional pathfinder usage:
```java
SteamNetworkEngine.findPath(start, goal, maxNodes);
```

---

## 8. Cross-Plugin Compatibility
All plugins automatically connect
as long as they use the same medium and compatible faces.

---

## 9. What this API intentionally does NOT do
- No items or recipes
- No GUIs
- No gameplay balancing
