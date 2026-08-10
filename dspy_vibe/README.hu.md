# dspy_vibe — magyar tájékoztató

A `dspy_vibe` egy laza, kötetlen kódolási kérésből strukturált fejlesztői briefet készít, majd ebből levezet egy futtatható `.agent` és egy újrahasználható `.skill` fájlt. A csomag a DSPy-ra épül, viszont működik nyelvi modell nélkül is: az alap konverter determinisztikus, se API-kulcs, se hálózat nem kell hozzá.

Az angol nyelvű, tömör áttekintés a csomag `__init__.py` leírásában és a forrásfájlok dokumentációs szövegeiben olvasható. Ez a dokumentum a teljes, magyar nyelvű használati útmutató.

## Miért van rá szükség

A vibe kódolás lényege a gyors, kötetlen utasítás: „csinálj egy sötét témát a dashboardra, a loginhoz ne nyúlj". Az ilyen kérés természeténél fogva hiányos. Ha közvetlenül egy kódoló ügynöknek adjuk, az ügynök kitalálja a hiányzó felét, majd magabiztosan lekódolja a saját feltételezéseit.

A `dspy_vibe` másképp jár el. A hiányzó döntéseket nem találja ki, hanem rögzíti őket nyitott kérdésként, az alkalmazott feltételezéssel együtt. Így az utasítás résein átlátszik a szándék, mielőtt bárki egyetlen sort is írna egy tévedésre.

Az egész rendszer egyetlen elv köré épül: a kitalálás rosszabb, mint a hiány. Egy vékony brief kevés időt pazarol, egy kitalált követelmény viszont rossz irányba viszi a munkát, ráadásul hivatalosnak látszik közben.

## Telepítés

```bash
git clone https://github.com/Pocomotoxx/promptdspyk
cd promptdspyk
pip install -e .
```

A csomag Python 3.10 és 3.14 között fut. A determinisztikus üzemmódnak nincs további függősége, a nyelvi modelles üzemmód a DSPy szokásos LM-beállítását használja.

## Gyors kezdés a parancssorból

A legegyszerűbb forma, kulcs nélkül:

```bash
python -m dspy_vibe convert "kellene egy sötét téma a dashboardra, a loginhoz ne nyúlj" --out ./out --tools "Read,Edit,Bash"
```

Három fájl keletkezik az `out` könyvtárban:

- `<slug>.spec.md` — a strukturált brief;
- `<slug>.agent` — a végrehajtó ügynök definíciója;
- `<slug>.skill` — az újrahasználható módszer.

A parancs a végén kiírja a bundle minőségi pontszámát és a bizalmi szintet, a blokkoló kérdéseket pedig külön kigyűjti. Blokkoló kérdés az, amelyhez a konverter nem tudott feltételezést rendelni: ezekre választ kell adni, mielőtt a munka elkezdődik.

Nyelvi modellel ugyanez a parancs a `--model` kapcsolóval bővül:

```bash
python -m dspy_vibe convert --file keres.txt --model openai/gpt-4o-mini --format json
```

## A folyamat lépései

A pipeline három, jól elkülönülő szakaszból áll. Mindegyik kimenete tipizált pydantic modell, ezért a nyelvi modell által generált és a determinisztikusan előállított eredmény ugyanazokon a szabályokon megy át. A hibás kimenet a validációnál elakad, nem jut el fájlig.

**1. A brief (`VibeSpec`).** A laza utasításból cél, hatókör, kizárt elemek, megkötések, ellenőrzési móddal ellátott elfogadási kritériumok, kockázatok és nyitott kérdések lesznek. Ez a rendszer magja. Az elfogadási kritériumhoz mindig tartozik egy konkrét ellenőrzési mód, azaz olyasmi, amit valaki tényleg lefuttat vagy megnéz. Ellenőrizhetetlen kritérium nem kritérium, csak kívánság.

