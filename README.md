# Julskattjakten

En digital julskattjakt för mobilen. Spelaren skriver sitt namn, löser fem stationer och tar sig till julfesten. Spelaren löser fem stationer i tur och ordning, och varje station ger en siffra till kodlåset på slutet:

1. **Korsord** – blandad allmänbildning med en gnutta jul
2. **Sudoku** – 6 × 6, unik variant för varje spel; siffran i den markerade rutan är nästa kodsiffra
3. **Frågesport** – åtta blandade frågor, fel svar ger 15 s straff
4. **Chiffer** – Caesarchiffer där nyckeln är spelarens sudokusiffra; meddelandet döljer en slumpad siffra
5. **Kodlåset** – lås upp dörren till julfesten med de fyra siffrorna

Sudoku och chiffer slumpas för varje spel, så slutkoden skiljer sig mellan spelarna. I mål visas spelarens namn, tid (inklusive straff), ett grattismeddelande och en topplista för enheten. Framstegen sparas i webbläsaren, så sidan kan laddas om mitt i spelet.

Spelet finns på svenska, finska, spanska och engelska – spelaren väljer språk på startsidan. Korsord, frågor och chiffer är anpassade för varje språk.

Statisk sida: allt finns i `index.html`, utan byggsteg eller beroenden.
