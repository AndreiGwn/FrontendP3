# StudyPlanner - Slim Studeren, Beter Presteren

## Beschrijving
StudyPlanner is een mobiele app die studenten helpt hun studietijd efficiënt te plannen en bij te houden. De app biedt een overzichtelijke interface waarmee je studiesessies kunt inplannen, vakken kunt beheren en je voortgang kunt volgen. Het doel is om studenten te ondersteunen bij het ontwikkelen van een consistente studiegewoonte.

## Doelgroep
- MBO/HBO/WO studenten die hun studietijd beter willen organiseren
- Zelfstudie-leerlingen die structuur nodig hebben
- Iedereen die een overzicht wil van hun leervoortgang

## Basisfuncties
- **Vakken beheren**: Vakken toevoegen, bewerken en verwijderen
- **Studiesessies plannen**: Sessies inplannen met vak, datum en duur
- **Voortgang bijhouden**: Overzicht van bestede studietijd per vak
- **Navigatie**: Intuïtieve bottom tab navigatie tussen schermen

## Screenshots

*(Screenshots worden toegevoegd tijdens de ontwikkeling)*

## Technologieën
- React Native (Expo)
- React Navigation (Bottom Tabs)
- AsyncStorage voor lokale opslag

## Installatie
```bash
cd StudyPlannerApp
npm install
npx expo start
```
Scan de QR-code met Expo Go op je telefoon, of druk op `w` voor de webbrowser.

## Navigatie
De app maakt gebruik van **Bottom Tab Navigation** met de volgende schermen:
- **Home** - Overzicht van studiesessies voor vandaag
- **Vakken** - Beheer je vakken (toevoegen/verwijderen)
- **Voortgang** - Statistieken en overzicht van studietijd

Bottom Tab navigatie is gekozen omdat het de meest intuïtieve navigatiemethode is voor een app met 3 hoofdschermen. De gebruiker kan snel schakelen tussen de schermen zonder extra stappen.

## Logboek

### Week 1 - Project opzet
- App-idee bedacht: een studieplannings-app
- README.md aangemaakt met projectvoorstel
- Doelgroep en basisfuncties bepaald

### Week 2 - Navigatie (Opdracht 6)
- Bottom Tab Navigation geïntegreerd met React Navigation
- Drie hoofdschermen aangemaakt: Home, Vakken, Voortgang
- Navigatie gekozen op basis van gebruiksvriendelijkheid

### Week 3 - Functionaliteit uitbreiding (Opdracht 8)
- Studiesessie-functionaliteit toegevoegd op het Home-scherm
- Gebruikers kunnen nu sessies toevoegen met vak, duur en notities
- Timer-weergave voor actieve studiesessies

## Reflecties en leerpunten
- React Navigation is eenvoudig op te zetten en biedt veel configuratiemogelijkheden
- State management met useState is voldoende voor een kleine app, maar bij grotere apps zou Context API of Redux handiger zijn
- Het is belangrijk om vroeg na te denken over de datastructuur van je app
