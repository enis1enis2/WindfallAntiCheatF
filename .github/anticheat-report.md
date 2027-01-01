# Windfall Fabric Anti-Cheat Monitor Report

**Generated:** 2027-01-01 05:23:27 UTC

---

## Windfall Fabric Current Checks

**Total: 55 checks**

### Combat
- `windfall.combat.hitboxes` — Hitboxes A
- `windfall.combat.selfinteract` — Self Interact A
- `windfall.combat.swordblock` — Sword Block A
- `windfall.combat.criticals` — Criticals A
- `windfall.combat.fastheal` — Fast Heal A
- `windfall.combat.killaura` — Kill Aura A
- `windfall.combat.backtrack` — Backtrack A
- `windfall.combat.aim` — Aim A
- `windfall.combat.multiinteract` — Multi Interact A
- `windfall.combat.macro` — Macro A
- `windfall.combat.reach` — Reach A
- `windfall.combat.autoclicker` — Autoclicker A

### Movement
- `windfall.movement.positionplace` — Position Place
- `windfall.movement.farbreak` — FarBreak A
- `windfall.movement.velocity` — Velocity A
- `windfall.movement.simulation` — Simulation A
- `windfall.movement.rotationplace` — Rotation Place
- `windfall.movement.timer` — Timer A
- `windfall.movement.fastbreak` — FastBreak A
- `windfall.movement.elytra` — Elytra A
- `windfall.movement.illegalmove` — IllegalMove A
- `windfall.movement.wrongbreak` — Wrong Break
- `windfall.movement.gravity` — Gravity A
- `windfall.movement.baritone` — Baritone A
- `windfall.movement.nofall` — NoFall A
- `windfall.movement.airliquidbreak` — Air Liquid Break
- `windfall.movement.positionbreak` — Position Break
- `windfall.movement.motion` — Motion A
- `windfall.movement.noswing` — No Swing A
- `windfall.movement.farplace` — FarPlace A
- `windfall.movement.phase` — Phase A
- `windfall.movement.groundspoof` — Ground Spoof A
- `windfall.movement.fly` — Flight A
- `windfall.movement.step` — Step A
- `windfall.movement.airliquidplace` — Air Liquid Place
- `windfall.movement.rotationbreak` — Rotation Break A
- `windfall.movement.invalidbreak` — InvalidBreak A
- `windfall.movement.invalidplace` — InvalidPlace A
- `windfall.movement.multibreak` — Multi Break
- `windfall.movement.noslow` — NoSlow A
- `windfall.movement.scaffold` — Scaffold A
- `windfall.movement.speed` — Speed A
- `windfall.movement.multiplace` — Multi Place

### Packet
- `windfall.packet.creative` — Creative A
- `windfall.packet.transaction` — Transaction A
- `windfall.packet.crash` — Crash A
- `windfall.packet.chat` — Chat A
- `windfall.packet.cheststealer` — Chest Stealer A
- `windfall.packet.exploit` — Exploit A
- `windfall.packet.sprint` — Sprint A
- `windfall.packet.bad` — Bad Packets A
- `windfall.packet.vehicle` — Vehicle A
- `windfall.packet.clientbrand` — Client Brand A
- `windfall.packet.order` — Packet Order A

### Inventory
- `windfall.inventory.inventory` — Inventory A

---

## Competitor Analysis

### Grim

**Missing from Windfall Fabric (21 checks):**

