---
{"dg-publish":true,"permalink":"/01-school/01-16-podnikatelske-analyzy-a-rozhodovanie/testovanie-normality-dat/","tags":["year3","winterSemester","uniPAaR"],"dg-note-properties":{"Date":"2026-10-14","Schoolyear":3,"Semester":"Winter","Class":"Business Analytics and Decision Making","tags":["year3","winterSemester","uniPAaR"]}}
---

# 3 otázky pred rozhodnutím
1. Ako vyzerá rozdelenie?
	- Posudzujeme tvar rozdelenia a predpoklady zvoleného modelu. Pomáha nám histogram, Q-Q graf a test normality.
2. Čo znamená neobvyklá hodnota?
	- Hodnota sa výrazne líši od ostatných údajov. Overujeme, či ide o chybu záznamu alebo o skutočnú udalosť
3. Ako presný je nás odhad?
	- Z výberu odhadujeme priemer populácie. Interval Spoľahlivosti doplna tento odhad dolinou a hornou hranicou.

> [!tip]
> **Extrémna hodnota** nemusí byť vždy extrémna. Môžu byť len stredové dáta veľmi husto zoskupené.

*príklad z prezentácie vložiť*

- Normálne rozdelenie má tvar zvona

*Príklad z prezentácie vložiť*

- 68% leží v rozsahu . . .
- . . .

# Šikmosť, špicatosť a z-skóre
- **Šikmosť** opisuje asymetriu rozdelenia
	- Kladná šikmosť znamena dlhší pravý chvost a záporná ľavý
- **Špicatosť** pomáha opísať chvosty rozdelenia
	- Normálne rozdelenie ma hodnotu 0
	- Kladnéhá hodnota poukazuje na ťažšie chvosty
- z = x - x- / s (*upraviť na LaTeX doma*)
	- Vyjadruje . . .

*Príklad z prezentácie vložiť*

- Histogram ukazuje tvar dát

*Príklad z prezentácie vložiť*

- P-P graf
- Porovnávame body s priamkou
- Blízko priamky
	- . . .
- Pravidelne zakrivenie
	- . . .

# Test normality
- Nulová hypotéza H0: Populácia má normálne rozdelenie
- Alternatívna hypotéza H1: Rozdelenie sa od normality odlišuje

**p < O.O5**
H0 zamietavé pri hladine významnosti *alfa = 0.05*.

**p >= 0.05**
H0 nezamietame. Výsledok este nepreukazuje normalitu.

## Ako čítať testy normality
**Shapirov-Wilkov test**
Porovnáva usporiadané hodnoty s normálnym modelom. SPSS zobrazuje štatistiku W, veľkosť výberu v stĺpci df a p-hodnotu v stĺpci Sig.

**Kolmogorovov-Smirnovov test**
Posudzuje rozdiel medzi empirickou a teoretickou distribučnou funkciou. SPSS používa Lillieforsovu korekciu pri odhade parametrov z dát.

**Hladina významnosti a p-hodnota**
. . .

## SPSS: kde nájdeme test normality
1. Analyse > Descrpitive Statistics > Explore
	- Skúmanú premennú presunieme do Dependant list.
	- . . .
2. Plots
	- . . .
3. Continue a OK
	- . . .

## SPSS výsledok: normalitu zamietame
- *Príklad z prezentácie vložiť*

### Test sa dopĺňa grafom
**Malý výber**
Test má nižšiu silu. Nevýznamné p nemusí zachytiť nenormalitu.

**Veľký výber**
Test má vyššiu silu. Významné p môže zachytiť malý rozdiel.

> [!info]
> Pri rozdielnych skupinách skúmame každú skupinu zvlášť

### Normalita závisí od analytickej úlohy
**Porovnávaie skupín**
Rozdelenie posudzujeme v jednotlivých skupinách. Spojenie skupín s rozdielnymi priemermi môže vytvoriť viac vrcholov v spoločnom histograme.

**Regresia a rezíduá**
Predpoklad normality sa týka chýb . . .

### Možnosti pri nemenných dátach
**Transformácia premennej**
Pri klasických a pravostranné šikmých dátach možno zvážiť logaritmu. Rovnakú funkciu pouzijeme na všetky hodnoty. Mení sa mierka aj interpretácia výsledku.

**Roustný alebo neparametrický postup**
Metódu vyberieme podla otázky a typu dat. Napríkad medián je menej citlivý na extrém než priemer. Neparametrické testy tiež majú vlastne predpoklady.

**Bootstrap ako doplnková možnosť**
Opakovane vyberáme vzorky s opakovaním . . .

> [!important]
> Extrémna hodnota **nemusí byt chyba**
> 
> **25 minút**
> Jedna objednávka trvala dlhšie
> 
> **Chyba záznamu?**
> Napríklad sekundy zadané ako minuty, preklep alebo duplicitný záznam. Opravu opierame o pôvodný údaj.
> 
> **Skutočný problém?**
> Napríklad výpadok systému alebo zložitá reklamácia. Takáto hodnota moze odhaliť prevádzkové riziko.
> 
> *Najprv treba overiť dôvod, až potom sa vyberie ďalší postup*

# IQR označí podozrivé hodnoty
- . . .

# Grubbsov test
- Preverí jednu hodnotu
- G = vzdialenosť od priemeru / smerodajná odchýlka

# Porovnanie testov extrémnych hodnôt
**Grubbsov test**
Testuje jednu odľahlo hodnotu v približne normálnom . . .

# Čo robíme s odľahlou hodnotou
1. **Overíme záznam**
	- Pri preukázanej chybe opravíme hodnotu podla pôvodného záznamu. Každú opravu a dôvod zmeny zaznamenáme
2. **Posúdime význam udalosti**
	- Ak udalosť patrí do skukmanej populácie, jej odstránenie moze podhodnotiť . . .
3. **Porovnáme výsledky**

# Priemer je odhad, ktorý má neistotu
Výberový priemer je bodový odhad priemeru všetkých objednávok . . .

## Čo znamená 95% spoľahlivosť?
Pri opakovanom náhodnom výbere by približne 95 zo 100 takto vypočítaných intervalov zachytilo skutočný priemer. . . .

# Smerodajná odchýlka a chyba priemeru
**Smerodajná odchýlka s**
Opisuje rozptýlenie jednotlivých hodnôt ako priemeru. V našom súbore s = 3.74 min. . . .

## Jedna objednávka zmení celý odhad
*Príklad z prezentácie*

## Čo mení šírku intervalu?
**Veľkosť výberu N**
Pri rovnakom . . .

## SPSS: Kde nájdeme interval priemeru
Analyse > . . .

### Základný postup
1. **Pozrieme sa na grafy**
	- Skontrolujeme histogram, P-P graf, Q-Q graf a boxplot. Posúdime symetriu, chvosty a podozrivé . . .
2. **Preveríme výsledky a extrémy**
	- . . .
3. **Uvedieme odhad aj jeho neistotu**
	- . . .