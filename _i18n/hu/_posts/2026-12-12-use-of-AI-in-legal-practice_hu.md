---
layout: post
title:  "MI-eszközök az ügyvédi gyakorlatban: előnyök és buktatók"
date:   2026-12-12 08:00:00 +0200
author: dr. Homoki Péter
image: 20261210_AI_in_legal_practice_control.jpg
tags: 
  - ERA
  - MI az ügyvédi gyakorlatban
  - nagy nyelvi modellek
  - agentikus keretrendszerek
  - ellenőrzés
  - jogi technológia
---

Az ERA (Európai Jogi Akadémia) 2026. december 10-én „[Fundamental Rights and EU Charter-Related Digital Tools](https://www.era.int/event/fundamental-rights-and-eu-charter-related-digital-tools-2/)” címmel webináriumot tartott. Felkértek, hogy tartsak előadást az MI-eszközök ügyvédi gyakorlatban való használatáról, aminek örömmel tettem eleget, mert jó apropó volt arra, hogy egy kicsit új szempontból végiggondoljam, hogy miként lehet az MI eszközök használata feletti irányításról valami hasznosat mondani viszonylag rövid idő alatt. Ez a bejegyzés az eredeti angol nyelvű előadás rövid átirata. Az eredeti diák [itt](/assets/files/20261210_Homoki_Peter_Use_of_AI_in_legal_practice.pdf) érhetők el.

## „Ne adjuk fel az irányítást pusztán a kényelem kedvéért!”

Kezdjük néhány egyszerű válasszal az előadást: a nagy nyelvi modellek (LLM-ek) képességeinek bámulatos fejlődése sokoldalú, valós előnyökkel jár számos területen. Segíthetnek abban, hogy jobb minőségű munkát végezzünk: pontosabban, átfogóbban, gyorsabban vagy olcsóbban, legyen szó kutatásról, elemzésről, szövegezésről vagy az ügyfelek igényeinek kiszolgálásáról.

A tanulást is gyorsíthatják: áttekinthetővé teszik a nehézkes tananyagokat is, elvégzik helyettünk a kritikai olvasás egy részét, így hamarabb juthatunk el oda, hogy „már csak” meg kelljen tanulnunk a megbízható tananyagot.

Segíthetnek az illusztrációk, memóriakártyák elkészítésében, és sok olyan apró, időrabló tevékenységben, aminek egyébként semmi köze a jogi tudásunkhoz, például egy szöveg adott formátumra igazításában vagy a mindennapi informatikai gondjaink megoldásában.

Ezek a sokoldalú eszközök tehát sok területen segíthetnek. A kockázatok azonban legalább ugyanilyen fontosak. Elveszíthetjük az irányítást egy adott jogi tevékenység felett (a kutatás, a tervezet, az ügyfélkapcsolat terén), sőt az egész gyakorlatunk és a jó hírnevünk felett is. Ráadásul ezekre a nehézségekre nincs egyetlen megoldás. Nem egy meghatározott MI-eszközkészletet használunk, hanem sok, eredetében, funkciójában és hátterében is nagyon eltérő eszközt. Az *irányítást* tehát nem tudjuk egységesen mérni, és harmadik fél sem tudja helyettünk biztosítani.

Az irányítás (kontroll) megtartása azon múlik elsősorban, hogy mennyire értjük, mit is csinál az eszköz:

- mit várhatunk tőle,
- mikor működik megbízhatóan, azt téve, amit szeretnénk, és hogyan vesszük észre, ha hibázik,
- hol vannak az eszköz korlátai.

Ahhoz, hogy megtartsuk a kontrollt, a lehető legjobban meg kell ismernünk az eszközeinket. Tekintsük át nagy vonalakban a ma elérhető MI-alapú eszközöket.

## LLM-ek, ágensek, „hámok” és agentikus keretrendszerek

Az LLM egy autoregresszív, Transformer-architektúrájú neurális hálózat. Ez a „varázslatos rész”: azáltal, hogy a bemenetből és a saját korábbi kimenetéből szöveget állít elő, hosszú időn át képes olyan pontos döntéseket hozni, ami nagyon meggyőzően utánozza az emberi intelligenciát.

A ciklus (*loop*) végrehajtja az LLM döntéseit, de az LLM dönti el, hogy az eredeti kérés megválaszolásához szüksége van-e újabb eszközhívásra, vagy már kiadhatja a végső választ.

Az LLM, a ciklus és az LLM által hívott eszközök együtt alkotják az *agentikus keretrendszert*. Ebben az értelemben a „hámot” (*harness*) az agentikus keretrendszernek az LLM-et kiszolgáló része alkotja. Fő feladata, hogy biztosítsa azt a programokra épülő hátteret, amellyel az LLM már pontosan tud együtt dolgozni. A harness az LLM hagyományos, szoftveres segítője, az agentikus keretrendszer pedig e két különböző rész egysége. (Sokan a harness-t és az agentikus keretrendszert szinonimaként használják.)

![LLM-ek, ágensek, hámok és agentikus keretrendszerek](/assets/images/original/20261210_AI_legal_dia03.png){:class="img-responsive slide"}

## Hogyan segítik az LLM-ek az MI-eszközöket?

### Meglévő eszközök LLM-funkciókkal

Mivel az ügyvédek sokféle eszközt használnak, érdemes őket egy jól látható jellemző alapján rögtön megkülönböztetni: mi volt az eszköz eredeti célja? (1) Egy meglévő funkciót javít LLM segítségével, vagy (2) a fő feladata elsődlegesen már az, hogy minél hatékonyabban használhassuk az LLM-eket?

Sok eszközben az LLM ugyanis csak egy kiegészítés, amely a meglévő funkciókat javítja. Az eszköz előállítója talán nem is jelzi, hogy az eszköz éppen LLM-et használ. Ilyen eszközök esetén az LLM gyorsabbá teheti a meglévő funkciókat, vagy alaposabbá a jogi kutatást pl. a szinonimák, a rangsorolás, a szűrés vagy az összefoglalók révén. Egy ügykezelő rendszerben időrendet készíthet a dokumentumokból, és adatokat nyerhet ki az ügyiratokból, beadványtervezetet készíthet és így tovább.

A gond az, hogyan kapcsolódnak ezek a különböző eszközök egymáshoz és a jogász által használt adatokhoz. Minden eszköz kiadója szeretné megszerezni a másik kiadó piacát, és nem fogják egymást segíteni az integrációban. Ez nem kellene azonban, hogy a jogász gondja legyen. A legátfogóbb eszközre van szükségünk: olyanra, amely minden lehetséges kontextushoz hozzáfér, ha mi ezt szeretnénk, például az e-mailekhez, egyes fájlokhoz, időkimutatásokhoz, ügyadatokhoz, számlázási adatokhoz. Minél sokoldalúbbak az LLM-ek, annál több értelme van annak, hogy a szövegkörnyezet minden releváns részét megadhassuk. Ennek biztonságosan és megbízhatóan, a saját döntésünk alapján és az adott feladathoz igazodva kell történnie. Nem jó, ha az ember drága idejét használják fel arra, hogy az integrációt biztosítsa azáltal, hogy kézzel az egyik eszközből a másikba másolgatunk.

![Meglévő eszközök LLM-funkciókkal: integráció és kontextus](/assets/images/original/20261210_AI_legal_dia04.png){:class="img-responsive slide"}

### Az MI mint réteg minden munka felett

Az MI mára sokkal több lett, mint csak egyes eszközök kiegészítő funkciója. Olyan képességgé vált, amelyet minden munkafolyamatba be kell építeni, mert nagyon sok munkafolyamat profitálhat a megbízható LLM-ek használatából. Hogy az MI-t hogyan kell integrálni, az LLM-eket hogyan kell támogatni, az viszont munkafolyamatonként nagyon eltérő.

Az 1950-es évektől kezdve már a számítógépeknek operációs rendszerekre volt szükségük ahhoz, hogy elterjedjenek: az erőforrások hatékony, de biztonságos használatához és megosztásához, a virtuális memóriához, a naplózáshoz, a jogosultságokhoz, a közös funkciókhoz és alprogramokhoz. Most az LLM-ekkel és ágensekkel hasonló helyzetben vagyunk: az iparág ugyanezt a hatékony, de biztonságos használatot próbálja kialakítani.

Sok szereplő verseng azért, hogy az ő eszköze legyen a *kiindulópont* egy adott felhasználási céllal, munkatípussal vagy akár hivatással összefüggő eszközök használatához.

![Az MI mint réteg minden munka felett](/assets/images/original/20261210_AI_legal_dia05.png){:class="img-responsive slide"}

### Agentikus keretrendszerek fejlesztőknek, szellemi munkát végzőknek és operációsrendszer-felhasználóknak

Egyes agentikus keretrendszereket, mint a Claude Code, az OpenAI Codex vagy a Google Antigravity, műszakilag jártas felhasználóknak, például programozóknak fejlesztették. Ezeket a sokoldalú eszközöket azonban pl. ügyvédek is használják, főleg ha a saját eszközeiket szeretnék fejlesztgetni, módosítani vagy javítani, vagy ha elakadnak egy műszaki problémával. (Mellékes, de fontos megjegyzés: figyeljünk arra, hogy a szolgáltatások üzleti feltételei korlátozhatják, mit is építhetünk velük. Az Anthropic [üzleti feltételei](https://www.anthropic.com/legal/commercial-terms) például tiltják, hogy a szolgáltatásokat a Claude-del versenyző termék vagy szolgáltatások létrehozására, nyújtására használjuk (D.4. pont) ... kérdés, hogy mit szól majd ehhez a versenyjog, ha egyre univerzálisabban használjuk az ilyen keretrendszereket.)

Más agentikus keretrendszerek viszont más felhasználókra összpontosítanak, például a szellemi munkát végzőkre vagy a hétköznapi felhasználókra. Ezek már kevesebb műszaki részletet mutatnak, mert éppen a kevésbé műszaki beállítottságú felhasználóknak szánták őket, elősegítendő, hogy ők jobban koncentrálhassanak azokra a rétegekre, amelyekkel általában foglalkoznak: az információra és a tudásra, a szövegezésre és a kutatásra. Ilyen a Claude (nem a Code-os változat) vagy a ChatGPT. Ennek azonban van ára: nem tudjuk a ténylegesen futó műszaki folyamatot irányítani. Nem feltétlenül látjuk a részleteket: a keretrendszer maga dönti el, hogy pl. alágensek futnak-e majd, és mi az ágensek tényleges feladata (promptja), mi számít hibának és így tovább.

Ugyanígy az operációs rendszerek kiadói is szeretnék maguknak megszerezni ezt az új réteget, ami a modellek és a felhasználók között nő, és kiterjeszteni a meglévő befolyásukat. Új funkciókat kínálnak, mint a Copilot, amely minden irodai munkában is segíteni próbál, vagy fejlett, beépített operációsrendszer-funkciókat nyújtanak, mint a szemantikus keresés vagy a képernyőtartalom átirata.

![Agentikus keretrendszerek célközönség szerint](/assets/images/original/20261210_AI_legal_dia06.png){:class="img-responsive slide"}

### Jogászoknak szánt és teljesen helyi agentikus keretrendszerek

Vannak kifejezetten a jogi hivatásra szakosodott agentikus keretrendszerek is, mint a Harvey vagy a Legora. Ezek kifejezetten az ügyvédi tevékenységet végzők számára szükséges eszközöket próbálják kínálni, például áttekintő táblázatokat, Word-bővítményeket és jogi adatbázis-hozzáférést.

A kérdés: megéri-e ilyen terméket használni az ügyvédek számára? Ellen tudnak-e állni az ilyen szakmaspecifikus keretrendszerek fejlesztői a frontier-modellek fejlesztői, az operációsrendszer-kiadók, a jogi adatbázisok kiadói és a praxiskezelő szoftverek kiadói folyamatos támadásának?

Egyes ügyvédi munkához pedig olyan általános eszközökre lesz szükség, amelyek azt biztosítják, hogy semmilyen adat ne hagyja el az ügyvéd által ellenőrzött, helyi környezetet. Az eddig felsorolt népszerű agentikus keretrendszerek többsége azonban nem így működik, ezért az ügyvédnek egy további agentikus keretrendszerre is szüksége lehet, amelyben a keretrendszer által hívott összes eszköz és adat helyben marad, akár a teljesítmény vagy a hatékonyság rovására is. (Erről lásd a CCBE [technikai útmutatóját az MI-eszközök és -modellek ügyvédi használatáról](https://www.ccbe.eu/fileadmin/speciality_distribution/public/documents/IT_LAW/ITL_Guides_recommendations/EN_ITL_20260327_CCBE-technical-guide-on-the-use-of-AI-tools-and-models-by-lawyers.pdf).)

![Jogászoknak szánt és teljesen helyi keretrendszerek](/assets/images/original/20261210_AI_legal_dia07.png){:class="img-responsive slide"}

## Miért rossz az átláthatóság az eszközök kiadóinak, és miért még rosszabb ezek hiánya a jogászoknak?

Mielőtt a részletekbe mennénk, térjünk vissza a kereskedelmi eszközök átláthatatlanságára. Ahogy mondtam, soha ne cseréljük el tudatosan az irányítást kényelemre: amit nem látunk, azt nem érthetjük meg és nem kontrollálhatjuk. Ha csak a végeredményt látjuk, nem tudhatjuk, milyen lépésekben jutott el hozzá az eszköz, és hol voltak a gyenge pontok. A legtöbb eszköznél csak a készítő tudná megadni a részleteket. Ez viszont versenyhátrány: minél több részletet árul el a kiadó, annál könnyebb lesz másnak lemásolni mindazt, ami az eszközét hasznossá teszi. A marketing is kevésbé hatásos, ha kiderül, hogy az ígért javulás csak egy adott tesztben (benchmarkban) 1%, nem pedig egy "elképesztő teljesítményjavulás".

Emiatt nagyon komoly kérdések megválaszolatlanul maradnak, és pusztán a kiadó márkaneve alapján kellene megbíznunk az eredményekben. Milyen folyamatot követett ténylegesen az LLM, hogy eljusson a megkapott végeredményig? Az adott feladatra az adott jogrendszerben tipikus lépéseket követte-e? Az eredmény előállítása során megközelített-e bármilyen műszaki korlátot, például méretben, az LLM-mel való párbeszédek fordulójának számában, vagy mikor kellett hiányzó adatok alapján dolgoznie? Milyen forrásokat használt? E termékek vagy a kiadók márkanéve önmagában még nem bizonyíték, még nem ugyanaz a súlya, mint egy elismert tudós vagy több évtizede működő jogi kiadó nevének.

![Az átláthatóság hiánya](/assets/images/original/20261210_AI_legal_dia08.png){:class="img-responsive slide"}

## Példa: a „memóriakorlát”, azaz a kontextusablak

Egy példa erejéig hadd térjek ki egy ilyen korlátra, mert később még szükségünk lesz rá. Az LLM egyszerre csak korlátozott mennyiségű szöveggel tud dolgozni: ez az ún. *kontextusablaka*, amelyet tokenben mérünk. A token egy szótöredék. Minden beleszámít ebbe a korlátba: a kérdésünk, a megadott dokumentumok, a modell rejtett gondolatmenete (érvelése, reasoning) és a válasza.

A csúcsmodellek 200.000 és egymillió token közötti kontextusablakot kínálnak, a saját gépünkön futó helyi modellek gyakran csak 32.000–64.000 tokent. Ez azonban nem csak egy felső határ: a minőség már jóval ezen ablak megtelte előtt is kezd leromlani. Ezt hívják „kontextusrothadásnak” (*context rot*). A használt nyelv is számít: ugyanaz a szöveg magyarul nagyjából kétszer annyi tokent fog lefoglalni, mint angolul.

Ha egy feladat nem fér bele a kontextusablakba, az eszköz ritkán fog szólni nekünk. Helyette csak csendesen kihagyja a forrásokat, vagy teljes elolvasás helyett csak összefoglalóból dolgozik. Ezért fontos, hogy minden általunk használt eszköznél ismerjük ezeket a korlátokat.

![Példa: a kontextusablak hossza](/assets/images/original/20261210_AI_legal_dia09.png){:class="img-responsive slide"}

## Determinisztikus és sztochasztikus összetevők

Ahogy láttuk, egy agentikus keretrendszer determinisztikus és sztochasztikus összetevőkből is áll. A determinisztikus eszközök kimenetére többnyire ugyanúgy támaszkodhatunk, ahogy már jogászként negyven éve támaszkodunk a számítógépes szoftverekre, a jogi adatbázisokra és a hivatkozási indexekre. Nem kell feltétlenül megértenünk a műszaki részleteket, hogy értsük, miként születtek az eredmények, mert ezek működése *kiszámítható*. A sztochasztikus összetevőkkel azonban óvatosabbnak kell lennünk: ilyenek az LLM-ek kimenetei, az általuk előállított szövegek. Ezek másfajta "gépek", és megbízhatóságuk sok mindenben hasonlít az ember által írt szövegekhez, de az embertől mégis nagyon különböznek:

1. Megtanultuk, hogy a másik ember nem változik nagyon gyorsan, ezért érdemes sok esetben időt fektetnünk "egymásba": mindketten nyerünk vele. Minél több időt fordítunk valakire, annál jobban megbízhatunk a munkájában. Az LLM-ekre ugyanez nem igaz. A modellfejlesztők lecserélhetik a modelleket, és egy modell kimenete jelentősen megváltozhat a bemenet látszólag jelentéktelen különbségei miatt is.
2. Az LLM-ek másként hibáznak, mint az emberek. Mindkettő hibás eredménye lehet meggyőző, de a jellemző hibáik különböznek, ezért másként lehet őket felismerni is.

Azt is látnunk kell, hogy a determinisztikus és a sztochasztikus közötti határ viszonylagos és képlékeny. A kimenet megbízhatósága függ a konkrét feladat összetettségétől, az eszköz működésétől, és attól is, hogyan fogalmazzuk meg a kérdésünket vagy készítjük elő a bemenetet. Például, ha egy adott jogszabályra hivatkozó összes ítéletet keressük, és csak 20 találatot kapunk, megbízhatunk az eredményben, ha ezután egyenként el tudjuk olvasni a találatokat (feltéve hogy elhisszük, hogy a keresés valóban minden releváns hivatkozást megtalált). Ugyanakkor ha 200 találatot kapunk, azokat a számítógép már helyettünk rangsorolja, így fontos, hogy értsük a rangsorolás módját.

![Determinisztikus és sztochasztikus összetevők](/assets/images/original/20261210_AI_legal_dia10.png){:class="img-responsive slide"}

## Ellenőrzési terv

Az ellenőrzésre fordított erőfeszítésünknek a kockázattal kell arányosnak lennie, nem a ráfordított idővel. Nagy kockázatú ügyekben el kell fogadnunk, hogy az LLM-mel támogatott előállítás az emberi ellenőrzéssel együtt több időt vehet igénybe, mint ha az egész munkát kezdettől fogva egy tapasztalt ember végezné. Különösen igaz ez az olyan új feladattípusoknál, ahol még nincs elég tapasztalatunk az adott típusú LLM-alapú eredményekkel.

Szükség lesz arra, hogy előre elkészítsünk egy részletes végrehajtási és ellenőrzési tervet. Ha még sosem tettünk ilyet, az első alkalommal több időt kell a munkafolyamat kutatására, tervezésére és elemzésére fordítanunk, mint amennyit egy ember a feladat „szokásos” elvégzésére fordítana. Ráadásul azt is el kell érnünk, hogy az LLM ne csak a végeredményt, a kimenetet adja meg, hanem nyújtson betekintést a gondolatmenetébe, hogy milyen feltételezésekkel és forrásokkal dolgozott. Ezt biztosíthatja maga a kimenet, vagy az LLM-et hívó eszköz által készített külön napló is. Fontos, hogy legalább a forrásokat és a kimenet mögötti üzleti logikát ellenőrizni tudjuk. Eddig az ügyvédeknek, jogtanácsosoknak nem kellett a munkájuk megkezdése előtt egy részletes kockázat- vagy veszélyelemzést végezniük, nem kellett egyfajta HACCP-terv, amilyet ma inkább az élelmiszer-biztonság területén látunk. A jövőben azonban lehet, hogy erre szükség lesz. Új ellenőrzési pontokat kell beépítenünk a munkafolyamatainkba, és részletesen ki kell vizsgálnunk, hogy mi okozhatta a hibás válaszokat.

Kevésbé kritikus esetekben elég lehet szúrópróbaszerűen is ellenőrizni a kimeneteket. Természetesen több ellenőrzésre van ott szükség, ahol a hibákat nehezebb észrevenni. Ha az eszközünkből vagy a modellből egy újabb verzió jön ki, az ellenőrzéseket és felméréseket újból el kell végeznünk, és meg kell tudnunk mondani, hogy mit jelent az, ha az ellenőrzés negatív eredménnyel jár (például ez esetben a teljes kimenetet tételesen át kell néznünk, némi elemzéssel).

![Ellenőrzési terv](/assets/images/original/20261210_AI_legal_dia11.png){:class="img-responsive slide"}

## Az agentikus munka jogi építőelemei és a hiányzó részletek

Nézzük meg, hogy milyen alapvető építőelemekkel találkozhatunk a jogászoknak írt agentikus keretrendszerek esetén. (Ez a lista inkább illusztráció, példálózó jellegű, nem az elméleti vagy gyakorlati teljesség igényével készült.)

1. **OLVAS (READ):** az építőelem feladata, hogy a megkapott forrásdokumentumokat olyan formára alakítsa, amelyet az LLM hatékonyan tud olvasni, stabil belső hivatkozási pontokkal (például oldal, bekezdés, cella). Ez az építőelem nagyrészt determinisztikus jellegű, de egyes részei, például a szövegréteg nélküli PDF-ek optikai karakterfelismerése, nagyon összetetté (és sztochasztikus jellegűvé) teheti az építőelemet. Egyes eszközöknél ennek az építőelemnek a feladata például az, hogy a rosszul szkennelt dokumentumokat és a kézírást is megbízható szöveggé alakítsa ahhoz, hogy az LLM be tudja olvasni. A táblázatokat is jól kell tudnia kezelni, pontos hivatkozásokkal kell szöveggé alakítania, és jeleznie kell, ha valamilyen szöveget nem tudott volna elolvasni (ahelyett hogy egyszerűen figyelmen kívül hagyja az ilyen szövegeket).
2. **KERES (FIND):** Ez az építőelem az információ-visszakeresés funkcióját biztosítja az LLM számára. Megtalálja, visszakeresi a releváns anyagokat, legyen az akár az ügyvédi iroda dokumentumkezelő rendszere, vagy egy jogi adatbázis. A kimenete a legtöbb esetben kiszámítható, de összetettebb kereséseknél (például több százezer dokumentumot tartalmazó adatkészletben vagy érvelés alapú visszakeresésnél) a felhasználónak már értenie kell, hogy miként is működik a keresés, és ismernie kell a jogi adatbázis-előfizetések korlátait vagy a források elérhetetlenségét.
3. **SZÖVEGEZ (DRAFT):** itt tudják igazán megmutatni az LLM-ek, hogy mit tudnak: utasítások, a megadott tények és minták alapján egy szöveget állítanak elő. Egy szövegszerkesztőben működve megbízhatóan kell tudnia olvasni és írni a változáskövetést és a megjegyzéseket is. Ez a keretrendszer leginkább sztochasztikus építőeleme.
4. **MINDEN TÉTELT MEGKÉRDEZ (ASK EACH ITEM, más néven „RÁCS/GRID”):** ez az építőelem egy-egy modellhívással végigvizsgálja a megadott szöveghalmaz összes tételét, és minden tétel esetén ugyanazt a rögzített kérdéssort teszi fel (pl. ha az adott megoldásban egy tétel egy egész dokumentum, akkor az adott dokumentumra vonatkozó összes kérdést egy fordulóban bemenetként megkapja az LLM). Ezt követően minden tételre külön, strukturált választ ad az LLM. Ez a jogi agentikus keretrendszerek jellegzetes építőeleme, mert nagyon széles körben használják, és a kimenetét gyakran táblázatban jelenítik meg: itt a sorok jelentik az egyes tételeket, és az oszlopok a kérdéseket. Használják például dokumentumok átvilágítására (*due diligence*) vagy egy szerződéstömeg áttekintésénél (ahol egy tétel egy dokumentum, és minden oszlop egy kinyerendő kérdés vagy keresendő kikötés), használják a szerződéskötési útmutatóknak (*playbook*) való megfelelés szerinti áttekintésekre (ahol minden tétel a szerződés egy-egy rendelkezése, minden oszlop egy elfogadható vagy el nem fogadható rendelkezést leíró szabály), valamint időrendek készítésénél (minden sor egy dokumentum, minden oszlop egy dátum vagy esemény).
5. **ÖSSZEGEZ (COMBINE):** nagyon hasonló a SZÖVEGEZ elemhez, de ez a rövidebb bemenetek szélesebb körével dolgozik, nem pedig teljes dokumentumokkal. Fő célja, hogy strukturált korábbi eredményekből emlékeztetőt vagy választ állítson össze. A SZÖVEGEZ elemmel szemben korábban kinyert információkkal dolgozik, például a MINDEN TÉTELT MEGKÉRDEZ eredményeivel. Ez nagyon fontos képesség ahhoz, hogy meggyőzőnek látszó kimenetet hozzunk létre egy olyan hatalmas dokumentumhalmazból, amely egyébként nem férne bele egyszerre az LLM memóriájába. A megbízhatósága kritikus.
6. **ELLENŐRIZ (CHECK):** egyetlen feladata, hogy megerősítse egy másik építőelem (például a SZÖVEGEZ, a MINDEN TÉTELT MEGKÉRDEZ vagy az ÖSSZEGEZ) kimenetében szereplő idézeteket. A jogi agentikus keretrendszer egyik legfontosabb eleme, ezért az építőelemnek determinisztikus biztosítékokra, programokra kell, hogy épüljön, nem pedig az LLM újbóli megkérdezésére. Például az, hogy egy idézett szöveg valóban létezik-e, azt egy hagyományos szoftvernek, mondjuk egy reguláris keresőkifejezésnek kell ellenőriznie, nem egy LLM ítéletének.
7. **TERVEZ (PLAN):** az építőelem eldönti, melyik építőelemet milyen sorrendben kell futtatni, és mit kell ellenőrizni ahhoz, hogy az eredeti kérés megbízhatóan teljesüljön. Képesnek kell lennie arra is, hogy szükség esetén megerősítést és pontosítást kérjen az embertől, és segítenie kell abban, hogy az ember megtarthassa az említett kontrollt.

![Hét jogi építőelem](/assets/images/original/20261210_AI_legal_dia12.png){:class="img-responsive slide"}

![MINDEN TÉTELT MEGKÉRDEZ: a „RÁCS”](/assets/images/original/20261210_AI_legal_dia13.png){:class="img-responsive slide"}

A gond az, hogy a kifejezetten ügyvédeknek kiadott agentikus keretrendszerek az átláthatóság versenykockázatai miatt nem árulják el ezeket a részleteket. Nem tudhatjuk, miként végzik a karakterfelismerést, milyen szöveget nem tudtak kinyerni, mekkora a "kontextusrothadás" esélye, túllépte-e a tokenek száma a kontextusablakot (a bemenetben vagy a kimenetben), és ami a legfontosabb, hogyan működnek a hivatkozás- és idézetellenőrző mechanizmusaik. Ezt a kimenetükből nekünk kell kiderítenünk, és magunknak kell értékelnünk az eredményeket.

## Emberi módszerek az eredmények ellenőrzésére

Az agentikus keretrendszerek kimenetének ellenőrzésére azonban minden embernek ki kell alakítania a saját gyakorlatát. Ezek a lépések nem függhetnek egy LLM döntésétől: ezeket mi magunk tesszük meg és teljes mértékben mi irányítjuk, ellensúlyozzuk vele a legtöbb jogi agentikus keretrendszer átláthatatlan működését.

Meg kell őriznünk a létrehozáshoz és az ellenőrzéshez bevált *promptokat*, az összes tanulsággal, akár egyfajta naplót vezetve. Ahhoz, hogy egy dokumentumot megbízhatóan ellenőrizhessünk, érdemes előre *ellenőrző listákat* készítenünk, akár a következő lépés bemenetéül szolgál a dokumentum, akár egy feladat végeredménye. Ezek a listák rögzíthetik azt, hogy bizonyos adatok szerepelnek-e az adott dokumentumban, vagy abból éppen hiányoznak. Idővel az elemzések és tapasztalatok alapján *közvetlen teszteket* és közvetett *közelítő módszereket* is kialakíthatunk arra, hogy jobban megértsük, miként is állítják elő ezek az eszközök az egyes eredményeket, akkor is, ha a működésük nagy része továbbra is átláthatatlan marad. Ki kell derítenünk a működés fontos paramétereit, például azt, hogy az egyes építőelemek mekkora dokumentumot is tudnak megbízhatóan kezelni. Ha a dokumentum meghaladja a már korábban említett kontextusablakot, az eszköz lehet, hogy csendben a teljes dokumentum elolvasása helyett csak azokat az információkat nyeri ki, amelyeket a promptunk szempontjából relevánsnak gondol, és erről a huszárvágásról nem is fogunk tudni. Ezért kell, hogy az agentikus keretrendszerek köré prompt- és kimenetmintákat, valamint teljes munkafolyamatokat építsünk, és ezáltal kicsit átláthatóbbá tegyük a működésüket.

## Összegzés

Az LLM-ek segítségével sokkal több dokumentumot és információt tudunk feldolgozni, mint pusztán determinisztikus eszközökkel, de ezek az új képességek új kihívásokat is jelentenek. Néhány tucat dokumentum átolvasása helyett az ügyvédi tevékenységet végzőktől száz vagy ezer dokumentum feldolgozását várják majd el, és ehhez egészen más tudásra lesz szükségünk. Már nem olvasunk el minden információt: egy sokkal nagyobb halmazból kell megbízhatóan kibányásznunk az értékes részeket. Mindez pedig átalakítja az eszközök hatékony használatához szükséges tudást is, a dokumentumokkal való munkánkat és az eszközkészletünket.

![Összegzés: ne cseréljük el a kontrollt a kényelemre!](/assets/images/original/20261210_AI_legal_dia15.png){:class="img-responsive slide"}

Remélem, sikerült megmutatnom, miért elengedhetetlen a munkánkhoz, hogy képesek legyünk ezen sokkal erősebb eszközök felett is megtartani az irányítást.
