# Time in words

Two small browser games for practising how to write the time in English, such as
"twenty-five to four". The time is always a multiple of five minutes, shown on an
analog and a digital clock.

- `index.html`: the start page, which shows the current time in words
- `time-cats.html`: the game with cats on a city roof
- `time-quokkas.html`: the game with quokkas on a beach

Classic mode asks ten questions. In crazy mode every right answer adds an animal
and every wrong answer sends one away.

## Running it

There is nothing to build: open `index.html` in a browser. Keep the three files
together, because they link to each other by name.

The 3D animals use [Three.js](https://threejs.org) from cdnjs and the lettering
comes from Google Fonts, so both need an internet connection.

## Deploying

GitHub Pages serves this repository as it is. In the repository settings, under
Pages, choose "Deploy from a branch", then `main` and `/ (root)`. After that,
every push to `main` updates the site. The empty `.nojekyll` file tells Pages to
skip its Jekyll build.
