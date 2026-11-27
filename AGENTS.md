# Regler för Blomsterskogen

Spelet, spelspecifika paket, tester och Blender-original utvecklas här. Storms motorpaket hämtas från Git med full commitidentifierare och incheckade låsfiler. `path` används för spelets egna paket.

Arbeta i Dunder, skriv dokumentation på svenska och kodkommentarer på engelska. Gör små commits på `main` och pusha direkt. Kör `dunder check`, på macOS även `dunder check --target x86_64-linux`, och kör `dunder test` i roten och i varje `packages/*`. Alla egna tester ska köras. Verifiera grafikändringar i spelet. Före push ska `dunder run tools/build-time.ddr` från reporoten klara 20 sekunder på Mikparchy.