**2. Az ügynök (`.agent`).** A brief megmondja, *ki* végzi a munkát: szerep, sorrendbe rakott lépések, korlátok. A kizárt elemek és a kockázatok automatikusan a korlátok közé kerülnek, így az ügynök nem tágíthatja csendben a saját hatókörét. A `--tools` listán kívüli eszközöket a rendszer eldobja, mert olyan eszközt nem ígérhet, amit a gazdakörnyezet nem ad.

**3. A skill (`.skill`).** A brief megmondja, *mi* a módszer, vagyis az a rész, amit a következő hasonló feladatnál is érdemes elővenni: triggerek, eljárás, ellenőrzések és explicit korlátok. A triggerek olyan kifejezések, amelyeket a felhasználó valóban beírna.

## A két kimeneti formátum

Az emitter két formátumot ismer, és mindkettő ugyanazt a validált modellt írja ki, ezért a formátumváltás nem változtat a jelentésen.

- `--format markdown` (alapértelmezett): YAML fejlécet tartalmazó Markdown. Az ügynökgazda-környezetek ezt közvetlenül beolvassák.
- `--format json`: sima adatfájl, programból könnyen feldolgozható.

A már meglévő fájlokat a rendszer nem írja felül, csak a `--overwrite` kapcsolóval. Egy kézzel utólag szerkesztett fájl értékesebb, mint egy friss generálás, ezért a csendes felülírás lenne a legrosszabb kimenet.

## A minőségi metrikák

A metrikák szándékosan gépiek, nyelvi modell nélküliek. Egy modell-bírót rá lehet beszélni a jó pontszámra, egy szkriptet nem. A leglényegesebb közülük a hűség: azt méri, hogy a brief állításai mennyire vezethetők vissza az eredeti utasításra. A hűség szorzóként működik, nem bónuszként. Ha bónusz lenne, a szó szerinti másolás kapná a legjobb pontot, vagyis a leglustább briefet jutalmaznánk. Szorzóként viszont pontosan azt bünteti, amire való: a kitalált hatókört.

A determinisztikus konverter szándékosan nem éri el a teljes pontszámot. Így marad tér, amit egy nyelvi modelles futásnak felül kell múlnia, különben nincs értelme a modell költségének.

## A VS Code kiterjesztés

A `vscode/` könyvtár egy vékony TypeScript réteget tartalmaz ugyanezen konverter fölött. A tényleges munkát a Python csomag végzi, a kiterjesztés csak a szerkesztőhöz köti.

Amit ad:

- **Vibe: Convert selection to brief** — kijelölsz egy laza mondatot vagy egy TODO-t, és briefet kapsz belőle;
- **Vibe: Generate .agent and .skill** — a fájlok a beállított mappákba kerülnek (alapból `.claude/agents` és `.claude/skills`);
- a **nyitott kérdések** a szerkesztő Problems paneljén jelennek meg, a blokkolók figyelmeztetésként. Ez a leghasznosabb rész: a vibe utasítás résein már a kódolás előtt átlátszol;
- a `--context` automatikus kitöltése a munkaterület kézirataiból (package.json, pyproject és társaik alapján felismeri a stacket).

A modellt és az eszközlistát a kiterjesztés beállításai között lehet megadni. A `dspyVibe.model` üresen hagyva a determinisztikus, kulcs nélküli üzemmód fut.

Fordítás és futtatás fejlesztéshez:

```bash
cd vscode
npm install
npm run compile
npm test
```

A kiterjesztés logikája `vscode` import nélküli, ezért egységtesztekkel fedett. Egyetlen integrációs teszt hívja a valódi Python konvertert, és kihagyja magát, ha a csomag nem elérhető.

## Amit a rendszer nem csinál

A `dspy_vibe` nem ír kódot. Briefet és definíciókat állít elő, a tényleges munkát az az ügynök végzi, akinek átadod. A nyitott kérdéseket sem dönti el helyetted, hanem jelenti őket. Ez nem hiányosság, hanem a rendszer legfőbb erénye: a hiányt láthatóvá teszi, ahelyett hogy egy magabiztos tévedéssel elfedné.
