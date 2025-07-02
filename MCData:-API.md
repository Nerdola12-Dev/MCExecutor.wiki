# MCData API Documentation
The MCData API allows developers to programmatically generate Minecraft Datapacks using Python.
With it, you can create cheats, utilities, educational scripts, or fun features directly injected into a selected Minecraft world.

# 🧠 Used in MCExecutor:
When using MCData via MCExecutor, the inject() function is called automatically.
Manual usage is only needed in standalone scripts.

# ⚙️ Core Functions
## loadstring(url) — Recommended
Loads and executes an external Python script from a provided URL.

## ⚠️ Warning: No antivirus or safety checking is built-in. Only use trusted URLs.

### Example:

`MCData.loadstring("https://example.com/script.py")`
or
`loadstring("https://example.com/script.py")`

# cmd(command, type) — Recommended
Adds a Minecraft command to the Datapack.

Use `MCData.Type.start()` to run on world load

Use `MCData.Type.loop()` to run every tick

### Example:

`MCData.cmd("say Hello World", MCData.Type.start())`
# 📦 Datapack Injection
## inject(path)
Generates and injects the Datapack into the given Minecraft world folder.

### Creates:

pack.mcmeta

load.mcfunction (start commands)

tick.mcfunction (loop commands)

load.json and tick.json tags

### ⚙️ MCExecutor Note:
This function is automatically executed when using the MCExecutor interface.
You only need to call it manually if running the script outside of MCExecutor.

# 🛠️ Functions Reference
## 🧾 General Commands
1. `MCData.give(MCData.Entity.all_players(), "minecraft:diamond", "{}", 1, MCData.Type.start())`
2. `MCData.teleport("MCData.Entity.closest_player()", MCData.Vector3(100, 64, 100), MCData.angle(0, 0), MCData.Type.loop())`
3. `MCData.summon("minecraft:zombie", MCData.Vector3(100, 64, 100), "", MCData.Type.start())`
4. `MCData.execute(["if score @a kills matches 10.."], "say Congrats!", MCData.Type.loop())`
## 🧮 Scoreboards
1. `MCData.scoreboards.create("kills", "dummy", MCData.Type.start())`
2. `MCData.scoreboards.set(MCData.Entity.all_players(), "kills", 0, MCData.Type.start())`
3. `MCData.scoreboards.add(MCData.Entity.all_players(), "kills", 1, MCData.Type.loop())`
4. `MCData.scoreboards.remove(MCData.Entity.all_players(), "kills", 1, MCData.Type.loop())`
5. `MCData.scoreboards.show("sidebar", "kills", MCData.Type.start())`
6. `MCData.scoreboards.delete("kills", MCData.Type.start())`
## 🧍‍♂️ Entity Selectors
1. `MCData.Entity.player("Steve")`
2. `MCData.Entity.entity("minecraft:zombie")     # @e[type=minecraft:zombie]`
3. `MCData.Entity.all_players()                  # @a`
4. `MCData.Entity.closest_player()               # @p`
5. `MCData.Entity.all_entity()                   # @e`
## 🧭 Directions & Angles
1. `MCData.direction.north()   # [-180, 0]`
2. `MCData.direction.south()   # [0, 0]`
3. `MCData.direction.east()    # [-90, 0]`
4. `MCData.direction.west()    # [90, 0]`
5. `MCData.angle(45, 30)       # Custom facing angle`
## 📍 Vectors
1. `MCData.Vector3(100, 64, 100)        # Absolute position`
2. `MCData.Vector3_normal()            # Equivalent to Minecraft’s ~ ~ ~ (relative position)`
## 🧹 Utilities
1. `MCData.clear()                      # Clears all queued commands`
2. `MCData.name("MyDatapack")           # Sets the Datapack name`
3. `MCData.extra_inject()               # Injects using the path in config.json`
# 📄 Starter Template

`from API import MCData`

`MCData.clear()`

`MCData.name("MyCheat")`

`# Example command`

`MCData.cmd("say Hello World", MCData.Type.start())`

`# No need to call MCData.inject() when using MCExecutor`