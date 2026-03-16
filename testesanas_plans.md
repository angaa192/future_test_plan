# Testēšanas plāns

**Projekts:** informatīva mājaslapa ar navigāciju, galeriju un kontaktformu

## 1. uzdevums. Kāpēc nepieciešama testēšana?

**1.1.** Programmatūras testēšana ir process, kurā pārbauda, vai programma darbojas pareizi, atbilst prasībām un nerada kļūdas lietotājam.

**1.2.** Testēšana jāveic jau izstrādes laikā, lai kļūdas atrastu pēc iespējas agrāk. Tas ietaupa laiku, samazina labošanas izmaksas un palīdz veidot stabilāku produktu.

**1.3.** Netestētā programmā var rasties šādas problēmas:
- pogas vai saites nedarbojas;
- forma pieņem nepareizus datus;
- lapas izkārtojums dažādās ierīcēs izskatās nepareizi;
- JavaScript kļūdu dēļ nedarbojas interaktīvās funkcijas.

## 2. uzdevums. Produkta funkcionalitātes analīze

| Funkcionalitāte | Lietotāja darbība | Sagaidāmais rezultāts |
|---|---|---|
| Navigācijas izvēlne | Lietotājs nospiež uz izvēlnes sadaļas | Atveras pareizā lapas sadaļa vai cita lapa |
| Attēlu galerija | Lietotājs pārskata attēlus vai atver tos lielākā skatā | Galerija tiek parādīta korekti un attēli ielādējas |
| Kontaktforma | Lietotājs ievada vārdu, e-pastu un ziņu, pēc tam nospiež sūtīšanas pogu | Forma pārbauda ievadi un nosūta ziņu, ja dati ir pareizi |
| Poga “Sūtīt” | Lietotājs nospiež pogu | Sistēma apstrādā darbību un parāda paziņojumu par rezultātu |

## 3. uzdevums. Ko nepieciešams testēt?

| Testējamais aspekts | Kāpēc tas jāpārbauda |
|---|---|
| Funkcionalitāte | Jāpārbauda, vai visas pogas, saites, formas un lapas daļas darbojas tieši tā, kā paredzēts. |
| Lietotāja ievade | Jāpārbauda, vai sistēma pieņem tikai korektus datus un parāda saprotamus kļūdu paziņojumus. |
| Dizains un izkārtojums | Jāpārbauda, vai lapa izskatās pareizi datorā un telefonā un vai elementi nepārklājas. |
| JavaScript darbība | Jāpārbauda, vai interaktīvās funkcijas strādā bez kļūdām un nerada problēmas lietotājam. |

## 4. uzdevums. Testēšanas gadījumu plānošana

| Testa Nr | Ko pārbaudīsi | Lietotāja darbība | Sagaidāmais rezultāts |
|---|---|---|---|
| 1 | Navigācijas saites | Noklikšķināt uz katras izvēlnes saites | Tiek atvērta pareizā sadaļa vai lapa |
| 2 | Kontaktformas obligātie lauki | Atstāt vienu vai vairākus laukus tukšus un nospiest “Sūtīt” | Forma netiek nosūtīta un parādās kļūdas paziņojums |
| 3 | E-pasta validācija | Ievadīt nepareizu e-pasta adresi, piemēram, user@ | Sistēma norāda, ka e-pasta formāts nav pareizs |
| 4 | Galerijas darbība | Atvērt galeriju un pārslēgt attēlus | Attēli ielādējas un tiek parādīti bez kļūdām |
| 5 | Pielāgošanās mobilajām ierīcēm | Atvērt lapu mazākā ekrānā | Lapas izkārtojums saglabājas saprotams un lietojams |

## 5. uzdevums. Kļūdainas ievades plānošana

| Ievades lauks | Iespējamā kļūdainā ievade | Kā sistēmai jāreaģē |
|---|---|---|
| E-pasta lauks | Nepareizs formāts, piemēram, test@ vai test.com | Jāparāda kļūdas paziņojums un forma nav jāsūta |
| Ziņas lauks | Tukšs lauks vai pārāk īss teksts | Jāparāda paziņojums, ka jāievada derīga ziņa |

## 6. uzdevums. Testēšanas plāna izvērtējums

Mans testēšanas plāns palīdz izveidot kvalitatīvāku produktu, jo tas ļauj savlaicīgi atrast kļūdas, pārbaudīt galvenās funkcijas un uzlabot lietotāja pieredzi vēl pirms projekta pabeigšanas.

Testēšanu veikšu regulāri izstrādes laikā.

**Pamatojums:** Šo variantu izvēlos tāpēc, ka regulāra testēšana palīdz pamanīt kļūdas uzreiz pēc izmaiņu veikšanas. Tādējādi problēmas ir vieglāk novērst, un projekta beigās nav jāpārlabo pārāk daudz lietu vienlaikus.

## 7. uzdevums. Iesniegšana

- Fails: `testesanas_plans.pdf`
- Commit nosaukums: `Add testing plan`
