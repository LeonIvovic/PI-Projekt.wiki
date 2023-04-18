# Neprijatelj se ne miče
## Opis problema
Problem nastaje prilikom mijenjanja `Position` varijable protivnika u C# skripti dodijeljenoj tom entitetu. Iako se `Position` varijabla zamijeni, odmah nakon toga se resetira na originalnu vrijednost, što daje dojam da se neprijatelj ne miče.
## Rješenje
Problem je u tome što `Animator` prebriše vrijednosti ako ih mijenjamo, te je potrebno napraviti Parent objekt u kojem stavimo `Enemy` objekt, te umjesto `Enemy` objekta mijenjamo poziciju Parent objekta, čime mijenjamo vrijednosti svih njegovih Child objekata, uključujući `Enemy` objekt.