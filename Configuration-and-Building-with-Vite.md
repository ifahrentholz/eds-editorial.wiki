## **Description**

A set of modular files was used for configuring and building web applications using Vite.


## **File Structure**

* **config.ts:** Sets the paths for the files to be compiled.

* **vite.helpers.ts:** Houses helper functions for generating block entries and icon type definitions, utilizing data from the config.ts file.

* **vite.config.ts:** This file plays a pivotal role in the build process by configuring the Vite build tool. Leveraging the helper functions from vite.helpers.ts, it dynamically adjusts the application building process according to the settings defined in config.ts. It fetches paths and block names from the src folder and passes them as input to Vite. Vite then leverages this input to bundle the compiled files and chunks efficiently into the dist folder, ensuring optimized and streamlined deployment of the application.




