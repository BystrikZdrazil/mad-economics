---
{"dg-publish":true,"permalink":"/01-school/01-16-podnikatelske-analyzy-a-rozhodovanie/formulacia-a-postup-testovania-hypotez/","tags":["year3","winterSemester","uniPAaR"],"dg-note-properties":{"Date":"2026-10-07","Schoolyear":3,"Semester":"Winter","Class":"Business Analytics and Decision Making","tags":["year3","winterSemester","uniPAaR"]}}
---

**Hypotéza** je tvrdenie alebo predpoklad, vyjadrujúci našu predstavu. Formulácia problému, ktorý sa má overiť štatistickými testami.

1. **Východisková hypotéza**
	- Založená na literatúre
	- Potvrdzuje predpokladaný výsledok
2. **Pracovná hypotéza**
	- Predpoklad pre ďalšie hypotézy
3. **Štatistická hypotéza**
	- Číselný predpoklad, o parametroch
	- Na základe dát je zamietnutá alebo potvrdená

# Nulová hypotéza (*H0*)
- Stav "*bez zmeny*"
- Zhoda, rovnosť

# Alternatívna hypotéza (*H1*)
- **Popiera H0**, platí, ak neplatí H0
- **Dvojstranná**: H1 : 0 != 0
- **Pravostranná**: H1 : 0 > 0
- **Ľavostranná**: H1 : 0 < 0

# 5 podmienok správnej hypotézy
1. **Overiteľnosť faktami**
2. **Vedecká konzistencia**
	- Nenarúša potvrdené zistenia
3. **Jeden vzťah**
	- Vyjadruje len jednu závislosť
4. **Predvída nové vzťahy**
	- Odhaľuje nové súvislosti
5. **Jasná formulácia**
	- Jednoznačná a zrozumiteľná

# Postup testovania hypotéz
1. Formulácia problému
2. Stanovenie H0 a H1
3. Voľba hladiny významnosti
	- Bežne okolo **0.05**, **0.1**, **0.01**
4. Získanie výberového súboru
5. Výber testovanej štatistiky
	- Na základe hypotézy
6. Výpočet testovacej štatistiky
7. Rozhodnutie (*prijatie / zamietnutie*)
8. Formulácia výsledkov

# Chyby pri rozhodovaní
**Chyba 1. druhu**
- Zamietame H0, hoci v skutočnosti platí

**Chyba 2. druhu**
- Prijímame H0, hoci v skutočnosti neplatí

# Pravidlo rozhodovania: P-hodnota (*Sig.*)
- Najnižšia hladina významnosti, pri ktorej zamietame H0

## Porovnanie P-hodnoty a alfy
- Ak p ≤ α (*napr. 0.05*): zamietame H0 – štatisticky významný rozdiel
- Ak p > α: prijímame H0 – rozdiel nie je významný

# Testy pre strednú hodnotu

## Z-test (*Známa sigma*)

![Pasted image 20261021174617.png](/img/user/06%20Images/Pasted%20image%2020261021174617.png)

## T-test (*Neznáma sigma*)

![Pasted image 20261021174632.png](/img/user/06%20Images/Pasted%20image%2020261021174632.png)

## Test rozptylu (*Variance*)

![Pasted image 20261021174641.png](/img/user/06%20Images/Pasted%20image%2020261021174641.png)

## Test rozdielu (*Proportion*)

![Pasted image 20261021174649.png](/img/user/06%20Images/Pasted%20image%2020261021174649.png)

# Intervaly spoľahlivosti
Odhad, ktorý s pravdepodobnosťou 1-a (*95%*) obsahuje skutočnú hodnotu parametra.

Ak interval neobsahuje testovanú hodnotu, potom H0 zamietame

![Pasted image 20261021174707.png](/img/user/06%20Images/Pasted%20image%2020261021174707.png)

## SPSS - One-Sample T-Test
- *Je priemerný vek respondentov 28 rokov?*
- 0.157 > 0.05 -> Prijímame H0
	- Vek je štatisticky zhodný s 28 rokmi

![Pasted image 20261021174721.png](/img/user/06%20Images/Pasted%20image%2020261021174721.png)

## SPSS - Independent-Samples T-Test
- *Líši sa vek žien z mesta a z dediny?*
- 0.432 > 0.05 -> Rozptyly sú rovnaké (*Equal variances assumed*)
- 0.132 > 0.05 -> Prijímame H0

![Pasted image 20261021174733.png](/img/user/06%20Images/Pasted%20image%2020261021174733.png)

## SPSS - ANOVA (*One-Way*)
- *Je vek rovnaký pre všetky 3+ kategórie vzdelania?*
- 0.001 <= 0.01 -> Zamietame H0
	- Aspoň jedna kategória má odlišný priemer

![Pasted image 20261021174805.png](/img/user/06%20Images/Pasted%20image%2020261021174805.png)

### ANOVA: Optimalizácia rozpočtu medzi kanálmi
- **Situácia**: Firma investuje rovnakú sumu do reklamy na štyroch platformách: Facebook, Google Ads, TikTok a LinkedIn.
- **Hypotéza (*H0*)**: Priemerná hodnota objednávky (*AOV*) je na všetkých platformách rovnaká.
- **Dáta**: Po mesiaci máte priemerné nákupy od 500 zákazníkov z každého zdroja.
- **Marketingový prínos**: Ak ANOVA ukáže významné rozdiely (*p < 0,05*), následný post-hoc test vám povie, ktorý kanál prináša najhodnotnejších klientov. Môžete tak presunúť rozpočet z neefektívnych platforiem tam, kde je AOV najvyššia.

### T-test: Personalizácia vs. Generický obsah
- **Situácia**: Chcete zistiť, či pridanie mena zákazníka do predmetu e-mailu skutočne zvyšuje tržby.
- **Metóda**: Rozdelíte databázu na dve náhodné polovice (*A: s menom, B: bez mena*).
- **Hypotéza (*H0*)**: Personalizované a generické e-maily generujú rovnaký priemerný výnos.
- **Marketingový prínos**: T-test potvrdí, či je zvýšenie tržieb o napr. 0,50 € na e-mail štatisticky významné, alebo ide len o náhodný výkyv. Pomôže to obhájiť investíciu do nástrojov na automatizáciu marketingu.

### Chi-kvadrát test: Vernosť značke podľa veku
- **Situácia**: Máte podozrenie, že vaša nová ekologická rada produktov láka skôr mladšie generácie.
- **Dáta**: Tabuľka početnosti nákupov rozdelená podľa vekových kategórií (*Gen Z, Mileniáli, Gen X*) a typu produktu (*Eko vs. Klasik*).
- **Hypotéza (*H0*)**: Voľba produktu je nezávislá od veku zákazníka.
- **Marketingový prínos**: Ak test zamietne nezávislosť, viete, že váš „zelený“ marketing funguje na konkrétnu cieľovú skupinu, a môžete podľa toho upraviť vizuálnu identitu kampaní pre ostatné skupiny.

### A/B Test (Z-test): Konverzný pomer na webovej stránke 
- **Situácia**: Na webovej stránke testujete dve verzie formulára: dlhý (*viac informácií o klientovi*) vs. krátky (*iba e-mail*).
- **Sledovaná metrika**: Konverzný pomer (Conversion Rate) – koľko % ľudí formulár vyplnilo.
- **Marketingový prínos**: Z-test pre podiely vám povie, či krátky formulár prináša výrazne viac leadov. Zároveň môžete vyhodnotiť „trade-off“ – či nárast kvantity leadov vykompenzuje stratu detailných informácií, ktoré by ste získali dlhším formulárom