# Blomsterskogen

Hjälp den lilla räven Vallmo att plocka en bukett i körsbärsgläntan. På Android leker ni genom att peka. På datorn finns tio blommor, tolv moln och fem bonusfjärilar. Spelet byggs med [Storm](https://github.com/Mik-pe/storm).

![Vallmo i körsbärsgläntan](docs/blomsterskogen.png)

## Spela på Android

Peka på en blomma så går Vallmo dit och plockar den. Peka på marken för att välja en ny väg eller på Vallmo för att klappa henne. Fyra blommor blir en bukett. Då dyker en stor blomknapp upp för den som vill plocka en till. Det går att stå kvar och leka i sin egen takt.

Tryck på hjärtat nere till vänster för att mysa med Vallmo. Trycker du igen medan hon leker gör hon en gest till. Peka på ett moln så tar Vallmo sats och hoppar upp. Klappa henne där uppe för att studsa igen, välj nästa moln för att hoppa vidare eller peka på en blomma för att komma ner och plocka den.

Hallonfågeln Pip flyger en liten runda när du pekar på henne. Klappa Sovigelkotten så tittar den upp ur sin lövbädd. Peka på den mintgröna Blomkannan så tippar den och vattnar. Du kan leka med dem igen, även när buketten är klar.

Spelet kräver Android 8.0 eller senare på en ARM64-enhet med Vulkan. För att bygga APK:n, lägg Blomsterskogen, Storm och Dunder i varsin katalog bredvid varandra. Använd [Storms mobilverktyg](https://github.com/Mik-pe/storm/blob/6b957be89e17ae194de56c55701757a88d63f03a/README.md#kör-first-light-på-telefonen) och en [Dunder-version med Android-stöd](https://github.com/Mik-pe/dunder/commit/409dedf5eb3ad4467fe3ef9785527bbc45c4e374). Kör från Blomsterskogens rot med Android-enhetens serienummer från `adb devices`.

```sh
export DUNDER="$(cd ../dunder && ./tools/bootstrap.sh)"
(cd ../storm && dunder run --locked tools/mobile.ddr -- android --project ../blomsterskogen)
adb -s "$SERIAL" install -r build/mobile/blomsterskogen.apk
adb -s "$SERIAL" shell am start -n se.storm.blomsterskogen/android.app.NativeActivity
```

## Spela på datorn

Installera Dunder 1.0.0 och Git. På Linux behövs också SDL2 och en Vulkan-drivrutin. På macOS används systemets Metal och AppKit. Vid första bygget hämtar Dunder motorpaketen från den revision som är låst i repot.

```sh
git clone https://github.com/Mik-pe/blomsterskogen.git
cd blomsterskogen
dunder run
```

Styr Vallmo med **WASD** eller **piltangenterna**. Gå intill blommorna för att plocka dem. Den tionde fullbordar buketten och vinner spelet. Du kan fortsätta upp bland molnen efteråt. Tryck **mellanslag** för att hoppa och håll en riktning även i luften. Landa på det rosa molnet och styr åt höger i studsen för att nå den översta fjärilen. **Q** pausar och **R** börjar om. I pausläget flyttar **Ett steg** fram simuleringen en tick.

Träd och buskar tonas ut där de skymmer Vallmo. De vita molnen och de rosa studsmolnen behåller hela sitt utseende även nära kameran. [Jämför samma löprunda före och efter toningen](docs/vallmos-siktlinje.mp4) · [Se Vallmo hoppa mellan molnen](docs/molnhopp.mp4)

## Bygg och provspela en bana

```sh
dunder build -o build/blomsterskogen
./build/blomsterskogen --play
./build/blomsterskogen --scene bana.storm.json --watch
```

Repots [MCP-konfiguration](.mcp.json) startar `./build/blomsterskogen --mcp` från reporoten. En agent kan bygga en bana, provspela bestämda indata och få både positioner och en PNG från GPU:n. Med `--watch` syns nästa sparade banändring i samma fönster. [Scenformat och en provkörning från start till mål](docs/spel.md)

### Redigera modellerna i Blender

Räven, gläntan och smådjuren har redigerbara Blender-original. [Räven](assets/blomsterskogen/vallmo.blend) · [Gläntan](assets/blomsterskogen/glade.blend) · [Blomman och insekterna](assets/blomsterskogen/creatures.blend)

Molnbanan har en egen Blenderfil med separata scener för det vita molnet, det rosa studsmolnet och bonusfjärilen. De exporteras till `cloud.glb`, `boost_cloud.glb` och `super_butterfly.glb`. [Molnbanans Blender-original](assets/blomsterskogen/canopy.blend)

Vallmo travar med diagonala tasspar. Skuldrorna tar emot vikten och svansens vita spets följer efter när hon vänder. Stanna ett steg framför en blomma så lutar hon sig fram och nosar två gånger. På den öppna stigen sträcker hon på sig efter en stunds vila. När hon plockar en blomma höjer hon hakan och kisar. [Jämför rörelsen med den förra versionen](docs/vallmos-steg.mp4) · [Se Vallmo nosa på Smörblomman](docs/vallmo-vid-blomman.mp4) · [Trav och hopp](src/fox_animation.ddr) · [Vila och blomgester](src/fox_expression.ddr)

I `vallmo.blend` står Vallmo på bildruta 1 och sitter på bildruta 35. Riggen **Vallmo · rigg** har 24 leder. Modellarket finns bland de packade bilderna. Kör **Exportera till Storm.py** i Blenders textredigerare för att skriva `vallmo.glb` bredvid Blenderfilen. Exporten använder viloposen och sparar riggens ledpunkter och tassarnas kontaktpunkter.

I `creatures.blend` finns en separat scen för varje figur. Redigera geometri och Principled BSDF-material i Blender, välj figurens scen och exportera som **glTF Binary (.glb)** med **Active Scene** och **+Y Up**. Behåll mesharnas prefix för rörliga delar, exempelvis `WingL_` och `WingR_`. Storm animerar dem kring modellens leder.

Granska exportens geometri och material med `storm --glb /sökväg/till/blomsterskogen/assets/blomsterskogen/vallmo.glb`. Bygg verktyget från [Storms repo](https://github.com/Mik-pe/storm). För att använda en ny export i spelet, ersätt motsvarande GLB och bygg spelet igen. Modellerna följer med i binären och Mac-appen.

Bygg en fristående spelapp på macOS med `dunder build --app --locked -o build/Blomsterskogen.app`. På Linux ger `dunder build --locked` den körbara spelbinären i `build/` under målets katalog.

## Testa ändringar

Kör `dunder test` i roten och i vart och ett av de två spelpaketen. På Mikparchy använder rotsviten `dunder test --timeout-ms 240000` för tester som spelar upp flera hundra bildrutor. Med `dunder run tools/build-time.ddr` mäts själva bygget separat.

## Projektet

Spelsimuleringen och agentens verktyg finns i `packages/blomsterskogen-play` och `packages/blomsterskogen-mcp`. Spelet använder Storms runtime, fysik och renderare. Storm Studio körs som ett eget verktyg. Uppdatera Git-revisionerna och låsfilerna tillsammans när spelet ska ta in en ny motorversion. [Spelets tidigare historik i Storm](https://github.com/Mik-pe/storm/tree/f1928299068c0a556ea8fcd8e904e61a83355448)
