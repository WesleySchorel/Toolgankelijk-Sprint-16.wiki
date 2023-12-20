## Netlify
Na week 2 vonden we het tijd om de website online te zetten. Dit hebben we gedaan door gebruik te maken van netlify. 

1. Ik starte met een account aan te maken en deze te koppelen met mijn github account.
2. Vervolgens kwam ik terecht op het Netlify dashboard. Hier klikte ik op de knop "Add new website" en klikte op de optie "Import an existing project"

![image](https://github.com/WesleySchorel/your-tribe-for-life-profile-card/assets/112857487/be795fae-7f81-496e-988b-7556ff17067c)
![image](https://github.com/WesleySchorel/your-tribe-for-life-profile-card/assets/112857487/c669fb54-3214-49f0-ad43-f38b3dfb03ac)

3. De volgende stap was om via github de juiste repository te deployen.

![image](https://github.com/WesleySchorel/your-tribe-for-life-profile-card/assets/112857487/6b848d80-67c2-4406-8dfe-01dfa9287bfa)

4. Voeg twee variables toe bij Environment variables (HYGRAPH_KEY en HYGRAPH_URL)
Om er voor te zorgen dat netlify connectie kan met onze hygraph moest ik onze hygraph url en hygraph url apart meegeven in netlify)

5. Vervolgens handelt Netlify het deployen af en staat de website online.

6. Ik heb een custom domein ingesteld zodat het duidelijker is waar de website over gaat.

![image](https://github.com/WesleySchorel/lose-your-head-the-client-case/assets/112857487/a1294320-0ab1-4844-a34d-b6ee69507a34)

## Error
Tijdens het deployen van onze website liepen we tegen een error aan. Dit kwam omdat onze hygraph gegevens in een .env bestand staan waardoor netlify er niet bij kan en dus niet door kon met deployen. Dit heb ik opgelost door te kijken of het mogelijk was deze via netlify zelf mee te geven. Ik heb hiervoor toen twee variables aangemaakt met de juiste informatie, het deployen ging hierna succesvol. 