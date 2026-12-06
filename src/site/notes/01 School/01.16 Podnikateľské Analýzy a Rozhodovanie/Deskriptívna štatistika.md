---
{"dg-publish":true,"permalink":"/01-school/01-16-podnikatelske-analyzy-a-rozhodovanie/deskriptivna-statistika/","tags":["year3","winterSemester","uniPAaR"],"dg-note-properties":{"Date":"2026-09-30","Schoolyear":3,"Semester":"Winter","Class":"Business Analytics and Decision Making","tags":["year3","winterSemester","uniPAaR"]}}
---

Predstavuje postupy, ktoré sumarizujú a opisujú údaje a umožňujú ich prehľadnú prezentáciu, vďaka čomu sú dáta zrozumiteľnejšie.

Pomáha lepšie pochopiť konkrétny súbor údajov a identifikovať jeho základné prvky a vzťahy.

Prínos deskriptívnej štatistiky je najmä v tom, že umožňuje zhrnúť údaje:
- Pomocou jednoduchých kvantitatívnych ukazovateľov (*napríklad percentá a priemery*)
- Pomocou vizuálnych súhrnov (*napríklad histogramy, krabicové grafy*)

> [!example] Kedy deskriptívna štatistika pomáha odpovedať na otázky
> - Aká je typická hodnota objednávky? - **Priemer**
> - Ktoré produkty/kategórie sa predávajú najčastejšie? - **Modus**
> - Sú tržby stabilne alebo veľmi kolíšu? - **Rozptyl**
> - Máme extrémne objednávky? (*VIP/veľkoobchod/chyba*) - **BoxPlot**

# Význam deskriptívnej štatistiky v marketingu
**Zhrnutie dát**: priemerné nákupy, medián, Rozptyl a frekvencie
**Segmentácia trhu**: vek, príjem, lokalita a preferencie zákazníkov
**Identifikácia trendov** a nákupných vzorcov, sledovanie KPI
**Výber cieľovej skupiny** a podpora marketingového plánovania

> [!example] Príklad
> Porovnávanie správania jednotlivých segmentov e-shopu

# Základné skupiny charakteristík
1. **Charakteristiky polohy**
	- Kde je “*stred*”
	- Napríklad typická hodnota nákupného košíka e-shopu
2. **Charakteristiky variability**
	- "*ako veľmi to lieta*"
	- Napríklad kolísanie denných tržieb
3. **Charakteristiky šikmosti**
	- Kam ide "*chvost*"
	- Napríklad väčšina košíkov malá, pár veľmi veľkých
4. **Charakteristiky špicatosti**
	- Ako často sú "*extrémy*"
	- Napríklad občasné extrémne nákupy počas akcie

## Charakteristiky polohy - priemer
1. **Aritmetický priemer**
	- Súčet všetkých hodnôt delený ich počtom
	- Napríklad priemerná hodnota objednávky za týždeň v e-shope
2. **Vážený aritmetický priemer**
	- Zohľadňuje rozdielnu dôležitosť alebo početnosť jednotlivých hodnôt
	- Je užitočný, keď jednotlivé pozorovania nemajú rovnakú váhu
	- Napríklad priemerná cena predaného produktu pri rôznych predaných množstvách
3. **Geometrický priemer**
	- Vhodný najmä pri finančných ukazovateľoch, súčin hodnôt, kde odmocniteľ predstavuje počet týchto hodnôt
	- Napríklad priemerné tempo rastu tržieb medzi mesiacmi v e-shope
4. **Harmonický priemer**
	- Menšia váha sa priraďuje veľkým hodnotám a veľká váha malým hodnotám, aby sa hodnoty správne vyvážili
	- Napríklad pri mierach typu "*na jednotku*" (*€/kus, €/100g, kusy/hod*), porovnanie výhodnosti balení alebo dodávateľov pri pomerových ukazovateľoch

## Charakteristiky polohy - medián
- Medián je hodnota v strede usporiadaného súboru
- Rozdelí data na 2 polovice
- **Je odolnejší voči extrémom**

> [!example] Príklad
> Medián hodnoty košíka - typická objednávka bežného zákazníka
> Medián je presne v strede, polovica objednávok je nižšia a polovica vyššia
> Nastavenie cenových hladín (*doprava zdarma, upsell*): medián často lepšie vystihuje realitu než priemer, je odolnejší voči extrémom
> Manažérske rozhodovanie - nastavenie dopravy zdarma (*napríklad nad 50€*) - porovnám priemer a medián

## Charakteristiky polohy - modus
- Modus je hodnota, ktora sa v súbore vyskytuje najčastejšie
- Podobe ako pri mediáne, modus nie je citlivý na extrémne hodnoty
- Nevýhoda: v súbore sa môže objaviť viac modusov
	- 1 modus -> unimodalny súbor
	- 2 moduly -> bimodálny súbor
	- Viac ako 2 modusy -> multimodálny súbor
- Môže nastať situácia, že modus neexistuje - keď je každá hodnota jedinečná (*nič sa neopakuje*)

> [!example] Príklad
> - Najčastejšie kupovaná kategória
> - Najčastejší spôsob doručenia
> - Najčastejšie zvolená veľkosť alebo farba
> - Skladové zásoby, výber obľúbených produktov, preferované doručenie

## Charakteristiky variability
- Stupeň rôznorodosti, rozptýlenia, kolísania alebo odchýleniu hodnôt od centrálnej hodnoty
- Popisujú ako ďaleko ležia údaje od seba a od priemeru
- Ak bolo cieľom mier polohy merať okolo akej hodnoty sú údaje v štatistickom súbore koncentrované, tak miery variability merajú nakoľko "*husto*" sa tieto hodnoty okolo miery polohy koncentrujú

>[!example]+ Príklad
>Sledovanie kolísania tržieb

