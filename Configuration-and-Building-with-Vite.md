## **Description**

A set of modular files was used for configuring and building web applications using Vite.


## **File Structure**

* **config.ts:** Sets the paths for the files to be compiled.


> <img width="711" alt="Screenshot 2024-04-10 at 15 25 33" src="https://github.com/ifahrentholz/eds-editorial/assets/72079771/916a5c49-f8e3-4823-b7eb-4224b7d281c8">



* **vite.helpers.ts:** Houses helper functions for generating block entries and icon type definitions, utilizing data from the config.ts file.

> <img width="687" alt="Screenshot 2024-04-10 at 15 28 09" src="https://github.com/ifahrentholz/eds-editorial/assets/72079771/ff329e02-b5b5-4ed9-87b0-cb6ea3403152">


* **vite.config.ts:** This file plays a pivotal role in the build process by configuring the Vite build tool. Leveraging the helper functions from vite.helpers.ts, it dynamically adjusts the application building process according to the settings defined in config.ts. It fetches paths and block names from the src folder and passes them as input to Vite. Vite then leverages this input to bundle the compiled files and chunks efficiently into the dist folder, ensuring optimized and streamlined deployment of the application.


> <img width="688" alt="Screenshot 2024-04-10 at 15 20 06" src="https://github.com/ifahrentholz/eds-editorial/assets/72079771/b18a8042-3372-4f90-93b3-d090d5ed3e60">