- `packet` **WallSprint** → `windfall.packet.wall sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/WallSprint.java`
- `packet` **HungerSprint** → `windfall.packet.hunger sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/HungerSprint.java`
- `movement` **WaterSprint** → `windfall.movement.water sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/WaterSprint.java`
- `packet` **GlidingSprint** → `windfall.packet.gliding sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/GlidingSprint.java`
- `packet` **SneakSprint** → `windfall.packet.sneak sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/SneakSprint.java`
- `packet` **BlindSprint** → `windfall.packet.blind sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/BlindSprint.java`
- `packet` **ItemUseSprint** → `windfall.packet.item use sprint`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/sprint/ItemUseSprint.java`
- `movement` **ElytraInput** → `windfall.movement.elytra input`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/ElytraInput.java`
- `movement` **WaterElytra** → `windfall.movement.water elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/WaterElytra.java`
- `movement` **GroundElytra** → `windfall.movement.ground elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/GroundElytra.java`
- `movement` **ElytraFrequency** → `windfall.movement.elytra frequency`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/ElytraFrequency.java`
- `movement` **FlyingElytra** → `windfall.movement.flying elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/FlyingElytra.java`
- `movement` **VehicleElytra** → `windfall.movement.vehicle elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/VehicleElytra.java`
- `movement` **MissingElytra** → `windfall.movement.missing elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/MissingElytra.java`
- `movement` **LevitationElytra** → `windfall.movement.levitation elytra`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/elytra/LevitationElytra.java`
- `movement` **InvalidPlaceFace** → `windfall.movement.invalid place face`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/scaffolding/InvalidPlaceFace.java`
- `movement` **InvalidPlaceCursor** → `windfall.movement.invalid place cursor`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/scaffolding/InvalidPlaceCursor.java`
- `combat` **MultiInteractTarget** → `windfall.combat.multi interact target`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/combat/MultiInteractTarget.java`
- `combat` **FastStab** → `windfall.combat.fast stab`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/combat/FastStab.java`
- `combat` **InvalidInteractCursor** → `windfall.combat.invalid interact cursor`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/combat/InvalidInteractCursor.java`
  - `scale = (float) packetEntity.getAttributeValue(Attributes.SCALE)`
- `combat` **MultiInteractCursor** → `windfall.combat.multi interact cursor`
  - Source: `common/src/main/java/ac/grim/grimac/checks/impl/combat/MultiInteractCursor.java`

**Matched with existing Windfall Fabric checks:**

- `ExploitB` → `Exploit A`
- `ExploitA` → `Exploit A`
- `NoSlow` → `NoSlow A`
- `Baritone` → `Baritone A`
- `PacketOrderI` → `Packet Order A`
- `PacketOrderA` → `Packet Order A`
- `PacketOrderF` → `Packet Order A`
- `PacketOrderD` → `Packet Order A`
- `PacketOrderH` → `Packet Order A`
- `PacketOrderP` → `Packet Order A`
- `PacketOrderL` → `Packet Order A`
- `PacketOrderE` → `Packet Order A`
- `PacketOrderC` → `Packet Order A`
- `PacketOrderB` → `Packet Order A`
- `PacketOrderK` → `Packet Order A`
- `PacketOrderN` → `Packet Order A`
- `PacketOrderM` → `Packet Order A`
- `PacketOrderO` → `Packet Order A`
- `PacketOrderG` → `Packet Order A`
- `PacketOrderJ` → `Packet Order A`
- `ElytraAlreadyGliding` → `Elytra A`
- `PositionBreakA` → `Position Break`
- `PositionBreakB` → `Position Break`
- `FarBreak` → `FarBreak A`
- `InvalidBreak` → `InvalidBreak A`
- `MultiBreak` → `Multi Break`
- `RotationBreak` → `Rotation Break A`
- `AirLiquidBreak` → `Air Liquid Break`
- `NoSwingBreak` → `No Swing A`
- `WrongBreak` → `Wrong Break`
- `FastBreak` → `FastBreak A`
- `AimModulo360` → `Aim A`
- `AimDuplicateLook` → `Aim A`
- `CrashB` → `Crash A`
- `CrashI` → `Crash A`
- `CrashC` → `Crash A`
- `CrashF` → `Crash A`
- `CrashE` → `Crash A`
- `CrashD` → `Crash A`
- `CrashG` → `Crash A`
- `CrashA` → `Crash A`
- `CrashH` → `Crash A`
- `VehicleD` → `Vehicle A`
- `VehicleE` → `Vehicle A`
- `VehicleF` → `Vehicle A`
- `VehicleA` → `Vehicle A`
- `VehicleB` → `Vehicle A`
- `FarPlace` → `FarPlace A`
- `DuplicateRotPlace` → `Rotation Place`
- `MultiPlace` → `Multi Place`
- `FabricatedPlace` → `InvalidPlace A`
- `RotationPlace` → `Rotation Place`
- `AirLiquidPlace` → `Air Liquid Place`
- `PositionPlace` → `Position Place`
- `NoFall` → `NoFall A`
- `SelfInteract` → `Self Interact A`
- `Reach` → `Reach A`
- `MultiActionsB` → `Multi Interact A`
- `MultiActionsC` → `Multi Interact A`
- `MultiActionsG` → `Multi Interact A`
- `MultiActionsE` → `Multi Interact A`
- `MultiActionsD` → `Multi Interact A`
- `MultiActionsA` → `Multi Interact A`
- `MultiActionsF` → `Multi Interact A`
- `Timer` → `Timer A`
- `TimerLimit` → `Timer A`
- `NegativeTimer` → `Timer A`
- `TickTimer` → `Timer A`
- `VehicleTimer` → `Timer A`
- `FlightA` → `Flight A`
- `Post` → `No Swing A`
- `ClientBrand` → `Client Brand A`
- `GroundSpoof` → `Ground Spoof A`
- `Phase` → `Phase A`
- `ChatC` → `Chat A`
- `ChatD` → `Chat A`
- `ChatA` → `Chat A`
- `ChatB` → `Chat A`

### TruthfulAC

**Missing from Windfall Fabric (25 checks):**

- `movement` **BFlyA** → `windfall.movement.bfly a`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/bedrock/BFlyA.java`
- `packet` **BadPacketR** → `windfall.packet.bad packet r`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketR.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacketZ** → `windfall.packet.bad packet z`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketZ.java`
- `packet` **BadPacketY** → `windfall.packet.bad packet y`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketY.java`
- `packet` **BadPacket8** → `windfall.packet.bad packet8`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket8.java`
  - `MAX_DIG_DIST = 6.0D`
- `packet` **BadPacketQ** → `windfall.packet.bad packet q`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketQ.java`
- `packet` **BadPacketM** → `windfall.packet.bad packet m`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketM.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacket5** → `windfall.packet.bad packet5`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket5.java`
- `packet` **BadPacket6** → `windfall.packet.bad packet6`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacket6.java`
- `packet` **BadPacketP** → `windfall.packet.bad packet p`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketP.java`
  - `POST_WINDOW_MS = 80L`
- `packet` **BadPacketT** → `windfall.packet.bad packet t`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketT.java`
  - `WINDOW_MS = 10_000L`
  - `SERVER_WINDOW_MS = 15_000L`
  - `GRACE = 3`
