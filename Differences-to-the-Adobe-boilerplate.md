## Adobe Boilerplate
The main build process and configuration of the page is implemented in two files: `aem.js` and `sripts.js`.

### aem.js
Sets up the page environment and starts RUM sampling. 
Contains the `buildBlock` function, loading functions like `loadBlock`, `loadCSS` and `loadScript` as well as decorating functions like `decorateSections` and `decorateBlock`.

<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/3d82e4e2-817e-4b4e-b228-c3fea468f852" width="700" />

### scripts.js
Implements three load functions for the different loading phases:

`loadEager`:
* Loads everything needed to get to LCP.
* Sets metadata of the page.
* Decorates sections, blocks, buttons and icons.
* Sets body on visible.

`loadLazy`:
* Loads everything that doesn't need to be delayed (blocks, header, footer, css, fonts).

`loadDelayed`:
* Loads everything that happens a lot later, without impacting the user experience.

## EDS Team Boilerplate
The main build process and configuration of the page is implemented in three service files (main, block and section) and initiated in the `main.ts` file.

### main.service.ts
Sets up the page environment.
Implements two load functions for the different loading phases: `loadEager` and `loadLazy`.

`loadEager`:
* Loads everything needed to get to LCP.
* Sets metadata of the page.
* Initialises sectionService.
* Calls the `decorateBlocks` function of the blockService.
* Sets body on visible.

`loadLazy`:
* Loads everything that doesn't need to be delayed (blocks, css, fonts).

### block.service.ts
Decorates all blocks.

### section.service.ts
Adjusts the markup of every section.