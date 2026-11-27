# Early Game All Items Merchant - Mod Internals & ID Registry

Technical breakdown and reserved ID/flag registry for **[Early Game All Items Merchant](https://www.nexusmods.com/sekiro/mods/2819)** (**Free v2.0** and **Balanced v1.2.2**) on Sekiro PC 1.06. Useful for mod mergers, tool authors, and anyone studying how the mod works under the hood.

For general Sekiro 1.06 modding notes, see [README.md](./README.md).

---

## 1. Architecture Overview

```text
Player uses Merchant's Charm (Goods 9850, Icon #588)
   --> Applies SpEffectParam 15990000 (8s hidden signal)
   --> Map EMEVD (P*10000 + 9871) warps invisible dummy NPC (c1001_0999) to Player
   --> Transfers SpEffect 15990000 to dummy -> wakes TalkESD tXXY990 (all 9 maps)
   --> TalkESD Hub (t110470 Fujioka + 9x tXXY990) drives:
         1. OpenRegularShop(1210000..1210258)           [Free: 14 tabs + All | Balanced: 7 tabs + All]
         2. AwardItemLot(5700/5710/5720 & 15993000+)    [Outfits + 7 Quick Kits (Free v2.0)]
         3. Global flags 11108500..11108750 -> EMEVD    [134 Skills + Sync + Unlock All + Uninstall]
         4. Native Engine UI & State Commands           [Gourd, Prosthetics, Skills, Restore, Difficulty]
```

To keep merging straightforward with overhauls (Resurrection, LMTSR, etc.), `gameparam.parambnd.dcx` is built directly from Vanilla 1.06 and modifies only:
- **Free v2.0:** 5 of 138 param tables (`EquipParamGoods`, `ShopLineupParam`, `SpEffectParam`, `ItemLotParam`, `SkillParam`).
- **Balanced v1.2.2:** 4 of 138 param tables (`SkillParam` untouched).

All other tables and all 373 vanilla `ShopLineupParam` rows remain untouched.

---

## 2. Reserved ID & Event Flag Registry (For Mod Mergers)

### Param Tables (`gameparam.parambnd.dcx`)

| Table | ID Range | Purpose |
| :--- | :--- | :--- |
| `EquipParamGoods` | `9850` | Merchant's Charm (reusable portable trigger) |
| `SpEffectParam` | `15990000` | Portable Charm invisible trigger signal (8s, `iconId = -1`) |
| `SkillParam` | `900000..900048` | 49 duplicate-safe skill rows (`acquireWeaponId = -1`, Free v2.0) |
| `ShopLineupParam` | `1100448`, `1100498` | Charm at Fujioka & Offering Box backup |
| `ShopLineupParam` | `1210000..1210258` | Free v2.0: 259 items across 14 categories |
| `ShopLineupParam` | `1210000..1210063` | Balanced v1.2.2: 64 progression-gated items across 7 categories |
| `ItemLotParam` | `15985000`, `15985010`, `15985020` | 3 Ninjutsu grants (Free v2.0) |
| `ItemLotParam` | `15992000`, `15992010` | Kuro's Charm & Bell Demon repeatable lots |
| `ItemLotParam` | `15993000..15993724` | 7 Quick Kits & Loadouts + Mortal Blade prereq (Free v2.0) |

### Shop Category Ranges

<details>
<summary><strong>Free v2.0 Categories (259 items: 1210000..1210258)</strong></summary>

```text
 1. 1210000..1210021 ( 22) Healing and Medicine
 2. 1210022..1210032 ( 11) Sugars and Spiritfalls
 3. 1210033..1210042 ( 10) Combat Supplies and Balloons
 4. 1210043..1210048 (  6) Reusable Tools
 5. 1210049..1210060 ( 12) Prayer Beads and Gourd Seeds
 6. 1210061..1210096 ( 36) Memories and Remnants
 7. 1210097..1210101 (  5) Dragon Mask and Blood Droplet
 8. 1210102..1210110 (  9) Upgrade Materials
 9. 1210111..1210123 ( 13) Prosthetic Components
10. 1210124..1210126 (  3) Outfits
11. 1210127..1210166 ( 40) Prosthetic Tools and Upgrades
12. 1210167..1210192 ( 26) Abilities and Esoteric Texts
13. 1210193..1210251 ( 59) Quest Items, Notes and Keys
14. 1210252..1210258 (  7) Currencies, Sen and Points
15. 1210000..1210258 (259) All Items
```

</details>

<details>
<summary><strong>Balanced v1.2.2 Categories (64 items: 1210000..1210063)</strong></summary>

```text
 1. 1210000..1210014 (15) Healing and Medicine
 2. 1210015..1210025 (11) Sugars and Spiritfalls
 3. 1210026..1210035 (10) Combat Supplies and Balloons
 4. 1210036..1210038 ( 3) Reusable Tools         [gated: Flag 9301, Gyoubu]
 5. 1210039..1210047 ( 9) Upgrade Materials
 6. 1210048..1210060 (13) Prosthetic Components
 7. 1210061..1210063 ( 3) Outfits                [gated: Flag 9303, Genichiro]
 8. 1210000..1210063 (64) All Items
```

</details>

### MSB, TalkESD, EMEVD, Event Flags, FMG & Textures

```text
MSB Dummy NPC  : c1001_0999 / Talk_MK_Portable
                 EntityID = XXY9999 (1009999, 1109999, 1119999, 1129999, 1309999,
                                     1509999, 1709999, 2009999, 2509999)
TalkESD        : t110470 (Fujioka) + tXXY990 (t100990..t250990 across all 9 maps)
EMEVD (per map): P*10000 + 8000..8048  (49 Weapon->Skill Sync events, Free v2.0)
  (P = 1010,     P*10000 + 8200..8333  (134 Learn Skill events, Free v2.0)
   1110..1112,   P*10000 + 8400        (1-Click Batched Unlock All Skills, Free v2.0)
   1310..2510)   P*10000 + 9870..9873  (4 Portable Charm lifecycle events)
                 m11_00 Event 11105766 (Early Fujioka spawn at Dilapidated Temple)
Event Flags    : 11108500..11108633    (134 Learn Skill triggers, Free v2.0, reset OFF on map load)
                 11108701 / 11108702   (Charm Menu Open mutex / Close signal)
                 11108703 / 11108750   (Uninstall Purge / Unlock All Skills triggers)
                 71102500..71102528    (29 finite-stock flags, Balanced v1.2.2)
item.msgbnd    : FMG 10 (Name) & FMG 20 (Info) -> Entry 9850
menu.msgbnd    : FMG 30 -> 15000012 ("Merchant Hub" / "Browse by Category"),
                           15982000..15987515, 15991000..15991727
Texture Atlas  : menu/hi & low/01_common.tpf.dcx -> SB_Icon (BC7 fmt 102), unused slot 588
```

---

## 3. Spawning Fujioka at Minute One Without Touching Story Flags

Fujioka's Dilapidated Temple actor (`c7430_0002`, Entity ID `1100708`, Talk ID `110470`) and his props (`1106700`) already exist in vanilla `m11_00_00_00.msb.dcx`. In `event/m11_00_00_00.emevd.dcx`, Event 50 calls `Event 11105766(1100708, 1106700)`, which normally keeps him hidden until quest flag `1921` (managed by `common_func` Event `20006128`) turns ON.

Replacing Event `11105766` with its direct enable sequence (DarkScript3) spawns him right at the start with zero `.msb` edits and zero story-flag side effects:

```javascript
$Event(11105766, Restart, function(chrEntityId, objEntityId) {
    ChangeCharacterEnableState(chrEntityId, Enabled);
    SetCharacterBackreadState(chrEntityId, false);
    SetCharacterImmortality(chrEntityId, Enabled);
    SetMultiplayerdependentBuffsNonboss(chrEntityId, Enabled);
    DeactivateObject(objEntityId, Enabled); // despite the DarkScript3 name, Enabled turns his props ON
    SetCharacterMaphit(chrEntityId, true);
    SetCharacterGravity(chrEntityId, Disabled);
    ForceAnimationPlayback(chrEntityId, 21000, true, false, false, 0, 1);
    EndEvent();
});
```

His TalkESD (`t110470`) never checks flag `1921` and already includes a vanilla fallback greeting (`not GetEventFlag(71100850)`) for players who meet him at the temple first, so his dialogue and Ashina Castle stay intact.

---

## 4. Free v2.0 Skill System: Deduplication, Batched Unlock All & Live Counters

- **Duplicate-Safe Skill Sync (`SkillParam 900000..900048`):** The 49 vanilla skills that set `acquireWeaponId` are cloned into `900000..900048` with `acquireWeaponId = -1` so syncing skills never adds duplicate weapons, paired with a TalkESD deduplication sweep using `PlayerEquipmentQuantityChange(ItemType.Weapon, id, -1)` + `assert GetCurrentStateElapsedFrames() > 1`.
- **Batched "Unlock All Skills" (`Event P*10000 + 8400`):** Firing 134 skill flags in a single frame can drop grants. Instead, global flag `11108750` triggers EMEVD to fire `11108500..11108633` in **6 batches (~22 flags each)** with **3-frame gaps** (`1001[01](3)`), clearing each batch before the next, then clears `11108750` to signal TalkESD. All 134 trigger flags reset OFF in Event 0 on map load.
- **Live Progress Counters:** Uses the TalkESD arithmetic FMG-ID offset trick (see [README.md](./README.md#4-live-progress-counters-in-talkesd-no-string-formatting)) across sequential `FMG 30` blocks (`15986000..15986088` for `0/88..88/88`, and strided category blocks starting at `15987000`).

---

## 5. Balanced v1.2.2: Progression Tiers, Finite Stock & Paid Economy

Balanced v1.2.2 keeps the Portable Merchant's Charm, early Fujioka spawn, automatic Outfit repair, Difficulty Settings, and safe uninstall while stripping Free-only sandbox tools (`Learn Skills`, `Quick Kits`, and `SkillParam` edits):

- **4 Boss Progression Tiers (`ShopLineupParam.flagId_forRelease`):**
  - `-1` (35 items, 50-1,500 Sen): Available immediately (basic heals, sugars, balloons, Scrap Iron, Black Gunpowder, early Prosthetic components).
  - `9301` (12 items, 300-2,000 Sen): After **Gyoubu** (Divine Confetti, Tanto/Monocular/Homeward Idol, mid materials, mid Prosthetic components).
  - `9303` (16 items, 900-3,000 Sen): After **Genichiro Rooftop** (Divine Grass, 5 Spiritfalls, late materials, late Prosthetic components, 3 Outfits).
  - `9309` (1 item, 5,000 Sen): After **True Corrupted Monk** (Lapis Lazuli, Goods `6400`).
- **Locked Tabs Hidden in TalkESD:** `AddTalkListDataIf(GetEventFlag(9301), ...)` hides Reusable Tools until Gyoubu, and `AddTalkListDataIf(GetEventFlag(9303), ...)` hides Outfits until Genichiro.
- **29 One-Time Unique Items (`sellQuantity = 1` + `eventFlag = 71102500..71102528`):** Covers Hidden Tooth, 3 Elemental Gourds, 5 Spiritfalls, Five-color Rice, Tanto, Monocular, Homeward Idol, 13 Prosthetic Components, and 3 Outfits. Unlimited consumables use `-1 / -1`.
- **Paid Economy Safety:** Keeps every vanilla `EquipParamGoods.sellValue` untouched, verifies `ShopLineupParam.value > EquipParamGoods.sellValue` on all 64 rows, and sets `saleValue = buyPrice` on the 11 sold items whose vanilla `saleValue` is `-1`.
