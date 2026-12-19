**Teny malagasy** · [English](README-en.md)

Safidio ny **Malagasy** ao amin’ny **Settings › General** raha hanova ny fitenin’ny
seha-pampiasa. Dika andrana ny fandikan-teny; izay mbola tsy voadika dia miseho amin’ny teny anglisy.

<p align="center">
  <a href="https://getartcraft.com/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="docs/brand/artcraft-logo-white.svg">
      <img alt="ArtCraft" src="docs/brand/artcraft-logo.svg" width="200">
    </picture>
  </a>
</p>


<p align="center">
  <img src="assets/app-icon/hicolor/256x256/apps/ai.storyteller.lightcraft.png" width="128" height="128" alt="LightCraft kisary: lynx voasokitra eo amin'ny taila amber">
</p>

<h1 align="center">LightCraft</h1>

<h3 align="center">Ny sarinao. Ny pikselinao. Ny solosainao.</h3>

<p align="center">
  <a href="README-en.md">English</a> ·
  <a href="README.zh-hans.md">简体中文</a> ·
  <a href="README.zh-hant.md">繁體中文</a>
</p>

<p align="center">
  <b>Tranomboky sary sy fampandrosoana manta; loharano misokatra, tranomboky sary tsy manimba ary mpamorona manta, namboarina tamin'ny Rust madio.</b><br>
  Teratany amin'ny macOS, Windows ary Linux. Ao amin'ny navigateur amin'ny WebAssembly. Ny fiafaran'ny fiara amin'ny alàlan'ny mpiasan'ny AI amin'ny MCP.
</p>

<p align="center">
  <img alt="Ampahany Rust" src="https://img.shields.io/badge/pure-Rust-f2a516?style=flat-square&logo=rust&logoColor=white">
  <img alt="macOS, Windows, Linux ary Web" src="https://img.shields.io/badge/macOS%20%C2%B7%20Windows%20%C2%B7%20Linux%20%C2%B7%20Web-8a5800?style=flat-square">
  <img alt="MCP mpizara tafiditra" src="https://img.shields.io/badge/MCP-ready-8a5800?style=flat-square">
  <img alt="Fahazoan-dalana: MIT OR Apache-2.0" src="https://img.shields.io/badge/license-MIT%20OR%20Apache--2.0-8a5800?style=flat-square">
  <a href="ROADMAP.md"><img alt="Toetra: tanora ary mihetsika haingana" src="https://img.shields.io/badge/status-young%20%26%20moving%20fast-f2a516?style=flat-square"></a>
  <br>
  <a href="https://sonarcloud.io/project/overview?id=storytold_lightcraft"><img alt="Notarafina tamin'ny SonarCloud" src="https://img.shields.io/badge/Scanned_by-SonarCloud-4b9fd5?style=flat-square&logo=sonarqubecloud&logoColor=white"></a>
  <a href="https://coderabbit.ai"><img alt="Nodinihin'ny CodeRabbit" src="https://img.shields.io/coderabbit/prs/github/storytold/lightcraft?style=flat-square&label=Reviewed%20by%20CodeRabbit&logo=coderabbit"></a>
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin'ny vondrom-piarahamonina ArtCraft ao amin'ny Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<p align="center">
  <a href="https://getartcraft.com/apps/lightcraft"><b>LightCraft amin'ny getartcraft.com</b></a> ·
  <a href="https://getartcraft.com/">ArtCraft</a> ·
  <a href="https://getartcraft.com/apps">Ireo singa mifandraika amin'ny Crafting Apps</a>
</p>

<br>

<p align="center">
  <img src="docs/images/hero-tetons.jpg" alt="Ny fijerin'i LightCraft miaraka amin'i Ansel Adams' The Tetons and the Snake River ao amin'ny loupe, ny tontonana Light and Effects dia misokatra eo ankavanana, ary ireo sary efatra mampiseho amin'ny sarimihetsika." width="100%">
  <br>
  <sub><i>Ansel Adams, "The Tetons and the Snake River" (1942). Public domain, US National Archives. Miorina amin'ny LightCraft.</i></sub>
</p>