### Variačné rozpätie
- Rozdiel medzi najnižšou a najvyššou hodnotou

> [!example] Príklad
> **Denné tržby**: min 800€, max 3400€ -> *rozpätie 2600€*
> **Využitie**: Rýchla kontrola stability, plánovanie kapacita prevádzky, zachytenie extrémov (*anomálií*)

### Kvartilové rozpätie
- Rozdiel medzi horným a dolným kvartilom

> [!example] Príklad
> **IQR hodnoty košíka**: ukáže Rozptyl bežných 50% objednávok
> **IQR = 9€** = stredných 50% objednávok je v *intervale 15-24€*
> 
> Menšie IQR = **stabilnejšie** nákupy
> Väčšie IQR = **väčšia** rôznorodosť

### Rozptyl
- Priemerný štvorcový rozdiel medzi hodnotami údajov a priemerom súboru

### Smerodajná odchýlka
- Vyjadruje, ako ďaleko v priemere ležia hodnoty sledovaného súboru od priemeru

>[!example]+ Príklad
>Priemer hodnoty košíka je 30€, SD je 5€
>- Typická hodnota objednávok je od priemeru približne 5€, teda kolíšu okolo priemeru

### Variačný koeficient
- Vyjadruje podiel smerodajnej odchýlky na priemere, relatívna variabilita v % (*nezávisí od jednotiek znaku v súbore*)

>[!example]+ Príklad
>- Vyjadruje kolísanie v %, napr. umožní porovnávať stabilitu produktov s rôznym priemerom predaja
>- Produkt A: priemer 100ks, SD 20ks -> CV = 20%

### Priemerná absolútna odchýlka
- Vyjadruje priemernú absolútnu vzdialenosť hodnôt od zvolenej strednej hodnoty (*napríklad priemeru alebo mediánu*)

>[!example]+ Príklad
>O koľko € sa denné tržby v priemere odlišujú od priemerných tržieb
>- Na rozdiel od rozptylu sa odchýlky neumocňujú na druhú

### Charakteristika šikmosti
- **Šikmosť** = miera asymetrie sledovaného súboru
- **Koeficient šikmosti** = charakteristika, na základe ktorej mozno určiť asymetriu súboru

Na základe koeficientu šikmosti vieme určiť, aké je rozdelenie dát a aká je vzájomná poloha charakteristík polohy.

- Ak **γ>0**, ide o **kladné** zošikmenie
	- Väčšina hodnôt je nižšia ako priemer
- Ak γ=0, rozdelenie je symetrické a platí priemer = medián = modus
- Ak **γ<0**, ide o **záporné** zošikmenie
	- Väčšina hodnôt je vyššia ako priemer

### Charakteristika špicatosti
- Miera koncentrácie hodnôt v okolo strednej hodnoty
- Čím vyššia je miera koncentrácie, tým je väčšia tendencia hodnôt sústrediť sa okolo aritmetického priemeru
- Špicatosť je štatistická miera používaná na opis rozdelenia a na zistenie, či sa v dátach vyskytujú odľahlé hodnoty

>[!example]+ Príklad
>Počas akcií (*Black Friday*) môže byť viac extrémnych objednávok -> špicatosť rastie

**γ>0** = rozdelenie je špicatejšie ako normálne (*väčšia pravdepodobnosť extrémnych hodnôt*)
**γ=0** = približne normálne rozdelenie
**γ<0** = rozdelenie je plochejšie

# Vizualizácia dát – ďalšie typy grafov
- **Stĺpcový graf** – porovnávanie predaja produktových kategórií
- **Koláčový graf** – podiel segmentov na celku
- **Čiarový graf** – vývoj tržieb alebo návštevnosti v čase
- **Bodový graf** (*scatter plot*) – vzťah medzi reklamnými výdavkami a predajom
- **Histogram** – intervaly početností; boxplot – medián, kvartily a odľahlé hodnoty

# Pravdepodobnosť – základné pojmy
- **Pravdepodobnosť** P(A) vyjadruje mieru možnosti, že nastane jav A: 0 ≤ P(A) ≤ 1
- P(A) = 0: nemožný jav; P(A) = 1: istý jav
- **Klasická definícia**: priaznivé výsledky / všetky rovnako možné výsledky
- **Štatistická definícia**: relatívna početnosť javu pri veľkom počte opakovaní
- **Príklad**: pravdepodobnosť, že návštevník e-shopu uskutoční objednávku

## Náhodný jav a náhodná premenná
- **Náhodný jav**: výsledok nemožno vopred s istotou určiť
- **Deterministický jav**: výsledok je pri známych podmienkach predvídateľný
- **Diskrétna náhodná premenná**: spočítateľné hodnoty – napr. počet nákupov
- **Spojitá náhodná premenná**: hodnoty z intervalu – napr. čas na stránke
- Pri modelovaní sa sledujú **podmienky** a prípadná **nezávislosť pokusov**

## Normálne (Gaussovo) rozdelenie
- **Symetrické zvonovité rozdelenie**; priemer = medián = modus
- Určuje ho stredná hodnota **μ** a smerodajná odchýlka **σ**
- **Empirické pravidlo**: približne 68 % / 95 % / 99,7 % hodnôt leží v intervale ±1σ / ±2σ / ±3σ

## Pravdepodobnosť v marketingovej praxi
- Odhad konverzií a počtu objednávok počas kampane
- Modelovanie návštevnosti a času medzi príchodmi zákazníkov
- Posudzovanie neistoty a rizika pri marketingovom plánovaní
- Deskriptívna štatistika opisuje pozorované dáta, pravdepodobnostné modely opisujú neistotu

>[!example]+ Príklad
>Historické dáta pomáhajú odhadnúť zaťaženie e-shopu počas akcie.