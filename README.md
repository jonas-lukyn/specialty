# SPECIALTY

Digitální prototyp deskové hry o pražírně výběrové kávy. Hraje se v prohlížeči u jednoho počítače: hráči se střídají v tazích (hot seat), 2–5 hráčů, zhruba 30–40 minut.

**Hrát:** https://jonas-lukyn.github.io/specialty/ – zadej jména hráčů, nic se neinstaluje. Rozehraná hra se ukládá v prohlížeči, po zavření okna jde pokračovat.

## Pravidla v kostce

- Všichni hrají na **společné chuťové mapě 7×7**: vodorovně Ovocnost, svisle Tělo. Každý na ní má dvě šarže kávy (žetony ve své barvě s čísly 1 a 2).
- **Dva módy:** základní (na naučení, bez pražíren, pořadí hráčů se nemění) a pokročilý (pražírny, začínající hráč se každé kolo posouvá).
- **Pražírny (pokročilý mód):** na začátku si každý hráč postupně lízne 2 pražírny, jednu si nechá a druhou vrátí do balíčku. Každá pražírna mění jedno pravidlo – viz tabulka níže.
- Tah = **2 akce**. Každá akce znamená poslat baristu na jedno ze tří míst:
  - **Farma** – na stole leží vždy 4 karty. Vezmi jednu, lízni naslepo (kartu ukážeš; vybavení, které už máš, odhodíš a lízneš další), nebo za 1 akci vyměň celou řadu (staré karty do odhozu, pak 4 nové). Zpracování hned posune neupraženou šarži. Pražicí profil si necháš (pak už navždy soukromý), nebo ho zveřejníš – když ho použije soupeř, dostaneš 1 bod. Veřejné jsou nejvýš 2; kdo zveřejní třetí, vybere, který z nich se otočí zpátky a zůstane majiteli jako soukromý. Vybavení (max. 1 od každého druhu) dává +2 body při prodeji.
  - **Balíček Farmy roste s počtem hráčů** (karty mají v rohu 2+ až 5+, hraje se s čísly do počtu hráčů): 2 hráči 16 zpracování / 6 profilů / 4 vybavení, 3 hráči 32/6/8, 4 hráči 48/9/12, 5 hráčů 64/12/16. Poměr vybavení k ostatním kartám je tak stejný; od každého vybavení je ve hře o kus méně, než je hráčů.
  - **Pražírna** – každý má jedno vlastní místo, praží tedy jednou za kolo. Základní pražení šarži nehýbe, profil ji posune. Upražená káva musí do dalšího tahu odpočinout.
  - **Kavárna** – Běžní zákazníci jsou **kávičkáři**: 4 body přesně na kávičkáře, 2 body o pole vedle, 1 bod prodej bez zákazníka (zákazníci zůstávají). +2 body za vybavení, které sedí s přípravou zákazníka. **VIP zákazník** dává 8 bodů, bere jen přesnou trefu a jen s jeho vybavením. Na stole je vždy jeden. Jaké vybavení bude chtít další zákazník a další VIP, je vidět předem (žetony leží v komínku vybavením nahoru).
- Jakmile někdo dosáhne cílového počtu bodů (**2 hráči 20, 3 hráči 18, 4 hráči 16, 5 hráčů 14** – čím víc hráčů, tím méně kol), kolo se dohraje a vyhrává nejvíc bodů. Při shodě rozhoduje víc obsloužených zákazníků (i VIP, prodeje bez zákazníka se nepočítají), pak se vítězství dělí. V pokročilém módu se ve 3–5 hráčích začínající hráč každé kolo posouvá, ve dvou začíná pořád stejný.

## Pražírny

| Pražírna | Schopnost |
|---|---|
| Řemeslná pražírna | Základní pražení smí posunout Tělo o 1 nahoru, nebo dolů. Veřejné profily ostatních nepoužívá. |
| Fermentační laboratoř | Kartu zpracování smí použít obráceně (obrátí se celý posun). |
| Přímý obchod | Po prodeji si lízne 3 původy a 1 si nechá jako novou šarži. |
| Velkopražírna | Jednou akcí upraží obě šarže, obě stejným způsobem. |
| Pop-up stánek | Kávu smí prodat hned po upražení, takový prodej ale dá o 1 bod méně. |
| Cupping laboratoř | Přesná trefa u kávičkáře 5 bodů, těsně vedle jen 1 bod. |
| Soutěžní barista | VIP obslouží i bez vybavení za 5 bodů, s vybavením dostane 9. |
| Konkurenční řetězec | Celkem 5×, nejvýš jednou za kolo smí ve svém tahu bez akce posunout neupraženou šarži soupeře o 1 pole (počítadlo 5–0 na kartě). |

Pražírny jsou vyladěné botem (tisíce simulovaných her): ve 3 a 4 hráčích má každá pražírna výherní šanci do ±3 procentních bodů od férového podílu, ve 2 hráčích do ±6.

Kompletní pravidla a vysvětlení kávových pojmů jsou ve hře pod tlačítkem **Pravidla**.

**Hmotná verze:** deska je jen chuťová mapa se souřadnicemi v každém políčku. Body se počítají kávovými zrnky ze společné misky: hnědé = 1 bod, zlaté = 5 bodů. Pět hnědých se hned mění za jedno zlaté. Počítadlo Konkurenčního řetězce je jedno hnědé zrnko.

## Technicky

Ovládá se přímo v polích Farma, Pražírna a Kavárna. Celá hra je jeden soubor `index.html` (HTML, CSS, JavaScript a písmo Archivo pod SIL Open Font License), bez instalace a bez závislostí. Stačí ho otevřít v prohlížeči.
