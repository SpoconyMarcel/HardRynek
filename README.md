# HardRynek (autor: slipz)
Klientowy mod Fabric na Minecraft 1.21.4 (anarchia.gg). Wszystko dziala tylko u Ciebie - nic nie jest wysylane na serwer.

- **K** - menu (wlacz/wylacz, ustaw fake kase, szybkie +100k / +1M / +10M / Reset)
- Kasa na scoreboardzie jest podmieniana na fake kase
- Klikniecie oferty w rynku: jesli stac Cie (fake kasa) -> "kupiono na niby" i odejmuje kase, jesli nie -> blokada. Prawdziwy klik nie idzie na serwer.

## Budowanie
Potrzebne: JDK 21 + Gradle 8.12
    gradle build
Gotowy plik: build/libs/hardrynek-1.0.0.jar -> wrzuc do .minecraft/mods (razem z Fabric Loader + Fabric API 1.21.4).

Alternatywnie wrzuc projekt na GitHub - workflow .github/workflows/build.yml sam zbuduje jar (zakladka Actions -> Artifacts).

## Konfiguracja
.minecraft/config/hardrynek.json
- scoreboardKeywords - slowa, po ktorych mod rozpoznaje linie z kasa na scoreboardzie
- marketTitleKeywords - slowa z tytulu GUI rynku (pusta lista = kazdy chest-GUI z cena w lore)
