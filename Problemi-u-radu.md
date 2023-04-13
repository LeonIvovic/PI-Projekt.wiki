# Problemi prilikom razvoja
Zapisivati svakakve probleme različitih vrsti kako bi se izbjegli u budućnosti i bez puno gubitka vremena.

## Igrač ne može skočiti

### Opis problema
Ovaj problem se često može dogoditi iz nepažnje ili iz zaborava pa umjesto da se gube sati na ovom problemu dobro ga je imati zapisanog. Igrač se može kretati lijevo/desno, ali ne može skakati ili može skakati samo na određenim platformama a ne na svima. Naime ukoliko igrač skače na nekoj platformi a ne skače na ostalima problem je ili u box collideru pojedine platforme ili u opcija layer pojedine platforme nije postavljena na `Ground`. 

### Rješenje
Igrač može skočiti jedino ako je na tlu, a to se provjerava kontaktom `GroundCheck` objekta sa nekim objektom koji ima postavljen ispravan layer.
Layer koji se provjerava se definira u [PlayerMovement.cs -> Ground Layer](https://github.com/LeonIvovic/PI-Projekt/blob/main/Assets/Scripts/PlayerMovement.cs#L24) preko Editora, a trenutno je postavljen na `Ground`
Kako bi kontakt bio registriran, platforma ili objekta treba imati i `Collider 2D` komponentu (bilo kojeg tipa: box, circle, polygon...)

Prema tome, ako je problem na nekoj specifičnoj platformi, moguće je da platformi nedostaje `Box collider 2D` komponenta ili njezin layer nije postavljen na `Ground`.
Ako je problem na svim platformama, potrebno je pregledati igrača, te jesu li sve potrebne vrijednost definirane u `PlayerMovement` skripti i `PlayerMovementData`. Npr. provjeriti maksimalni mogući skok, postojanje ground check objekta i njegova povezanost sa `PlayerMovement` skriptom, ispravno postavljeni layer u `PlayerMovment` skripti i slično.
Kada dodamo te promjene igrač bi opet trebao moći skakati. Ukoliko problem nije riješen možda je do implementacije kretanja igrača no za to je vrlo mala šansa ili je možda u pitanju potpuno novi još ne viđeni problem.