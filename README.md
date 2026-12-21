# Kumite taktika

Taktička igra karate borbe (kumite) za mobitel. Igrači naizmjence biraju napadačku kombinaciju i obranu, a igra boduje razmjenu i objašnjava zašto je obrana uspjela ili nije.

## Načini igre

- **Protiv računala:** računalo ima skrivenu naviku (bježi, kontrira, blokira ili napada). Na kraju borbe saznaš koja je bila i kako se protiv nje boriti.
- **Dva igrača na jednom mobitelu:** prije svakog skrivenog izbora pojavi se zaslon da drugi igrač ne gleda.
- **Online preko koda sobe:** jedan igrač otvori sobu i dobije kod od 5 znakova, a drugi ga upiše na svom mobitelu.

## Postavljanje na GitHub Pages

1. Na github.com otvori **New repository**, npr. `kumite-igra`, i označi **Public**.
2. Klikni **uploading an existing file** i povuci `index.html` i `README.md`. Zatim klikni **Commit changes**.
3. Otvori **Settings → Pages**. Pod **Branch** odaberi `main` i mapu `/ (root)`, pa **Save**.
4. Nakon 1 do 2 minute igra je na adresi `https://primaka1.github.io/kumite-igra/`.

## Napomene

- Online način koristi besplatni javni poslužitelj PeerJS samo za spajanje dvaju mobitela. Ne jamči ga nitko, pa na nekim školskim ili mobilnim mrežama spajanje možda neće uspjeti. Ostala dva načina rade uvijek.
- Igra ne traži prijavu, ne pita za imena i nema dopisivanja. Statistika se sprema samo na uređaju na kojem se igra.
- Kombinacije i obrane su pojednostavljene za učenje taktike. Pravilnu tehniku pokazuje trener.
