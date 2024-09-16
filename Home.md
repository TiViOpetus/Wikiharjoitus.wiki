# Markdown-kieli
**Markdown** on sivunkuvauskieli, jolla tuotetaan erilaisia dokumentteja. Useimmat nykyaikaiset Web-palvelimet tukevat **html**:n lisäksi myös `.md`-tiedostoja.

## Koodikatkelmat
Koodikatkelmille eli snippeteille on oma merkintä, jota ei löydy painikkeista. Se tehdään kolmella `-merkillä.

```python
pii = 3.14159
def keha(halkaisija):
     return halkaisija * pii

def ympyran_ala(halkaisija):
    return (halkaisija / 2)**2 * pii

print('ympyrän ala on ', ympyran_ala(1))

lista = [1, 3, 3, 6]
monikko = (1, 5 ,5)
joukko = {'a', 'x', 'z'}
sanakirja = {'koira' : 'hund', 'kettu' : 'räv', 'karhu' : 'björn', 'virtahepo' : 'flodhäst'}
kaupungit = ['Turku', 'Tampere', 'Oulu']
kaupungit.sort()
print(kaupungit)
```
## Taulukot
Taulukot luodaan pystyviivojen `|` ja tavuviivojen `-` avulla. Seuraavassa esimerkissä on kolmen sarakkeen taulukko:

| Englanti | Suomi | Käyttötarkoitus |
|---|---|---|
Shift | Vaihto | Iso kirjain tai näppäinhatun ylempi merkki
Backspace | Askelpalautin | Poistaa kirjaimen kursorin vasemmalta puolelta
Delete | Korjausnäppäin | Poistaa kirjaimen kursorin oikealta puolelta
Space(bar) | Välilyönti | Tyhjä väli tai pelkkä aksenttimerkki
Tabulator (tab) | Sarkausnäppäin (sarkain) | Tyhjää, esim 4 väliä
Tilde | Tilde, nasaali, liudentuma | `~`-merkki
Upper mark | Hattu | `^`-merkki
Back tick | Accent grav | `-merkki Markdown: koodin alku ja loppu
Tick | Accent equ | `´`-merkki
Slash | Kauttaviiva | `/`-merkki
Back slash | Kenoviiva | `\`-merkki

### Harjoitus1
Selvitä, minkä nimisiä ovat erilaiset sulkeet (bracket) ja tee niistä taulukko, johon tulee 3 saraketta: Nimi suomeksi, Nimi englanniksi ja Symboli sekä näppäinkomento. Näppäinkomennot koodina (harmaalla pohjalla).

| Suomi | Englanti | Symboli ja näppäinkomennot |
|---|---|---|
(Kaari)sulku | (Arch) bracket | `( )` `VAIHTO` + `8` ja `VAIHTO` + `9`
Hakasulku | Square bracket | `[ ]` `ALT GR` + `8` ja `ALT GR` + `9`
Aaltosulku | Curly bracket | `{ }`  `ALT GR` + `7` ja `ALT GR` + `0`
Kulmasulku | Angle bracket | `< >` `<` ja `SHIFT` + `<`

> :warning: Githubin markdown ei tue ylä ja alaindeksejä normaalilla tavalla, vaan joudumme käyttämään **html**-tageja niiden tekemiseen. 

## Ala- ja yläindeksit
Indeksiin tulevat kirjaimet ja numerot vaativat html-tagien käyttämistä. Yläindeksi (superscript) saadaan aikaiseksi `<sup> indeksi </sup>` avulla. Alaindeksi (subscritp) taas tehdään `<sub> indeksi </sub>` merkinnällä.

Esimerkiksi neliömetri on m<sup>2</sup> tai veden kemiallinen kaava H<sub>2</sub>O