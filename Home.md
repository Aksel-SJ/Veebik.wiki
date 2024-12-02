# Veebilehe projekti wiki

## Ülevaade

- **Eesmärk**: Projekti eesmärk oli luua veebisait, mis võimaldab kiiret juurdepääsu abistavatele õppematerjalidele informaatika tudengitele ning ka teistele huvilistele, pakkudes hõlpsat juurdepääsu vajalikele materjalidele ja visuaalsele sisule.  
- **Kirjeldus**: Meie veebileht on kasulike allikate ja materjalide kogum IT valdkonnas tegelevate inimestele (eelkõige algajatele). Veebileht hõlmab näiteks selliseid teemasid nagu graafika, tehisintellekt, matemaatika, kursused, artiklid ning dokumentatsioonid.  
- **Link veebisaidile**: _(Lisa siia link, kui sait on avalik.)_  
- **Visuaalne ülevaade**: Kolme lehe kujutised paigutatakse ühele reale, et anda kiire ülevaade saidi sisust ja ülesehitusest.

---

## Paigaldamine ja projekti arhitektuur

### Koodi paigaldamine arvutisse
Koodi paigaldamiseks järgige alltoodud juhiseid:
```bash
# Klooni repositoorium
git clone https://github.com/kasutaja/projektinimi.git
# Liigu projekti kausta
cd projektinimi
# Paigalda vajalikud sõltuvused (nt npm või pip)
npm install


## Projekti struktuur
Projekti failistruktuur ja vastav jaotus:

- **/public/** – Staatilised failid nagu pildid ja ikoonid.
- **/src/** – Põhikood (sh komponendid ja stiilifailid).
- **/styles/** – CSS/SASS failid (iga fail vastutab kindla lehe või komponendi stiili eest, seletus allpool).
- **server.js** – Backendi põhifail, kui kasutatakse serverit.
- **code/** – Põhikood, kus asuvad kaustad `pages` ja `src`.
- **/pages/** – Teise ja kolmanda lehe kood.
- **/src/** – CSS failid, JavaScripti failid ja pildid.

### CSS failide jaotus
- **Animations.css** – Sisaldab animatsioonide määratlusi.
- **Animations2.css** – Sisaldab täiendavaid animatsioone.
- **Animations3.css** – Veel üks animatsioonide määratlustega fail.
- **Global.css** – Sisaldab üldisi stiilireegleid kogu veebilehele.
- **Kolmasleht.css** – Spetsiifilised stiilid veebilehe kolmanda lehekülje jaoks.
- **Mainpage.css** – Stiilid esilehele ehk veebisaidi avalehele.
- **Normalize.css** – Reseti või normaliseerimise fail, mis tagab, et stiilid näeksid ühtemoodi välja kõikides brauserites.
- **Style2.css** – Üldine või alternatiivne stiilifail, mida kasutatakse konkreetsete elementide kujundamiseks.
- **Teineleht.css** – Spetsiifilised stiilid veebilehe teise lehekülje jaoks.

### Disain
Kõik kujundused loodi Figma tööriistas:  
[Vaata disaini Figmas](https://www.figma.com/design/4udAN2ROjOxmoiSN7wqk0S/Untitled?node-id=82-116&node-type=frame)

---

## Panus projekti
Projekti liikmete panus:

- **Evelina** – Kirjutas koodi, tegeles disaini ning sisu koostamisega.
- **Aksel** – Kirjutas samuti koodi ja aitas lehe funktsionaalsust luua.
- **Elisabet** – Hoolitses kujunduse, viimistluste ja tähtaegadest kinnipidamise eest.

### Koostöö ja suhtlus
Kõik tiimiliikmed aitasid üksteist ja jagasid omavahel oma ideid. Suhtlus toimus enamasti veebi kaudu, kuid korraldati ka näost näkku koosolekuid, kus tehti olulised otsused ja jagati ülesandeid.

---

## Protsess ja ajakulu
Projekti tööjaotus ja ajakulu:

1. **Disain** – Kujundati Figmas, protsess võttis aega umbes 10 tundi.
2. **Allikate ja õppematerjalide otsing** – Kulutati umbes 5 tundi.
3. **Koodi kirjutamine ja veebilehe loomine** – Võttis kokku umbes 20–30 tundi.
4. **Testimine ja parandused** – Täienduste tegemiseks kulus veel 5 tundi.

---

## Lingid ja materjalid
Kasulikud lingid ja viited:

- [Behance (Disain)](https://www.behance.net/search/projects/Free%20Assets#)
- [Pexels (Disain)](https://www.pexels.com/)

---

## Kokkuvõte
See oli meie esimene veebisaidi loomise projekt ning see pakkus palju uusi teadmisi ja kogemusi. Saime palju õppida nii tehnilises kui ka meeskonnatöös ning oleme tulemusega rahul. Oleme uhked oma saavutuste üle!

