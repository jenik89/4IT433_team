# Silver I – squad 25

## Business otázky a zdroje dat

Přehled společných podkladů a pravidel návrhu je v [README Silver guildy](https://github.com/pozd00/4IT433_Silver_Guilda/blob/main/README.md).

Přehled 17 business otázek DPP a přiřazení zdrojů ke každé otázce jsou ve společném podkladu Silver guildy [silver-i-business-otazky-a-zdroje.md](https://github.com/pozd00/4IT433_Silver_Guilda/blob/main/silver-i-business-otazky-a-zdroje.md). Návrh navazuje na [silver-jednotny-model.pdf](https://github.com/pozd00/4IT433_Silver_Guilda/blob/main/silver-jednotny-model.pdf) a definice v [silver-i-slovnik.md](https://github.com/pozd00/4IT433_Silver_Guilda/blob/main/silver-i-slovnik.md).

Pro podrobnější návrh vybíráme část otázky Q02 zaměřenou na dobu do plné úhrady pohledávky. Zdrojem jsou interní data z Fabric SQL uložená v Bronze v prostředí Fabric DEV.

## Datový model pro dobu úhrady

| Bronze zdroj v DEV | Cílová Silver tabulka podle guildy | Co představuje jeden řádek |
|---|---|---|
| `bronze_prepravni_kontrola` | `silver_inspection_case` | Jeden případ přepravní kontroly |
| `bronze_pohledavka` | `silver_receivable` | Jedna pohledávka vzniklá z přirážky |
| `bronze_platba` | `silver_payment` | Jedna platba nebo jeden pokus o platbu |

- Pohledávku přiřazujeme ke kontrole přes `INSPECTION_CASE_SK`. Ve Fabric DEV se všech 5 000 pohledávek spárovalo právě s jednou kontrolou.
- Platbu přiřazujeme k pohledávce přes `RECEIVABLE_SK`. Ve Fabric DEV se všech 4 582 záznamů plateb spárovalo právě s jednou pohledávkou. Pohledávka může mít více záznamů plateb.

## Význam údajů a pravidlo výpočtu

- **Dlužná částka** je částka v poli `SURCHARGE_DUE`, kterou pro tento výpočet používáme jako hranici plné úhrady.
- **Úspěšná platba** je záznam se stavem `SUCCESS`. Do kumulativního součtu zahrnujeme částky těchto plateb.
- **Datum plné úhrady** je první datum, kdy kumulativní součet úspěšných plateb za pohledávku dosáhne dlužné částky nebo ji překročí.
- **Doba do plné úhrady** je rozdíl v kalendářních dnech mezi datem kontroly a datem plné úhrady. Průměr počítáme z pohledávek, které dosáhly plné úhrady.
