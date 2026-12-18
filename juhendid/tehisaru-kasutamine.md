# Tehisaru kasutamise juhend

## Sissejuhatus

DigiTaru projektis tohib tehisaru kasutada kõigis töö osades, ka koodi kirjutamisel, kui täidate kaks tingimust: panete kirja, milleks te seda kasutasite, ja oskate iga esitatud rida ise selgitada. Nii ütleb projekti [README](../README.md) ja sellest lähtub ka [hindamisjuhend](../õpetaja%20materjalid/hindamisjuhend.md).

Juhend on mõeldud 11. klassi meeskondadele, kes teevad projekti „Abiks lapsevanemale: uurige ja looge digilahendus“, ning nende juhendajatele informaatikas, eesti keeles ja perekonnaõpetuses. See täiendab tugikeskkonna teisi [juhendeid](./README.md).

[DigiTaru](https://web.htk.tlu.ee/digitaru/projekt/front-matter/introduction/) on gümnaasiumi informaatika kokkuvõttev arendusprojekt, kus tiim läbib väleda tarkvaraarenduse tsükli ideest prototüübi esitlemiseni. Tallinna Ülikooli 2021. aasta projektiõpik tehisaru kasutamist ei reguleeri, seega kehtivad tehisaru kohta selle juhendi ja tugikeskkonna reeglid.

## Viis põhimõtet

Tehisaru on abiline, mitte meeskonnaliige: otsused, vastutus ja hinne jäävad teile.

1. **Sina vastutad tulemuse eest.** Kood või tekst, mida sa selgitada ei oska, ei lähe sinu panusena arvesse ([hindamisjuhend, p 3](../õpetaja%20materjalid/hindamisjuhend.md)).
2. **Ole aus.** Pane kirja, milleks ja kuidas tehisaru kasutasid. Varjatud kasutus on probleem, avatud kasutus mitte.
3. **Kontrolli kõike.** Tehisaru eksib enesekindlalt: mõtleb välja allikaid, teenuseid, seadusi ja koodifunktsioone. Igal väitel peab olema päris allikas.
4. **Kaitse inimeste andmeid.** Intervjueeritavate, pereliikmete ja kasutajate isikuandmed ei lähe tehisarusse ega avalikku repositooriumi.
5. **Inimene enne masinat.** Uurimuse süda on päris lapsevanemate vajadused. Tehisaru ei asenda intervjuusid, kasutajateste ega spetsialisti nõuannet.

## Tehisaru sprintide kaupa

Igas sprindis on töid, kus tehisaru säästab aega, ja töid, mida peate tegema ise.

| Sprint | Tehisaru võib aidata | Teete ise |
|---|---|---|
| 1. Uurime | uurimisküsimuse sõnastuse variandid; intervjuuküsimuste mustand; otsingusõnad ja mõisted, mida edasi uurida | allikate leidmine ja lugemine; intervjuud päris inimestega; olemasolevate lahenduste katsetamine |
| 2. Kavandame | intervjuumärkmete (anonüümsete) rühmitamine teemadeks; persoona ja loo mustandi kriitika; tehnoloogiate võrdlus | järeldused uurimusest; persoona ja lugu päris andmete põhjal; prototüübi proovimine väljaspool meeskonda |
| 3. Arendame ja testime | koodi selgitamine ja vigade otsimine; koodinäited; testjuhtumite ideed; lihtsa keele ettepanekud | arhitektuuri valik; abilise sisu ja loogika; kasutajatestid vähemalt viie inimesega |
| 4. Viimistleme ja kaitseme | uurimistöö teksti keeleülevaatus; esitluse struktuuri kriitika; harjutusküsimused kaitsmiseks | uurimistöö tekst ja allikate kokkuvõte; oma panuse kirjeldus; kaitsmisel vastamine |

**Tehisaru ei kasuta te kunagi selleks, et**

- välja mõelda intervjuu vastuseid, testijate tagasisidet või muid andmeid;
- anda lapsevanemale meditsiinilist, psühholoogilist või juriidilist nõu: lahendus juhatab usaldusväärse info ja spetsialisti juurde, mitte ei pane diagnoose;
- leida toetusi, teenuseid või kontaktandmeid ilma, et kontrolliksite neid ametlikult lehelt (Rajaleidja, KOV, Sotsiaalkindlustusamet jt);
- kirjutada valmis uurimistöö osi, mida esitate oma tekstina.

## Kasutuse dokumenteerimine tugikeskkonnas

Tehisaru kasutus pannakse kirja samasse kohta, kus muugi töö: issue'de alla, WIKI-sse ja commit'idesse. Nii näeb juhendaja seda töö käigus, mitte alles lõpus.

| Kus | Mida kirja panna | Millal |
|---|---|---|
| Issue kommentaar | tööriist, milleks kasutasid, mida muutsid või kontrollisid | kui viid ülesande veergu „Tagasisidestamisel“ |
| Commit'i sõnum | märge, kui suurem osa koodist on tehisaru abiga tehtud, nt „Lisa vormi kontroll (tehisaru abiga, üle vaadatud)“ | iga sellise commit'i juures |
| WIKI fail `tehisaru-logi.md` | koondtabel kogu meeskonna kasutusest | jooksvalt, üle vaadatud retrospektiivis |
| WIKI [retrospektiivid](../WIKI/retrospektiivid.md) | mis tehisaruga hästi töötas, kus see eksis | iga sprindi lõpus |
| Isiklik panus (sprint 4) | mida tegid ise, mida õppisid, milleks ja kuidas tehisaru kasutasid | töö lõpus, igaüks eraldi |

Looge WIKI kausta fail `tehisaru-logi.md` ja kasutage seda tabelit:

```markdown
| Kuupäev | Kes | Tööriist | Milleks | Mida ise muutsime või kontrollisime | Issue |
|---|---|---|---|---|---|
| 12.02 | Mari | ChatGPT | intervjuuküsimuste mustand | jätsime 6 küsimusest 4, lisasime 2 oma | #5 |
| 03.03 | Jaan | Copilot | vormi valideerimise kood | testisime 3 juhtumiga, parandasime tühja välja vea | #14 |
```

## Hea viiba koostamine

Mida täpsemalt kirjeldate olukorda, seda kasulikum on vastus. Hea viip sisaldab nelja osa:

1. **Roll ja kontekst:** kes sa oled ja mis projekti teed.
2. **Ülesanne:** mida täpselt vajad.
3. **Piirangud:** keel, pikkus, sihtrühm, tehnoloogia.
4. **Vorm:** tabel, loetelu, koodinäide koos selgitusega.

Ära jää esimese vastusega rahule: küsi täpsustusi, palu põhjendada ja küsi, mida vastus ei arvesta.

**Nõrk viip:** „Tee mulle äpp lapsevanematele.“

**Tugev viip:** „Olen 11. klassi õpilane ja teen meeskonnaga veebilahendust lapsevanemale, kelle lapsel on kirjutamisraskused. Kasutame Pythonit ja Flaski. Selgita, kuidas teha lihtne küsimustik, mis suunab vastuste põhjal ühele kolmest infolehest. Näita lühikest koodinäidet ja selgita iga osa, et oskaksin seda ise kaitsmisel seletada.“

**Näited rollide kaupa**

| Roll | Näidispäring |
|---|---|
| Analüütik | „Siin on 8 intervjuuküsimust lapsevanemale. Millised neist on suunavad või liiga üldised? Paku parandusi ja põhjenda.“ |
| Disainer | „Kirjeldan kasutaja teekonda viie sammuna. Millised sammud võivad väsinud vanemale telefonis segased olla?“ |
| Programmeerija | „See funktsioon annab vea [viga]. Selgita, miks, ja näita parandust. Ära kirjuta kogu faili ümber.“ |
| Testija | „Abiline küsib 4 küsimust ja suunab vastuste põhjal infoleheni. Milliseid ootamatuid olukordi peaksin testima?“ |
| Sisutoimetaja | „Muuda see tekst lihtsamaks: lühemad laused, ilma erialasõnadeta. Ära muuda sisu ega lisa uusi väiteid.“ |
| Projektijuht | „Meil on 3 nädalat ja 5 inimest. Siin on ülesannete nimekiri. Milliseid riske näed ja mida võiks järjekorras muuta?“ |

## Andmekaitse ja turvalisus

Kõik, mida tehisarusse kirjutate, läheb välisettevõtte serverisse. Seetõttu kehtib sama reegel mis avalikule repositooriumile: isikuandmed sinna ei kuulu.

**Tehisarusse ei kirjuta te kunagi**

- intervjueeritavate nimesid, kontakte, salvestisi ega transkriptsioone, millest inimest ära tunneb;
- terviseandmeid ega muid tundlikke andmeid laste ja perede kohta;
- oma või kaaslaste paroole, API-võtmeid ega kooli kontode andmeid.

Kui soovite intervjuumärkmeid tehisaruga analüüsida, eemaldage enne nimed, kohad, koolid ja muud tunnused. Kirjutage „Vanem A“, mitte inimese nimi.

**Kui teie lahendus ise kasutab tehisaru** (nt juturobot):

- API-võti ei tohi olla repositooriumis: hoidke seda keskkonnamuutujas või GitHubi *Secrets* all;
- lahendus ei kogu ega salvesta kasutaja isikuandmeid;
- öelge kasutajale selgelt, et ta suhtleb tehisaruga ja vastused võivad eksida;
- piirake robotit nii, et see ei pane diagnoose ja suunab alati usaldusväärse allika või spetsialisti juurde;
- testige, mida robot vastab kriisiolukorra küsimustele, ja lisage abitelefonide info.

Kasutage kooli poolt lubatud tööriistu ja järgige nende vanusepiiranguid. Kahtluse korral küsige juhendajalt.

## Akadeemiline ausus ja viitamine

Tehisaru ei ole allikas. See võib aidata allikat leida, kuid uurimistöös viitate alati päris dokumendile, mille olete ise avanud ja läbi lugenud.

- **Faktid:** iga väide toetusest, teenusest, seadusest või uuringust peab olema kontrollitud ametlikust allikast. Tehisaru pakutud viide võib olla väljamõeldud.
- **Oma kokkuvõte:** eesti keele hindamisel loeb, et olete allikatest teinud oma kokkuvõtte. Tehisaru ümber sõnastatud tekst ei ole teie kokkuvõte.
- **Keeleabi on lubatud:** tehisaru võib teie teksti õigekirja ja selgust üle vaadata. Sisu ja mõtted peavad jääma teie omaks.
- **Kaitsmine:** iga liige peab oskama oma osa koodist ja tekstist selgitada. Harjutage seda koos: üks küsib, teine selgitab ilma ekraanita.

**Tehisaru kasutamise märkimine uurimistöös**

Lisage uurimistöö sissejuhatusse või lisasse lõik, mis ütleb, millist tööriista ja milleks kasutasite. Näiteks:

> Töö koostamisel kasutasime tehisaru ChatGPT (OpenAI) intervjuuküsimuste esialgse loetelu koostamiseks ja uurimistöö teksti keeleliseks ülevaatuseks ning GitHub Copiloti koodi vigade otsimiseks. Kõik tehisaru pakutud väited kontrollisime allikatest ja koodi testisime ise.

Sama põhimõtet järgib ka tugikeskkond: selle README lõpus on kirjas, et stardipaketi mustandi koostamisel kasutati Claude'i (Anthropic). Kui teie kool kasutab kindlat viitamisstiili, järgige selle juhiseid tehisaru märkimiseks.

## Kontrollnimekiri

**Enne viiba kirjutamist**

- [ ] Tean, mida täpselt vajan ja miks.
- [ ] Päringus ei ole nimesid, kontakte, terviseandmeid ega paroole.
- [ ] Olen kirjeldanud konteksti, piirangud ja soovitud vormi.

**Pärast vastust**

- [ ] Olen faktid kontrollinud ametlikust allikast.
- [ ] Olen koodi käivitanud ja testinud.
- [ ] Saan vastusest aru ja oskan seda oma sõnadega selgitada.
- [ ] Olen vastust kohandanud meie projekti ja kasutaja järgi.

**Töö käigus ja lõpus**

- [ ] Kasutus on kirjas issue all või failis `tehisaru-logi.md`.
- [ ] Retrospektiivis arutasime, kus tehisaru aitas ja kus eksis.
- [ ] Uurimistöös on tehisaru kasutus märgitud.
- [ ] Igaüks on kirjutanud, mida ta ise tegi ja milleks tehisaru kasutas.

## Allikad

- [Tugikeskkonna README](../README.md): projekti reeglid, sh tehisaru kasutamise reegel
- [Hindamisjuhend](../õpetaja%20materjalid/hindamisjuhend.md): isiklik panus ja tehisaru kasutuse kirjeldamine
- [Juhend õpilasele](./juhend-õpilasele.md): WIKI, issue'd ja Kanbani tahvel
- [DigiTaru projektiõpik: sissejuhatus](https://web.htk.tlu.ee/digitaru/projekt/front-matter/introduction/) ja [eesmärk](https://web.htk.tlu.ee/digitaru/projekt/chapter/1-1-eesmark/), Tallinna Ülikool
- [DigiTaru õpik: kasutajakeskne disain ja prototüüpimine](https://web.htk.tlu.ee/digitaru/disain/)
