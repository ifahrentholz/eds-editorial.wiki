## **Description**

A set of modular files was used for configuring and building web applications using Vite.

## **Features**

* Dynamic configuration:
* * Utilized the config.ts file to flexibly adjust application settings such as source file paths and icon types.
* Building with Vite:
* * Facilitated the application building process by using helper functions in the vite.helpers.ts file, allowing for dynamic generation of block entries and icon type definitions.

## **File Structure**

* **config.ts:** Contains the definition of the Config interface and application configuration, including source file paths and other settings.

 > `export interface Config {`

>    `mainTsPath: string;`

>  `}`

>  `export const config: Config = {`

>    `mainTsPath: 'src/main.ts',`

>  `};`
* **vite.helpers.ts:** Houses helper functions for generating block entries and icon type definitions, utilizing data from the config.ts file.

> `const getBlockEntry = (blockName: string, fileType: string): string | null => {`

>   `const filePath = resolve(__dirname,``src/blocks/${blockName}/${blockName}.${fileType}``);`

>   `return existsSync(filePath) ? filePath : null;`

> `};`
* **vite.config.ts:** Configured the Vite build tool, leveraging helper functions in the vite.helpers.ts file to adjust the application building process according to settings defined in config.ts.

> `import { defineConfig } from 'vite';`

> `import { generateBlockEntries, generateIconNameType } from './vite.helpers';`

> `import { config } from './config.ts';`

> `export default defineConfig(() => {`

>   > `generateBlockEntries();`

> >   `generateIconNameType();`

> >   `const { mainTsPath, mainScssPath } = config;`

>   `return {`

> >    ` `main: mainTsPath,``

> `>     `styles: mainScssPath,``

>   `};`

> `});`


