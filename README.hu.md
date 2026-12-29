<img src="icon.png" width="96" alt="">

# Foremate Dev: AI szoftverfejlesztő csapat a gépeden

[English](README.md)

AI ügynökökből álló csapat, amely veled együtt fejleszti a programodat, Windowson, TypeScriptben, C#-ban, Pythonban, Javában vagy bármilyen más nyelven. Te a saját szavaiddal leírod, mit szeretnél; a csapatvezető felosztja a munkát az egyszerre, külön git brancheken dolgozó fejlesztők között, és összerakja a kész részeket. A csapattagok [Claude Code](https://claude.com/claude-code) sessionök.

Független program, nem hivatalos Anthropic termék.

Egy varázsló mindent beállít, egyszerre egy kérdéssel. Új projekthez és meglévőhöz is jó.

**[Foremate-dev.exe letöltése](https://github.com/KallosLaszlo/foremate-dev/releases/latest/download/Foremate-dev.exe)** · [összes verzió](https://github.com/KallosLaszlo/foremate-dev/releases)

![A kezdőlap: új projekt, vagy csapat egy meglévő projekthez](images/hu/start.png)

**Ezen az oldalon:** [Mi kell hozzá](#mi-kell-hozzá) · [Első indítás](#első-indítás-lépésről-lépésre) · [Beszélgetés a csapattal](#beszélgetés-a-csapattal) · [Mindennapi használat](#mindennapi-használat-a-projekt-lapja) · [A kódod térképe](#a-kódod-térképe) · [Visszaállás](#valami-elromlott-állj-vissza) · [A csapat](#a-csapat) · [Haladóknak](#haladóknak) · [Kérdések](#kérdések)

## Mi kell hozzá

- Windows 10 vagy 11
- saját **fizetős Claude előfizetés** (Pro, Max vagy Ultra; az ingyenessel nem működik). Egyszerre több ügynök dolgozik, ezért a keret gyorsabban fogy, mint csevegéskor.
- szabad lemezhely: minden fejlesztő a projekt egy másolatán dolgozik
- az eszközök, amelyekkel a projekted készül (Node.js, .NET, Python és a többi). Ha a nulláról indulsz, a csapatvezető segít választani, és megmondja, honnan töltsd le őket.

Minden mást (Git, Claude Code és néhány kisebb program) a varázsló telepít.

## Első indítás, lépésről lépésre

### 1. Töltsd le és nyisd meg az exét

Első alkalommal a Windows egy kék figyelmeztető ablakot mutat. Kattints a **További információ**, majd a **Futtatás mindenképpen** gombra. [Miért figyelmeztet?](#miért-figyelmeztet-a-windows)

### 2. Mondd meg, mit szeretnél

- **Új projektet kezdek:** nyomd meg a *Kezdjük* gombot, és írj be egy nevet; a program készít neki egy mappát.
- **Van már projektem, csapatot kérek hozzá:** nyomd meg a *Mappa kiválasztása* gombot, és válaszd ki a projekt legfelső mappáját, ahol a git repó van.

Később itt, legfelül lesznek a projektjeid, és egy kattintással elindítod vagy megnyitod őket.

### 3. Mondd meg, mivel készül

![A nyelv és a keretrendszer kiválasztása](images/hu/engine.png)

Meglévő projektnél a program ezt magától felismeri, például a `package.json`, a `*.csproj` vagy a `pyproject.toml` fájlból, és ki is javíthatod. Ha még nem döntöttél, válaszd a „Még nem tudom” lehetőséget: a csapatvezető megkérdezi, mit szeretnél készíteni, és segít dönteni.

### 4. Válassz modellt

![A modell kiválasztása: mindegyik mellett ott van, mennyit fogyaszt a Sonnethez képest](images/hu/model.png)

A program megkérdezi, milyen Claude előfizetésed van, aztán azt, hogy melyik modellel dolgozzon a csapat. Az okosabb modell gyorsabban fogyasztja a keretedet:

| Modell | Fogyasztás a Sonnethez képest | Mire jó |
|---|---|---|
| **Sonnet** | 1× | A legtöbb feladathoz elég |
| **Opus** | 2× | Nehéz hibák, nagy átalakítások |
| **Fable** | 4× | A legnehezebb feladatok. Pro előfizetésnél külön kell fizetni érte, Max és Ultra előfizetésnél a heti keret legfeljebb feléig használható |

Az arányok az Anthropic árlistájából valók (2026. december), a program mindig a friss listát olvassa. A kódkereső és a webkereső mindig Haiku marad: a kereséshez az is elég, és sokkal kevesebbet fogyaszt.

**Ha Sonnetet választasz, a csapatvezetőt akkor is érdemes Opusra tenni.** Ő érti meg, mit szeretnél, ő bontja feladatokra, és ő ellenőrzi a kész munkát. Ha ő téved, a többiek is rossz irányba dolgoznak. Az oldalon egyetlen pipa, és csak az ő fogyasztása nő.

### 5. Válaszd ki a csapat méretét

![A csapat méretének kiválasztása](images/hu/size.png)

A program az előfizetésedhez ajánl egy méretet. A kis csapat ugyanazt tudja, mint a nagy, csak kevesebb dolgon dolgozik egyszerre. Bármikor módosíthatod.

### 6. Mondd meg, mi kell még

![Kiegészítők: kezdő mód, rövid válaszok, Claude app, frontend, backend, biztonsági ellenőr, dokumentáció, kódtérkép](images/hu/extras.png)

Ha most ismerkedsz ezzel, pipáld be a **Kezdő vagyok** sort: a csapatvezető így szakszavak nélkül beszél, egyszerre egy dolgot kérdez, és elmondja, hogyan próbálhatod ki, ami elkészült.

- **Rövid, tömör válaszok a csapatvezetőtől:** a lényeget mondja, hosszú magyarázat nélkül.
- **Külön frontend és backend fejlesztő:** akkor éri meg, ha mindkét oldalon sok a munka.
- **Biztonsági ellenőr:** átnézi a kockázatos módosításokat, például a belépést, a jogosultságokat és a beírt adatok kezelését. Csak akkor fut, amikor kell.
- **A kód térképe:** a csapat gyorsabban eligazodik a projektedben, te pedig csillagrendszerként nézheted a kódot, lásd [lent](#a-kódod-térképe).

A **Claude app** alapból be van pipálva: a csapatvezetőt a telefonodról is eléred, lásd [lent](#a-claude-appból-is).

### 7. Telepítés és indítás

![Az utolsó oldal az indítás előtt: mit telepít, és mi fog történni](images/hu/summary.png)

Ez az oldal pontosan leírja, mi fog történni. A telepítés néhány perc. Ha még nem vagy bejelentkezve a Claude-ba, megnyílik hozzá egy ablak.

## Beszélgetés a csapattal

![Most mit csináljak: hova írj, és kimásolható mondatok](images/hu/now.png)

A csapat egy Herdr nevű program ablakában dolgozik. **A bal felső részbe írj**, ott van a csapatvezető. A többi részben a többiek munkáját látod, nekik nem kell írnod.

Úgy írj, mintha egy embernek írnál. Néhány első mondat:

- „Csináljunk egy egyszerű webes feladatkezelőt: lehessen feladatot felvenni, kipipálni és keresni.”
- „Van egy ötletem, de nem tudom, hogyan kezdjem. Kérdezz, és javasolj egy egyszerű első változatot!”
- „Nézd át a projektet, és mondd el röviden, hogyan épül fel, mi van kész, és mi hiányzik.”

A jó kérés kicsi, és azt írja le, mit szeretnél látni: „a lista emlékezzen az utolsó szűrésre” jobban működik, mint „legyen jobb a lista”.

### A Claude appból is

Ha bekapcsolod a Remote Controlt (a varázslóban, vagy a Kiegészítők lapon a **Claude app** mellett), a csapatvezetővel a Claude appban is beszélhetsz, a gépeden és a telefonodon, nem csak a Herdr ablakában. Nyisd meg az app Code részét, vagy böngészőben a [claude.ai/code](https://claude.ai/code) oldalt, és a listában válaszd a projekted nevét, amely `-lead` végződésű. A pontos nevet a program is kiírja.

Claude előfizetés kell hozzá, API-kulccsal nem működik. A csapat a te gépeden dolgozik, ezért annak bekapcsolva kell maradnia.

### Hívd fel a csapatodat

A Claude asztali appban élőszóban is beszélgethetsz a csapattal:

1. Indítsd el a csapatot, ahogy szoktad.
2. A Claude asztali app **Code** részében nyiss egy új beszélgetést **a projekted mappájában**.
3. Indíts benne hívást, és mondd el, mit szeretnél. Például: „Hogy áll a csapat?” vagy „Mondd meg a csapatvezetőnek, hogy legyen Excel-letöltés is.”

Ez a beszélgetés átadja a kérésedet a csapatvezetőnek, és elmondja a válaszát. A feladatokat továbbra is a csapatvezető osztja ki, így nem akad össze semmi. Amit nem lehet visszacsinálni, azt a csapatvezető a saját ablakában kéri tőled jóváhagyásra. Az első alkalommal a Claude megkérdezi, használhatja-e a `dev-team` skillt: engedélyezd. Írásban ugyanígy működik.

A hívás a Claude app saját funkciója, még próbaváltozat, ezért nem biztos, hogy nálad már elérhető. Meglévő projektnél előbb nyomd meg a **Csapat frissítése** gombot.

## Mindennapi használat: a projekt lapja

![Egy projekt áttekintése: dolgozik a csapat, ki min dolgozik, hol tart a Claude-keret, jobb oldalt pedig a kód élő térképe](images/hu/project.png)

Nyisd meg az exét, és nyomd meg a projekted mellett a **Megnyitás** gombot. Bal oldalt négy lapot találsz:

- **Áttekintés:** elindítod és leállítod a csapatot, látod, ki min dolgozik, és mennyi fogyott. Ha egy csapattag engedélyt kér tőled, az itt legfelül látszik.
- **Csapat:** ki dolgozzon neked és melyik modellel, lásd [lent](#a-csapat-módosítása).
- **Mentések:** elmented a projektet, vagy visszaállsz egy korábbi állapotra, lásd [lent](#valami-elromlott-állj-vissza).
- **Kiegészítők:** a Claude app, a kód térképe és a csapattal együtt nyíló programok (a szerkesztőd vagy bármi más). Itt vannak a **részletes beállítások** is.

Ha leállítod a csapatot, a munka megmarad, legközelebb onnan folytatjátok. A program kezdőlapján minden projekted ott van, és egy kattintással indul.

Ha sötétebben szereted, bal oldalt lent nyomd meg a **Sötét felület** gombot.

![Ugyanez a lap sötét felülettel](images/hu/dark.png)

## Mennyit fogyasztott a csapat?

![A keretek, a csapattagok tokenjei és a fogyasztási előzmények egy év naptárával](images/hu/usage.png)

Az áttekintésen látod:

- **5 órás keret** és **heti keret:** mennyit használtál el a Claude-előfizetésedből, és mikor újul meg. Ebbe minden Claude-használatod beleszámít, nem csak a csapaté. Napi keret a Claude-nál nincs.
- **A csapattagok tokenjei** az indítás óta és az egész projektben: látod, ki használja a legtöbbet.
- **Fogyasztási előzmények:** egy-egy oszlop az elmúlt 30 nap mindegyikéhez. Az **1 év** gombra az egész év naptára jön: egy négyzet egy nap, és minél erősebb a színe, annál több token fogyott. Vidd az egeret egy nap fölé, és látod a számot. Az előzmények erre a projektre vonatkoznak, minden projektnek saját van.

A csapatvezető, aki éppen dolgozik, és aki rád vár, mindig felül látszik. A többiek egy sor mögött vannak: kattints **A többiek** sorra, ha látni szeretnéd őket. A tokenjeik az összegben így is benne vannak.

A program a Claude Code naplóiból számolja a tokeneket, a gépeden. A régi naplókat a Claude Code egy idő után törli; amit a program egyszer megszámolt, az megmarad. A számok a csapat első válasza után jelennek meg. A keretet a Claude csak előfizetésnél adja meg, API kulcsnál nem.

## A kódod térképe

A projekt lapjának jobb oldala csillagrendszerként mutatja a projektedet. Minden csillag egy fájl, egy osztály vagy egy függvény, a vonalak pedig azt mutatják, mi mihez tartozik. Ha a csapat módosít valamit, a kép kicsivel később magától újrarajzolódik. Egérrel forgathatod és nagyíthatod. Ha egy csillagra kattintasz, csak az a része látszik a kódnak; a **Vissza a teljes térképre** gomb (vagy az Esc billentyű) visszavisz.

A térkép a kész, összefésült kódot mutatja. Amin egy fejlesztő éppen dolgozik, az összefésülés után kerül rá. A térkép fölött látod, mikor változott utoljára a kész kód, és kinek a munkája nincs még rajta.

Nem csak nézni való: a csapatvezető és a csapattagok ugyanezt a térképet kérdezik meg, mielőtt keresni kezdenek. Megmondja nekik, hol van egy függvény, és mi hívja, így kevesebb fájlt olvasnak el, és látják, mi mást érint egy módosítás.

Neked nincs vele teendőd. Meglévő projektnél a program magától feltérképezi a kódot, amikor legközelebb mentesz vagy elindítod a csapatot. Első alkalommal ehhez letölt még egy programot (kb. 47 MB). Nagy projektnél ez néhány perc is lehet, a csapat közben már dolgozhat.

Ha nem kéred, vedd ki a pipát **A kód térképe** sorból a részletes beállításokban. Visszakapcsolni a **Kiegészítők** lapon tudod.

## Valami elromlott? Állj vissza

A program a csapat minden indításakor elmenti a projekted állapotát, és akkor is, amikor megnyomod a **Mentés most** gombot. Ha valami félresikerült:

1. Zárd be a programot, amelyet fejlesztesz, és a szerkesztődet.
2. Nyisd meg a **Mentések** lapot, és keresd meg, amelyik kell, például a tegnap estit.
3. Nyomd meg mellette a **Visszaállok erre** gombot.

![Egy projekt mentései, mindegyik mellett a visszaállás gombjával](images/hu/saves.png)

A mostani állapotot a program előbb elmenti, így ezt is vissza tudod csinálni. Minden mentés a gépeden marad. Amit az eszközeid maguktól újra elkészítenek (`node_modules`, buildek), az nincs benne.

## A csapat

| Csapattag | Feladata | Kicsi | Közepes | Teljes |
|---|---|:-:|:-:|:-:|
| Csapatvezető | veled beszél, tervez, kiosztja és ellenőrzi a munkát | ✓ | ✓ | ✓ |
| Fejlesztők | bármilyen fejlesztés, minden rétegben; egyszerre dolgoznak | 1 | 2 | 2 |
| Összefésülő | összerakja a kész részeket, javítja az ütközéseket | | ✓ | ✓ |
| Tesztelő | hibákat keres és tesztterveket ír, amikor a csapatvezetőnek kell | | ✓ | ✓ |
| Biztonsági ellenőr | belépés, jogosultságok, beírt adatok, jelszavak, függőségek; csak olvas, nem módosít | | ✓ | ✓ |
| Felülettervező | új képernyőket és folyamatokat tervez | | ✓ | ✓ |
| Frontend | képernyők, űrlapok, komponensek | | | ✓ |
| Backend | szerver oldal, üzleti logika, adatbázis, API-k | | | ✓ |
| Dokumentáló | leírja, hogyan működik a program | | | ✓ |

A kis csapatban a csapatvezető rakja össze a kész részeket. Két segéd mindig van, ők gyorsan keresnek a kódban és a weben.

### A csapat módosítása

![A Csapat lap: minden csapattagnak kapcsolója és modellje van, és itt a fejlesztők száma is](images/hu/team.png)

A **Csapat** lapon bekapcsolod, kire van szükséged, kiválasztod a modelleket meg a fejlesztők számát, aztán megnyomod a **Mentés** gombot. Az **Új csapattag** gombbal sajátot is kitalálhatsz, például egy mobilapp-felelőst: megadod a nevét és egy-két mondatban a feladatát, a részletes leírást pedig megírja a Claude Code. A saját csapattagjaid mellett ott van a szerkesztés és a törlés gombja. A törlés azonnal érvényes; a csapattag munkája és branche megmarad.

**Elég egyszer elmondanod, ki hogyan dolgozzon.** Szólj a csapatvezetőnek, például: „a fejlesztők mindig írjanak tesztet”, vagy „a képernyők szövege legyen francia”. Beírja az adott csapattag fájljába, és a csapattag minden feladata elején megkapja. A fájlok a projekted `.team/members` mappájában vannak (`claude_dev.md` a fejlesztőké, `claude_all.md` mindenkié), és kézzel is szerkesztheted őket.

A „legújabb” mindig a család legújabb modellje: ha kijön egy új, nyomd meg újra a **Mentés** gombot a Csapat lapon.

**Minden új feladat tiszta lappal indul.** Mielőtt egy csapattag olyan feladatot kap, amelynek nincs köze az előzőhöz, a program kiüríti a beszélgetését, így a régi munka nem zavarja meg, és a keretedet sem fogyasztja. Ha a csapatvezető ugyanahhoz a munkához küldi vissza, megmarad, amit tud.

**Van, aki csak akkor fut, amikor dolga van.** Az összefésülő és a dokumentáló magától elindul, amikor a csapatvezető feladatot ad neki, külön lapon a Herdr ablakában, és két perccel a munkája után bezárul. A fő lap áttekinthető marad, és addig nem foglal memóriát, amíg nincs dolga. A Csapat oldalon mindegyiknél megválaszthatod: *csak ha kell* vagy *mindig fut*.

**Akkor is módosíthatsz, amikor a csapat fut.** Mentés után csak azok a csapattagok indulnak újra, akiket a változás érint. Aki épp dolgozik, befejezi a feladatát, és a következőnél vált át. A csapatvezető akkor vált át, amikor senkinek nincs feladata, és a beszélgetésed megmarad. Ha rá várni kell, az áttekintésen egy üzenet és egy gomb jelzi.

Minden más a **részletes beállításokban** van (a Kiegészítők lapról nyílik): a csapattagok mappái, a csapat nyelve, a dokumentáció és a többi.

![A részletes beállítások](images/hu/settings.png)

## Haladóknak

Minden fejlesztő a saját git branchén, saját worktree-ben dolgozik; a kész brancheket az összefésülő (vagy a csapatvezető) olvasztja be a tiédbe. A csapat semmit nem pushol, hacsak nem kéred. Minden beállítás a projekted `.claude/team/team.conf` fájljában van.

PowerShellben, a projekt mappájában:

| Parancs | Mit csinál |
|---|---|
| `.\team.cmd up` | elindítja a csapatot, vagy pótolja, aki hiányzik |
| `.\team.cmd down` | leállítja a csapatot; a branchek és a kész munka megmarad |
| `.\team.cmd status` | ki min dolgozik |
| `.\team.cmd wt` | a branchek állapota |
| `.\team.cmd add` | még egy fejlesztő |
| `.\team.cmd restart dev1` | egy csapattag újraindítása (a nyitott feladatát eldobja) |
| `.\team.cmd save "a nagy változás előtt"` | elmenti a projekt állapotát |
| `.\team.cmd saves` / `.\team.cmd restore <azonosító>` | kilistázza a mentéseket / visszaáll az egyikre (leállított csapatnál) |

A mentések git commitok a `refs/team-save/` alatt, a branchekben nem látszanak. A visszaállás új commitot készít, így az előzményekből semmi nem vész el.

## Kérdések

### Miért figyelmeztet a Windows?

Mert az exe nincs digitálisan aláírva. A Windows által ismert aláíráshoz fizetős tanúsítvány kell, ez pedig egy ingyenes program. A figyelmeztetés nem azt jelenti, hogy bármit talált a fájlban.

Ellenőrizheted, hogy az eredeti fájl van-e nálad: a [kiadások oldalán](https://github.com/KallosLaszlo/foremate-dev/releases) minden fájl mellett ott van az SHA-256 ellenőrző összege. PowerShellben, a letöltött fájl mappájában:

```powershell
Get-FileHash .\Foremate-dev.exe
```

A két értéknek egyeznie kell. Csak erről az oldalról töltsd le az exét. Amikor a program frissíti magát, ezt az ellenőrzést magától elvégzi.

### Mit tehet a csapat a gépemen?

A csapattagok a projekted mappájában fájlokat módosítanak és parancsokat futtatnak anélkül, hogy mindegyiknél megkérdeznének (ez a Claude Code auto módja). A projektnek adj saját mappát, és ami fontos, abból tarts máshol is másolatot. Éles rendszerek jelszavait ne tartsd benne: ami a mappában van, azt a csapat el tudja olvasni.

### Felkerül valahova a kódom?

Maga a program semmit nem tölt fel. Az ügynökök Claude Code sessionök, tehát amit a projektedből elolvasnak, az eljut az Anthropichoz, mint a Claude Code bármilyen használatakor. Ha a kód a cégedé, előbb kérdezd meg ott, használhatod-e hozzá a Claude-ot.

Magától semmit nem pushol. Új projektnél az első `.gitignore` kihagyja a mentésekből a jelszavas és kulcsfájlokat (`.env`, `*.pem` és a többi).

### Kinek a munkája van a programban?

Az exében egyetlen idegen rész van: a Microsoft Edge WebView2, ez mutatja a kód térképét. A licencét a programban, a **Névjegy és licencek** alatt olvashatod. A többi program nincs benne az exében. A telepítő a készítőjüktől tölti le őket, amikor szükség van rájuk, és mindegyikre a saját licence érvényes:

| Program | Készítő | Licenc |
| --- | --- | --- |
| [Git for Windows](https://gitforwindows.org) | The Git Development Community | GPL-2.0 |
| [jq](https://jqlang.org) | Stephen Dolan | MIT |
| [Claude Code](https://claude.com/product/claude-code) | Anthropic | a cég saját feltételei |
| [Herdr](https://github.com/herdrdev/herdr) | herdrdev | Apache-2.0 |
| [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp) | DeusData | MIT |

A Claude és a Claude Code név az Anthropicé, a többi név a tulajdonosaiké. Ezt a programot egy független fejlesztő készíti, egyikük sem ellenőrizte vagy támogatja.

### Milyen program készíti a kód térképét?

A [codebase-memory-mcp](https://github.com/DeusData/codebase-memory-mcp), egy ingyenes, nyílt forrású program (MIT). A te gépeden fut, és a térkép is ott marad. A helye: `%LOCALAPPDATA%\claude-herder-team\codemap`; ha a Windows ott nem engedi tárolni az adatait, akkor `C:\claude-herder-team`.

Ha a kép nem jelenik meg az ablakban, a gombbal a böngészőben nyithatod meg. A csapat mindkét esetben tudja használni a térképet.

### Kis feladatokra is sok tokent használ a csapat

Nézd meg a projektedben a `CLAUDE.md` fájlt. Ezt minden csapattag minden feladatnál végigolvassa, ezért rövidnek kell lennie: nagyjából 200 sornak. Ha nagyon hosszúra nőtt, a csapatvezető a csapat indulásakor szól, és a projekt lapján is megjelenik egy jelzés a **Rendbe teteti** gombbal. A régi változat megmarad.

### Azt írja, hogy elfogyott a keret

Várd meg, amíg megújul, vagy dolgozz kisebb csapattal. A projekted lapja megmutatja, [mikor újul meg a keret](#mennyit-fogyasztott-a-csapat).

### Hogyan kapom meg az új verziót?

Az exe induláskor megnézi, van-e új, és amíg használod, utána is óránként legfeljebb egyszer. Ha van, szól, és egy gombra lecseréli magát. A projekt lapján ezután felajánlja a csapat fájljainak frissítését is. A futó csapatot ehhez nem kell leállítanod.

A **Claude Code-ból** is jönnek új verziók. Ha a csapat indításakor van ilyen, a program megkérdezi, telepítse-e előbb. Ehhez zárd be a többi Claude Code ablakot: a Windows nem engedi cserélni a programot, amíg fut.

### Egy csapattag elakadt

Nem kell semmit leállítanod. Ha egy parancs beragad egy csapattagnál, a csapat magától megkéri, hogy nézze meg és állítsa le, és ha ez sem segít, szól a csapatvezetőnek. Régebbi projektnél ehhez nyomd meg a projekt lapján a **Csapat frissítése** gombot.

### Valami nem működik

Nyomd meg bal oldalt a menüben a **Hiba vagy javaslat** sort (a kezdőlapon alul van). Írd le, mi történt, vagy válaszd a **Javaslat** gombot, ha ötleted van, aztán nyomd meg a **Küldés** gombot. GitHub-fiók nem kell hozzá.

![A Hiba vagy javaslat ablak: mi történt, mit csináltál előtte, és menjen-e vele a napló és egy kép](images/hu/report.png)

- **Mi megy el:** amit leírtál, és ha a pipát meghagyod, a napló a verziókkal és a beállításokkal. Ebben a Windows-felhasználóneved, az e-mail címek és a jelszónak látszó részek helyén jelölés van, de benne van, min dolgozott a csapat. Kép az ablakról csak akkor megy, ha kéred. A **Megnézem, mi megy el** gomb előre megmutat mindent.
- **Ki kapja meg:** Kallós László, a program készítője, egy zárt GitHub-tárolóban, a Cloudflare szolgáltatásán át. A napló, a kép és az elérhetőséged 90 nap után magától törlődik, a leírt szöveg megmarad. Ha előbb töröltetnéd, küldj egy új jelentést a régi számával.
- **Magától semmi nem megy el.**

GitHub-fiókkal itt is [nyithatsz issue-t](https://github.com/KallosLaszlo/foremate-dev/issues/new/choose); az az oldal nyilvános.

---

Játékot fejlesztesz? Ugyanilyen csapat Unreal Engine-hez, Unityhez és Godothoz: [Game-dev-team](https://github.com/KallosLaszlo/game-dev-team).

Ebben a repóban csak a kész exék vannak, a forrás nem. Nem hivatalos Anthropic termék.

Készítette: Kallós László · Ha tetszik, támogathatsz: [Ko-fi](https://ko-fi.com/laszlokallos) · [GitHub Sponsors](https://github.com/sponsors/KallosLaszlo)
