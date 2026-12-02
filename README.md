<p align="center"><img src="docs/assets/banner.svg" width="100%" alt="Pokedex: A Pokédex web page built on the public PokeAPI"></p>

A static Pokédex web page that loads Pokémon from the public [PokeAPI](https://pokeapi.co/). It was built by a two-person team in November 2021 as coursework at Universidad Distrital Francisco José de Caldas.

> **Status:** finished in 2021. Kept as an archive; not maintained. The Heroku deployment it once had is no longer online.

## What it does

- Fetches Pokémon #1 to #799 from PokeAPI in the browser and shows each one as a card.
- Each card has a button that opens a Bootstrap modal with the sprite, name, Pokédex number, weight, height and type.
- Plays Pokémon background music, with a button to pause and resume it.

## Stack

HTML · JavaScript (fetch, no framework) · Bootstrap 5 · Sass · live-server

## Run it

Untested since 2021.

```bash
npm install
npm start      # live-server
```

Then open the `src` folder in the page that live-server shows.

## Structure

```
src/
  index.html        the page
  JS/pokeApi.js     PokeAPI calls and card/modal templates
  JS/musica.js      music toggle
  styles/           Sass source and compiled CSS
  theme/            fonts, Poké Ball icon, music
package.json        live-server and Bootstrap
node_modules/       dependencies, committed with the source
```

## Credits

Carlos Stiven Mora Hoyos and Fabian Florez Florez Parga.
