# Objašnjenja glavnih dijelova koda

Neki bitniji dijelovi samog projekta detaljno objašnjeni i prikazani.

## Kretnja igrača

Za svaku platformer igricu vrlo je važno imati igrača koji ima dobro definirane kretnje. Po time se misli na dobru responzivnost i ugodnu kretnju. Vrlo je izazovno postići zadovoljavajuću implementaciju kretnji zbog vrlo velikog broja mogućnosti same implementacije. U ovom projektu mi smo se odlučili na implementaciju koja se fokusira na gravitacijski utjecaj i skaliranje. RigidBody komponenta zaslužna je za fiziku. Prate se stanje kretnje, orijentacija, skok i padanje. Ukoliko je igrač na tlu povjerava se unos podataka, a ako je u zraku onemogućava se ponovno skakanje i dupli skok te se prilagođava gravitacija i padanje samog igrača.

Isječak koda ispod prikazuje nam nekoliko uvjeta unutar `if` tvrdnje prema kojima se određuje na koji će način gravitacija utjecati na igrača s obzirom na to gdje se nalazi te jeli u zraku ili na podu.

Funkcija SetGravityScale služi kako bi namjestila pomoću parametara utjecaj gravitacije na igrača.


```cs
        // If falling and we press the down button
        if (rb.velocity.y < 0 && moveInput.y < 0)
        {
            // Much higher gravity if holding down
            SetGravityScale(Data.gravityScale * Data.fastFallGravityMult);
            // Caps maximum fall speed, so when falling over large distances we don't accelerate to insanely high speeds
            rb.velocity = new Vector2(rb.velocity.x, Mathf.Max(rb.velocity.y, -Data.maxFastFallSpeed));
        }
        else if (isJumpCut)
        {
            // Higher gravity if jump button released
            SetGravityScale(Data.gravityScale * Data.jumpCutGravityMult);
            rb.velocity = new Vector2(rb.velocity.x, Mathf.Max(rb.velocity.y, -Data.maxFallSpeed));
        }
        else if ((isJumping || isJumpFalling) && Mathf.Abs(rb.velocity.y) < Data.jumpHangTimeThreshold)
        {
            SetGravityScale(Data.gravityScale * Data.jumpHangGravityMult);
        }
        else if (rb.velocity.y < 0)
        {
            // Higher gravity if falling
            SetGravityScale(Data.gravityScale * Data.fallGravityMult);
            // Caps maximum fall speed, so when falling over large distances we don't accelerate to insanely high speeds
            rb.velocity = new Vector2(rb.velocity.x, Mathf.Max(rb.velocity.y, -Data.maxFallSpeed));
        }
        else
        {
            // Default gravity if standing on a platform or moving upwards
            SetGravityScale(Data.gravityScale);
        }

```



Što se tiče brzine kretnje potrebno je definirati maksimalnu brzinu i akceleraciju, kada se igrač kreće u jednom smjeru on će ubrzavati do maksimalne brzine. Kretanje zrakom ima odvojene vrijednosti akceleracije i maksimalne brzine što omogućuje prilagodbu, te veću ili manju kontrolu kretanja u zraku.
Ovisno o tome koliko se dugo drži tipka za skok igrač će skočiti više ukoliko je zadržana duže, te niže ukoliko je tipka prije otpuštena.

```cs


        if (CanJumpCut()) {
            rb.AddForce(Vector2.down * rb.velocity.y * 0.5f, ForceMode2D.Impulse);
            isJumpCut = true;
        }


```

Kada je tipka za skok otpuštena dodaje se vektor sile prema dolje magnitude pola trenutne vertikalne brzine. 




