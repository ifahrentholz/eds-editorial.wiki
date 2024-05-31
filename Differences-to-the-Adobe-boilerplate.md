## Adobe Boilerplate
The main build process and configuration of the page is implemented in two files: `aem.js` and `sripts.js`.

### aem.js
Sets up the page environment and starts RUM sampling. 
Contains the `buildBlock` function, loading functions like `loadBlock`, `loadCSS` and `loadScript` as well as decorating functions like `decorateSections` and `decorateBlock`.

<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/3d82e4e2-817e-4b4e-b228-c3fea468f852" width="700" />

### scripts.js
Implements three load functions for the different loading phases:

`loadEager`
* Loads everything needed to get to LCP.
* Sets metadata of the page.
* Decorates sections, blocks, buttons and icons.
* Sets body to visible.

<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/aea4b445-082e-445a-befe-d7180b852b98" width="700" />
<br><br>

`loadLazy`
* Loads everything that doesn't need to be delayed (blocks, header, footer, css, fonts).

<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/14a3ba8e-9b34-441f-a7bf-ccbcf91854fd" width="700" />
<br><br>

`loadDelayed`
* Loads everything that happens a lot later, without impacting the user experience.

<br>

## EDS Team Boilerplate

Entrypoint is the `src/main.ts` file, the main build process and configuration of the page though is implemented in the `src/app` folder. Once the document is in ready state `interactive` or `complete`, an instance of the HLX class is initialised.

### index.ts
The HLX class is found in the `src/app/index.ts` file and contains functions for every loading phase. Each function is called one after the other during initialisation.

<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/e8f25c7f-0ed0-43cf-a9e6-754ea9d03ed7" width="300" />
<br><br>

`beforeLoadEager`
<br>
Initialises RUM sampling and adds language, template and theme to the document.

<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/c45c257e-dcae-4578-b54b-cf7279f5b710" width="700" />
<br><br>

`loadEagerPromise`
<br>
Decorates buttons and blocks, adjusts the markup and metadata of every section and sets the body to visible. Waits for LCP, then loads modules and styles for the first section.

<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/1facb544-7312-4ccf-998a-15120254f7f3" width="700" />
<br><br>

`loadLazyPromise`
<br>
Loads blocks, CSS and fonts.

<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/0ad6a2af-246a-4e03-8ceb-d42950e401f7" width="700" />
<br><br>

Every loading phase function iterates through an array that can be filled beforehand with tasks to be run during the corresponding phase.

<img src="https://github.com/ifahrentholz/eds-editorial/assets/156672452/536691a1-9d13-4bc6-a08c-6b65f52fcc16" width="300" />