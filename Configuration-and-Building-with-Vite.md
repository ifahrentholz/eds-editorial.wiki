## **Description**

A set of modular files was used for configuring and building web applications using Vite.


## **File Structure**

* **config.ts:** Sets the paths for the files to be compiled.

* **vite.helpers.ts:** Houses helper functions for generating block entries and icon type definitions, utilizing data from the config.ts file.

* **vite.config.ts:** Configures the Vite build tool, leveraging helper functions from vite.helpers.ts file to adjust the application building process according to settings defined in config.ts. It fetches paths and block names from the src folder and passes them as input to Vite, which then bundles the compiled files and chunks into the dist folder.




