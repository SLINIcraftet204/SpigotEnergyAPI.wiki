## Purpose of this page
This page is for developers who want to build **modules / plugins**
on top of **SpigotEnergyAPI** without reading the entire API source code.

After this page, you should understand:
- how a module is structured
- how block types are registered
- how networks form automatically
- how steam / energy is transferred

---

## 1. Requirements

- Paper / Spigot / Bukkit (Paper recommended)
- Java 17+
- Basic Bukkit plugin development knowledge
- SpigotEnergyAPI as a **jar dependency**
  (downloaded from GitHub Releases or built manually)

The API jar is installed on the server and referenced via
`depend:` in the module's `plugin.yml`.

---

## 2. Core idea (important!)

> **The API handles networks – your plugin handles gameplay**

Your plugin:
- places blocks
- assigns block types
- produces or consumes steam / energy

The API:
- detects connections
- finds paths
- transfers media
- connects plugins automatically

---

## 3. Creating a module (minimal)

### plugin.yml

```yaml
name: FluxPipes
version: 1.0.0
main: com.example.fluxpipes.FluxPipesPlugin
depend: [SpigotEnergyAPI]
```

---

## 4. Implement ApiModule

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
    public void onDisable() {}
}
```

---

## 5. Register the module

Inside your plugin's `onEnable()`:

```java
SpigotEnergyAPI.getInstance()
    .getModuleRegistry()
    .register(this, new FluxPipesModule());
```

From this moment on, the API is aware of your module.

---

## 6. Register block types (core concept)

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

---

## 7. Activate block on placement

```java
CustomBlockApi.setType(block, "fluxpipes:steam_pipe");
```

That’s all.
The block is now part of the network.

---

## 8. Producing & consuming steam

### Producer

```java
SteamApi.addSteam(block, 20);
```

### Consumer

```java
SteamApi.removeSteam(block, 10);
```

The API automatically handles routing and transfer.

---

## 9. Cross-plugin connectivity

If multiple plugins:
- use the same medium (`STEAM`)
- define compatible connection faces

--> all blocks connect automatically,
without plugins knowing about each other.

---

## 10. Common mistakes

- Block type not registered → block ignored
- CustomBlockApi not set → normal block
- Different media → no connection
- No compatible faces → no path

---

## 11. Best Practices

- Always use `module:block`
- Register block types on module enable
- Use the API storage systems
- Let the API handle routing & transfer
