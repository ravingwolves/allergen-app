# Allergenen checker

Een eenvoudige webapp die ingrediënten controleert op je eigen lijst met allergenen. Werkt in de browser op je telefoon, zonder account.

- **Streepjescode scannen** met de camera (of een foto). De ingrediënten komen live uit [Open Food Facts](https://world.openfoodfacts.org), ook voor Duitse producten.
- **Foto van het etiket**: de tekst wordt in de browser gelezen met Tesseract.js (Nederlands en Duits).
- **Ingrediënten typen** of **product zoeken op naam** (Nederland, Duitsland of alle landen).
- **Mijn lijst**: profielen en per ingrediënt kiezen (kan ik eten, beperken, vermijden, gevaarlijk). De woordenlijst kent Nederlandse en Duitse termen.
- **Mijn producten**: bewaarde producten, met een melding als de ingrediënten veranderen.

Alles wat je instelt blijft op je eigen telefoon (localStorage). Via Mijn lijst > Profielen beheren kun je een link met je lijst maken of een reservekopie opslaan.

Tip: zet de app op je beginscherm (Delen > Zet op beginscherm). Dan blijft je lijst ook op een iPhone goed bewaard.

Productgegevens: Open Food Facts (ODbL). Streepjescodes lezen: ZXing (Apache-2.0, zie zxing-LICENSE.txt). Tekst lezen: Tesseract.js (Apache-2.0).
