## **Description**

A set of modular files consisting of config.ts, vite.helpers.ts, and vite.config.ts is used for configuring and building web applications using the Vite tool. These files are crucial for the compilation and building process, providing flexible configuration and optimized package creation. They enable precise customization of the build process to meet the project's requirements, contributing to more effective management of the application structure and streamlined deployment. Additionally, they allow for the use of TypeScript (TS) for compilation to JavaScript (JS) and the SCSS preprocessor for generating cascading styles, enabling project development in a clear and scalable manner.


## **File Structure**

* **config.ts:** Sets the paths for the files to be compiled.

> <img width="677" alt="Screenshot 2024-04-10 at 15 31 36" src="https://github.com/ifahrentholz/eds-editorial/assets/72079771/a98f2737-3820-4330-9b38-64c6283a1e90">


* **vite.helpers.ts:** Houses helper functions for generating block entries and icon type definitions, utilizing data from the config.ts file.

> <img width="687" alt="Screenshot 2024-04-10 at 15 28 09" src="https://github.com/ifahrentholz/eds-editorial/assets/72079771/ff329e02-b5b5-4ed9-87b0-cb6ea3403152">


* **vite.config.ts:** This file plays a pivotal role in the build process by configuring the Vite build tool. Leveraging the helper functions from vite.helpers.ts, it dynamically adjusts the application building process according to the settings defined in config.ts. It fetches paths and block names from the src folder and passes them as input to Vite. Vite then leverages this input to bundle the compiled files and chunks efficiently into the dist folder, ensuring optimized and streamlined deployment of the application.


> <img width="688" alt="Screenshot 2024-04-10 at 15 20 06" src="https://github.com/ifahrentholz/eds-editorial/assets/72079771/b18a8042-3372-4f90-93b3-d090d5ed3e60">




