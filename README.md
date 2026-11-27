# Sekiro 1.06 Modding Notes

Practical engine notes, param structures, silent pitfalls, and reusable patterns for modding **Sekiro: Shadows Die Twice (PC v1.06)**.

Sekiro has far less public modding documentation than Dark Souls 3 or Elden Ring, and its engine has plenty of quiet traps that can burn hours of trial and error. Everything below - table names, column names, event flags, FMG IDs, TalkESD commands, and EMEVD opcodes - was checked directly against Sekiro PC 1.06 files.

For the full architecture and reserved ID/flag registry of **Early Game All Items Merchant (Free v2.0 & Balanced v1.2.2)**, see [EARLY_GAME_MERCHANT_INTERNALS.md](./EARLY_GAME_MERCHANT_INTERNALS.md).

## Contents

- [1. File Formats, ModEngine Overrides & Merging](#1-file-formats-modengine-overrides--merging)
- [2. Shop Engine Rules (ShopLineupParam & EquipParamGoods)](#2-shop-engine-rules-shoplineupparam--equipparamgoods)
- [3. Opening a TalkESD Menu From an Item Across All 9 Maps](#3-opening-a-talkesd-menu-from-an-item-across-all-9-maps)
- [4. Live Progress Counters in TalkESD (No String Formatting)](#4-live-progress-counters-in-talkesd-no-string-formatting)
- [5. Combat, Deflect, Posture, Lightning & Spirit Emblem Internals](#5-combat-deflect-posture-lightning--spirit-emblem-internals)
- [6. SpEffectParam Traps, Passive Player Hooks, Death & Resurrection](#6-speffectparam-traps-passive-player-hooks-death--resurrection)
- [7. Movement, Camera, Stealth AI, NG+ Scaling & Economy Tables](#7-movement-camera-stealth-ai-ng-scaling--economy-tables)
- [8. Outfits, Real Skill Unlocking, ItemLots, Reflections, Icons & Safe Uninstall](#8-outfits-real-skill-unlocking-itemlots-reflections-icons--safe-uninstall)
- [9. Useful TalkESD Commands & EMEVD Opcodes](#9-useful-talkesd-commands--emevd-opcodes)
- [10. Reference Tables (Maps, Boss Flags, FMG IDs & QA Checklist)](#10-reference-tables-maps-boss-flags-fmg-ids--qa-checklist)

---

## 1. File Formats, ModEngine Overrides & Merging

```text
mods/
  param/gameparam/gameparam.parambnd.dcx  -> BND4 archive containing all 138 .param tables
  event/mXX_XX_00_00.emevd.dcx            -> Map-local event scripts (active while in that map)
  event/common.emevd.dcx                  -> Global events active across all maps (e.g. Event 831 Bell Demon)
  event/common_func.emevd.dcx             -> Shared callable EMEVD functions (e.g. NPC state machines)
  script/talk/mXX_XX_00_00.talkesdbnd.dcx -> BND4 archive of TalkESD dialogue/menu state machines per map
  map/mapstudio/mXX_XX_00_00.msb.dcx      -> Map placement (Enemies, Objects, Regions, Talk links, DrawGroups)
  msg/engus/item.msgbnd.dcx               -> BND4 of 18 FMG tables (Item/Weapon/Protector/NPC/Place text)
  msg/engus/menu.msgbnd.dcx               -> BND4 of 19 FMG tables (Dialogue, EventText, Menus, Dialogs)
  menu/hi & low/01_common.tpf.dcx         -> TPF texture atlases (SB_Icon BC7 fmt 102, HUD & UI icons)
```

Key rules before editing or shipping:

- **ModEngine replaces whole files, not rows:** If two mods both ship `gameparam.parambnd.dcx` or `m11_00_00_00.emevd.dcx`, one overwrites the other unless you run a **3-way vanilla-diff merge** (comparing Mod A vs Vanilla and Mod B vs Vanilla at the param-row, FMG-entry, or EMEVD-event level).
- **Oodle Kraken DLL:** Sekiro DCX archives use Oodle Kraken. Any C# / SoulsFormats script needs `oo2core_6_win64.dll` (copied from your Sekiro install directory) next to the executable or DCX read/write fails.
- **Diff `gameparam` against Vanilla 1.06 before release:** GUI param editors can leave stray edits in unrelated tables or columns (such as `consumeResourceItemA`) that cause avoidable merge conflicts with overhauls.
- **Localization:** Never copy `msg/engus` over other locale folders (`jpnjp`, `zhocn`, `korkr`, `rusru`, etc.) or you turn the entire vanilla game into English. For multi-language support, merge only your custom FMG entry IDs into each locale's vanilla FMG.
- **ESDTool `-basedir`:** When decompiling or compiling `.talkesdbnd.dcx` with `esdtool.exe`, always pass `-basedir` pointing to a folder containing `map/mapstudio` and `msg`.

---

## 2. Shop Engine Rules (ShopLineupParam & EquipParamGoods)

### The 4 Silent Shop Engine Traps

Almost every "empty shop" or "missing items" bug in Sekiro comes from these four rules:

1. **The Promissory Note (`+50` Shift / Null Shop) Trap:**
   Vanilla merchant TalkESDs (such as `t110410` and `t110470`) open shops via helper `x29(shop1, shop2)`, which checks `GetEventFlag(6020)` (Anayama's Promissory Note) and shifts the range by `+50` (`OpenRegularShop(shop1 + 50, shop2 + 50)`) to open discounted rows. On custom shop tabs, that `+50` shift bleeds tabs into adjacent categories and pushes the last tab into empty ID space.
   - **Fix:** Call `OpenRegularShop(start, end)` directly instead of `x29()`.

2. **Anti-Arbitrage Filter (`buyPrice < sellValue` Hides Items):**
   Sekiro silently hides any Buy row where `ShopLineupParam.value < EquipParamGoods.sellValue` (when `sellValue > 0`) to block buy/sell Sen loops. In a 0-Sen shop, vanilla sellable goods like Pellets (`3020`), all 5 Sugars (`3400..3440`), Divine Confetti (`3450`), Upgrade Materials (`6000..6400`), and Coin Purses vanish unless you zero their `sellValue`.
   - **Fix:** Set `EquipParamGoods.sellValue = 0` (or `-1`) for 0-Sen items, or keep `value > sellValue` in paid shops. Coin Purses (`3700/3704/3708`) still grant their 100/500/1000 Sen on use because that comes from `SpEffectParam.soul`, not `sellValue`.

3. **The `saleValue <= 0` Visibility Rule:**
   Do not confuse `saleValue` (shop valuation) with `sellValue` (resell value). Many vanilla items - Hidden Tooth (`3291`), Spiritfalls (`3350..3390`), Nightjar Monocular (`3900`), Homeward Idol (`3980`), Remnants (`5300..5322`), Esoteric Texts (`2920..2924`), Skill Point (`1200`), Mortal Blade (`2400`), Outfits (`9800..9820`), and custom goods - have `saleValue = -1`, which hides them from Buy shops regardless of `ShopLineupParam.value`.
   - **Fix:** Set `EquipParamGoods.saleValue >= 1` (e.g., `buyPrice` or `1000`) on every sold good.

4. **`value_SAN`, Padding Bytes, Duplicate IDs & Junk Rows:**
   Keep `ShopLineupParam.value_SAN = -1` (not `0`), clone new rows from a verified vanilla row like `1100400` so padding bytes match, keep all IDs strictly unique and sorted ascending (duplicate IDs shadow each other), and skip cut/dummy Goods IDs (`5000`, `110000`, `110900`, `690000..699000`, `1700000+`).

### Progression-Gated Stock & Permanent Finite Stock

Note the exact Sekiro 1.06 column names in `ShopLineupParam` (they differ from Elden Ring):

| Column | Type | Purpose |
| :--- | :--- | :--- |
| `flagId_forRelease` | `s32` | Unlock flag (`-1` = always unlocked; set to a boss flag like `9301`, `9303`, `9309` to hide the item until defeated) |
| `sellQuantity` | `s16` | Stock limit (`-1` = unlimited; `N > 0` = finite quantity) |
| `eventFlag` | `s32` | Persistent event flag tracking remaining stock (`-1` = unlimited/untracked) |
| `value` | `s32` | Buy price override in Sen |
| `value_SAN` | `s16` | Keep at `-1` for regular Sen shops |

- **Hiding locked category tabs in TalkESD:** If every item in a tab is gated behind a boss flag, gate the TalkESD menu entry too with `AddTalkListDataIf(GetEventFlag(9301), ...)` so players never click into an empty tab early.
- **Persistent finite stock (`sellQuantity = 1`):** Setting `sellQuantity = 1` alone does not persist stock across reloads - you must pair it with a unique unused flag in `ShopLineupParam.eventFlag` (for example, unused flags in the `m11_00` block such as `71102500..71102528`).
- **Re-buyable unique items (no duplicates, re-buyable if destroyed):** Leave `sellQuantity = -1` and `eventFlag = -1`, and cap the item on `EquipParamGoods` with `maxNum = 1`, `maxRepositoryNum = 0`, `autoReplenishType = 0`.

---

## 3. Opening a TalkESD Menu From an Item Across All 9 Maps

Sekiro has no native "open TalkESD from an inventory item" command and no cross-map global TalkESD. To open a full merchant/utility menu from a reusable item anywhere in the world:

1. **Item -> Invisible Signal:**
   Create a custom item in `EquipParamGoods` (e.g. `9850`) with `refId_default = 15990000`, `isConsume = 0`, `maxNum = 1`, `maxRepositoryNum = 0`, `autoReplenishType = 0` (blocks Storage Box duplication), `saleValue = 100`, `sellValue = -1`. In `SpEffectParam 15990000`, set `effectEndurance = 8.0` and `iconId = -1` (no HUD icon).
2. **Invisible Talk Host in Each Map MSB:**
   In all 9 playable map MSBs, place dummy enemy part `c1001_0999` (Model `c1001`, Entity ID `XXY9999`, `NpcParam 10010001`, `ThinkParam 10010000`) linked via a Talk event to map TalkESD `tXXY990`.
3. **4-Event Map-Local EMEVD Handshake (`P*10000 + 9870..9873`):**
   ```text
   +9870 (Init)    : SetCharacterDefaultBackreadState(True), BackreadState(False),
                     SetNetworkUpdateRate(True), Invincibility(On), Gravity(Off),
                     Maphit(True), TeamType(26 = Neutral), clear SpEffect & mutex flags.
   +9871 (Summon)  : Wait for Player(10000) has SpEffect 15990000 & mutex OFF ->
                     WarpCharacterAndCopyFloor(dummy -> Player) ->
                     ClearSpEffect(Player, 15990000) -> SetSpEffect(dummy, 15990000).
   +9872 (Cleanup) : Wait for close flag ON -> clear SpEffect on dummy & player ->
                     reset close flag OFF.
   +9873 (Purge)   : Wait for uninstall flag ON ->
                     2003[24] RemoveItemFromPlayer(Goods, 9850, 1) -> reset flag OFF.
   ```
4. **TalkESD Combat & Soft-Lock Guard (`tXXY990_1`):**
   Wait for `DoesSelfHaveSpEffect(15990000)`, lock a mutex flag, check `GetWhetherEnemiesAreNearby(0)`, and monitor `IsPlayerDead() or HasPlayerBeenAttacked() or GetDistanceToPlayer() > 10` inside `WhilePaused()` so any surprise attack calls `ForceCloseMenu()` + `ForceCloseGenericDialog()` instead of trapping the player.

---

## 4. Live Progress Counters in TalkESD (No String Formatting)

Sekiro's TalkESD and FMG engine has no runtime string formatting (no `%d` placeholders). However, TalkESD's expression evaluator lets you sum `ComparePlayerInventoryNumber(...)` results (`0` or `1`) directly inside an FMG ID argument.

Pre-generate sequential `FMG 30` entries (e.g. `15987000` = `"Shinobi Arts (0/13)"`, `15987001` = `"Shinobi Arts (1/13)"`, ..., `15987013` = `"Shinobi Arts (13/13)"`), then pass `baseId + sum` into `AddTalkListDataIf` or `OpenGenericDialog`:

```python
# 15987000 = "Shinobi Arts (0/13)", 15987001 = "Shinobi Arts (1/13)", ...
AddTalkListDataIf(
    not ComparePlayerInventoryNumber(ItemType.Weapon, 200100, CompareType.GreaterOrEqual, 1, False) or ...,
    1,
    15987000 + (
        ComparePlayerInventoryNumber(ItemType.Weapon, 200100, CompareType.GreaterOrEqual, 1, False)
        + ComparePlayerInventoryNumber(ItemType.Weapon, 200300, CompareType.GreaterOrEqual, 1, False)
        + ... # sum of all 13 virtualWeaponIds in this tree
    ),
    -1
)
```

This gives live progress counters and auto-hides completed categories directly in TalkESD without DLL hooks or EMEVD flag tracking.

---

## 5. Combat, Deflect, Posture, Lightning & Spirit Emblem Internals

### Normal Guard (L1 Hold) vs Perfect Deflect (`JustGuard`) in `EquipParamWeapon`

Sekiro splits blocking and deflecting into two parallel column groups on `EquipParamWeapon`:

```text
Normal Guard    : physGuardCutRate, magGuardCutRate, fireGuardCutRate,
                  thunGuardCutRate, darkGuardCutRate
                  (Vanilla Kusabimaru 5000: phys=100, mag=25, fire=33, thun=0, dark=50)
Perfect Deflect : physJustGuardCutRate, magJustGuardCutRate, fireJustGuardCutRate,
                  thunJustGuardCutRate, darkJustGuardCutRate
Deflect Status  : poisonJustGuardResist, diseaseJustGuardResist, bloodJustGuardResist,
                  curseJustGuardResist, freezeJustGuardResist (100 = zero buildup on deflect)
Posture Defense : staminaGuardDef
```

- **Weapon Row Coverage Trap:** Kusabimaru is not just row `5000`. Combat Arts temporarily swap to separate weapon entries, so guard/deflect edits must cover Kusabimaru rows `5000..7700` AND `8000000..8000200`, plus Loaded Umbrellas (`76000..76400` and `760000..764000`), Bare Hands, and Mortal Blade.
- **Player Attacks & Posture Recovery:** `AtkParam_Pc` (443 rows) controls damage (`atkPhys`), posture damage (`atkStam`), and impact freeze (`hitStopTime`). Posture recovery speed curves live in `StaminaControlParam` (`staminaRecoverRatio_forType000..015`).

### Spirit Emblem Costs Are Split Across Two Columns

- **Prosthetic Tools & Emblem Combat Arts (58 rows):** `EquipParamWeapon.resourceItemA` (e.g. Loaded Shuriken `70000` = 1, Firecracker `71000` = 2, Flame Vent `72000` = 3, Loaded Umbrella `76000` = 1, Whistle `79000` = 3).
- **Ninjutsu & Spiritfalls (8 rows):** `EquipParamGoods.consumeResourceItemA` (Bloodsmoke `2100` = 6, Puppeteer `2110` = 5, Bestowal `2120` = 7, Spiritfalls `3350..3390` = 2/3/2/1/3).
- **Carry Limit & Infinite Consumables:** `EquipParamGoods.maxNum` controls pocket stack (`1000` Spirit Emblem, `3000` Healing Gourd), and setting `isConsume = 0` makes any consumable reusable indefinitely.

### Vanilla Lightning Reversal Quirks (`AtkParam_Npc` & `SpEffectParam`)

- Three vanilla Okami lightning attacks in `AtkParam_Npc` (`13100202`, `13101122`, `13101502`) deal `atkPhys = 16, atkThun = 0` instead of lightning damage.
- Grounded lightning shock damage is handled separately by `SpEffectParam 9430..9435` (e.g. row `9430`: `changeHpRate = 10, changeHpPoint = 160`), separate from mid-air lightning catches.

---

## 6. SpEffectParam Traps, Passive Player Hooks, Death & Resurrection

1. **Sign-Inversion Trap (Negative = Heal, Positive = Damage):**
   In `SpEffectParam`, negative `changeHpRate` / `changeHpPoint` **heals** (e.g. Sculptor's Idol full restore `SpEffect 100` has `changeHpRate = -100` and `revivalRecastDamage = 99999`), while positive values **deal damage** (e.g. lightning shock `SpEffect 9430` has `changeHpRate = +10, changeHpPoint = +160`).

2. **Wrapper-Chaining Trap (Why Editing `3400` Does Nothing):**
   Many consumables point `EquipParamGoods.refId_default` to a zero-duration wrapper SpEffect that chains to the real buff at `+1` (or higher offsets for passives like Devotion):
   ```text
   Goods 3020 (Pellet)           -> SpEffect 3020 (endur=0) -> Real buff: 3021 (effectEndurance=9.9s)
   Goods 3400 (Ako's Sugar)      -> SpEffect 3400 (endur=0) -> Real buff: 3401 (effectEndurance=30s)
   Goods 3410 (Yashariku's Sugar)-> SpEffect 3410 (endur=0) -> Real buff: 3411 (effectEndurance=30s, maxHpRate=0.5)
   Goods 3450 (Divine Confetti)  -> SpEffect 3450 (endur=0) -> Real buff: 3451 (effectEndurance=60s,
                                    cycleOccurrenceSpEffectId=3452, atkOccurrenceSpEffectId=104016)
   ```
   Always inspect the chained `+1` and `cycleOccurrenceSpEffectId` rows instead of stopping at `refId_default`.

3. **Permanent Passive Player SpEffect Without EMEVD:**
   `RoleParam` row `0` (Player) has 10 permanent passive slots: `spEffectID0` through `spEffectID9`. Putting a custom `SpEffectParam` ID there keeps it active across all 9 maps without touching any EMEVD file. For one-hit challenge mods, using a damage-multiplier SpEffect here preserves full Vitality so Ceremonial Tanto, Yashariku's Sugar, small falls, and mid-air Lightning Reversal still work normally.

4. **Death Penalties, Dragonrot, Resurrection & Death-Screen Timings:**
   | Param Table | Row(s) | Key Columns |
   | :--- | :--- | :--- |
   | `TentativePlayerParam` | `0` | `MoneyLostRate` (50), `SkillPointLostRate` (50), `DeceasedThreshold` (15) |
   | `CultSettingParam` | `0..23` | `cultDead_Probability`, `cultDeadType_Probability` (NPC Dragonrot roll) |
   | `ActionUnlockParam` | `2000` | `action02` (`1` = enabled, `0` = disables Resurrection) |
   | `CharaInitParam` | Player rows | `revivalMaxNum` (starting Resurrection node count) |
   | `DyingEffectParam` | `0` | `fadeTime_NormalToDyingBegin`, `fadeTime_DyingBeginToDyingLoop`, `fadeTime_DyingLoopToNormal`, `fadeTime_DyingLoopToWaitBegin`, `fadeTime_WaitToNormal` |

---

## 7. Movement, Camera, Stealth AI, NG+ Scaling & Economy Tables

| Feature | Param Table | Rows | Verified Columns |
| :--- | :--- | :--- | :--- |
| Grapple Reach | `WirePointSearchParam` | `0, 100, ...` | `actionDistanceFar` (15m), `findDistanceFar` (25m), `actionDistanceNear` (3m) |
| Camera & FOV | `LockCamParam` | `150` (Row `0` default) | `camDistTarget` (4.5m), `camFovY` (43 deg), `chrLockRangeMaxRadius` (30m) |
| Fall Immunity | `HitMtrlParam` | `51` | `disableFallDamage` (`0` -> `1`) |
| Enemy Stats | `NpcParam` | `1279` | `hp`, `stamina` (posture), `staminaRecoverBaseVel`, `getSoul` (XP), `teamType` |
| Stealth & AI | `NpcThinkParam` | `771` | `eye_dist_perceive`, `eye_ang_left_perceive`, `eye_ang_right_perceive` (+ `_normal`, `_around`) |
| Noise Radius | `AiSoundParam` | `90` | `radius` (footstep/combat noise reach) |
| NG+ & Charmless | `ClearCountCorrectParam` | `16` (`1..7` Protected, `101..107` Charmless) | `MaxHpRate`, `MaxStaminaRate`, `PhysicsAttackRate`, `SoulRate`, `SkillPointRate` |
| Loot Vacuum | `ResourceItemParam` | `6` | `GetVelocityMin`, `GetVelocityMax`, `GetMaxSpeed` |
| Upgrade Costs | `EquipMtrlSetParam` | `111` | `materialId01`, `itemNum01` |
| Sword Buff Glow | `PhantomParam` | `117` (e.g. `28, 29`) | `edgeColorR`, `edgeColorG`, `edgeColorB` |

---

## 8. Outfits, Real Skill Unlocking, ItemLots, Reflections, Icons & Safe Uninstall

- **Outfits (`Another's Memory`) require 3 layers:** Buying Goods `9800 / 9810 / 9820` alone does not unlock "Change Form" at Sculptor's Idols. Each outfit needs Goods + `ItemLot` (watch for the `x31000` piece in every set!) + unlock flag:
  - **Shura:** Goods `9800` + ItemLot `5700` (Protectors `300000, 301000, 331000, 302000, 303000, 304000`) + Flag `50003430`
  - **Ashina:** Goods `9810` + ItemLot `5710` (Protectors `400000, 401000, 431000, 402000, 403000`) + Flag `50003431`
  - **Tengu:** Goods `9820` + ItemLot `5720` (Protectors `500000, 501000, 531000, 502000, 503000`) + Flag `50003432`
- **Real Skill Unlocking (`2003[91]`):** Buying skill Goods (e.g. Mibu Breathing Goods `2420`) does not grant the skill. Skills live in `SkillParam` backed by hidden `virtualWeaponId` rows (e.g. `SkillParam 610` -> `virtualWeaponId 680000`) and must be granted via EMEVD instruction `2003[91](int32 skillParamId)`. Watch out for the 49 vanilla skills that also set `acquireWeaponId`: firing `2003[91]` when the player already owns that weapon creates permanent duplicate weapons unless you clone those rows with `acquireWeaponId = -1`.
- **`ItemLotParam` Sequential Chains:** `AwardItemLot(baseId)` rolls consecutive IDs (`baseId, baseId+1, ...`) until an ID gap. Keep chains to `<= 6` consecutive rows (matching vanilla Shura `5700..5705`) and leave gaps between bundles. Category bitmasks: Weapon = `0`, Protector = `268435456` (`0x10000000`), Goods = `1073741824` (`0x40000000`). Use `lotItemBasePoint01 = 1000` and `getItemFlagId = -1` for repeatable guaranteed drops.
- **Story-Safe Boss Reflections:** Reflections of Strength check for owning the 17 Boss **Remnants** (Goods `5300..5313, 5320..5322`), not boss-defeat flags. Awarding those Remnants unlocks every Reflection (including all 3 Inner bosses) without touching story or time-of-day flags.
- **Custom Icons Without `.layout` Edits:** Paint your icon into an unused vanilla UV slot (such as Icon ID `588`) inside `SB_Icon` (BC7 Format 102) in both `menu/hi/01_common.tpf.dcx` and `menu/low/01_common.tpf.dcx`. Avoiding `.layout` edits prevents HUD/UI mod conflicts.
- **Preventing `?GoodsName?` Ghosts on Uninstall:** Deleting a mod while a `.sl2` save still holds a custom Goods ID leaves an orphaned `?GoodsName?` entry. Cap custom key items at `maxNum = 1, maxRepositoryNum = 0, autoReplenishType = 0`, have players unequip them from Quick Items, then remove via both EMEVD `2003[24] RemoveItemFromPlayer` and TalkESD `PlayerEquipmentQuantityChange(..., -1)` before saving and removing mod files.

---

## 9. Useful TalkESD Commands & EMEVD Opcodes

### Native TalkESD Commands

```python
# 1. Healing Gourd Upgrade (+1; wrap in while True for Max 10, no Gourd Seed needed):
if not GetEstusAllocation(EstusType.HP) > GetItemHeldNumLimit(ItemType.Goods, 3000):
    EstusAllocationUpdate(GetEstusAllocation(EstusType.HP) + 1, 0)
    assert GetCurrentStateElapsedFrames() > 1

# 2. Native Sculptor & Skill Menus Anywhere:
SetEventFlag(6013, FlagState.On)           # 6013 = Mechanical Barrel fitted (required!)
UpgradeProstheticsMenu()                   # Wait: CheckSpecificPersonMenuIsOpen(-1, 0)
OpenTranspositionShop(1101000, 1101009)    # Fit New Prosthetic Tool
OpenSkillMenu()                            # Acquire Skills Tree

# 3. Full Restore (HP, Posture & Status Effects):
GiveSpEffectToPlayer(100)
assert GetCurrentStateElapsedFrames() > 1

# 4. Instant Kuro's Charm (Flag 6911 + Goods 9003):
EnableCharmHardships(True)                 # + remove Goods 9003 for Charmless
EnableCharmHardships(False)                # + award Goods 9003 for Protected

# 5. Instant Bell Demon (Flag 9830 + Goods 3730):
SetEventFlag(9830, FlagState.On)           # + award Goods 3730 (reverse to disable)

# 6. CheckSpecificPersonMenuIsOpen Wait IDs:
#    (1, 0) = Talk Options  |  (5, 0) = Shop  |  (12, 0) = Choices  |  (-1, 0) = Upgrade/Skill
```

> **Critical Timing Rule:** `PlayerEquipmentQuantityChange`, `EstusAllocationUpdate`, and `GiveSpEffectToPlayer` commit on the **next frame**. Always follow them with `assert GetCurrentStateElapsedFrames() > 1` or loops will double-fire in the same frame.

<details>
<summary><strong>Sekiro 1.06 EMEVD Opcode Quick Reference</strong></summary>

```text
Condition / Flow Instructions:
  0[00]     IfConditionGroup                 (evaluate condition group into MAIN)
  3[00]     IfEventFlag                      (check global/local event flag state)
  3[04]     IfPlayerHasDoesNotHaveItem       (Goods/Weapon/Protector ownership check)
  3[08]     IfPlayerInoutMap                 (check player is inside area/block map)
  4[05]     IfCharacterHasSpEffect           (check entity SpEffect, e.g. Player 10000)
  1000[01]  SkipIfConditionGroupState        (conditional line skip)
  1000[04]  EndUnconditionally               (0 = EndEvent, 1 = RestartEvent)
  1001[00]  WaitFixedTimeSeconds             (float seconds)
  1001[01]  WaitFixedTimeFrames              (int32 frames, e.g. 3-frame batch gap)

Action Instructions:
  2000[00]  InitializeEvent                  (start map-local event from Event 0 / 50)
  2000[06]  InitializeCommonEvent            (call shared event in common_func.emevd)
  2003[02]  SetEventFlag                     (int32 flagId, int32 state 0/1)
  2003[04]  AwardItemLot                     (int32 itemLotId)
  2003[18]  ForceAnimationPlayback           (entityId, animId, loop, ...)
  2003[24]  RemoveItemFromPlayer             (itemType, itemId, qty - sweeps storage too!)
  2003[91]  AcquireSkill                     (int32 skillParamId - 4-byte single arg)
  2004[02]  SetCharacterTeamType             (entityId, teamType - 26 = Neutral)
  2004[05]  ChangeCharacterEnableState       (entityId, 0=Disabled / 1=Enabled)
  2004[08]  SetSpEffect                      (entityId, spEffectId)
  2004[10]  SetCharacterGravity              (entityId, 0=Disabled / 1=Enabled)
  2004[12]  SetCharacterImmortality          (entityId, 0=Disabled / 1=Enabled)
  2004[15]  SetCharacterInvincibility        (entityId, 0=Disabled / 1=Enabled)
  2004[21]  ClearSpEffect                    (entityId, spEffectId)
  2004[29]  SetCharacterBackreadState        (entityId, bool)
  2004[31]  SetCharacterMaphit               (entityId, bool)
  2004[34]  SetNetworkUpdateRate             (entityId, bool)
  2004[35]  SetCharacterDefaultBackreadState (entityId, bool)
  2004[42]  WarpCharacterAndCopyFloor        (entityId, targetType, targetEntity, ...)
  2005[03]  DeactivateObject                 (objEntityId, 1=Enabled / 0=Disabled)
  2007[02]  DisplayBanner                    (bannerId, e.g. 15 = Bell Demon dispelled)
```

</details>

---

## 10. Reference Tables (Maps, Boss Flags, FMG IDs & QA Checklist)

<details>
<summary><strong>Appendix A - All 9 Playable Maps & Event Prefixes</strong></summary>

| Map ID | EMEVD Prefix | Area |
| :--- | :--- | :--- |
| `m10_00_00_00` | `1010` | Hirata Estate |
| `m11_00_00_00` | `1110` | Ashina Outskirts / Dilapidated Temple |
| `m11_01_00_00` | `1111` | Ashina Castle |
| `m11_02_00_00` | `1112` | Ashina Reservoir / Secret Passage |
| `m13_00_00_00` | `1310` | Abandoned Dungeon |
| `m15_00_00_00` | `1510` | Ashina Depths / Mibu Village |
| `m17_00_00_00` | `1710` | Sunken Valley |
| `m20_00_00_00` | `2010` | Senpou Temple, Mt. Kongo |
| `m25_00_00_00` | `2510` | Fountainhead Palace |

</details>

<details>
<summary><strong>Appendix B - Vanilla Boss Progression Flags (9300..9317) & Key System Flags</strong></summary>

| Flag | Map & Local Event | Boss |
| :--- | :--- | :--- |
| `9300` | `m11_02` (`11125800`) | Prologue Genichiro Encounter |
| `9301` | `m11_00` (`11105800`) | Gyoubu Masataka Oniwa |
| `9302` | `m10_00` (`11005800`) | Lady Butterfly |
| `9303` | `m11_01` (`11115800`) | Genichiro Ashina (Castle Rooftop) |
| `9304` | `m17_00` (`11705800`) | Guardian Ape |
| `9305` | `m20_00` (`12005800`) | Folding Screen Monkeys |
| `9306` | `m15_00` (`11505800`) | Corrupted Monk (Illusion) |
| `9307` | `m17_00` (`11705850`) | Headless Ape |
| `9308` | `m11_01` (`11115850`) | Great Shinobi Owl |
| `9309` | `m25_00` (`12505950`) | True Corrupted Monk (Fountainhead Bridge) |
| `9310` | `m25_00` (`12505880`) | Divine Dragon |
| `9311` | `m11_02` (`11125830`) | Genichiro, Way of Tomoe (Final Field Phase 1) |
| `9312` | `m11_02` (`11125860`) | Isshin, the Sword Saint (Final Boss) |
| `9313` | `m11_00` (`11105900`) | Demon of Hatred |
| `9315` | `m11_01` (`11115900`) | Emma, the Gentle Blade (Shura Route) |
| `9316` | `m11_01` (`11115920`) | Isshin Ashina (Shura Route Final Boss) |
| `9317` | `m10_00` (`11005900`) | Owl (Father) (Hirata Estate 2nd Memory) |

**Key System Flags:**
- `6013`: Mechanical Barrel fitted (required for `UpgradeProstheticsMenu`)
- `6020`: Anayama's Promissory Note (triggers `x29` `+50` shop shift)
- `6911`: Kuro's Charm hardship state (`1` = Charmless, `0` = Protected)
- `8301` / `8302`: Story time-of-day state (Dusk / Night Invasion)
- `9830`: Bell Demon active state (paired with Goods `3730`)
- `50003430` / `50003431` / `50003432`: Change Form unlock (Shura / Ashina / Tengu)

</details>

<details>
<summary><strong>Appendix C - Exact FMG ID Map (item.msgbnd.dcx & menu.msgbnd.dcx)</strong></summary>

```text
item.msgbnd.dcx (18 FMGs):
  10 = Goods Name (291)        | 20 = Goods Short Info (271) | 24 = Goods Caption/Lore (4)
  11 = Weapon/Tool Name (170)  | 21 = Weapon Info (170)      | 25 = Weapon Lore (169)
  12 = Protector/Outfit (4)    | 22 = Protector Info (4)     | 40 = Combat Art Categories (60)
  18 = NPC Names (90)          | 19 = Place Names (11)

menu.msgbnd.dcx (19 FMGs):
   1 = Dialogue / TalkMsg (6700)    | 30 = Event / Talk Menu Text (1103) [AddTalkListData!]
   2 = Remnant Messages (8573)      |  3 = Cutscene Subtitles (71)
  70 = In-Game Menu (74)            | 76 = Menu Common (722)   | 77 = Menu Other (557)
  78 = Dialogs (161)                | 79 = Key Guide (120)     | 80/81 = Line & Item Help
 200..204 = Sekiro NTC_ Menu, Help, KeyGuide, System & Dialog strings
 205 / 206 = Loading Screen Text & Titles (86 each)
```

</details>

<details>
<summary><strong>Appendix D - Quick Pre-Release QA Checklist</strong></summary>

- [ ] Diff `gameparam.parambnd.dcx` against Vanilla 1.06 (only intended tables/rows touched, zero stray edits).
- [ ] Shop visibility: unique sorted IDs, `value_SAN = -1`, `saleValue >= 1`, `value >= sellValue`.
- [ ] Test shops with Anayama's Promissory Note (flag `6020` ON) to confirm zero `+50` range shifts.
- [ ] Verify all `ItemLotParam` chains are `<= 6` rows with ID gaps and valid category bitmasks.
- [ ] Decompile edited TalkESD files back to Python: zero missing FMG strings and 1-frame waits intact.
- [ ] Test cross-map features in both Dilapidated Temple (`m11_00`) and another map.
- [ ] Test Outfits on a save that already owned Goods `9800/9810/9820`, and test Uninstall -> Load Save for zero `?GoodsName?` ghosts.

</details>

---

## Companion Internals & Reference Mods

- [Early Game All Items Merchant - Internals & Reserved ID Registry](./EARLY_GAME_MERCHANT_INTERNALS.md) ([Nexus Mods](https://www.nexusmods.com/sekiro/mods/2819)) - working implementation of the Portable Charm (`TalkESD` across 9 maps), arithmetic progress counters, early Fujioka spawn, outfit auto-repair, and progression-gated shops.
- [Sekiro Mod Merger](https://www.nexusmods.com/sekiro/mods/2975) - 3-way vanilla-diff merger for `gameparam`, `FMG`, `EMEVD`, and `TalkESD` conflicts.
- [Deflect or Die](https://www.nexusmods.com/sekiro/mods/2968) - working example of `EquipParamWeapon` JustGuard/Guard separation, `RoleParam` passive `SpEffectParam` hooks, and Lightning Reversal handling.
