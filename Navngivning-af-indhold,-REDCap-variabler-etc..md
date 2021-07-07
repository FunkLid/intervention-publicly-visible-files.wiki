# Navgivning

Navngivningen er noget af det vigtigste og sværeste, når man et nyt behandlingsprogram skal laves. Det gør en kæmpe forskel for, hvor nemt eller svært det bliver senere hen at finde rundt i indholdet i et program og de tilhørende id'er, som er blevet brugt både før og efter den første test af programmet.

### Deskriptive og kortfattede titler

F.eks. kan det være problematisk at navngive moduler efter deres placering i en rækkefølge af moduler. Det kan illustreres med et eksempel:

Tobias har behandlingsprogrammet med navnet Mit Behandlingsprogram. Programmet har 10 moduler i alt. Derfor har Tobias valgt at navngive moduler på platformen efter systemet "Mit Behandlingsprogram - Modul 1" og derefter.
Men nu er der gået 3 måneder og det viser sig efter test, at det faktisk er mere optimalt, at modul 1 bytter plads med modul 2, og at modul 3 bytter på plads med modul 4. Og så har vi problemet. For nu har modul 1 faktisk titlen og symstemtitlen modul 2 og modul 2 har faktisk titlen og systemtitlen modul 1. Det samme med modul 3 og 4. Nu begynder det at blive ekstremt svært at holde styr på, hvad der ligger hvor, fordi der er en sammensmeltning af navnet på modulet og en rækkefølge, som skal være fleksibel og uafhængig fra navnene. Og problemet bliver faktisk værre. For det samme gør sig gældende for REDCap, hvor han har brugt samme system. 
3 mdr senere sidder Tobias i sin lejlighed og bruger variablen "modul_1_side_4_øvelse_3" på selve Modul 2 Side 2 Øvelse 1. Navngivningen er gået galt, og han kan ikke finde rundt i noget længere.

#### Derfor: Giv meget gerne moduler en deskriptiv systemtitel. "Modul 4" er ikke særlig deskriptivt. "Min fysiske energi" er til gengæld nemt at huske og har forbindelse direkte til indholdet af selve modulet. Det kan også nemt laves om til en kortfattet systemtitel som f.eks. "energi", "fysisk" eller lign. som er kortfattet, men deskriptivt alligevel. 

### Et eksempel på god navngivning

Tobias har behandlingsprogrammet "Tobias' underlige program", som har projektnavnet "TSC". TSC har 3 moduler:

* Alkohol er god terapi
* Få mindre styr på dine tanker
* Jeg er træt af at høre på komikere udtale sig om ting de ikke aner noget om (Ja, især dig Brian Mørk)

Tobias kan godt lide at give sine moduler meget lange titler, fordi han ikke ved bedre. De 3 moduler har derfor indenfor Tobias' eget system fået nogle kortere titler: Alkohol, tanker, udtale. 

Tobias opretter de 3 moduler på selve platformen under "Indhold" og "Add Content" og giver dem de korte titler som systemtitel og de lange som overskrift indenfor modulet. Tobias ved, at systemtitlens navn bare skal hjælpe ham selv med at holde styr på modulet imens selve overskriften er den patienter ser. 

Men Tobias har inden han har færdiggjort det første program allerede fået en million ideer til nye behandlingsprogrammer, fordi hans hoved ikke har en stopklods og det første program er ikke så lovende som han troede. Hans patienter har det ikke så godt, så han laver et nyt program for at give dem behandling for det første program. 
Tobias er snedig og beslutter sig derfor for at alle modulerne, som hører til det første behandlingsprogram i systemtitlen skal have præfixet "TSC", som er det korte, interne projektnavn, som alligevel ikke er offentligt. Så det første modul i program 1 hedder nu i systemtitlen "TSC-alkohol. Tobias har valgt ikke at lave mellemrum på siderne af bindestregen, fordi han kender sig selv og ved, at han kommer til at glemme mellemrummene alligvel. Han opererer heller ikke med blokbogstaver i systemtitlen, fordi det kan han ikke administrere, når han laver behandlingsprogrammer, imens han er påvirket. 
 
Det viser sig at være en god ide, fordi senere kan Tobias bare søge på "TSC" efter content type "moduler", og så ved han, at det kun er modulerne for det første program, der dukker op. Hvis Tobias ikke havde 2 programmer liggende på den samme underside, så kunne han have undladet præfixet, for så giver det sig selv, at alle moduler hører til det program. Men i det her tilfælde, hvor der er flere programmer på samme underside til internetbehandling.dk giver det mening. 

Når Tobias laver modulsider til sine 3 moduler, så bibeholder han navnet for modulet og forlængere det bare med "-side-x", hvor x er sidetallet. Tobias vil gerne lave deskriptive systyemtitler til alle 300 sider i programmet, men det bliver simpelthen for meget arbejde, fondsmidlerne er opbrugte, alle er trætte og det kommer næsten til at gøre det sværere at finde rundt i. 
Så side 1 i modul 1 (TSC-alkohol) kommer til at hedde "TSC-alkohol-side-1" i systemtitlen, og så finder han senere på en bedre titel, som kan komme i "Overskrift"-feltet for siden og som er den hans patienter kommer til at læse. 
"TSC" er deskriptivt nok præfix til at identificere det enkelte program og "alkohol" er deskriptivt og kort nok til at man både kan kende modulet og skrive det hurtigt. 

#### Ok, ok, men hvad gør han så for at sikre, at variablerne er navngivet fornuftigt, og at det senere er til at finde rundt i?