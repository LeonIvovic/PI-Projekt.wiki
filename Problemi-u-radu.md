# Problemi prilikom razvoja
Zapisivati svakakve probleme različitih vrsti kako bi se izbjegli u budućnosti i bez puno gubitka vremena.

### Problem da igrač ne želi skočiti

Ovaj problem se često može dogoditi iz nepažnje ili iz zaborava pa umjesto da se gube sati na ovom problemu dobro ga je imati zapisanog. Naime ukoliko igrač skače na nekoj platformi a ne skače na ostalima problem je ili u box collideru pojedine platforme ili u opcija layer pojedine platforme nije postavljena na `Ground`. Ukoliko su sve platforme postavljene na layer `Ground` a igrač još uvijek ne skače, potrebno je provijeriti je li [PlayerMovement.cs -> Ground Layer](https://github.com/LeonIvovic/PI-Projekt/blob/main/Assets/Scripts/PlayerMovement.cs#L24) postavljen na `Ground` u editoru.