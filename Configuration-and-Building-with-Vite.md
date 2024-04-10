## **Description**

These configuration files provide a structured setup for building the project using Vite, encompassing various aspects such as TypeScript compilation, SCSS processing, asset management, and minification.


## **File Structure**

* **config.ts:** Sets the paths for the files to be compiled.

> <img width="677" alt="Screenshot 2024-04-10 at 15 31 36" src="https://github.com/ifahrentholz/eds-editorial/assets/72079771/a98f2737-3820-4330-9b38-64c6283a1e90">


* **vite.helpers.ts:** Houses helper functions for generating block entries and icon type definitions, utilizing data from the config.ts file.

> <img width="687" alt="Screenshot 2024-04-10 at 15 28 09" src="https://github.com/ifahrentholz/eds-editorial/assets/72079771/ff329e02-b5b5-4ed9-87b0-cb6ea3403152">


* **vite.config.ts:** Defines the configuration options for the Vite build. 
The paths to the TypeScript and CSS files are extracted from an external configuration file (config.ts). These paths are then resolved relative to the current directory and added to the inputOptions of the Vite configuration object.
The name of every block and icons is extracted with the help of a helper function from vite.helpers.ts and also added to the inputOptions.  The output files are directed to the dist folder as the output directory. 

Additionally, the
minifyHTML
plugin is conditionally added for production builds to minify HTML literals.

> <img width="688" alt="Screenshot 2024-04-10 at 15 20 06" src="https://github.com/ifahrentholz/eds-editorial/assets/72079771/b18a8042-3372-4f90-93b3-d090d5ed3e60">




