# Concrete Crown

Upload the extracted contents together to a new private GitHub repository. Keep package.json at the repository root. In Base44 Base Code, connect GitHub, select this repository and open a preview.

Use Node 22 or 24. Install with `npm install`, preview with `npm run dev`, build with `npm run build`. Static output is dist. The original game also works directly on a static server from game/ without Node dependencies.

## First message for Base Code

Run the existing Concrete Crown game with npm run dev. Keep the current WebGL city, camera, endless forward movement, art, controls, UI and local saves. Preserve the classic script order in game/index.html. Check the title screen, start a run, test steering, pause and resume at phone size. Report missing files or runtime errors before making any design changes. If something blocks preview, make only the smallest fix and explain it.

## Source map

Edit game/ directly. index.html and style.css define the layout. ui.js handles menus and local saves. render.js draws the canvas overlay. city.js handles the camera and WebGL world. run.js contains gameplay and synthesized sound. Keep art/ and fonts/ alongside the scripts. Player saves stay in the original browser and origin. The package includes no player data.
