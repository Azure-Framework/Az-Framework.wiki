# Azure Framework Wiki (FiveM)

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:007BFF,100:FFFFFF&height=170&section=header&text=AZURE%20FRAMEWORK%20WIKI&fontSize=52&fontColor=FFFFFF&fontAlignY=38&animation=fadeIn&desc=Guides%20%E2%80%A2%20Exports%20%E2%80%A2%20Troubleshooting&descAlignY=66&descSize=16&descColor=EAF3FF" />
</p>

> **Azure Framework** is a modular FiveM ecosystem designed for Discord-first servers and scalable setups.  
> Use it as a **full framework**, a **hybrid**, or a **lightweight vMenu mode**.

---

## Table of Contents
- [Quick Start](#quick-start)
- [Folder Layout](#folder-layout)
- [Start Order](#start-order)
- [Configuration](#configuration)
- [Lua Basics for FiveM](#lua-basics-for-fivem)
- [How Exports Work](#how-exports-work)
- [Azure Exports Cheat Sheet](#azure-exports-cheat-sheet)
- [Common Tutorials](#common-tutorials)
- [Troubleshooting](#troubleshooting)
- [FAQ](#faq)

---

## Quick Start

1) Install required dependencies  
2) Start **Az-Framework**  
3) Drop Azure modules into `resources/[Framework]/`  
4) `ensure [Framework]`

---

## Folder Layout

```text
resources/
  oxmysql/
  ox_lib/
  ox_target/
  Az-Framework/
  Az-CharacterUI/          (optional)
  [Framework]/
    Az-Banking/
    Az-Admin/
    Az-Jailing/
    Az-MDT/
    ...etc
```

---

## Start Order

Add this to your `server.cfg` **in this exact order**:

```cfg
ensure oxmysql            # (NEEDED)
ensure ox_lib             # (NEEDED)
ensure ox_target          # (NEEDED)

ensure screenshot-basic   # (IF YOU ARE USING)
ensure fivem-appearance   # (IF YOU ARE USING)
ensure MugShotBase64      # (IF YOU ARE USING)
ensure glitch-minigames   # (IF YOU ARE USING)

ensure Az-Framework       # (NEEDED)
ensure Az-CharacterUI     # (IF YOU ARE USING)

ensure [Framework]        # (ALL OTHER Az-* RESOURCES GO HERE)
```

---

## Configuration

### Discord credentials (server.cfg)
Keep tokens out of Lua.

```cfg
set DISCORD_BOT_TOKEN "YOUR_TOKEN"
set DISCORD_WEBHOOK_URL "YOUR_WEBHOOK"
set DISCORD_GUILD_ID "YOUR_GUILD_ID"
```

### oxmysql connection (server.cfg)
Most common format:

```cfg
set mysql_connection_string "mysql://USER:PASSWORD@HOST/DATABASE?charset=utf8mb4"
```

**Examples**
```cfg
# Local (XAMPP / MariaDB)
set mysql_connection_string "mysql://root:password@127.0.0.1/azframework?charset=utf8mb4"

# Remote host
set mysql_connection_string "mysql://azuser:azpass@db.myhost.com/azframework?charset=utf8mb4"
```

> Tip: If your password contains special characters, URL-encode it (see troubleshooting).

---

## Lua Basics for FiveM

### Client vs Server scripts
- **client.lua** runs on the player’s machine (UI, controls, local effects).
- **server.lua** runs on the server (database, money, permissions, syncing).

### Useful natives
```lua
-- client
local ped = PlayerPedId()
local coords = GetEntityCoords(ped)

-- server
print(("Player %s connected"):format(source))
```

### Basic events
```lua
-- server.lua
RegisterNetEvent("az:test")
AddEventHandler("az:test", function(msg)
  print(("Got message from %s: %s"):format(source, msg))
end)

-- client.lua
TriggerServerEvent("az:test", "hello")
```

---

## How Exports Work

Exports are **public functions** a resource exposes so other resources can call them.

### Calling an export (server or client)
```lua
exports['Az-Framework']:addMoney(source, 500)
```

### Calling an export and using its return value
```lua
local job = exports['Az-Framework']:getPlayerJob(source)
print("Job:", job)
```

### Creating your own export
```lua
-- server.lua (in YOUR resource)
local function hello(name)
  return ("Hello %s!"):format(name)
end

exports("hello", hello)
```

Then in another resource:
```lua
local msg = exports['my-resource']:hello("Azure")
print(msg)
```

> Exports work across resources **as long as** the exporting resource is started first.

---

## Azure Exports Cheat Sheet
> Commonly used exports from Az-Framework.

### Money / Economy
```lua
exports['Az-Framework']:addMoney(src, amount)
exports['Az-Framework']:deductMoney(src, amount)
exports['Az-Framework']:depositMoney(src, amount)
exports['Az-Framework']:withdrawMoney(src, amount)
exports['Az-Framework']:transferMoney(src, targetSrc, amount)

exports['Az-Framework']:GetPlayerMoney(src)
exports['Az-Framework']:sendMoneyToClient(src)
exports['Az-Framework']:claimDailyReward(src)
```

### Job / Discord / Admin
```lua
exports['Az-Framework']:getPlayerJob(src)
exports['Az-Framework']:getDiscordID(src)
exports['Az-Framework']:isAdmin(src)
exports['Az-Framework']:logAdminCommand(src, commandName, extra)
```

### Character helpers
```lua
exports['Az-Framework']:GetPlayerCharacter(src)
exports['Az-Framework']:GetPlayerCharacterName(src)
```

### Parking helpers
```lua
exports['Az-Framework']:RegisterParkedWorldVehicle(discordID, netId, plate)
exports['Az-Framework']:UnregisterParkedWorldVehicle(netId)

exports['Az-Framework']:GetPlayerParkedVehicles(discordID, function(rows) end)
exports['Az-Framework']:GetParkedVehicleByPlate(discordID, plate, function(row) end)
exports['Az-Framework']:IsVehicleParked(discordID, plate, function(isParked) end)
```

---

## Common Tutorials

### 1) Give a player money when they type a command (server)
```lua
-- server.lua
RegisterCommand("giveme", function(source, args)
  local amt = tonumber(args[1]) or 100
  exports['Az-Framework']:addMoney(source, amt)
  TriggerClientEvent("chat:addMessage", source, { args = { "^2Azure", "Added $" .. amt } })
end)
```

### 2) Block a command unless the player is an admin
```lua
RegisterCommand("azadmin", function(source)
  local ok = exports['Az-Framework']:isAdmin(source)
  if not ok then
    TriggerClientEvent("chat:addMessage", source, { args = { "^1Azure", "You are not an admin." } })
    return
  end

  exports['Az-Framework']:logAdminCommand(source, "azadmin", "opened admin command")
  TriggerClientEvent("chat:addMessage", source, { args = { "^2Azure", "Admin command executed." } })
end)
```

### 3) Show job on client HUD (client)
```lua
-- client.lua
CreateThread(function()
  while true do
    Wait(5000)
    -- job check must be server-side in most setups, so do an event/callback pattern if needed.
    -- If your framework exposes job client-side, you can call it here.
    exports['Az-Framework']:refreshHUD()
  end
end)
```

### 4) Add a compatibility wrapper export (optional)
If another script expects a different export name, wrap it:

```lua
-- server.lua in your resource
exports("AddMoney", function(src, amount)
  return exports['Az-Framework']:addMoney(src, amount)
end)
```

---

## Troubleshooting

### oxmysql isn’t connecting (most common)
**Symptoms**
- Database tables not creating
- Errors like “failed to connect”, “access denied”, “unknown database”

**Checklist**
1. Confirm `ensure oxmysql` is **above** Az-Framework
2. Confirm your connection string is set:
   ```cfg
   set mysql_connection_string "mysql://USER:PASSWORD@HOST/DATABASE?charset=utf8mb4"
   ```
3. Confirm the database exists (create it in HeidiSQL/phpMyAdmin)

---

### “Access denied for user”
- Wrong username/password
- Wrong host permissions

Fix:
- Try local user: `root`
- Verify password
- Ensure the DB user has privileges on that database

---

### Special characters in password break the connection string
If your password has `@ : / ? # & %` you must URL-encode it.

Example:
- Password: `pa@ss:word`
- Encoded: `pa%40ss%3Aword`

Then:
```cfg
set mysql_connection_string "mysql://user:pa%40ss%3Aword@127.0.0.1/azframework?charset=utf8mb4"
```

---

### “Unknown database”
Create it first:
- `azframework` (or whatever name you used)

Then restart the server.

---

### “No such export” or exports returning nil
**Cause:** resource load order.

Fix:
1. Ensure `ensure Az-Framework` is above your resource
2. Restart the server (not just a single resource)
3. Confirm resource name matches the folder name in `resources/`

---

### Script says `attempt to call a nil value`
This usually means:
- You are calling a function that doesn’t exist,
- or you are calling server-only code from client (or vice versa).

Fix:
- Make sure `exports['Az-Framework']:addMoney(...)` is called from **server** context (money usually server-side).
- If you need to call it from client, trigger a server event and call it there.

---

### My UI / NUI doesn’t open
Checklist:
- Resource has `ui_page` and correct `files` listed (fxmanifest.lua)
- Your browser console (F8) shows no NUI errors
- You aren’t opening UI on resource start by mistake
- Ensure `ox_lib` started before UI resources (if used)

---

## FAQ

### Do <details> sections start collapsed?
Yes — as long as you **do not** use `<details open>`.

### Where do I put my Azure modules?
Put them in `resources/[Framework]/` and use:
```cfg
ensure [Framework]
```

### Can I rename the `[Framework]` folder?
Yes — but then you must `ensure [YourFolderName]`.

---

<p align="center">
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:FFFFFF,100:007BFF&height=110&section=footer&animation=fadeIn" />
</p>
