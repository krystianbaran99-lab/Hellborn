# Licencje rzeczy z zewnątrz użytych w grze

Kod, grafika i teksty gry powstały dla Hellborna. Z zewnątrz pochodzi tylko to, co jest niżej.

## Litery

- **Grenze** (SemiBold), litery do czytania – Copyright 2019 The Grenze Project Authors (https://github.com/Omnibus-Type/Grenze)
- **Texturina** (Bold), litery tytułów – Copyright 2020 The Texturina Project Authors (https://github.com/Omnibus-Type/Texturina)

Obie na licencji SIL Open Font License 1.1: wolno ich używać w płatnej i darmowej grze, nie wolno sprzedawać samych krojów, tekst licencji ma iść razem z grą
(jest w paczce Androida jako `assets/LICENCJE.md`). W grze są obrysy wybranych liter (`src/04_letters.js`, robi je `tools/letters.py`).

```
-----------------------------------------------------------
SIL OPEN FONT LICENSE Version 1.1 - 26 February 2007
-----------------------------------------------------------

PREAMBLE
The goals of the Open Font License (OFL) are to stimulate worldwide
development of collaborative font projects, to support the font creation
efforts of academic and linguistic communities, and to provide a free and
open framework in which fonts may be shared and improved in partnership
with others.

The OFL allows the licensed fonts to be used, studied, modified and
redistributed freely as long as they are not sold by themselves. The
fonts, including any derivative works, can be bundled, embedded,
redistributed and/or sold with any software provided that any reserved
names are not used by derivative works. The fonts and derivatives,
however, cannot be released under any other type of license. The
requirement for fonts to remain under this license does not apply
to any document created using the fonts or their derivatives.

DEFINITIONS
"Font Software" refers to the set of files released by the Copyright
Holder(s) under this license and clearly marked as such. This may
include source files, build scripts and documentation.

"Reserved Font Name" refers to any names specified as such after the
copyright statement(s).

"Original Version" refers to the collection of Font Software components as
distributed by the Copyright Holder(s).

"Modified Version" refers to any derivative made by adding to, deleting,
or substituting -- in part or in whole -- any of the components of the
Original Version, by changing formats or by porting the Font Software to a
new environment.

"Author" refers to any designer, engineer, programmer, technical
writer or other person who contributed to the Font Software.

PERMISSION & CONDITIONS
Permission is hereby granted, free of charge, to any person obtaining
a copy of the Font Software, to use, study, copy, merge, embed, modify,
redistribute, and sell modified and unmodified copies of the Font
Software, subject to the following conditions:

1) Neither the Font Software nor any of its individual components,
in Original or Modified Versions, may be sold by itself.

2) Original or Modified Versions of the Font Software may be bundled,
redistributed and/or sold with any software, provided that each copy
contains the above copyright notice and this license. These can be
included either as stand-alone text files, human-readable headers or
in the appropriate machine-readable metadata fields within text or
binary files as long as those fields can be easily viewed by the user.

3) No Modified Version of the Font Software may use the Reserved Font
Name(s) unless explicit written permission is granted by the corresponding
Copyright Holder. This restriction only applies to the primary font name as
presented to the users.

4) The name(s) of the Copyright Holder(s) or the Author(s) of the Font
Software shall not be used to promote, endorse or advertise any
Modified Version, except to acknowledge the contribution(s) of the
Copyright Holder(s) and the Author(s) or with their explicit written
permission.

5) The Font Software, modified or unmodified, in part or in whole,
must be distributed entirely under this license, and must not be
distributed under any other license. The requirement for fonts to
remain under this license does not apply to any document created
using the Font Software.

TERMINATION
This license becomes null and void if any of the above conditions are
not met.

DISCLAIMER
THE FONT SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND,
EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO ANY WARRANTIES OF
MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT
OF COPYRIGHT, PATENT, TRADEMARK, OR OTHER RIGHT. IN NO EVENT SHALL THE
COPYRIGHT HOLDER BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY,
INCLUDING ANY GENERAL, SPECIAL, INDIRECT, INCIDENTAL, OR CONSEQUENTIAL
DAMAGES, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING
FROM, OUT OF THE USE OR INABILITY TO USE THE FONT SOFTWARE OR FROM
OTHER DEALINGS IN THE FONT SOFTWARE.
```

## Portret Egora: tytuł, strona w przeglądarce, ikona

To jeden płaski rysunek zrobiony od zera (`tools/egor_art.cjs` → `src/art/face.js` i ikony): nic w nim nie pochodzi z zewnątrz. Wzorem wyglądu był rysunek
postaci od autora gry; nic z niego nie skopiowano.

## Dźwięki instrumentów

Muzykę w grze (melodie, aranżacje i program, który ją gra) napisano od zera dla Hellborna; jest w `src/06_songs.js`, `src/06_songs_boss.js` i
`src/06_band.js`. Efekty (cięcia, bloki, ryki) robi sam program, bez nagrań. Z zewnątrz pochodzą tylko **pojedyncze dźwięki instrumentów**
(jedna nuta, jedno uderzenie), przycięte, nastrojone i przerobione przez `tools/samples/make.py`. W grze są w `src/06_samples.js`.

Wszystkie nagrania są na licencji **CC0 1.0** (przekazane do domeny publicznej: wolno używać w płatnej grze, zmieniać i nie trzeba podpisywać).
Licencję każdej biblioteki przeczytano w jej własnym repozytorium (plik `LICENSE`) 2026-12-24. Tekst: https://creativecommons.org/publicdomain/zero/1.0/legalcode

| Biblioteka | Autor | Skąd | Wersja (commit) | Licencja | Użytych nagrań |
|---|---|---|---|---|---|
| VSCO 2: Community Edition | Versilian Studios | https://github.com/sgossner/VSCO-2-CE | `440300901dfe` | CC0 1.0 (https://github.com/sgossner/VSCO-2-CE/blob/HEAD/LICENSE) | 92 |
| VCSL, Versilian Community Sample Library | Versilian Studios | https://github.com/sgossner/VCSL | `c1ea7bcc3c73` | CC0 1.0 (https://github.com/sgossner/VCSL/blob/HEAD/LICENSE) | 76 |
| Emilyguitar | Karoryfer Samples | https://github.com/sfzinstruments/karoryfer.emilyguitar | `b4920dc662fd` | CC0 1.0 (https://github.com/sfzinstruments/karoryfer.emilyguitar/blob/HEAD/LICENSE) | 38 |
| Growlybass | Karoryfer Samples | https://github.com/sfzinstruments/karoryfer.growlybass | `4f483268fc66` | CC0 1.0 (https://github.com/sfzinstruments/karoryfer.growlybass/blob/HEAD/LICENSE) | 16 |
| Big Rusty Drums | Karoryfer Samples | https://github.com/sfzinstruments/karoryfer.big-rusty-drums | `f07ce00df34a` | CC0 1.0 (https://github.com/sfzinstruments/karoryfer.big-rusty-drums/blob/HEAD/LICENSE) | 50 |

Bez żadnych nagrań, wyliczone przez `tools/samples/make.py`: chór („aa”, „oo”), nucenie, szepty (bez słów), para KATA, bicie serca oraz pogłos i brzmienie wzmacniaczy gitar.

Podziękowanie, które warto dać w grze, choć licencja go nie wymaga: „Nagrania instrumentów: Versilian Studios, Karoryfer Samples (CC0)”.

**Zasada na przyszłość:** nowe nagranie tylko z licencją CC0 lub z domeny publicznej, przeczytaną u źródła, i od razu wpis tutaj. Listę poniżej
wypisuje `make.py --sources plik.json`.

### Każde użyte nagranie

#### VSCO 2: Community Edition

- **kotły** (`timp`): `Percussion/Timpani/` `Timpani1_Hit_v3_rr1_Sum.wav`, `Timpani2_Hit_v4_rr1_Sum.wav`, `Timpani3_Hit_v4_rr1_Sum.wav`
- **tremolo kotłów** (`roll`): `Percussion/Timpani/Rolls/` `Timpani2_Roll_v5_rr1_Sum.wav`
- **narastający talerz** (`swell`): `Percussion/` `susCymb1-cresc-Median_v1.wav`
- **wiolonczele krótkie** (`celli`): `Strings/Cello Section/spic/` `spic_A2_v2_RR1.wav`, `spic_A2_v2_RR2.wav`, `spic_B1_v2_RR1.wav`, `spic_B1_v2_RR2.wav`, `spic_C1_v2_RR1.wav`, `spic_C1_v2_RR2.wav`, `spic_C3_v2_RR1.wav`, `spic_C3_v2_RR2.wav`, `spic_D2_v2_RR1.wav`, `spic_D2_v2_RR2.wav`, `spic_E1_v2_RR1.wav`, `spic_E1_v2_RR2.wav`, `spic_F2_v2_RR1.wav`, `spic_F2_v2_RR2.wav`, `spic_G1_v2_RR1.wav`, `spic_G1_v2_RR2.wav`
- **skrzypce krótkie** (`vspic`): `Strings/Violin Section/Spic/` `VlnEns_Spic_A3_v2_rr1.wav`, `VlnEns_Spic_A3_v2_rr2.wav`, `VlnEns_Spic_B2_v2_rr1.wav`, `VlnEns_Spic_B2_v2_rr2.wav`, `VlnEns_Spic_B4_v2_rr1.wav`, `VlnEns_Spic_B4_v2_rr2.wav`, `VlnEns_Spic_C4_v2_rr1.wav`, `VlnEns_Spic_C4_v2_rr2.wav`, `VlnEns_Spic_D3_v2_rr1.wav`, `VlnEns_Spic_D3_v2_rr2.wav`, `VlnEns_Spic_E4_v2_rr1.wav`, `VlnEns_Spic_E4_v2_rr2.wav`, `VlnEns_Spic_F#3_v2_rr1.wav`, `VlnEns_Spic_F#3_v2_rr2.wav`, `VlnEns_Spic_G2_v2_rr1.wav`, `VlnEns_Spic_G2_v2_rr2.wav`, `VlnEns_Spic_G4_v2_rr1.wav`, `VlnEns_Spic_G4_v2_rr2.wav`
- **wiolonczele długie** (`cellos`): `Strings/Cello Section/susvib/` `susvib_A2_v3_1.wav`, `susvib_C1_v3_1.wav`, `susvib_C3_v3_1.wav`, `susvib_D2_v3_1.wav`, `susvib_G1_v3_1.wav`
- **skrzypce i altówki długie** (`violins`): `Strings/Viola Section/susvib/` `ViolaEns_susvib_D3_v2_1.wav`, `ViolaEns_susvib_G2_v2_1.wav`; `Strings/Violin Section/susVib/` `VlnEns_susVib_A3_v2.wav`, `VlnEns_susVib_B4_v2.wav`, `VlnEns_susVib_D3_v2.wav`, `VlnEns_susVib_E4_v2.wav`, `VlnEns_susVib_G2_v2.wav`
- **skrzypce tremolo** (`tremolo`): `Strings/Violin Section/Trem/` `VlnEns_Trem_A2_v2.wav`, `VlnEns_Trem_A3_v2.wav`, `VlnEns_Trem_E4_v2.wav`
- **skrzypce szarpane** (`pizz`): `Strings/Solo Violin/Pizz/` `LLVln_Pizz_A4_p_RR2.wav`, `LLVln_Pizz_C4_p_RR2.wav`, `LLVln_Pizz_E4_p_RR2.wav`, `LLVln_Pizz_G3_p_RR1.wav`, `LLVln_Pizz_G5_p_RR2.wav`
- **skrzypce solo (WIEDŹMA, GRABARZ, BAGIENNIK)** (`fiddle`): `Strings/Solo Violin/Arco Vib/` `LLVln_ArcoVib_A4_f.wav`, `LLVln_ArcoVib_A5_f.wav`, `LLVln_ArcoVib_C4_f.wav`, `LLVln_ArcoVib_C5_f.wav`, `LLVln_ArcoVib_E4_f.wav`, `LLVln_ArcoVib_E5_f.wav`, `LLVln_ArcoVib_G3_f.wav`
- **rogi** (`horns`): `Brass/F Horn/sus/` `MOHorn_sus_A#1_v3_1.wav`, `MOHorn_sus_A2_v3_1.wav`, `MOHorn_sus_C3_v3_1.wav`, `MOHorn_sus_C3_v4_1.wav`, `MOHorn_sus_D2_v3_1.wav`, `MOHorn_sus_D2_v4_1.wav`, `MOHorn_sus_F2_v3_1.wav`
- **puzony i tuba** (`lowbr`): `Brass/Tenor Trombone/sus/` `tenortbn_sus_A#1_v3_1.wav`, `tenortbn_sus_C#3_v3_1.wav`, `tenortbn_sus_C3_v3_1.wav`, `tenortbn_sus_D#1_v3_1.wav`, `tenortbn_sus_D2_v3_1.wav`, `tenortbn_sus_F1_v3_1.wav`, `tenortbn_sus_F2_v3_1.wav`; `Brass/Tuba/sus/` `Tuba3_sus_A#0_v3_rr1_Mid.wav`, `Tuba3_sus_A#1_v3_rr1_Mid.wav`, `Tuba3_sus_D#1_v3_rr1_Mid.wav`, `Tuba3_sus_D2_v3_rr1_Mid.wav`
- **puzony i tuba, krótkie** (`stab`): `Brass/Tenor Trombone/stac/` `tenortbn_stac_A#1_v4_rr1.wav`, `tenortbn_stac_A#2_v4_rr1.wav`, `tenortbn_stac_D3_v4_rr1.wav`, `tenortbn_stac_F1_v4_rr1.wav`, `tenortbn_stac_F2_v4_rr1.wav`; `Brass/Tuba/stac/` `Tuba3_stac_A#0_v2_rr1_Sum.wav`, `Tuba3_stac_A#1_v2_rr1_Sum.wav`, `Tuba3_stac_F1_v2_rr1_Sum.wav`

#### VCSL, Versilian Community Sample Library

- **bębny wojenne** (`war`): `Membranophones/Struck Membranophones/Bass Drum 1/` `BDrumNew_hit_v5_rr1_Sum.wav`, `BDrumNew_hit_v7_rr1_Sum.wav`, `BDrumNew_hit_v7_rr2_Sum.wav`; `Membranophones/Struck Membranophones/Frame Drum/` `HDrumL_Hit_v3_rr1_Sum.wav`, `HDrumL_Hit_v3_rr2_Sum.wav`; `Membranophones/Struck Membranophones/Tom 2/Mallet/` `TomL_HitM_v4_rr1_Mid.wav`, `TomL_HitM_v4_rr2_Mid.wav`
- **bębny wojenne wysokie** (`warh`): `Membranophones/Struck Membranophones/Frame Drum/` `HDrumS_Hit_v3_rr1_Sum.wav`, `HDrumS_Hit_v3_rr2_Sum.wav`; `Membranophones/Struck Membranophones/Tom 1/Mallet/` `TomH_HitM_v4_rr1_Mid.wav`, `TomH_HitM_v4_rr2_Mid.wav`
- **uderzenie (bęben + gong)** (`impact`): `Idiophones/Struck Idiophones/Gong 1/` `gong_fff.wav`; `Membranophones/Struck Membranophones/Bass Drum 2/` `bassdrum_hit_ff.wav`
- **gong** (`gong`): `Idiophones/Struck Idiophones/Gong 1/` `gong_f.wav`
- **klawesyn (BARON)** (`harpsi`): `Chordophones/Zithers/Harpsichord, French/Sustains/` `Harpsi2_Normal_A#2_rr1_Main.wav`, `Harpsi2_Normal_C1_rr1_Main.wav`, `Harpsi2_Normal_C2_rr1_Main.wav`, `Harpsi2_Normal_C4_rr1_Main.wav`, `Harpsi2_Normal_D3_rr1_Main.wav`
- **ksylofon z kości (BARON)** (`bones`): `Idiophones/Struck Idiophones/Claves/` `Claves1_Hit_v3_rr1_Mid.wav`; `Idiophones/Struck Idiophones/Woodblock/` `wood_click_ff.wav`; `Idiophones/Struck Idiophones/Xylophone/Hard Mallets/` `Xylo_Hard_C4_ff_01_far.wav`, `Xylo_Hard_C5_ff_01_far.wav`, `Xylo_Hard_C6_ff_01_far.wav`, `Xylo_Hard_G3_ff_01_far.wav`, `Xylo_Hard_G4_ff_01_far.wav`, `Xylo_Hard_G5_ff_01_far.wav`
- **grzechot kości** (`rattle`): `Idiophones/Struck Idiophones/Claves/` `Claves1_Hit_v3_rr1_Mid.wav`, `Claves2_Hit_v3_rr1_Mid.wav`; `Idiophones/Struck Idiophones/Woodblock/` `wood_click_f_rr1.wav`
- **kalimba** (`kalimba`): `Idiophones/Plucked Idiophones/Kalimba, Kenya/` `Mbira6_Normal_MainSpirit_B2_k8_vl3_rr2.wav`, `Mbira6_Normal_MainSpirit_C#4_k2_vl3_rr2.wav`, `Mbira6_Normal_MainSpirit_D#3_k9_vl3_rr2.wav`, `Mbira6_Normal_MainSpirit_G#3_k4_vl3_rr2.wav`
- **pozytywka (WIEDŹMA)** (`box`): `Idiophones/Plucked Idiophones/Kalimba, Kenya/` `Mbira6_Normal_MainSpirit_B2_k8_vl3_rr2.wav`, `Mbira6_Normal_MainSpirit_C#4_k2_vl3_rr2.wav`, `Mbira6_Normal_MainSpirit_D#3_k9_vl3_rr2.wav`, `Mbira6_Normal_MainSpirit_G#3_k4_vl3_rr2.wav`; `Idiophones/Struck Idiophones/Glockenspiel/` `glock_medium_C5_01.wav`
- **harfa** (`harp`): `Chordophones/Composite Chordophones/Folk Harp/` `EWHarp_Normal_C1_v3_RR1.wav`, `EWHarp_Normal_C2_v3_RR1.wav`, `EWHarp_Normal_C3_v3_RR1.wav`, `EWHarp_Normal_C4_v3_RR1.wav`, `EWHarp_Normal_F#2_v3_RR1.wav`, `EWHarp_Normal_F#3_v3_RR1.wav`, `EWHarp_Normal_F#4_v3_RR1.wav`
- **pianino** (`piano`): `Chordophones/Zithers/Upright Piano, Knight/Sustains/` `Player_vl1_rr1_A0.wav`, `Player_vl1_rr1_A2.wav`, `Player_vl1_rr1_A4.wav`, `Player_vl1_rr1_C#2.wav`, `Player_vl1_rr1_C#4.wav`, `Player_vl1_rr1_F1.wav`, `Player_vl1_rr1_F3.wav`
- **szkło (ostatnia walka)** (`glass`): `Idiophones/Struck Idiophones/Vibraphone/Bowed/` `Vibes_bowed_A4_rr1_Main.wav`, `Vibes_bowed_D4_rr1_Main.wav`, `Vibes_bowed_E3_rr1_Main.wav`
- **flet** (`recorder`): `Aerophones/Edge-blown Aerophones/Baroque Tenor Recorder/SusVib/` `TenRecorder_SusVib_C4_rr1_Main.wav`, `TenRecorder_SusVib_D3_rr1_Main.wav`, `TenRecorder_SusVib_F#4_rr1_Main.wav`, `TenRecorder_SusVib_G3_rr1_Main.wav`
- **kowadło (KAT)** (`anvil`): `Idiophones/Struck Idiophones/Anvil/` `Anvil_Hit1_v3_rr1_Mid.wav`, `Anvil_Hit2_v3_rr1_Mid.wav`, `Anvil_Hit3_v3_rr1_Mid.wav`; `Idiophones/Struck Idiophones/Brake Drum/` `BrakeDrum1_Hammer_v3_rr1_Mid.wav`
- **stuk żelaza** (`clank`): `Idiophones/Struck Idiophones/Brake Drum/` `BrakeDrum1_Hammer_v2_rr1_Mid.wav`, `BrakeDrum2_Hammer1_v2_rr1_Mid.wav`
- **trzask bata (NADZORCA)** (`whip`): `Idiophones/Struck Idiophones/Slapstick/` `slapstick_rr1.wav`, `slapstick_rr2.wav`
- **łańcuchy (STRÓŻ)** (`chain`): `Idiophones/Struck Idiophones/Anvil/` `Anvil_Hit2_v1_rr1_Mid.wav`; `Idiophones/Struck Idiophones/Brake Drum/` `BrakeDrum1_Hammer_v1_rr1_Mid.wav`
- **warknięcie (OGAR)** (`snarl`): `Aerophones/Lip Aerophones/Didgeridoo/` `Didgeridoo1_Bark1_Main_rr3.wav`, `Didgeridoo1_BarkDown2_Main.wav`, `Didgeridoo1_Phrase5_Main.wav`
- **burdon bagna (BAGIENNIK)** (`didge`): `Aerophones/Lip Aerophones/Didgeridoo/` `Didgeridoo1_Sus2_Main.wav`
- **łopata (GRABARZ)** (`spade`): `Idiophones/Struck Idiophones/Brake Drum/` `BrakeDrum2_Hammer3_v2_rr1_Mid.wav`; `Membranophones/Struck Membranophones/Frame Drum/` `HDrumL_HitMuted_v3_rr1_Sum.wav`, `HDrumL_HitMuted_v3_rr2_Sum.wav`
- **bęben szczelinowy** (`log`): `Idiophones/Struck Idiophones/Slit Drum/` `LogDrumHi_MedM_v3_rr1_Sum.wav`, `LogDrumLo_MedM_v3_rr1_Sum.wav`
- **grzechotka** (`shaker`): `Idiophones/Struck Idiophones/Shaker, Large/` `LShaker_Hit_rr1_Mid.wav`, `LShaker_Hit_rr2_Mid.wav`

#### Emilyguitar

- **gitary przesterowane, dźwięk brzmiący** (`gpow`): `notes/` `a2_f_rr1.wav`, `a2_f_rr2.wav`, `a2_f_rr3.wav`, `a3_f_rr1.wav`, `a3_f_rr2.wav`, `c3_f_rr1.wav`, `c3_f_rr2.wav`, `c3_f_rr3.wav`, `c4_f_rr1.wav`, `c4_f_rr2.wav`, `db2_f_rr1.wav`, `db2_f_rr2.wav`, `e2_f_rr1.wav`, `e2_f_rr2.wav`, `eb3_f_rr1.wav`, `eb3_f_rr2.wav`, `eb3_f_rr3.wav`, `gb2_f_rr2.wav`, `gb2_f_rr3.wav`, `gb3_f_rr1.wav`, `gb3_f_rr2.wav`, `gb3_f_rr3.wav`
- **gitary przesterowane, tłumione** (`gpm`): `notes/` `a2_f_rr1.wav`, `a2_f_rr2.wav`, `a2_f_rr3.wav`, `c3_f_rr1.wav`, `c3_f_rr2.wav`, `c3_f_rr3.wav`, `db2_f_rr1.wav`, `db2_f_rr2.wav`, `db2_f_rr3.wav`, `e2_f_rr1.wav`, `e2_f_rr2.wav`, `e2_f_rr3.wav`, `eb3_f_rr1.wav`, `eb3_f_rr2.wav`, `eb3_f_rr3.wav`, `gb2_f_rr1.wav`, `gb2_f_rr2.wav`, `gb2_f_rr3.wav`, `gb3_f_rr1.wav`, `gb3_f_rr2.wav`, `gb3_f_rr3.wav`
- **gitara solowa** (`glead`): `notes/` `a3_f_rr3.wav`, `a4_f_rr3.wav`, `a5_f_rr1.wav`, `c4_f_rr1.wav`, `c5_f_rr1.wav`, `eb3_f_rr2.wav`, `eb4_f_rr2.wav`, `eb5_f_rr2.wav`
- **gitara czysta** (`gcln`): `notes/` `a2_mf_rr2.wav`, `a4_mf_rr2.wav`, `c4_mf_rr2.wav`, `e2_mf_rr2.wav`, `eb3_mf_rr2.wav`, `gb3_mf_rr2.wav`, `gb4_mf_rr2.wav`

#### Growlybass

- **bas, dźwięk długi** (`bass`): `sustain/` `a2_ff_rr1.wav`, `c3_ff_rr4.wav`, `db2_ff_rr3.wav`, `db2_ff_rr4.wav`, `e2_ff_rr2.wav`, `eb3_ff_rr3.wav`
- **bas, krótkie uderzenia** (`bstac`): `staccato/` `a2_staccato_rr1.wav`, `a2_staccato_rr3.wav`, `c3_staccato_rr1.wav`, `c3_staccato_rr3.wav`, `db2_staccato_rr1.wav`, `db2_staccato_rr3.wav`, `e2_staccato_rr1.wav`, `e2_staccato_rr3.wav`, `eb3_staccato_rr1.wav`, `eb3_staccato_rr3.wav`

#### Big Rusty Drums

- **stopa** (`kick`): `Samples/kick_24/kick/kick/` `k_vl13_rr1.flac`, `k_vl13_rr2.flac`, `k_vl13_rr3.flac`; `Samples/kick_24/kick/oh/` `k_vl13_rr1.flac`, `k_vl13_rr2.flac`, `k_vl13_rr3.flac`
- **werbel** (`snare`): `Samples/snare_14/rimshot/btm/` `sn_rims_vl6_rr1.flac`, `sn_rims_vl6_rr2.flac`, `sn_rims_vl6_rr3.flac`, `sn_rims_vl6_rr4.flac`; `Samples/snare_14/rimshot/oh/` `sn_rims_vl6_rr1.flac`, `sn_rims_vl6_rr2.flac`, `sn_rims_vl6_rr3.flac`, `sn_rims_vl6_rr4.flac`; `Samples/snare_14/rimshot/top/` `sn_rims_vl6_rr1.flac`, `sn_rims_vl6_rr2.flac`, `sn_rims_vl6_rr3.flac`, `sn_rims_vl6_rr4.flac`
- **werbel marszowy** (`march`): `Samples/snare_14/center/btm/` `sn_center_vl8_rr1.flac`, `sn_center_vl8_rr2.flac`, `sn_center_vl8_rr3.flac`; `Samples/snare_14/center/oh/` `sn_center_vl8_rr1.flac`, `sn_center_vl8_rr2.flac`, `sn_center_vl8_rr3.flac`; `Samples/snare_14/center/top/` `sn_center_vl8_rr1.flac`, `sn_center_vl8_rr2.flac`, `sn_center_vl8_rr3.flac`
- **tom wysoki** (`tomh`): `Samples/tom_14/center/cl/` `t14_vl6_rr1.flac`, `t14_vl6_rr2.flac`; `Samples/tom_14/center/oh/` `t14_vl6_rr1.flac`, `t14_vl6_rr2.flac`
- **tom średni** (`tomm`): `Samples/tom_15/center/cl/` `t15_vl7_rr1.flac`, `t15_vl7_rr2.flac`; `Samples/tom_15/center/oh/` `t15_vl7_rr1.flac`, `t15_vl7_rr2.flac`
- **tom niski** (`toml`): `Samples/tom_18/center/cl/` `t18_vl7_rr1.flac`, `t18_vl7_rr2.flac`; `Samples/tom_18/center/oh/` `t18_vl7_rr1.flac`, `t18_vl7_rr2.flac`
- **hi-hat zamknięty** (`hat`): `Samples/hihat_14/tc/oh/` `ht_tc_vl7_rr1.flac`, `ht_tc_vl7_rr2.flac`, `ht_tc_vl7_rr3.flac`
- **hi-hat otwarty** (`hato`): `Samples/hihat_14/open/oh/` `ht_open_vl5_rr1.flac`
- **ride** (`ride`): `Samples/ride_22/rd/oh/` `rd_vl4_rr1.flac`, `rd_vl4_rr2.flac`
- **ride, dzwonek talerza** (`bell`): `Samples/ride_22/bl/oh/` `rd_bl_vl3_rr1.flac`
- **crash** (`crash`): `Samples/crash_17/cr/oh/` `cr_vl4_rr1.flac`, `cr_vl4_rr3.flac`
- **china** (`china`): `Samples/china_18/cn/oh/` `cn_vl5_rr1.flac`
- **talerz od tyłu** (`suck`): `Samples/crash_17/cr/oh/` `cr_vl4_rr2.flac`
