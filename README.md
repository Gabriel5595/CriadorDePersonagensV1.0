# D&D Character Creator v1.0

An interactive console application in **Java 17 and Spring Boot** that walks a player through creating a Dungeons & Dragons 5th edition character, from rolling attributes to calculating hit points and armour class. Game data is read from JSON files, and every choice is saved back to JSON with **Jackson**.

Built for Instituto Infnet's Computer Engineering degree, December 2023. The game text is in Portuguese. The REST API version of this project is [CriadorDePersonagemV2.0](https://github.com/Gabriel5595/CriadorDePersonagemV2.0).

## How it works

The creation steps run in sequence as Spring `ApplicationRunner` components, ordered with `@Order`:

| Step | Loader | What the player does |
| --- | --- | --- |
| 1 | `PersonagemBasicoLoader` | Enters their own name and the character's name |
| 2 | `AtributosLoader` | Rolls 4d6 six times, drops the lowest die each time, and assigns the six results to Strength, Dexterity, Constitution, Intelligence, Wisdom and Charisma |
| 3 | `RacaLoader` | Chooses a race: Human, Elf or Dwarf |
| 4 | `ClasseLoader` | Chooses a class (Fighter, Rogue or Ranger), which also sets the character's skills |
| 5 | `EquipamentosLoader` | Picks weapon, armour, other gear and starting money |
| 6 | `VidaEDefesaLoader` | Gets hit points and armour class, calculated from class, armour and attributes |

Each step prints the result, saves it to its own JSON file and appends it to `Personagem.json`, which ends up holding the full character sheet.

## Project structure

```
consoleLoaders/            one ApplicationRunner per creation step
model/
  negocio/                 domain classes: Atributos, Raca, Classe, Arma, Armadura, Dados (dice), VidaEDefesa...
  service/mappers/JSON/    Jackson readers and writers for each domain class
  testes/                  manual test programs for each class
  documentacao/            UML class diagram, activity and state diagrams, step list
recursos/JSON/
  raca/, classe/, arma/, armadura/   game data (races, classes, weapons, armour)
  personagem/                        output: the character being created
```

The domain was designed before coding. The UML class diagram and the activity diagram are in `model/documentacao/` as images and Visio files.

## Tech stack

Java 17 · Spring Boot 3.1 · Jackson Databind · Lombok · Maven

## Running

Requirements: JDK 17.

```bash
git clone https://github.com/Gabriel5595/CriadorDePersonagensV1.0.git
cd CriadorDePersonagensV1.0
./mvnw spring-boot:run
```

Run it from the project root, because the JSON files are read and written with paths relative to it. Answers must match the options as written, with accents: `Anão`, `Força`.

## What I practised

- Modelling a rules-heavy domain in object-oriented Java, designed with UML first
- Serialising and deserialising objects with Jackson
- Using Spring's `ApplicationRunner` and `@Order` to drive a step-by-step flow
- Separating domain classes, data mappers and user interaction