- `packet` **BadPacketL** → `windfall.packet.bad packet l`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketL.java`
- `packet` **BadPacketV** → `windfall.packet.bad packet v`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketV.java`
- `packet` **BadPacketO** → `windfall.packet.bad packet o`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketO.java`
- `packet` **BadPacketN** → `windfall.packet.bad packet n`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketN.java`
  - `POST_WINDOW_MS = 55L`
- `packet` **BadPacketB** → `windfall.packet.bad packet b`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketB.java`
  - `MAX_FLYING_STREAK = 20`
- `packet` **BadPacketU** → `windfall.packet.bad packet u`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketU.java`
- `packet` **BadPacketF** → `windfall.packet.bad packet f`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/packet/badpacket/BadPacketF.java`
- `movement` **ScaffoldFace** → `windfall.movement.scaffold face`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldFace.java`
  - `FLAG_BUFFER = 5.0D`
  - `REPEAT_TICKS = 20`
  - `clickedId = data.getWorldCache().getBlockId(clicked.getX(), clicked.getY(), clicked.getZ())`
- `movement` **ScaffoldRotation** → `windfall.movement.scaffold rotation`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldRotation.java`
  - `EXPANSION = 0.10D`
  - `FLAG_BUFFER = 6.0D`
  - `targetX = clicked.getX() + face.getModX()`
- `movement` **ScaffoldMotion** → `windfall.movement.scaffold motion`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldMotion.java`
  - `HISTORY_TICKS = 24`
  - `WINDOW_TICKS = 16`
  - `FLAG_BUFFER = 4.0D`
