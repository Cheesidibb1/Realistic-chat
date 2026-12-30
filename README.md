# Realistic Chat (NeoForge 1.21.1)

## FUNCTIONALITY ADDED TO CREATE: RF
Chat that behaves like talking in the real world. Messages are delivered per listener and blurred
(using Minecraft's scrambled `§k` text) depending on how well that listener could hear.

| Situation | Result |
|---|---|
| Within 8 blocks | Perfectly clear |
| 8–48 blocks | Increasingly blurred, gone past 48 |
| ALL CAPS message (3+ letters, no lowercase) | Counts as shouting: distance is halved, so it carries ~2x as far |
| Solid blocks between you | +35% blur per block (max 80%), shouting does **not** help here |
| Any wool block in the line of sight | Nothing gets through at all |
| Different dimension | Not heard |

You always see your own messages clearly. The server console logs the original text.

Tuning lives in `Hearing.java` (ranges, wall penalty). Wall detection is in `Occlusion.java`.

## Build

Needs JDK 21 and access to `maven.neoforged.net`.

```bash
gradle build        # jar ends up in build/libs/
gradle runServer    # dev server
```

It is server-side logic only, so put the jar in the server's `mods/` folder.
