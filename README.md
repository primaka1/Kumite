# Kumite taktika

**Igraj:** [https://primaka1.github.io/Kumite/](https://primaka1.github.io/Kumite/)

Taktička igra karate borbe (kumite) za mobitel. Igrači naizmjence biraju napadačku kombinaciju i obranu, a igra boduje razmjenu i objašnjava zašto je obrana uspjela ili nije.

## Načini igre

- **Protiv računala:** računalo ima skrivenu naviku (bježi, kontrira, blokira ili napada). Na kraju borbe saznaš koja je bila i kako se protiv nje boriti.
- **Dva igrača na jednom mobitelu:** prije svakog skrivenog izbora pojavi se zaslon da drugi igrač ne gleda.
- **Online preko koda sobe:** jedan igrač otvori sobu i pošalje poveznicu ili kod od 5 znakova. Prvi koji uđe igra kao AO, a svi ostali koji uđu u istu sobu su gledatelji i prate borbu uživo. Ako se veza prekine ili se stranica ponovno učita, igra se sama ponovno spaja i borba se nastavlja.
- **Kartice poteza:** devet kombinacija kao animacije sa strane i odozgo, s tekstom napada, znaka i obrane. Animacija se prikazuje i nakon svake razmjene u igri.

## Postavljanje na GitHub Pages

1. Na github.com otvori **New repository**, npr. `Kumite`, i označi **Public**.
2. Klikni **uploading an existing file** i povuci `index.html` i `README.md`. Zatim klikni **Commit changes**.
3. Otvori **Settings → Pages**. Pod **Branch** odaberi `main` i mapu `/ (root)`, pa **Save**.
4. Nakon 1 do 2 minute igra je na adresi [https://primaka1.github.io/Kumite/](https://primaka1.github.io/Kumite/). Adresa razlikuje velika i mala slova u nazivu repozitorija.

## Ažuriranje igre

U repozitoriju klikni `index.html`, zatim ikonu olovke ili **Add file → Upload files** i učitaj novu datoteku s istim imenom. Klikni **Commit changes**. Za 1 do 2 minute nova verzija je na istoj adresi. Na mobitelu osvježi stranicu.

## Napomene

- Online način šalje poteze preko dva besplatna javna internet posrednika (MQTT: broker.emqx.io i broker.hivemq.com), pa radi na bilo kojoj mreži. Posrednike ne jamči nitko. Ako mreža blokira priključke 8084 i 8884 (neke školske mreže), spajanje neće uspjeti. Ostala dva načina rade uvijek.
- Igrač koji otvori sobu neka nakon slanja poveznice vrati igru na ekran. Gost čeka do 3 minute. Ako se domaćinova stranica u međuvremenu ponovno učita, soba se nastavlja s istim kodom.
- Poteze na posredniku može vidjeti svatko tko zna kod sobe. Igra ne šalje imena ni druge osobne podatke. Igrač koji otvori sobu treba nakon slanja poveznice vratiti se u igru i držati je otvorenu na ekranu.
- Igra ne traži prijavu, ne pita za imena i nema dopisivanja. Statistika se sprema samo na uređaju na kojem se igra.
- Kombinacije i obrane su pojednostavljene za učenje taktike. Pravilnu tehniku pokazuje trener.
