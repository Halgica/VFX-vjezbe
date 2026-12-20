## DZ1 – Eksplozija (FX_Explosion)

**Efekt:** Efekt eksplozije koji sam radio za timski projekt (Low poly movement shooter)

**Događaj:** Igrač treba shvatiti da je na tom mjestu nešto eksplodiralo (npr. Bačva, granata).

**Referenca:** [link na video/GIF iz igre](https://www.youtube.com/shorts/fcdwElKUNcs).

**Video efekta:** [link na video](https://youtube.com/shorts/umSC4rnspRc)

**Faze:**
- Akcija (0–0,15 s): Core - Kratki jak bljesak
- Potvrda (0–0,6 s): Fire - Kratka vatra koja prati bljesak
- Posljedica (0-1.2 s): Debris - Komadi koji lete van iz eksplozije i padaju na tlo
- Slijeganje (0-1.3 s): Smoke - Tamni dim izlazi iz eksplozije te se smanjuje i nestaje


| Sloj | Uloga | Ključni modul |
|-------|-----------------|---------------|
| Core   | glavni trenutak – bljesak       | Burst 1, trajanje 0,15 s, Size over Lifetime 0,5 → 1, Billboard |
| Fire   | vatrena kugla                   | Burst 6, Shape Sphere (r 0,3), Start Size 1,2–2, Start Speed 0,3–1,5, Start Lifetime 0,5–0,7 s, Size over Lifetime 0,6 → 1 |
| Debris | komadi koji lete i padaju       | Burst 15, Shape Hemisphere, Start Speed 7, Mesh renderer (Cube), Collision, Rotation over Lifetime, Size over Lifetime → 0 |
| Smoke  | dim i slijeganje, tamna podloga | Burst 10, Shape Hemisphere, Mesh renderer (Cube), Size over Lifetime 0,4 → 1 → 0, Color over Lifetime alfa → 0, Alpha Blend |

**Varijanta:** FX_Explosion_Big – jača / veća eksplozija. Promijenjeno: Scaling Mode na svim slojevima prebačen na Hierarchy i root skaliran na 1,5× – cijeli efekt (bljesak, vatra, komadi, dim) je 1,5× veći

**Izvori:** Teksture korištene za ovaj efekt su sa vježbi (Soft, explosion_flipbook), low-poly materijali za Debris/Smoke iz timskog projekta, pomoć pri provjeri zahtjeva i pisanju README-a – AI.
