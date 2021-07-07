# Code Snippets

### Overskrifter

Kun 1 h1 for en side! h4, h5 og h6 er som regel unødvendige. Lad være med at få overskriften til at stå med fed med b-tagget. Det er unødvendigt, da den allerede står med fed. 
Husk at være konsistent med brugen af overskrifter på siden. Se evt. punktet "Gode regler for indhold". 

```html
<h1>Her er overskriften på hele siden. Der findes kun 1 af dem</h1>
```
```html
<h2>Her er en underoverskrift. Der kan være flere af mig</h2>
```
```html
<h3>Her er en under-underoverskrift</h3>
```

### Brødtekst

```html
<p>Her er en smule brødtekst</p>
```

```html
<p>Her er en smule brødtekst og noget skrevet med <b>fed</b></p>
```

```html
<p>Her er en smule brødtekst og noget skrevet kursiv <i>kursiv</i></p>
```

```html
<p>Her er en smule brødtekst med et linjebrud <br/>midt i det hele</p>
```

### Links

Href-attribut er adressen, som linket skal gå til. Hvis link skal åbne i en ny fane kan man sætte target-attributen til "_blank". Hvis det er lige meget, så undlad den.

```html
<a href="" target="_blank"></a>
```

### Indsæt billede

Src-attributen på img-tagget peger til den rå sti i dette repository, hvor filen ligger.
For at få den "rå"-adresse skal man klikke download for et billede. Man skal klikke RAW-knappen, hvis det er en svg-fil.

```html
<img src=""/>
```

### Placeholders i tekstfelter

```html
<textarea placeholder="Her er en tekst der forsvinder når man begynder at skrive i feltet"></textarea>
```

### Checkbokse

Indsæt følgende blok for hver checkboks. Skift id'et ud med noget entydigt, og udfyld 'name' og selve indholdet af labelen (de må gerne være ens).

```html
<div>
  <input type="checkbox" id="unikt_id" name="Min checkboks">
  <label for="unikt_id">Min checkboks</label>
</div>
```

### Øvrige kodebidder

```html
<!-- Insert on node 938 in the Mine Symptomer project -->

<h1>ØVELSEN: ”MINE VÆRDEIER”</h1>

<hr />
<div class="dragAndDropWrapper">
  <div class="valueWrapper flex">
    <p class="value" val="Socialt engagement">[<strong class="orangered">værdier til værdisortering ]</strong></p>

    <p class="value" id="val0" val="Socialt engagement">Jeg griber ind, når jeg ser noget uretfærdigt ske</p>

    <p class="value" id="val1" val="Tro">Min tro giver mig styrke</p>

    <p class="value" id="val2" val="Enhed med naturen">Det er mit mål at leve i harmoni med naturen</p>

    <p class="value" id="val3" val="Selverkendelse">Det er vigtigt for mig at reflektere over mig selv og min adfærd</p>

    <p class="value" id="val4" val="Sundhed">Jeg lægger stor vægt på sund kost</p>

    <p class="value" id="val5" val="Efterlade sig spor">Jeg forsøger at gøre verden til et lidt bedre sted</p>

    <p class="value" id="val6" val="Spiritualitet">Der findes ting, jeg vil betegne som hellige</p>

    <p class="value" id="val7" val="Udfordring">Jeg søger efter udfordringer</p>

    <p class="value" id="val8" val="Individualisme">Uafhængighed er utroligt vigtigt for mig</p>

    <p class="value" id="val9" val="Magt">Når jeg får muligheden for det, demonstrer jeg mine styrker</p>

    <p class="value" id="val10" val="Udvikling">Jeg søger stadig efter opgaver, der kan lære mig noget nyt</p>

    <p class="value" id="val11" val="Præstation">Det er vigtigt for mig at levere enestående præstationer</p>

    <p class="value" id="val12" val="Frihed">For mig står frihed over alt</p>

    <p class="value" id="val13" val="Viden">Jeg hører til dem, der gerne sætter spørgsmålstegn ved alt</p>

    <p class="value" id="val14" val="Kreativitet">Picasso havde ret i, at det vigtigste i livet er at være kreativ og
      fantasifuld</p>

    <p class="value" id="val15" val="Tradition">Jeg foretrækker at mit liv forløber i kendte baner</p>

    <p class="value" id="val16" val="Pragmatisme">Man bør altid være realist</p>

    <p class="value" id="val17" val="Moral">God opførsel er vigtigt for mig</p>

    <p class="value" id="val18" val="Fornuft">Fornuften er alle tings mål</p>

    <p class="value" id="val19" val="Fællesskab">Jeg har behov for nærhed til andre mennesker</p>

    <p class="value" id="val20" val="Morskab">Det er vigtigt for mig at grine hjerteligt mindst én gang om dagen</p>

    <p class="value" id="val21" val="Kærlighed">Jeg tager mig særligt tid til alt, der angår romantisk kærlighed</p>

    <p class="value" id="val22" val="Afslapning">Man bør forkæle sig selv jævnligt</p>

    <p class="value" id="val23" val="Omsorg">Jeg gør mig ofte tanker om, hvordan jeg kan glæde andre</p>

    <p class="value" id="val24" val="Nærvær">Jeg ønsker at være helt tilstede i hvert øjeblik af mit liv</p>

    <p class="value" id="val25" val="Indre balance">Jeg stræber efter indre harmoni</p>
  </div>

  <div class="colWrapper flex">
    <div class="colItem">
      <h3 class="colTitle">Uenig</h3>

      <div class="valueCol low" id="col0">&nbsp;</div>
    </div>

    <div class="colItem">
      <h3 class="colTitle">Enig</h3>

      <div class="valueCol high" id="col1">&nbsp;</div>
    </div>
  </div>

  <p><textarea id="valueSorter" name="valueSorter" data-storage-id="value_sort"></textarea></p>
</div>

<hr />
<p>Nu skal du undersøge dine værdier. Du gør det ved at tage stilling til en række udsagn om ting, som andre har funder
  vigtige. Du skal afgøre, om de også er vigtige for dig.</p>

<p>Hvis udsagnet passer godt på dig, kan du klikke på det og trække det ud til højre i den grønne cirkel. Hvis udsagnet
  ikke passer godt på dig, trækker du det ud til venstre i den røde cirkel.</p>

<figure class="center align-top"><img alt="SKRIV EN BESKRIVELSE HER"
    src="/sites/default/files/easy/Værdisortering.png" />
  <figcaption>&nbsp;</figcaption>
</figure>

<p>Nu har du sorteret udsagnene første gang. Du skal nu udvælge de vigtigste 3-5 udsagn. De udsagn, som er vigtigst for
  dig, trækker du til højre i den grønne cirkel. De udsagn, som er lidt mindre vigtige, trækker du til venstre i den
  røde cirkel</p>

<p>&nbsp;</p>

<p>&nbsp;</p>

<figure class="center align-top"><img alt="SKRIV EN BESKRIVELSE HER" height="316"
    src="/sites/default/files/easy/Note-Prioritering.png" width="475" />
  <figcaption>&nbsp;</figcaption>
</figure>
```