> [!NOTE]
> **ArtCraft dia vondrom-piarahamonina mpanakanto avy amin'ny lafim-piainana rehetra.** Digital, generative, mozika,
> lalao — raha manao zavatra ianao dia iray aminay. **[Tongasoa eto amin'ny Discord](https://discord.gg/artcraft).**

<p align="center">
  <a href="#edit-like-you-mean-it">Fanitsiana</a> ·
  <a href="#color-grading-the-cinematic-way">Fandanjalanjana ny lokon’ny lahatsary</a> ·
  <a href="#before--after">Alohan'ny & aorian'ny</a> ·
  <a href="#masking-that-goes-where-you-point">Masking</a> ·
  <a href="#presets-profiles--the-color-mixer">Presets</a> ·
  <a href="#organize-everything">Tranomboky</a> ·
  <a href="#built-for-agents">Agent & MCP</a> ·
  <a href="#fast-native-private">Fampisehoana</a> ·
  <a href="#feature-status">Status</a> ·
  <a href="#quick-start">Fanombohana haingana</a> ·
  <a href="ROADMAP.md">Drafitra fampandrosoana</a> ·
  <a href="#downloads">Fisintomana</a> ·
  <a href="#the-crafting-apps">Crafting Apps</a>
</p>

<br>

<a name="edit-like-you-mean-it"></a>

## Ahitsio araka izay tianao

LightCraft dia efitra maizina tanteraka amin'ny fampiharana tokana tokana. Ny fanitsiana rehetra dia **tsy manimba**, ka ny tany am-boalohany
tsy kitihana mihitsy. Ny slider tsirairay dia maneho amin'ny alalan'ny a **Scene-referred, wide-gamut, 32-bit mitsingevana fantsona**: misongadina
mihodinkodina toy ny sarimihetsika, misokatra ny aloka tsy misy halo, ary madio foana ny loko manomboka amin'ny fisamborana ka hatramin'ny fanondranana.

<table>
<tr>
<td width="50%" valign="top">

<a name="-light"></a>

### ☀️ Maivana
**Exposure, Mifanohitra, Misongadina, Aloka, Fotsy, Mainty**, with edge-aware local tone mapping (a guided filter on
log-luminance). Misintona −100 Misongadina dia mamerina ny lanitra mitsoka tsy misy loko volondavenona azonao avy amin'ny fiolahana tsy misy dikany.

<a name="-color"></a>

### 🎨 Loko
**White balance** amin'ny mari-pana sy ny loko (Kelvin ho an'ny manta, relatif ho an'ny JPEG) miaraka amin'ny preset, Auto sy a
click-to-neutralise **eyedropper**. **Vibrance** izay miaro ny loko hoditra, **Saturation**, tarika 8 **Mixer loko**
(hue / saturation / luminance) sy 3-dalana **Fandanjalanjana ny lokon’ny lahatsary** kodiarana misy fangaro sy fifandanjana. Kajy ao daholo izany
OkLCh, habaka loko perceptual maoderina.

</td>
<td width="50%" valign="top">

<a name="-effects"></a>

### ✨ Vokatra
**Texture** ho an'ny antsipiriany tsara, **Fahazavana** ho an'ny punch midtone, **Dehaze** (fantsona maizina mialoha miaraka amin'ny fanatsarana voatarika;
manosika azy ho ratsy mba hanampiana atmosfera), aorian'ny fambolena **Vignette** miaraka amin'ny laharam-pahamehana misongadina, boribory sy volom-borona, ary
sarimihetsika tsy miankina amin'ny fanapahan-kevitra **voamaina** amin'ny habeny sy ny haratsiana.

### 📈 Tsipika fanitsiana ny haavon’ny hazavana
Kurva faritra parametrika misy fizarazarana azo mihetsika **plus** teboka ho an'ny RGB, Mena, Maitso ary Manga. Ny curves dia monotone
fanorenana, ka tsy mahazo tsy nahy inversion feo.

</td>
</tr>
</table>

<p align="center">
  <img src="docs/images/curve-tetons.jpg" alt="Misokatra eo ambanin'ny tontonana Light ny Tone Curve, miaraka amin'ny curve S malefaka amin'ny curve teboka RGB ampiharina amin'ny The Tetons sy ny Reniranon'ny Snake" width="100%">
  <br>
  <sub>S malefaka amin'ny curve teboka RGB, eo ambanin'ny slider Light. <i>Ansel Adams, 1942 (sehatra ho an'ny daholobe).</i></sub>
</p>

<br>

<a name="color-grading-the-cinematic-way"></a>

## Fandanjalanjana loko amin’ny fomba sarimihetsika

Aloka misaraka, midtone ary manasongadina tsy miankina miaraka amin'ny kodiarana miloko taritina na aiza na aiza. Eto ambany, an'i Dorothea Lange
*Reny mpifindra monina* mahazo feo mafana, mitovitovy amin'ny printy (misongadina amin'ny 42°, aloka amin'ny 28°) amin'ny fisintonana roa.

<p align="center">
  <img src="docs/images/grading-migrant-mother.jpg" alt="Kodiarana fanasokajiana loko ho an'ny midtones, aloka ary misongadina eo akaikin'i Dorothea Lange's Migrant Mother, mafana be toy ny printy" width="100%">
  <br>
  <sub>Aloka, midtones ary manasongadina kodiarana ao amin'ny tontonana Loko. <i>Dorothea Lange, "Reny mpifindra monina" (1936). Public Domain, Tranombokin'ny Kongresy.</i></sub>
</p>

<br>

<a name="before--after"></a>

## Alohan'ny & aorian'ny

Press <kbd>\\</kbd> hanova ny fijery mialoha, <kbd>Y</kbd> ho an'ny mifanila, na <kbd>Shift</kbd>+<kbd>Y</kbd> ho an'ny a
fisarahana fijery. Ny sary tsirairay eto ambany dia tena pikantsary an'ny LightCraft, nalain'ny masoivoho ho azy amin'ny alàlan'ny
[fantsona fanaraha-maso](#built-for-agents).

<table>
<tr>
<td width="50%"><img src="docs/images/ba-tetons.jpg" alt="Mifanila mialoha sy aorian'ny The Tetons sy ny Reniranon'ny Snake: ny aoriana dia misy rahona lalina kokoa ary aloka mivelatra kokoa manamorona ny renirano"><br><sub><b>Ny Tetons sy ny Reniranon'ny Menarana.</b> Misongadina −45, Aloka +38, Clarity +28, Dehaze +18. <i>Ansel Adams, 1942 (sehatra ho an'ny daholobe).</i></sub></td>
<td width="50%"><img src="docs/images/ba-migrant-mother.jpg" alt="Mifanila mialoha sy aorian'ny reny mpifindra monina: mafana kokoa ny any aoriana, misy aloka mitsangana"><br><sub><b>Reny mpifindra monina.</b> Aloka +42, Texture +18, kilasy misy tonony, vignette. <i>Dorothea Lange, 1936 (sehatra ho an'ny daholobe).</i></sub></td>
</tr>
<tr>
<td width="50%"><img src="docs/images/ba-earthrise.jpg" alt="Mifanila mialoha sy aorian'ny Fiposahan'ny Tany: ny Tany eo ambonin'ny faravodilanitra, ny aorian'izay dia mafana kokoa sy manankarena kokoa."><br><sub><b>Fitsanganan-tany.</b> Dehaze +22, Misongadina −30, fifandanjana fotsy mafana kokoa, Vibrance +22. <i>NASA / Bill Anders, Apollo 8, 1968 (domaine public).</i></sub></td>
<td width="50%"><img src="docs/images/ba-blue-marble.jpg" alt="Mifanila mialoha sy aorian'ny The Blue Marble: ny aoriana dia misy mainty lalina kokoa sy antsipirihany rahona mafy kokoa"><br><sub><b>Ny Blue Marble.</b> Misongadina −38, Mainty −20, Dehaze +15, Vibrance +30. <i>NASA, Apollo 17, 1972 (faritra ho an'ny daholobe).</i></sub></td>
</tr>
</table>

<br>

<a name="masking-that-goes-where-you-point"></a>

## Saron-tsary mifanaraka amin’ny faritra tondroinao

Loko amin'ny a **Borosy** (habe, volom-borona, mikoriana, hakitroky, mamafa), mitete **Manaraka tsipika mahitsy** Ary **Radial gradients** miaraka amin'ny draggable
tsimatra, na fidio amin'ny **Famirapiratana**, **Loko isan-karazany**, **Sky**, **lohahevitra** Ary **Lafika**. Manambatra ny singa
miaraka amin’ny **Manampia / manala / mifanelanelana**, avadiho ny iray amin'izy ireo, ary antsoy amin'ny 17 fanitsiana eo an-toerana isaky ny saron-tava (Temp, Tint,
Exposure, Contrast, Misongadina, Aloka, Fotsy, Mainty, Texture, Clarity, Dehaze, Hue, Saturation, Sharpness, Noise,
Moiré, Defringe), miampy vola iray manontolo.

Desktop **Object** Ary **Farito** Ny saron-tava dia mampiasa SAM 3 ho an'ny fifantenana mifototra amin'ny tsindry sy amin'ny lahatsoratra, miaraka
modely napetraka; jereo [fametrahana modely sy fepetra](docs/ai-masks.md). Mbola ampiasaina ihany ny safidy lohahevitra, Sky sy Background
heuristika klasika. Mamoaka sy manondrana ny saron-tava misy modely efa misy nefa tsy napetraka ny modely.

<p align="center">
  <img src="docs/images/masking.jpg" alt="Panel saron-tava miaraka amin'ny saron-tava Sky linear sy saron-tava masoandro radial; ny gradient radial dia atao toy ny rakotra mena manodidina ny masoandro eo amin'ny sehatry ny farihy" width="100%">
  <br>
  <sub>Saron-tava "Sun glow" radial (Temp +40, Exposure +0.50) mipetaka eo ambonin'ny saron-tava "Sky". <i>Sary avy amin'ny tranomboky demo noforonin'ny LightCraft.</i></sub>
</p>

<br>

<a name="presets-profiles--the-color-mixer"></a>

## Fikirakirana efa vonona, mombamomba ary fampifangaroana loko

Iraika amby efapolo vita tanana no sambo ao anaty boaty (*Golden Hour, Teal & Orange, Faded Matte, Selenium Tone, Crisp
Mitsivalana* sy ny maro hafa), samy manana ny **Vola** Slider avy amin'ny 0 mankany 200%. Tehirizo ny anao manokana avy amin'ny vondrona misy anao, marika
ankafizinao, ary mandika, mametaka na mampifanaraka ny fanovana amin'ny safidy iray manontolo miaraka amin'ireo vondrona nofidinao.

<p align="center">
  <img src="docs/images/presets-mixer.jpg" alt="tsanganana preset navondrona ho B&W, Loko, Sarimihetsika, Landscape, Portrait ary Style, eo anilan'ny tontonana Loko miaraka amin'ny Mixer Color tarika 8 misokatra amin'ny volomparasy" width="100%">
  <br>
  <sub>Ny tsanganana Presets eo akaikin'ny 8-band Color Mixer. <i>Sary avy amin'ny tranomboky demo.</i></sub>
</p>

<table>
<tr>
<td width="50%" valign="top">

<a name="-crop-straighten--geometry"></a>

### ✂️ Fanapahana sisiny, fanitsiana fitongilanana ary fanitsiana endrika
Free or locked aspect ratios (1:1, 4:5, 5:7, 2:3, 4:3, 16:9, 16:10, original), drag-to-rotate straightening that always
mitazona ny vokatra lehibe indrindra ao anatin'ny sary, ny ampahatelon'ny / grid / ny taham-bolamena, ny fihodinana ary ny fihodinana 90°, miampy
manual Vertical, Horizontal, Rotate, Aspect, Scale ary Offset transforms.

</td>
<td width="50%" valign="top">

<a name="-black--white"></a>

### ⚫️ Mainty & Fotsy
Click iray (<kbd>V</kbd>) ho monochrome, miaraka amin'ny tarika 8 **B&W Mix** izay mamela anao hanamaizina ny lanitra na hampamirapiratra ny raviny.
Avy eo, tohizo amin'ny Color Grading ho an'ny selenium, sepia na pirinty misaraka.

</td>
</tr>
<tr>
<td width="50%"><img src="docs/images/crop-tetons.jpg" alt="Fitaovam-pambolena ao amin'ny The Tetons and the Snake River: 16 avy amin'ny 9 dia nihodina kely, miaraka amin'ny fametahana fitsipika-ampahatelony ary ny tsipika Geometry eo ankavanana."><br><sub>A 16:9 voahitsy + 2.5° miaraka amin'ny ampahatelony manarona. <i>Ansel Adams, 1942 (sehatra ho an'ny daholobe).</i></sub></td>
<td width="50%"><img src="docs/images/bw-split.jpg" alt="Zarao aloha sy aorian'ny fijerena ny dongom-pasika: loko eo ankavia, mainty sy fotsy misy voa sy vignette eo ankavanana"><br><sub>Fijery misaraka: loko tany am-boalohany eo ankavia, B&W miaraka amin'ny Clarity, Vignette ary Grain eo ankavanana. <i>Tranomboky Demo.</i></sub></td>
</tr>
</table>

<br>

<a name="organize-everything"></a>

## Mandamina ny zava-drehetra

Fitehirizam-boky tsy mety aminao: **Sary rehetra**, **Nampiana vao haingana**, **Picks**, **Amin'ny Daty**, **Albums** nested in
**lahatahiry**, ary **Voafafa vao haingana**. Omban'ny <kbd>0</kbd>–<kbd>5</kbd>, saina miaraka amin'ny <kbd>P</kbd> / <kbd>X</kbd> /
<kbd>U</kbd>, etikety miloko miaraka amin'ny <kbd>6</kbd>–<kbd>9</kbd>. Karoka mahafantatra saha:
`rating:>3 flag:pick iso:>800 camera:x2 date:2026-04 keyword:mountains person:"Jane Doe"`; mifanitsy koa ny teny tsotra
ireo olona voatonona eo amin'ny tarehiny, ireo teny mitovy hevitra amin'ny teny fanalahidy voatondro na ny ray aman-dreniny, ary ireo teny nalaina dia mitazona teny maromaro
miaraka. Ohatra, `Zebra` mahita **Zebra Crossing** na dia tapaka aza ny fanondranana synonym, ary `kw:"Zebra
fiampitana"` matches the whole synonym. Use `-keyword:Occasion` hahitana sary tsy hita izy roa **fotoana** Ary
ny teny fototra rehetra ao aminy, ao anatin'izany ny sary tsy misy teny fanalahidy mihitsy. Ampifandraiso amin'ny sehatra hafa, toy ny amin'ny
`keyword:Film -kw:"Family events"`, ary misafidy **File → Album Smart vaovao avy amin'ny Sivana…** mba hitazomana lisitra izany
mihena rehefa manisy marika ny sary ianao. Isaky ny mijery ny datin'ny fakana sary,
daty fanafarana, daty hanovana, anarana, naoty, habe na kisendrasendra (shuffle stable; View → Sort → Reshuffle ho an'ny vaovao). Ny nohamarinina **Sary Grid** Ary **Square Grid** virtoaly ny fomba fijery,
noho izany dia milamina tsara izy ireo na manana sary efapolo na efatra alina ianao.

Ny **Olona** jereo ny vondrona nomena anarana, anisan'izany ny anarana vakiana avy amin'ny XMP; Ny boaty tarehy dia azo ovaina amin'ny loupe.
Eo amin'ny desktop, ny fisavana mandeha ho azy sy ny fanekena dia mampiasa modely azo atao apetraka amin'ny **Settings → Faces**; tsy misy lanja
mitambatra. Jereo [modely tarehy sy setup](docs/faces.md).

<table>
<tr>
<td width="50%"><img src="docs/images/grid-demo.jpg" alt="Saripika sary nohamarinina an'ny 24 sary demo misy naoty sy saina, ary sisiny misy rakikira misy akany eo ambanin'ny lahatahiry Travel 2026"><br><sub>Sary Grid misy rakikira mipetaka ao anaty lahatahiry, naoty ary saina. <i>Tranomboky Demo.</i></sub></td>
<td width="50%"><img src="docs/images/grid-pd.jpg" alt="Square Grid mampiseho ireo sarin-tseranana efatra ho an'ny daholobe misy naoty kintana sy sainam-pirenena"><br><sub>Square Grid amin'ireo sary efatra fampirantiana ho an'ny daholobe.</sub></td>
</tr>
<tr>
<td colspan="2"><img src="docs/images/info-earthrise.jpg" alt="Ny tontonana fampahafantarana momba ny Earthrise mampiseho ny anaran-drakitra, 2400 avy amin'ny 2400 JPEG refy, naoty, saha lohateny ary metadata fakantsary"><br><sub>Ny tontonana Info: rakitra, refy, naoty, lohateny, caption, copyright ary metadata fakantsary. <i>NASA / Bill Anders, "Earthrise", Apollo 8, 1968 (domaine public).</i></sub></td>
</tr>
</table>

<br>

<a name="built-for-agents"></a>

## Namboarina hampiasain’ny mpiasa IA

Ny singa rehetra amin'ny sakafo, ny slider, ny kapoka borosy, ny tahony ary ny fanendry fanalahidy amin'ny LightCraft dia **baiko** miaraka amin'ny id stable ary
Ireo singa mifandraika amin'ny JSON Ny UI, ny klavier, ny CLI, ny JSON-tsipika fanaraha-maso fantsona ary ny **MCP mpizara** fandefasana rehetra
amin'ny alàlan'ny teboka fidirana iray ihany. Ny mpiasa iray dia afaka manapaka tifitra iray, mamolavola azy, manarona lanitra ary manondrana azy, ary *Jereo* ny vokany.

```sh
lightcraft --control 7980 ~/Pictures/trip
```
```jsonc
{"method": "engine.execute", "params": {"command": "photo.flag",  "params": {"flag": "pick"}}}
{"method": "engine.execute", "params": {"command": "develop.set", "params": {"values": {"light.highlights": -45, "light.shadows": 38}}}}
{"method": "engine.execute", "params": {"command": "mask.add",    "params": {"kind": "radial", "center": [0.62, 0.4], "rx": 0.2, "ry": 0.14}}}
{"method": "ui.clickWidget",   "params": {"id": "slider:effects.clarity"}}       // drive any widget by name
{"method": "ui.pointer",       "params": {"events": [{"kind":"down","x":0.2,"y":0.3}, {"kind":"up","x":0.4,"y":0.3}]}}
{"method": "ui.screenshot",    "params": {"path": "after.png"}}
```

- **Rejistra baiko.** `engine.commands` mitanisa ny baiko misy; `develop.controls` mitanisa ny slider tsirairay
  range, default ary sanda ankehitriny.
- **MCP mpizara.** `lightcraft-cli mcp` mampiseho ny rejisitra baiko amin'i Claude (na mpanjifa MCP), miaraka
  mpanampy amin'ny fanafarana, manontany, mampivelatra, mamadika (naverina ho sary) ary fanondranana. Tsy manana mpanampy ho azy ny saron-tava:
  mamorona sy manova azy ireo amin'ny alalan'ny `command_run` (e.g. `mask.add`). Izy io dia mandeha tsy misy loha, na miraikitra
  mankany amin'ny fampiharana mihazakazaka misy pikantsary, kitiho ary fihetsika. Jereo [docs/mcp.md](docs/mcp.md).

  ```sh
  cargo build --release -p lightcraft-cli
  claude mcp add lightcraft -- "$PWD/target/release/lightcraft-cli" mcp ~/Pictures/shoot          # headless
  claude mcp add lightcraft-app -- "$PWD/target/release/lightcraft-cli" mcp --connect 127.0.0.1:7980  # live app
  ```
- **CLI azo soratana:** `lightcraft-cli run --import in.dng develop.set control=light.exposure value=0.7 app.export
  path=out.jpg longEdge=2048` dia mitondra baiko rehetra (tsy misy loha, ao amin'ny tranomboky voatahiry, na manohitra ny fampiharana mandeha)
  ary manonta vokatra JSON iray isaky ny baiko; `lightcraft-cli render in.dng -o out.jpg --set light.exposure=0.7 --preset …`
  manonta vokatra JSON miaraka amin'ny lalan'ny famoahana, ny refin'ny piksel, ny lalan'ny sidecar ary ny milisegondra lasa.
- **Esory ny zava-drehetra**, ao anatin'izany ny hetsika ataon'ny mpiasa: dingana iray manafoana ny fisintonana slider (na fanavaozam-baovao voarakitra an-tsoratra).
- **Taratasy fifandraisana (fampiharana teratany / CLI):** mifidy sary, avy eo **File → Takelaka data PDF…**. Misafidiana A4 na Letter, landscape,
  andalana / tsanganana sy ny anaran-drakitra; tehirizo PDF misy pejy ary pirinty avy amin'ny mpijery PDF anao. Ny fanondranana dia mampiasa ny
  fanovana amin'izao fotoana izao, ampifandraiso amin'ny sary tsirairay tsy misy fitetezana bebe kokoa, ary adika amin'ny 150 dpi amin'ny sRGB. Ny fanondranana ambadika
  manohana fanafoanana sy miaro ny tany am-boalohany sy XMP sidecars. Ireo singa mifandraika amin'ny CLI

  ```sh
  lightcraft-cli run --import ~/Pictures/shoot library.selectAll export.contactSheet path=Contact.pdf paper=a4 columns=3 rows=4 captions=true
  ```

  `export.contactSheet` manaiky mazava ihany koa `ids`, `landscape=true`, ary `paper=letter`. Izy io dia manolo ny efa misy
  ny vokatra dia aorian'ny fahombiazan'ny PDF manontolo. fetra: 1, 000 sary, 100 pejy, 256 MiB; ny lohateny dia rasterized
  miaraka amin'ny fandrakofana endri-tsoratra mitovy amin'ny mari-pamantarana (CJK dia mitaky craft-fonts), miaraka amin'ny anarana lava nohafohezina eo afovoany.
  Ity dia rindranasan'ny takelaka fifandraisana,
  tsy mpanonta printy na mpanonta fandrafetana fonosana sary.
- **Famolavolana fanontana (fampiharana teratany / CLI):** **File → Print…** manokatra ny tonian-dahatsoratry ny maody fanontana: Sary tokana,
  Contact Sheet, Picture Package (Auto Layout dia mametraka sela eo amin'ny pejy) ary Custom Package (tarika sy hanova ny haben'ny sela,
  filaharana manangom-bokatra, mipetaka amin'ny sela na tsipika), Zoom mba hameno / ahodina mba hifanaraka, Sisin-tsary sy tsipika anatiny, taratasy
  habe manomboka amin'ny 4 × 6 ka hatramin'ny 13 × 19 ary A3 ka hatramin'ny A5 na fomba amam-panao, sisiny, mpanapaka in/cm/mm/pt, fiaviana pejy, 72–720 ppi,
  ary ny maodely voatahiry. **Manonta amin'ny PDF…** mandika ao ambadika. Ny zavatra rehetra dia a `print.*` baiko
  (`print.get`, `print.set`, `print.cell.add`, `print.layout.autoLayout`, `print.exportPdf`,
  `print.template.save`...), ka ny CLI sy MCP dia mitondra azy koa:

  ```sh
  lightcraft-cli run --import ~/Pictures/shoot print.set 'layout={"style":"picturePackage","page":{"paper":"8x10"}}' \
      print.cell.add width=5 height=7 print.cell.add width=2.5 height=3.5 print.layout.autoLayout print.exportPdf path=Package.pdf
  ```

  Ny tontolon'ny Print Job dia manohana ny mombamomba ny mpanonta / taratasy ICC, ny fikasana, ny fanonerana teboka mainty,
  fanitsiana fanontana, maranitra ary 8/16-bit PDF vokatra. Fanontam-pirinty mivantana amin'ny alàlan'ny fifanakalozan-kevitra sy pejy fanontana OS
  tsy mbola misy ny overlay (plate identité, watermark, laharan'ny pejy).
- **Slideshows:** **View → Slideshow** milalao ny sary ao amin'ny efijery feno, miaraka amin'ny fade, miverimberina ary kisendrasendra.
  **Settings → Slideshow** manefy lamina, maodely, fiaviana, overlay ary efijery lohateny. Fanondranana teratany
  manohana PDF, filaharana JPEG ary horonan-tsary AV1 amin'ny MP4 na WebM; mozika sy tonian-dahatsoratry ny Module Slideshow natokana
  tsy hita. Jereo [docs/slideshow.md](docs/slideshow.md).
- **Ny widget tsirairay dia azo apetraka** (`ui.widgets`) ary azo kitihina amin'ny anarana, noho izany dia miasa ny UI tena izy, fa tsy a
  varavarana sisiny.
- Ny pikantsary amin'ity README ity dia novokarin'ny [`docs/showcase/`](docs/showcase/) scripts.
  Reference protocole: [docs/control-protocol.md](docs/control-protocol.md).

<br>

<a name="fast-native-private"></a>

## Haingana, mandeha amin’ny solosainao ary mitahiry ny fiainana manokana

- **Rust madiodio, tsy misy C.** RAW decoders (DNG, Canon CR2/CR3, Sony ARW, Nikon NEF, Fujifilm RAF incl. X-Trans,
  Panasonic RW2 / Leica RWL, Pentax PEF, Olympus ORF), ny siansa miloko manokana, ny fantsonay manokana. JPEG, PNG, TIFF, WebP,
  PSD composite, JPEG XL, GIF (frame voalohany) ary BMP misokatra anio; Sary HEIC/HEIF koa miaraka `--features heif` (HEVC dia safidy amin'ny fotoana fananganana,
  toy ny amin'ny PhotoCraft).
- **Scene-referred & wide-gamut.** Linear Rec.2020 mitsingevana anatiny, fifandanjana fotsy mifanaraka amin'ny Bradford, sarintany gamut
  ho solon'ny clipping, soroka sarimihetsika ho an'ny fandalovana manta sy pixel tena marina ho an'ny JPEG tsy nokasihinao.
- **Fanovana tsy miankina amin'ny fanapahan-kevitra.** Ny haben'ny radii sy ny borosy dia mifandraika amin'ny sary, ka ny 400 px px, ny anao
  Ny fampisehoana 5K sy ny fanondranana MP 60 dia mitovy.
- **GPU-haingana, CPU-marina.** Ny fantsona fampandrosoana manontolo dia mandeha amin'ny kernel compute wgpu (Metal / Vulkan / DX12),
  nanamarina tamin'ny fantsona CPU ho ao anatin'ny 1/255. Amin'ny 24 MP manta (Apple M4 Pro): averina indray ny fanavaozana slider
  ~4 ms, lope MP mangatsiaka 2.5 ao amin'ny ~30 ms, ary fanondranana feno amin'ny ~ 0.3 s misy ny kaody JPEG mifanitsy.
  Raha tsy misy GPU dia mandeha amin'ny kojakojan'ny CPU rehetra ny fantsona mitovy, ary mamerina ny dingana misy fiantraikany amin'ny slider ihany. Fanondranana batch
  mandika sary maromaro mifanandrify, ka mifanipaka amin'ny fandikan'ny hafa ny famaha ny kaody sy ny kaody.
- **Famonoana avy hatrany.** Ny fanokafana manta dia mampiseho ny fijeriny fakan-tsary tafiditra ao anatin'ny ~0.1 s raha
  manaraka ny render feno (~ 0.2–0.5 s ho an'ny 24 MP). Ny sary manaraka sy teo aloha dia voaomana ao ambadika, ka manitsaka
  amin'ny alalan'ny tifitra maka ~50 ms isaky ny sary.
- **Fandikana ambadika.** Ny dobo mpiasa iray dia mamoaka ny loupe, aloha/aorian'ny ary ny thumbnail rehetra hita ao amin'ny UI
  kofehy: drafitra mandritra ny fisintonana, kalitao feno amin'ny famoahana.
- **Eo an-toerana-voalohany.** Tsy misy kaonty, tsy misy rahona, tsy misy telemetry, tsy misy famandrihana. Ny katalaoginao dia diarin'ny append-only
  Hetsika azo vakiana azon'ny olona azonao avahana, averina na averina.

<br>

<a name="feature-status"></a>

## Toetra mampiavaka

LightCraft dia tanora ary mihetsika haingana: **alfa**. **Izay ijoroantsika am-pahatsorana** (andininy ao amin'ny [Drafitra fampandrosoana](ROADMAP.md) Ary
[docs/target-app-parity.md](docs/target-app-parity.md)):

- **Raha ny isan'ny endri-javatra dia ao amin'ny ~82% izahay** (ny endri-javatra fototra 98%), arahana andalana isaky ny andalana
  [docs/parity-checklist.md](docs/parity-checklist.md).
- **Amin'ny maha-fitaovana andavan'andro antsika dia akaiky kokoa ny 61% ho an'ny vokatra manontolo, ~ 51% ho an'ny mpaka sary miasa mahazatra ary ~ 65% ho an'ny
  fampiasana andavanandro.** Tena tsara ho an'ny JPEG/DNG sy ny ankamaroan'ny Sony / Panasonic /
  Fujifilm / Nikon / taloha-Canon manta amin'ny milina iray; jereo [docs/raw-parity.md](docs/raw-parity.md) ho an'ny fakantsarinao.
- **Ny banga lehibe indrindra:**
  - **fakan-tsary loko calibration:** Sony, Nikon, Panasonic, Fujifilm and Canon CR3 and CRW raws have guarded estimates from their camera JPEGs, with built-in Canon EOS D60, ILCA-99M2, ILCE-7CR, ILCE-7M4, ILCE-7RM5, X-H2S, X-T4, Nikon Z 6II, Z 8, D5300, D750, D780 and D90 profiles; measured calibration covers one model so far (chart-measured matrices for the Canon EOS D60), and other raws or rejected fits retain a neutral matrix;
  - **variana CR3 tsy tohana sy NEFs Nikon High Efficiency:** Ireo dia mampiasa ny JPEG mipetaka rehefa misy. Olympus compressed ORF dia tsy tohanana amin'ny decoding sensor ary mampiasa ny JPEG previews rehefa misy ([docs/orf-compression.md](docs/orf-compression.md)); Fujifilm Lossy/lossy compressed RAF izao dia mamadika ny angona sensor; [fanamarinana sy toromarika famerenam-boky efa misy](docs/raf-compression.md);
  - **Ny kalitao AI sy ny fanamboarana modely:** Ny lohahevitra sy ny fifantenana Sky dia heuristika mahazatra; Zavatra / Famaritana ny fampiasana an
    Modely SAM 3. AI Denoise dia manohana an'i Bayer RAW miaraka amin'ny lanja RawNIND, alaina rehefa avy nanaiky
    ny fepetrany, na ny lanja napetraka misaraka, raha X-Trans sy
    denoise linear-RGB sy Super Resolution tsy hita; jereo [AI saron-tava](docs/ai-masks.md) Ary [AI Denoise](docs/denoise.md);
  - **tranomboky amin'ny tambajotra:** a preview reads the raw's header — or, for a CR3 or a TIFF raw whose preview tag sits past it, exactly the ranges the sparse planner names — and its embedded JPEG only (56.5 MB → 5.9 MB, 10 s → 1 s on the test share), but the *mandroso* mbola mila ny angon-drakitra sensor amin'ny tariby ny sary; jereo [docs/raw-preview-reads.md](docs/raw-preview-reads.md);
  - **fampisehoana HDR eo amin'ny efijery, fanafarana/fanitsiana horonan-tsary, ary ny fijerena ny maody Boky / Sari-tany.** Print layouts ary
    asa famokarana PDF voarindra loko; tsy hita intsony ny fivoahan'ny mpanonta mivantana sy ny takelaka misy pejy. Famerenana Slideshow
    ary asa fanondranana, miaraka amin'ny tonian-dahatsoratra modely manokana sy mozika mbola tsy hita.
- **Inona no manaraka:** Jereo [ny banga laharana](docs/gaps.md) Ary [ny tondrozotra](docs/roadmap.md).

| Faritra | Status |
|---|---|
| Tranomboky: rakitsary, lahatahiry, rakikira marani-tsaina, stacks (anisan'izany ny auto-stack), kopia virtoaly, naoty, saina, etikety, bara sivana, karohy, karazana, grids, filmstrip | ✅ |
| Culling: Ampitahao (zoom-pandrindrana) sy ny fijerin'ny Fanadihadiana, fandrosoana mandeha ho azy, fijerena eo noho eo | ✅ |
| Maivana, Loko, Effet (fomba vignette), Curve Tone (+ manadio saturation, fanitsiana kendrena), Mixer loko (+ kendrena), Loko teboka, Famaritana ny loko, calibration, B&W | ✅ |
| Masking: borosy, linear, radial, luminance / loko isan-karazany, manampy / manala / mifanelanelana; Mifantoha ary mamaritra ny safidy | ✅ · Zavatra/famaritana dia mila SAM 3; Subject/Sky mijanona ho heuristic ([antsipiriany](docs/ai-masks.md)) |
| Manapaka, manitsy fitaovana + manitsy mandeha ho azy, mivadika, mihodina, aspect ratios, overlay | ✅ |
| Profiles (Loko, tsy miandany, Vivid, Landscape, Portrait, Monochrome: ny endriny manokana), preset, dikan-teny, tantara, kopia / apetaho / fampifanarahana | ✅ |
| Loko fakan-tsary: DNG matrices, fakan-tsary voaaro-JPEG endrika mifanaraka sy naorina-in profil ho an'ny fakan-tsary voafantina | 🚧 Ny fandrefesana calibration sy ny fandrakofana isaky ny maodely dia mbola tsy feno ([parity manta](docs/raw-parity.md)) |
| Native macOS menu bar (vokatra avy amin'ny rejisitra baiko), fantsona fanaraha-maso + ny widget rehetra azo apetraka, sary UI tsy misy loha | ✅ |
| RAW: DNG, CR2, CR3 (tsy misy fatiantoka CRX Bayer ary dikan-teny 0x100/0x200 C-RAW), ARW, NEF (tsy voatsindry + tsy misy fatiantoka/fatiantoka voatsindry, anisan'izany ny fatiantoka taorian'ny fisarahana), Fujifilm + tsy voatsindry + Bayer tsy voatsindry + RW2 / Leica RWL / Panasonic RAW (ny endrika manta rehetra, DMC-LX1 ka hatramin'ny DC-S1RM2), Pentax PEF, Olympus ORF (tsy voatsindry, 12.8 bpp), Samsung SRW (tsy voatsindry); previews natao ho an'ny format rehetra incl. CR3 | 🚧 · variana CR3 hafa, decode ORF / SRW ary Nikon HE NEF ⬜ ([parity manta](docs/raw-parity.md)) |
| Detail: maranitra, famirapiratana + fihenan'ny feo | ✅ · AI Denoise 🚧 (Bayer, RawNIND dia milanja ho fampidinana rehefa avy nanaiky ny fepetrany; [setup](docs/denoise.md)), Super Resolution ⬜ |
| Esory / Sitrana / Clone toerana (loharano mandeha ho azy), Famenoana tsy miteraka, tsimatra azo ovaina, Alaivo sary an-tsaina, maso mena ary maso biby | ✅ · Famenoana mampiasa PatchMatch; tsy misy famenoana generative |
| Fanondranana: JPEG / PNG / TIFF / flat PSD / WebP / AVIF / JPEG XL / manta na nadika DNG / tany am-boalohany, habe, fetran'ny haben'ny rakitra, fanamafisam-peo, fametahana anarana, batch, politika metadata, mari-pamantarana lahatsoratra na sary | ✅ |
| HDR: Fanovana HDR miaraka amin'ny fetran'ny efitranon-doha, famoahana SDR, sary an-tsaina ny HDR; mahazo sarintany JPEG, PQ/HLG AVIF, PQ PNG/JPEG XL ary fanondranana TIFF mitsingevana | ✅ · Fampisehoana HDR ⬜ |
| Ny faharetan'ny tranomboky (Login'ny op tsy misy fiatoana + sary, fametahana lafika, notaterina tsy nahomby), cache thumbnail disk | ✅ |
| Fanafarana: Ampio amin'ny toerana / Copy / Move, hanova anarana sy ny lasitra fampirimana, fitaovana, fisavana duplicate, lahatahiry nijery; Fikarohana lahatahiry eo an-toerana | ✅ |
| MCP mpizara (fampiharana tsy misy loha na mivantana, tranomboky maharitra), CLI, fantsona fanaraha-maso | ✅ |
| XMP sidecars (mamaky / manoratra, auto-manoratra), mamaky `crs:` amboary fikandrana, fisie preset (`.lcpreset`, XMP preset) | ✅ |
| Optika (fanolanana, vignetting, auto + manual CA, defringe, fanitsiana lens mipetaka amin'ny rakitra DNG, Panasonic / Leica RW2 / RWL angona fanodikodinana ary Nikon Z 6II / Z 8 / Z f angona fanodinkodinana), Geometry (miova, Constrain Crop), Mitsangàna (Auto/Level/V) | ✅ · mombamomba ny fakan-tsary (ny anay) ⬜ |
| Fampifangaroana sary: HDR (mirindra mandeha ho azy, deghost), Panorama (spherical/cylindrical/perspective, boundary warp, autocrop), HDR Panorama → DNG | ✅ |
| Pipeline GPU (compute wgpu, CPU-marina ao anatin'ny 1/255), famerenan'ny CPU amin'ny fetran'ny fitaovana / lesoka | ✅ · WebGPU ao amin'ny navigateur 🚧 |
| Hitan'ny olona, XMP anarana tarehy sy boaty tarehy azo ovaina; fanaraha-maso sy famantarana ny tarehy mandeha ho azy | ✅ · Mitaky modely azo atao ny fitadiavana/fahafantarana ([setup](docs/faces.md)) |
| GPX tracklog auto-tagging sy geocoding mivadika ivelan'ny aterineto | ✅ Ny anaran'ny toerana dia mitaky ny angon-drakitra GeoNames; Fijerena sari-tany ⬜ |
| Famolavolana pirinty, fonosan-tsary, maodely ary fanondranana PDF tantanana loko | ✅ fandrindrana/PDF · 🚧 famoahana mpanonta mivantana sy fametahana pejy |
| Famerenana amin'ny Slideshow, fandrindrana, overlay, modely ary fanondranana PDF/JPEG/AV1 | ✅ playback · 🚧 tonian-dahatsoratra sy mozika manokana ([antsipiriany](docs/slideshow.md)) |
| Fanafarana/fanovana sy Module Boky | ⬜ |
| Fanamboarana tranonkala (UI mitovy amin'ny navigateur amin'ny alàlan'ny WASM): tranomboky maharitra ao amin'ny OPFS/IndexedDB, famandrihana Web Worker, fampidinana fanondranana | ✅ · WebGPU, fitiliana Safari/Firefox 🚧 |

<sub>✅ miasa anio · 🚧 mandeha · ⬜ tsy nanomboka</sub>

<br>

<a name="quick-start"></a>

## Fanombohana haingana

Mitaky Rust 1.95 na vaovao kokoa ny fananganana toeram-piasana, ao anatin'izany ny desktop, tranonkala ary ny fampiharana CLI.

```sh
git clone https://github.com/storytold/lightcraft && cd lightcraft
cargo run --release -p lightcraft                       # opens your library (~/Pictures/LightCraft Library; a new one starts with demo photos)
cargo run --release -p lightcraft -- ~/Pictures/trip    # import your photos (folders are scanned, duplicates skipped)
cargo run --release -p lightcraft -- --memory           # a throwaway in-memory demo session (writes nothing)
cargo run --release -p lightcraft -- --control 7980     # with the automation channel
cargo run --release -p lightcraft -- --no-update-check  # skip the look for a newer release at start, whatever Settings ▸ General says, for this run
cargo xtask web --serve                                 # the same app in the browser: http://127.0.0.1:8080/
cargo run --release -p lightcraft-cli -- render photo.jpg -o out.jpg --set light.exposure=0.5
cargo xtask ci                                          # fmt, clippy, HEIF, tests, parity, layers, assets, WASM
cargo xtask ci --quick                                  # only what your branch's changes can break (minutes)
cargo xtask test -p lightcraft-raw --keep-going         # tests only, with ci's caps; runs every binary, names each that failed
```

`cargo xtask ci --quick` ampitahaina amin'ny fototra mitambatra ny `origin/main` (`--base REF` ho an'ny hafa)
ary mihazakazaka fmt, clippy, ny fitsapana ny fonosana niova, sosona ary fananana, miampy HEIF, parity ary
ny wasm manamarina rehefa mikasika azy ireo ny fiovana; fiovana ho `Cargo.toml`, `Cargo.lock` na ny lint
config dia manandrana ny zava-drehetra. GitHub dia mihazakazaka feno `cargo xtask ci` amin'ny fangatahana fisarihana rehetra
(`.github/workflows/ci.yml`). Iray monja `ci` mandeha amin'ny fotoana iray isaky ny milina: iray faharoa, avy amin'ny iray hafa
worktree, miandry ny voalohany ary manonona azy, satria ny maromaro indray mandeha dia maharitra kokoa noho ny in
mihodikodina. `LIGHTCRAFT_CI_SLOTS=2` mamela roa; `LIGHTCRAFT_CI_LOCK=off` mitsambikina ny hidin-trano.

Ny CI dia mivadika amin'ny fampahalalam-baovao debug an-databatra ary asa fananganana iray isaky ny 1.5 GB an'ny RAM
azo alaina rehefa manomboka izany (farafahakeliny iray isaky ny CPU; 4 raha tsy azo vakiana ny fitadidiana), noho izany
8 GB milina misy 6 GB manangana maimaim-poana miaraka amin'ny 4, ary milina be atao tsy misy maimaim-poana
manorina amin'ny vitsy kokoa. Manaraka ny kofehy fitsapana, voasarona amin'ny 4. Ao amin'ny Linux fitadidian'ny container na cgroup
fetra (mpitondra CI, sehatra systemd miaraka amin'ny `MemoryMax`) isaina: ny RAM misy dia raha be indrindra ny
efitra tavela eo ambaniny.
Ireo rohy debuginfo feno, iray isaky ny CPU, raha tsy izany dia mandany RAM alohan'ny hanaovana fitsapana. Ny fandrakofana GPU dia
tsy miova. mazava `CARGO_PROFILE_DEV_DEBUG`, `CARGO_BUILD_JOBS`, `RUST_TEST_THREADS` Ary
`NEXTEST_TEST_THREADS` ny fanovana dia manafoana ireo default ireo. Mitohy ny fitsapana
`cargo test`; `LIGHTCRAFT_NEXTEST=1` mitondra azy ireo eo ambany [entana-manaraka](https://nexte.st) kosa (iray
dingana isaky ny fitsapana, miadana kokoa eto satria samy mamerina ny seho demo). Ny baiko fampivoarana mahazatra dia mitazona ny firafiny manokana.

Hanao fitsapana tsy misy ny sisa `ci`, fampiasana `cargo xtask test` fa tsy `cargo test --workspace`,
izay manao fitsapana iray isaky ny CPU amin'ny binary fitsapana rehetra (amin'ny milina 16-core dia lany ny fitsapana UI irery.
fahatsiarovana) ary tsy maka slot CI. Manana izany `ci`ny satrony ary miandry ny slot, manorina ny tanjona fitsapana rehetra
indray mandeha (ny fananganana mitovy amin'ny `ci`'s, ka tsy manangana ny iray hafa) ary mitantana ny binary fitsapana tsirairay, na ireo
ny `-p PKG` fonosana, miaraka amin'izay manaraka `--` (`fitsapana xtask entana -p lightcraft-ui-egui --
i18n::`). It stops at the first failing binary; `--keep-going` dia mitantana azy rehetra ary manonona ny anarana tsirairay
tsy nahomby, toy ny `ci`Manao ny dingana fitsapana. `--doc` manampy ny doctests; `LIGHTCRAFT_NEXTEST=1` mihatra eto koa, aiza
`--test-threads N` Ary `--nocapture` lasa safidy ho an'ny manaraka ary sivana ihany, `--exact`,
`--skip`, `--ignored` Ary `--include-ignored` mety manaraka `--`.

**Miorina amin'ny milina misy fitadidiana ny famoahana:** [#1196](https://github.com/storytold/lightcraft/issues/1196)
mitatitra ny Arch/AUR release-link OOM dia mamono amin'ny milina 16 GB rehefa manangana miaraka ny desktop sy CLI.
miaraka amin'ny fampahalalana feno debug, LTO manify ary singa codegen iray. Ny default CI etsy ambony dia tsy mihatra amin'ny
mahazatra `cargo build --release`. Atombohy amin'ny asa iray; mety tsara ny roa raha ampy ny fitadidiana:

```sh
CARGO_BUILD_JOBS=1 cargo build --release -p lightcraft -p lightcraft-cli
# Alternatively: CARGO_BUILD_JOBS=2 cargo build --release -p lightcraft -p lightcraft-cli
```

Raha misy tontolo famonosana manome fampahalalana feno debug na firafitry ny LTO mavesatra fitadidiana dia ampiasao
baiko-local override ho an'ny fananganana loharano misy fahatsiarovana ambany kokoa:

```sh
CARGO_BUILD_JOBS=1 CARGO_PROFILE_RELEASE_DEBUG=0 CARGO_PROFILE_RELEASE_LTO=false CARGO_PROFILE_RELEASE_CODEGEN_UNITS=16 cargo build --release -p lightcraft -p lightcraft-cli
```

Ireo fanendrena akorandriaka POSIX ireo dia tsy misy fiantraikany amin'ity baiko ity ihany, fa tsy ny fanamafisana ny Cargo manerantany na ny
mombamomba ny famoahana repository. Mety hanova ny zava-bita sy ny haben'ny binary ny fanalana LTO; manakana ny debug
Ny fampahalalana dia mampihena ny antsipirihan'ny debugging. Torolàlana fananganana izany, fa tsy antoka ho an'ny milina rehetra
ampy fahatsiarovana. Ny fonosana midina ambany dia tokony hanao andiana fananganana binary lehibe ary hisorohana ny debug feno
fampahalalana miaraka amin'ny LTO sy unit codegen iray amin'ny mpanamboatra manana fahatsiarovana ambany. PKGBUILD manondrana
Ny firafitry ny mombamomba azy manokana dia afaka manodina ny fari-piainana nolovaina; amboary ny fomba fanamboarana fonosana eo an-toerana na
mifandraisa amin'ny mpitahiry azy fa tsy mihevi-tena mialoha ny tontolo iainana `makepkg` hatao laharam-pahamehana.

**Linux / Arch manangana olana: rustc SIGILL miaraka amin'i ThinLTO.**
In [#2811](https://github.com/storytold/lightcraft/issues/2811), Arch Linux x86_64 miorina amin'ny
AMD Ryzen 9 7900X3D miaraka amin'ny 64 GB RAM tsy nahomby tamin'ny rustc 1.99.0 / LLVM 23.1.1, AUR `lightcraft`
`0.7.1-1` Ary `0.13.0-1`, `RUSTFLAGS="-C opt-level=3 -C target-cpu=native"`, ary ny firafitry ny famoahana
`opt-level=3`, `lto=thin`, `codegen-units=1`. `cargo build --frozen --release` tonga ny executable
vata talohan'ny nianjeran'ny rustc misy famantarana 4 (`SIGILL` / `ILL_ILLOPN`). Ny fanariam-pako fototra dia manondro ny LLVM's
SelectionDAG / vector-combine optimization path; ny tena fototry ny compiler dia tsy navahana.
Tsy midika akory izany fa ny milina rehetra miaraka amin'io fitaovana io na rojom-pitaovana dia tsy hahomby. Hafa ny tsikaritra
Ny tsy fahombiazan'ny 16 GB OOM dia mamono in [#1196](https://github.com/storytold/lightcraft/issues/1196) ambony;
tsy misy porofo manamarina ny foto-kevitra iombonana.

Ho an'ny fananganana loharano mivantana Cargo, ny fanodinkodinana ny LTO eo an-toerana dia:

```sh
CARGO_PROFILE_RELEASE_LTO=off cargo build --frozen --release
```

Ny mpanao gazety @rwarmstr dia nanamarina ny vahaolana tamin'ny fanondranana `CARGO_PROFILE_RELEASE_LTO=off` **ao anatin'ny
AUR PGBUILD `_srcenv()` asa** ary manangana indray ny dikan-teny roa, tsy miova
`RUSTFLAGS`. Ny mpanao gazety no nanandrana ny fomba fanamboarana AUR, fa tsy ny fiantsoana mivantana Cargo etsy ambony.
Variable misy prefix amin'ny `makepkg` Ny fanondranana ny PKGBUILD irery ihany no mety hosoloina; ny fomba fahandro
tsy maintsy manaja na mametraka ny fanonganana. Vidin'ny AUR `!lto` Ny fitondran-tena miala dia arahana misaraka
[#2813](https://github.com/storytold/lightcraft/issues/2813).

[Ny antontan-taratasin'ny LTO Cargo](https://doc.rust-lang.org/cargo/reference/profiles.html#lto) manavaka
`false` avy amin'ny `off`: `false` mbola afaka manao LTO eo an-toerana manify manerana ny vondrona codegen (raha tsy hoe
`codegen-units=1` Na `opt-level=0`); `off` manakana ny LTO mazava. Ny fomba fanamboarana ambany fitadidiana etsy ambony dia
tsy miova. Ity vahaolana ity dia natao ho an'ny fananganana voa, fa tsy default vaovao; Mety hiova ny fampiatoana ny LTO
fampisehoana, habe mimari-droa ary fitondran-tena fananganana.

Fitsapana mila GPU, corpus, tarehin-tsoratra vita amin'ny asa tanana na pass modely tsy misy fanamarinana na inona na inona rehefa
tsy hita ireo (tsy misy "statut" ny libtest), noho izany `cargo xtask ci` mitanisa azy ireo: mirakitra fitsingerenan'ny fitsapana
miaraka amin’ny `lightcraft_testkit::skip!`, ary ny hazakazaka dia mifarana amin'izay natolotry ny milina (OS, CPU, RAM, GPU
adapters isaky ny backend, corpus, fonts) ary isaky ny mitsambikina amin'ny antony. Manoratra izany `target/ci/report.json` Ary
`target/ci/summary.md`, sakana hapetaka amin'ny PR (`--summary-md` manonta azy); `--hardware` miasa koa ny
Ny fitsapana GPU amin'ny backend rehetra izay manana adapter hardware. Tsy misy nakarina.

**Lahatsoratra sinoa sy japoney** mila ny repo font ifampizarana, fampidirana fananganana safidy (famoahana ofisialy dia ahitana azy foana):

```sh
git clone https://github.com/storytold/craft-fonts ../craft-fonts
CRAFT_FONTS_DIR=../craft-fonts cargo run --release -p lightcraft
```

Raha tsy misy izany LightCraft dia manangana sy mandeha mitovy, fa ny soratra sinoa sy japoney dia tsy misy glyphs. Tsy manolo-tena amin'izany mihitsy ny endritsoratra
repo — izay mandeha any dia voalaza ao amin'ny [craft-fonts README](https://github.com/storytold/craft-fonts#readme).

**Fitenin’ny rindrankajy:** **Settings → General → Language** (Anglisy, 简体中文, 繁體中文（台灣）, 日本語, Português (Brasil), Español, Deutsch, Русский, Français, Українська, Polština, Čo ქართული, Svenska, Suomi, Bahasa Indonesia, Tiếng Việt); mihatra avy hatrany ny safidy ary mitohy. Jereo [docs/localization.md](docs/localization.md).

**Log:** ny app desktop dia manoratra ny diariny amin'ny fahadisoana mahazatra sy ny `logs/lightcraft.log` ao amin'ny lahatahiry Settings azy
(Linux `$XDG_CONFIG_HOME/lightcraft/logs/`, amin'ny alàlan'ny default `~/.config/lightcraft/logs/`; macOS
`~/Library/Application Support/LightCraft/logs/`; Windows `%APPDATA%\LightCraft\logs\`), tsy ao amin'ny tranomboky mihitsy.
**Fomba entina entina:** rakitra iray antsoina hoe `portable.txt` (na `LightCraft.portable`) eo akaikin'ny executable dia mamindra ny toe-javatra
folder ho `LightCraftData` eo anilany. A
manomboka amin'ny menio desktop na ny Dock tsy manana terminal, koa ampidiro amin'ny tatitra momba ny bibikely ity rakitra ity (**Fanampiana ▸ Sokafy Log
Lahatahiry** aseho ao amin'ny mpitantana ny rakitra). Ny fanombohana tsirairay dia mihetsika ny
teo aloha log to `lightcraft.1.log` ary ny iray ho `lightcraft.2.log`, noho izany dia tafavoaka velona ny diarin'ny hazakazaka nianjera
fanombohana manaraka; mijanona tsy mitombo ny rakitra amin'ny 16 MiB, `--version` Ary `--help` aza manoratra, ary mihazakazaka miaraka
`LIGHTCRAFT_NO_PREFS` midira amin'ny fahadisoana mahazatra ihany. Amin'ny alàlan'ny default dia miditra ao amin'ny boaty manokana ny LightCraft `info` sy ny zavatra hafa rehetra
amin'ny `warn`. `LIGHTCRAFT_LOG=info` Na `debug` miasa toy ny teo aloha (io ambaratonga io ho an'ny vata LightCraft manokana, fampitandremana ary
fahadisoana avy amin'ny sisa; sanda hafa: fampitandremana sy fahadisoana ihany) ary mandresy `RUST_LOG`, izay misolo toerana hafa
ny default amin'ny env_logger-style directives toy ny `RUST_LOG=debug` Na `RUST_LOG=warn,lightcraft_pipeline=trace` (a
toromarika mifarana amin'ny `*` mandrakotra ny tanjona rehetra manomboka amin'izany, toy ny ao `lightcraft*=debug`). Voarakitra ao ny tahotra
koa, ary in `lightcraft-panics.log` ao amin'ny lahatahiry Settings; mihazakazaka miaraka `--memory` Na `LIGHTCRAFT_NO_PREFS` Tatitra
amin'ny fahadisoana mahazatra ihany izy ireo. Ny logger dia `apps/lightcraft/src/logging.rs`.

Ny fananganana tranonkala dia mila ny `wasm32-unknown-unknown` tanjona sy ny mifanandrify `wasm-bindgen` CLI
(`cargo xtask web` manonta ny baiko fametrahana marina); jereo [docs/web.md](docs/web.md).

**Nix** manangana ny app desktop ary `lightcraft-cli` (Ny fananganana Nix dia misy foana ny fampidirana litera asa tanana, noho izany Japoney
misy glyphs ny lahatsoratra):

```sh
nix run github:storytold/lightcraft                    # the desktop app
nix build github:storytold/lightcraft                  # → ./result/bin/{lightcraft,lightcraft-cli}
nix develop github:storytold/lightcraft                # rust toolchain + native deps + fonts
```

Amin'ny NixOS, mandehana a `cargo` manangana avy `nix develop`: ivelan'io tsy hitan'ny app `libvulkan.so.1`, tsy mahita GPU sy
Mandefa amin'ny CPU, miadana kokoa (milaza izany indray mandeha amin'ny fanombohana). `nix run` Ary `nix build` amboary ny lalana.

Ao amin'ny fikandrana flake (NixOS, mpitantana trano, nix-darwin):

```nix
# flake.nix
inputs.lightcraft.url = "github:storytold/lightcraft";
# optional: build against your own nixpkgs instead of the one LightCraft pins
# inputs.lightcraft.inputs.nixpkgs.follows = "nixpkgs";

# then, in a NixOS or home-manager module (where `inputs` is in scope):
nixpkgs.overlays = [ inputs.lightcraft.overlays.default ];   # makes `pkgs.lightcraft` available
environment.systemPackages = [ pkgs.lightcraft ];           # home-manager: home.packages = [ pkgs.lightcraft ];
```

`nix build` mametraka ny rakitra desktop, kisary hicolor ary metadata AppStream mitovy amin'ny .deb/.rpm, ary mandeha
`cargo test --workspace` ho toy ny dingana fanaraha-maso azy (tsidiho miaraka amin'ny `pkgs.lightcraft.overrideAttrs { doCheck = false; }`).

**Kitendry:** <kbd>G</kbd> grid · <kbd>D</kbd> antsipiriany · <kbd>E</kbd> manova · <kbd>C</kbd> voly · <kbd>M</kbd> saron-tava ·
<kbd>Shift</kbd>+<kbd>P</kbd> presets · <kbd>\\</kbd> tany am-boalohany · <kbd>Y</kbd> mialoha / aorian'ny · <kbd>Z</kbd> zoom ·
<kbd>J</kbd> clipping · <kbd>⌘Z</kbd> manafoana · <kbd>⌘/</kbd> hitsin-dàlana rehetra.

<a name="how-its-built"></a>

## Ahoana ny fananganana azy

Toeram-piasana Cargo voalohany amin'ny maotera misy vata kely efa voasedra miaraka amin'ny soso-kevitra hentitra (`cargo xtask layers`): `geom`,
`color`, `raster`, `tiff` → `raw`, `codecs`, `meta`, `develop` → `pipeline` → `catalog` → `engine` → `ui-egui`. Ny
egui frontend dia vata iray azo swappable; tsy misy eto ambany fa misy UI misy. `mcp` ary ny apps (`lightcraft`,
`lightcraft-cli`) mipetraka eo ambony `engine`.

<a name="contributing"></a>

## Mandray anjara

Ny olombelona sy ny mpiasa dia manaraka fitsipika mitovy, koa vakio [AGENTS.md](AGENTS.md) voalohany. Ny dikan-teny fohy:

- **Efitrano madio.** Aza mamaky na oviana na oviana ny binary proprietary na GPL raw/photo code (darktable, RawTherapee, LibRaw, rawspeed, dcraw…);
  asa avy amin'ny fanombanana ho an'ny daholobe sy ny fijerena boaty mainty.
- **Tsy misy fananan-tany, hatramin'izay:** tsy misy kisary, pikantsary, preset, mombamomba, LUTs na endri-tsoratra avy amin'ny vokatra ara-barotra. Isaky ny
  sary, kisary ary endritsoratra ao amin'ny repo dia tany am-boalohany, sehatra ho an'ny daholobe, Creative Commons, OFL na nahazoana alalana, ary manana
  fidirana ao [assets/ATTRIBUTION.md](assets/ATTRIBUTION.md) nampiana tao anatin'io commit io ihany. Mandeha ny endritsoratra vaovao
  [storytold/craft-fonts](https://github.com/storytold/craft-fonts), tsy eto.
- Ny fitsipika iombonana, anisan'izany ny fisavana ho an'ny vata novainao, dia ao anatiny [AGENTS.md](AGENTS.md).
- **Aza mianjera mihitsy.** Ny kaody tsy andrana dia mamerina lesoka fa tsy mikoropaka: tsia `unwrap()`, `expect()`, `panic!` Na
  `unsafe` (ivelany `crates/sysmem` Ary `crates/wincolor`), nanamarina ny indexing amin'ny zavatra rehetra azo avy amin'ny fampidirana, ary a
  fitsapana fihemorana miaraka amin'ny fanamboarana fianjerana rehetra. Details in [AGENTS.md](AGENTS.md) (fitsipika 13 sy 29).

Fanontaniana, hevitra na bibikely tianao horesahina aloha? Ento any izy ireo [Discord](https://discord.gg/artcraft).

<br>

<a name="downloads"></a>

## Fisintomana

**Vaovao amin'ny LightCraft?** Download izany avy amin'ny [Pejy LightCraft ao amin'ny getartcraft.com](https://getartcraft.com/apps/lightcraft). Izany no fomba mora indrindra hametrahana azy.

**Te hamorona na endrika manokana?** Ny GitHub, ny [Kinova farany](https://github.com/storytold/lightcraft/releases/latest) manana ny fananganana rehetra voatanisa etsy ambany, ary [Kinova rehetra](https://github.com/storytold/lightcraft/releases) manana dikan-teny teo aloha sy ny fanamarihany. `<ver>` ao amin'ny anaran'ny rakitra no misy ny laharan'ny dikan-teny, ary `SHA256SUMS.txt` mitanisa checksum ho an'ny rakitra tsirairay.

**miaraka amin’ny [Homebrew](https://brew.sh)** amin'ny macOS na Linux, izay mitazona azy ireo amin'izao fotoana izao `brew upgrade`:

```sh
brew install --cask lightcraft    # the app
brew install lightcraft-cli       # the command-line tool
```

### Windows

| Kinova | Fampidirana | Azo alefa tsy mila fampidirana |
|---|---|---|
| x64 (64-bit Intel/AMD) | `lightcraft-<ver>-windows-x64.msi` | `lightcraft-<ver>-windows-x64-portable.zip` |
| arm64 (Snapdragon sy PC ARM hafa) | `lightcraft-<ver>-windows-arm64.msi` | `lightcraft-<ver>-windows-arm64-portable.zip` |
| x86 (32-bit) | `lightcraft-<ver>-windows-x86.msi` | `lightcraft-<ver>-windows-x86-portable.zip` |

Ny installers sy ny executables dia voasonia code. Ny installer dia manontany hoe iza no hametraka ary aiza (ho an'ny kaontinao ihany, in
`%LOCALAPPDATA%\Programs\ArtCraft\LightCraft`, amin'ny alàlan'ny default; "Ny olona rehetra amin'ity solosaina ity" dia mampiasa
`C:\Program Files\ArtCraft\LightCraft` (`Program Files (x86)` ho an'ny fananganana 32-bit); Ny fanavaozana dia mijanona ao amin'ny lahatahiry nofidinao) ary mifarana amin'ny pejy iray manamarina fa napetraka ny LightCraft, miaraka amin'ny
safidy hanombohana azy. Ho an'ny fametrahana tsy voakarakara: `msiexec /i lightcraft-<ver>-windows-x64.msi /qn INSTALLFOLDER="D:\Apps\LightCraft\"`.
Ny fametrahana mangina dia isaky ny mpampiasa amin'ny alàlan'ny default. `INSTALLFOLDER` misafidy ny lahatahiry, fa tsy ho an'iza nametrahana azy;
Ampiana `ALLUSERS=1`, avy amin'ny terminal avo lenta na fitaovana fametrahana, ho an'ny fametrahana ny mpampiasa rehetra.

**Manavao na manaisotra ny fametrahana ny efa antitra `.msi`, sa mijanona amin'ny fahadisoana 1612 na 1714?** Windows dia manala ny kinova napetraka
miaraka amin'ny dika mitovy azy manokana amin'ny installer an'io dikan-teny io; raha lany ilay kopia dia angatahany ny rakitra tany am-boalohany dia mijanona
(Ny fanavaozana dia mifarana amin'ny fahadisoana 1603). Ampidino ny famotsorana ny MSI amin'ny dikan-teny ary manangana izay nametrahanao azy
[Kinova rehetra](https://github.com/storytold/lightcraft/releases) ary mihazakazaka
`msiexec /fv "<path to that .msi>" /qb+ /norestart`, manaiky ny fanomezan-dàlana raha toa ka mampiseho iray ny Windows. Izay mamerina
ny kopia cache; dia andramo indray ny fanavaozana na esory. Ny fanokafana ny MSI, na ny fisafidianana Repair na Uninstall eo aminy, dia mety mbola
tsy mahomby. Ny fahadisoana 1603 dia misy antony hafa koa; raha tsy manampy izany dia sokafy ny olana misy ny hafatra diso.

### macOS

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| App, universal (Apple silicon + Intel) | `lightcraft-<ver>-macos-universal.dmg` | Voasonia sy notary |
| Fitaovana andalana baiko, universal | `lightcraft-cli-<ver>-macos-universal.zip` | Voasonia sy notary |

### Linux

| Endrika | x86_64 | aarch64 (ARM64) | Fanamarihana |
|---|---|---|---|
| AppImage | `lightcraft-<ver>-linux-x86_64.AppImage` | `lightcraft-<ver>-linux-aarch64.AppImage` | portable; fanavaozana miaraka amin'ny [AppImageUpdate](https://github.com/AppImageCommunity/AppImageUpdate) (`.zsync` rakitra) |
| Flatpak | `lightcraft-<ver>-linux-x86_64.flatpak` | `lightcraft-<ver>-linux-aarch64.flatpak` | Sandboxed; `flatpak install --user <file>` |
| Debian/Ubuntu | `lightcraft-<ver>-linux-x86_64.deb` | `lightcraft-<ver>-linux-aarch64.deb` | |
| Fedora/RHEL/openSUSE | `lightcraft-<ver>-linux-x86_64.rpm` | `lightcraft-<ver>-linux-aarch64.rpm` | |
| Tarball | `lightcraft-<ver>-linux-x86_64.tar.gz` | `lightcraft-<ver>-linux-aarch64.tar.gz` | Esory na aiza na aiza |

Ho an'ny fametrahana tsy misy loha amin'ny x86_64 na aarch64, esory fotsiny ny CLI avy amin'ny tarball famotsorana.
Miantehitra amin'ny tranomboky rafitra ny tarball. Amin'ny rafitra Debian na Ubuntu kely indrindra miaraka amin'ny glibc 2.35 na aoriana,
hametraka ny runtime miankina amin'ny `apt-get update` arahin'ny `apt-get install libc6 libgcc-s1`
toy ny faka. Avy amin'ny kaonty mahazatra misy fidirana sudo, asio prefix ny baiko tsirairay miaraka amin'ny `sudo`.

Set `package` amin'ny anaran'ny arsiva tsy misy `.tar.gz` (soloy ny version sy architecture eto ambany):

```sh
package=lightcraft-0.22.0-linux-x86_64
tar -xzf "$package.tar.gz" "$package/bin/lightcraft-cli"
"$package/bin/lightcraft-cli" commands
```

Ny binary dia mifandray mivantana amin'ny glibc (2.35 na aoriana) sy libgcc_s. Ny tranomboky Windowing sy GPU dia entina amin'ny fotoana fampandehanana rehefa ampiasaina.

RISC-V (riscv64): `lightcraft-<ver>-linux-riscv64.tar.gz`, tarball ihany (glibc 2.39 na vaovao kokoa, ohatra: Ubuntu 24.04+).

Amin'ny biraon'ny Wayland LightCraft dia mandeha amin'ny XWayland rehefa misy izany, satria X11 ihany no manome
windows file drag-and-drop; mametraka `LIGHTCRAFT_WAYLAND=1` mampiasa Wayland teratany (fanamafisana fractional maranitra, tsy misy latsaka).

### FreeBSD

Ny fonosana famotsorana FreeBSD efa namboarina ankehitriny dia mitaky FreeBSD 15.1 na aoriana. Izy ireo dia natsangana tamin'ny fampiasana ny kendrena famoahana FreeBSD 15.1-STABLE; Ny famoahana FreeBSD taloha dia tsy tohanan'ireo binary ireo.

| Kinova | Rakitra |
|---|---|
| x86_64 | `lightcraft-<ver>-freebsd-x86_64.tar.gz` |
| aarch64 (ARM64) | `lightcraft-<ver>-freebsd-aarch64.tar.gz` |

<a name="web-webassembly"></a>

### Tranonkala (WebAssembly)

| Kinova | Rakitra | Fanamarihana |
|---|---|---|
| Site static | `lightcraft-web-<ver>.zip` | Mihazakazaka amin'ny navigateur maoderina; mampiantrano azy amin'ny mpizara static rehetra |

<br>

<a name="the-crafting-apps"></a>

## Ny fianakaviana Crafting Apps

Ny LightCraft dia iray amin'ireo **Crafting Apps**: fitaovana famoronana maimaimpoana maimaim-poana avy amin'ny
[ArtCraft](https://getartcraft.com/) ekipa, samy nosoratana avy amin'ny scratch amin'ny Rust ary samy afaka
mijoro ho azy.

| | App | Inona no anton'izany | Kaody | Fanazavana |
|:-:|---|---|---|---|
| <img src="https://raw.githubusercontent.com/storytold/photocraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.photocraft.png" alt="" width="32" height="32"> | **PhotoCraft** | Fanovana sary: sosona, saron-tava, karazana ary rakitra PSD tena izy | [GitHub](https://github.com/storytold/photocraft) | [Tranonkala](https://getartcraft.com/apps/photocraft) |
| <img src="https://raw.githubusercontent.com/storytold/vectorcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.vectorcraft.png" alt="" width="32" height="32"> | **VectorCraft** | Vector fanoharana | [GitHub](https://github.com/storytold/vectorcraft) | [Tranonkala](https://getartcraft.com/apps/vectorcraft) |
| <img src="https://raw.githubusercontent.com/storytold/filmcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.filmcraft.png" alt="" width="32" height="32"> | **FilmCraft** | Fanovana horonan-tsary, loko ary feo | [GitHub](https://github.com/storytold/filmcraft) | [Tranonkala](https://getartcraft.com/apps/filmcraft) |
| <img src="https://raw.githubusercontent.com/storytold/lightcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.lightcraft.png" alt="" width="32" height="32"> | **LightCraft** | Tranomboky sary sy fampandrosoana manta | [GitHub](https://github.com/storytold/lightcraft) | [Tranonkala](https://getartcraft.com/apps/lightcraft) |
| <img src="https://raw.githubusercontent.com/storytold/pdfcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.pdfcraft.png" alt="" width="32" height="32"> | **PdfCraft** | Mamaky, mandamina ary miaro ny PDF | [GitHub](https://github.com/storytold/pdfcraft) | [Tranonkala](https://getartcraft.com/apps/pdfcraft) |
| <img src="https://raw.githubusercontent.com/storytold/effectcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.effectcraft.png" alt="" width="32" height="32"> | **EffectCraft** | Sarimihetsika mihetsika sy vokatra hita maso | [GitHub](https://github.com/storytold/effectcraft) | [Tranonkala](https://getartcraft.com/apps/effectcraft) |
| <img src="https://raw.githubusercontent.com/storytold/designcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.designcraft.png" alt="" width="32" height="32"> | **DesignCraft** | Fametrahana pejy sy famoahana | [GitHub](https://github.com/storytold/designcraft) | [Tranonkala](https://getartcraft.com/apps/designcraft) |
| <img src="https://raw.githubusercontent.com/storytold/figcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.figcraft.png" alt="" width="32" height="32"> | **FigCraft** | Famolavolana interface tsara sy prototyping | [GitHub](https://github.com/storytold/figcraft) | [Tranonkala](https://getartcraft.com/apps/figcraft) |
| <img src="https://raw.githubusercontent.com/storytold/wordcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.wordcraft.png" alt="" width="32" height="32"> | **WordCraft** | Fanodinana teny sy antontan-taratasy | [GitHub](https://github.com/storytold/wordcraft) | [Tranonkala](https://getartcraft.com/apps/wordcraft) |
| <img src="https://raw.githubusercontent.com/storytold/soundcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.soundcraft.png" alt="" width="32" height="32"> | **SoundCraft** | Fandraketam-peo sy fanitsiana | [GitHub](https://github.com/storytold/soundcraft) | [Tranonkala](https://getartcraft.com/apps/soundcraft) |
| <img src="https://raw.githubusercontent.com/storytold/deckcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.deckcraft.png" alt="" width="32" height="32"> | **DeckCraft** | Famelabelaran-kevitra sy tora-pasika | [GitHub](https://github.com/storytold/deckcraft) | [Tranonkala](https://getartcraft.com/apps/deckcraft) |
| <img src="https://raw.githubusercontent.com/storytold/cadcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.cadcraft.png" alt="" width="32" height="32"> | **CADCraft** | Famolavolana informatika | [GitHub](https://github.com/storytold/cadcraft) | [Tranonkala](https://getartcraft.com/apps/cadcraft) |
| <img src="https://raw.githubusercontent.com/storytold/gridcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.gridcraft.png" alt="" width="32" height="32"> | **GridCraft** | Spreadsheets sy angona | [GitHub](https://github.com/storytold/gridcraft) | [Tranonkala](https://getartcraft.com/apps/gridcraft) |
| <img src="https://raw.githubusercontent.com/storytold/texturecraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.texturecraft.png" alt="" width="32" height="32"> | **TextureCraft** | Hosodoko 3D texture | [GitHub](https://github.com/storytold/texturecraft) | [Tranonkala](https://getartcraft.com/apps/texturecraft) |
| <img src="https://raw.githubusercontent.com/storytold/craft-anything/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.craft-anything.png" alt="" width="32" height="32"> | **Craft na inona na inona** | Jereo ny fiasan'ny logiciel rehetra, dia manaova ny anao manokana | [GitHub](https://github.com/storytold/craft-anything) | [Tranonkala](https://getartcraft.com/apps/craft-anything) |
| <img src="https://raw.githubusercontent.com/tangency-labs/solidcraft/main/assets/icons/app/linux/exports/hicolor/64x64/apps/io.tangencylabs.solidcraft.png" alt="" width="32" height="32"> | **SolidCraft** | Parametric 3D CAD avy amin'ny Tangency Labs (fampiharana iombonana) | [GitHub](https://github.com/tangency-labs/solidcraft) | |
| <img src="https://raw.githubusercontent.com/storytold/anicraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.anicraft.png" alt="" width="32" height="32"> | **AniCraft** | Animation vector 2D | [GitHub: AniCraft](https://github.com/storytold/anicraft) | [Tranonkala](https://getartcraft.com/apps/anicraft) |
|  | **ArtCraft** | Famoronana sary sy horonan-tsary miaraka amin'ny AI | [GitHub: ArtCraft](https://github.com/storytold/artcraft) | [Tranonkala](https://getartcraft.com/) |
| <img src="https://raw.githubusercontent.com/storytold/craft-launcher/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.artcraft-launcher.png" alt="" width="32" height="32"> | **ArtCraft launcher** | Fantaro ary apetraho ny fampiharana Craft | [GitHub: ArtCraft mpandefa](https://github.com/storytold/craft-launcher) | [Famoahana](https://github.com/storytold/craft-launcher/releases) |
| <img src="https://raw.githubusercontent.com/storytold/fontcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.fontcraft.png" alt="" width="32" height="32"> | **FontCraft** | Mikaroka, mampitaha ary mitantana endritsoratra | [GitHub: FontCraft](https://github.com/storytold/fontcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/loopcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.loopcraft.png" alt="" width="32" height="32"> | **LoopCraft** | Beats, lamina ary hira | [GitHub: LoopCraft](https://github.com/storytold/loopcraft) |  |
| <img src="https://raw.githubusercontent.com/storytold/materialcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.materialcraft.png" alt="" width="32" height="32"> | **MaterialCraft** | Fitaovana fomba fiasa | [GitHub: MaterialCraft](https://github.com/storytold/materialcraft) | [Tranonkala](https://getartcraft.com/apps/materialcraft) |
| <img src="https://raw.githubusercontent.com/storytold/stencilcraft/main/assets/app-icon/hicolor/64x64/apps/ai.storyteller.stencilcraft.png" alt="" width="32" height="32"> | **StencilCraft** | Famolavolana stencil sy fanomanana fanapahana | [GitHub: StencilCraft](https://github.com/storytold/stencilcraft) |  |

Ary [**ArtCraft**](https://getartcraft.com/) ny tenany, ny sary AI sy ny horonan-tsary studio ho an'ny mpanakanto izay te-hifehy tena.

<br>

<p align="center">
  <a href="https://discord.gg/artcraft"><img alt="Midira ao amin'ny vondrom-piarahamonina ArtCraft ao amin'ny Discord" src="https://img.shields.io/badge/Join%20us%20on%20Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" height="40"></a>
</p>

<h3 align="center">Avia hanao zavatra miaraka aminay</h3>

<p align="center">
  Ny Discord no toerana ivorian'ny mpanakanto isan-karazany: olona mandoko, mitifitra, manao sary, manapaka sarimihetsika,
  karazana karazana, ary mbola fantatry ny olona izay tiany hatao. Zarao izay asanao,
  mangataha fanampiana, lazao aminay izay simba, na lazao aminay izay tianao hataon'ireo fitaovana ireo.
  Na inona na inona fitaovana ampiasainao ary na firy taona ianao no nanao izany, dia tonga soa eto ianao.
</p>

<p align="center">
  <a href="https://discord.gg/artcraft"><b>discord.gg/artcraft</b></a> ·
  <a href="https://getartcraft.com/">getartcraft.com</a> ·
  <a href="https://getartcraft.com/apps">Ny fianakaviana Crafting Apps</a> ·
  <a href="https://getartcraft.com/apps/lightcraft">LightCraft</a>
</p>

<br>

<a name="license-and-credits"></a>

## Fahazoan-dalana sy fankasitrahana

LightCraft dia manana lisansa roa [MIT](LICENSE-MIT) Na [Apache-2.0](LICENSE-APACHE), araka ny safidinao.
Copyright (c) 2026 ArtCraft Team and the LightCraft contributors. Required notices are in [FANAMARIHANA](NOTICE).

Ny endritsoratra, kisary, sary ary fananana hafa mitambatra dia mitazona ny fahazoan-dàlana misokatra; voatanisa ny tsirairay
miaraka amin'ny mpanoratra, loharano ary fahazoan-dàlana ao [assets/ATTRIBUTION.md](assets/ATTRIBUTION.md).

Ny sarin'ny fampirantiana dia sarin'asa ho an'ny daholobe, ampiasaina amin'ny Wikimedia Commons: Ansel Adams, *Ny Tetons sy ny Reniranon'ny Menarana*
(1942, arisiva nasionaly amerikana); Dorothea Lange, *Reny mpifindra monina* (1936, Tranombokin'ny Kongresy); Bill Anders / NASA,
*Fitsanganan-tany* (1968); NASA, *Ny Blue Marble* (1972). Ny tranomboky demo dia novokarin'ny LightCraft. UI endri-tsoratra:
Inter (SIL OFL 1.1). Trano vita amin'ny [craft-fonts](https://github.com/storytold/craft-fonts) (famoahana ofisialy rehetra)
ampidiro ihany koa ny endritsoratra sinoa sy japoney (Noto Sans CJK SC, BIZ UDPGothic, BIZ UDMincho, Shippori Mincho; SIL OFL 1.1), voatanisa ao amin'ny
[ATTRIBUTION.md](https://github.com/storytold/craft-fonts/blob/main/ATTRIBUTION.md). Ny kisary rehetra dia tany am-boalohany.

Ny vidiny sy ny fotoana nitarika ny ArtCraft arakaraka ny habetsahany takiana, ny fahazoana sy ny toerana fivarotana [`docs/brand/`](docs/brand/) dia marika famantarana ny
Ekipa ArtCraft ary tsy voarakotry ity lisansa ity. Izy ireo dia azo ampiasaina afa-tsy tsy voaova, ary toy ny
Ampahany amin'ny tahiry LightCraft, eo ambany [`docs/brand/LICENSE-brand.txt`](docs/brand/LICENSE-brand.txt).
Ny forks sy ny dikan-teny novaina dia tsy maintsy manala azy ireo.

<p align="center">
  <a href="https://getartcraft.com/"><img alt="ArtCraft" src="docs/brand/artcraft-mark.svg" width="28"></a><br>
  <sub>Nataon'ny <a href="https://getartcraft.com/">ArtCraft</a> ekipa sy fiaraha-monina.</sub>
</p>

<a name="star-history"></a>

## Tantara kintana

[![Tabilao tantara kintana](https://api.star-history.com/svg?repos=storytold/lightcraft&type=Date&legend=top-left)](https://www.star-history.com/?repos=storytold%2Flightcraft&type=date&legend=top-left)

Ny tontonana Tranomboky, Fitaovana, ary Presets dia azo atambatra indray, zaraina, mitsingevana ao anatin'ny varavarankelin'ny fampiharana, mihidy ary averina misokatra. Ny fitaovana dia mitazona ny fomba fanovana / Crop / Masking amin'izao fotoana izao; mijanona miaraka ny fijerena sary sy ny filmstrip. Tariho ny lohatenin'ny tontonana mankany amin'ny sisiny kendrena na lohapejy hafa. Ny menio contexte dia manolotra tontonana Float, Move to group, ary Close panel. Ny tontonana efa misy dia mamindra indray ny tontonana amin'ny toerana voatahiry; Reset Panel Layout dia mamerina ny fisehon'ny fampiharana. Ny tontonana mitsingevana dia mijanona ao anatin'ny varavarankelin'ny fampiharana ankehitriny.

Fampahalalana → Fijery feno dia mameno toerana tsy hita ho an'ny sary GPS amin'ny fijerena ankehitriny. Jereo [famenoana toerana](docs/location-filling.md).