- `movement` **ScaffoldReach** → `windfall.movement.scaffold reach`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/world/scaffold/ScaffoldReach.java`
  - `JITTER = 0.25D`
  - `FLAG_BUFFER = 4.0D`
  - `faceX = clicked.getX() + 0.5D + face.getModX() * 0.5D`
- `combat` **LagA** → `windfall.combat.lag a`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/combat/lag/LagA.java`
  - `MAX_ATTACK_AGE_TICKS = 40`
  - `BACKTRACK_TOLERANCE = 0.45D`
  - `HARD_CEILING = 7.5D`
- `combat` **LagB** → `windfall.combat.lag b`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/combat/lag/LagB.java`
  - `MIN_REACH_TO_TRIGGER = 3.1D`
  - `WINDOW_MS = 8000`
  - `MIN_DESYNC_HITS = 3`
- `combat` **LagC** → `windfall.combat.lag c`
  - Source: `src/main/java/ret/tawny/truthful/checks/impl/combat/lag/LagC.java`
  - `MIN_SAMPLES = 20`
  - `MIN_CORRELATION = 0.85D`
  - `PING_BIN_COUNT = 4`

**Matched with existing Windfall Fabric checks:**

- `BSpeedA` → `Speed A`
- `BReachA` → `Reach A`
- `MovementCheckSupport` → `Phase A`
- `GroundSpoofF` → `Ground Spoof A`
- `GroundSpoofC` → `Ground Spoof A`
- `GroundSpoofE` → `Ground Spoof A`
- `GroundSpoofG` → `Ground Spoof A`
- `GroundSpoofD` → `Ground Spoof A`
- `GroundSpoofB` → `Ground Spoof A`
- `BaritoneC` → `Baritone A`
- `BaritoneA` → `Baritone A`
- `BaritoneB` → `Baritone A`
- `VelocityA` → `Velocity A`
- `VelocityC` → `Velocity A`
- `VelocityB` → `Velocity A`
- `VelocityD` → `Velocity A`
- `Simulation` → `Simulation A`
- `InventoryA` → `Inventory A`
- `SprintA` → `Sprint A`
- `SprintB` → `Sprint A`
- `BadPacketE` → `Bad Packets A`
- `BadPacketD` → `Bad Packets A`
- `BadPacketG` → `Bad Packets A`
- `BadPacketK` → `Bad Packets A`
- `BadPacketH` → `Bad Packets A`
- `BadPacketA` → `Bad Packets A`
- `BadPacketI` → `Bad Packets A`
- `BadPacketJ` → `Bad Packets A`
- `CrasherA` → `Crash A`
- `PacketOrderA` → `Packet Order A`
- `PacketOrderD` → `Packet Order A`
- `PacketOrderE` → `Packet Order A`
- `PacketOrderC` → `Packet Order A`
- `PacketOrderB` → `Packet Order A`
- `TimerA` → `Timer A`
- `InvalidA` → `InvalidBreak A`
- `RaycastA` → `Reach A`
- `FastBreakA` → `FastBreak A`
- `PhaseA` → `Phase A`
- `CrystalAuraA` → `Kill Aura A`
- `AnchorAuraA` → `Kill Aura A`
- `AimC` → `Aim A`
- `AimB` → `Aim A`
- `AimA` → `Aim A`
- `HitboxA` → `Hitboxes A`
- `KillAuraB` → `Kill Aura A`
- `KillAuraG` → `Kill Aura A`
- `KillAuraE` → `Kill Aura A`
- `KillAuraD` → `Kill Aura A`
- `KillAuraC` → `Kill Aura A`
- `KillAuraF` → `Kill Aura A`
- `KillAuraH` → `Kill Aura A`
- `AutoClickerC` → `Autoclicker A`
- `AutoClickerE` → `Autoclicker A`
- `AutoClickerA` → `Autoclicker A`
- `AutoClickerD` → `Autoclicker A`
- `AutoClickerB` → `Autoclicker A`
- `ReachA` → `Reach A`

---

## Summary

- Windfall Fabric has **55 checks**
- Found **46 new checks** across competitors that Windfall Fabric doesn't have

## Recommendations

1. Review generated skeleton files in `src/main/java/io/windfall/anticheat/core/check/impl/`
2. Implement detection logic based on competitor reference
3. Tune thresholds and buffer values for each check
4. Register new checks in `CheckManager.java`
5. Add config entries to `config.yml`
6. Test on live server before enabling punishable mode
