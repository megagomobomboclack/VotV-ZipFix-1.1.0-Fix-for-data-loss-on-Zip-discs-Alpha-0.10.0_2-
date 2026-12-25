VotV ZipFix 1.1.0 — Fix for data loss on Zip discs (Alpha 0.10.0_2)
=====================================================================

Contents:

  ● [ZipFix-1.1.0.zip](ZipFix-1.1.0.zip?raw=true)        — install via Gale (Settings/Mods -> Install from file)
                              or any Thunderstore-compatible manager.

  ● [ZipFix-1.1.0-manual.zip](ZipFix-1.1.0-manual.zip?raw=true) — manual installation (extract into shimloader\mod or
                              Binaries\Win64\Mods); includes INSTALL.txt.

In short: blocks written from a floppy to a Zip disc via the PC buffer no longer disappear
after ejecting and re-inserting the Zip disc.

Requirements: Voices of the Void Alpha 0.10.0_2, UE4SS 3.x (Gale / unreal_shimloader).
Tested with UE4SS v3.0.1 Beta #0. Does not patch the game: Lua hooks only; saves and pak
files are not modified, and regular floppy discs are unaffected.

Verification: after starting the game, C:\Users\Public\votvfix\zipfix.log should contain
4 lines: "hook registered" and "ZipFix ready".
