# Odabir optimalne lokacije za stadion hrvatske nogometne reprezentacije

Studentski projekt iz kolegija **GIS u primjeni**
Geodetski fakultet Sveučilišta u Zagrebu — diplomski studij, smjer Geoinformatika
Mentor: prof. Mateo Gašparović
Autori: **Leo Žagar** i **Kristijan Osojnički**

Ovaj repozitorij sadrži **interaktivni web-GIS** kojim se prikazuju rezultati
analize traženja najbolje lokacije za nogometni stadion u Hrvatskoj.

## Ukratko o postupku

Lokacije su određene višekriterijskom analizom (MCDM) metodom ponderiranog
linearnog zbrajanja (WLC), gdje su težine kriterija dobivene metodom **AHP**.
Analiza je rađena u GRASS GIS-u na podacima za cijelu Hrvatsku (ceste,
željeznice, vode, naselja, namjena prostora, nagib terena, aerodromi, bolnice,
turistički sadržaji). Maskom su isključena neprikladna područja (voda, gusto
urbano, zaštićena priroda, prevelik nagib i zaštitni pojasevi), a preostali
prostor je ocijenjen i rangirani su najbolji kandidati.

## Pokretanje web-GIS-a

Otvori `webgis/index.html` u pregledniku (dvoklik). Potreban je internet jer se
podloga (OpenStreetMap) i Leaflet učitavaju s weba; svi ostali podaci su
ugrađeni u `bands.js`. U aplikaciji se uživo mogu mijenjati težine kriterija i
zaštitni pojasevi te pratiti kako se mijenja karta pogodnosti i kandidati.

## Izvori podataka

- **OpenStreetMap** — ceste, željeznice, vode, naselja, turistički sadržaji
  (© OpenStreetMap suradnici, ODbL)
- **CORINE Land Cover 2018** — namjena prostora (Copernicus / EEA)
- **Natura 2000 / zaštićena područja** (DZZP / EEA)
- **Digitalni model reljefa (DEM)** — za izračun nagiba

## Licenca

Objavljeno pod [MIT licencom](LICENSE). Ulazni podaci podliježu uvjetima svojih
izvora (vidi gore).
