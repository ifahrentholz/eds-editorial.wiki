Based on the example below, you can see how the icons were implemented in the project.

## **Custom Component**

As you can see in the posted image below, on the left ( highlighted in blue ) is the name of the icon, which as input will be passed on. 

![Screenshot 2024-04-11 at 13 04 30](https://github.com/ifahrentholz/eds-editorial/assets/72079771/e9e0459d-8dc9-4dbd-9c73-d7dd234f2c8e)



Then in our project we create a block named 'features' and in it we create a template for our table.  

![Screenshot 2024-04-11 at 10 02 57](https://github.com/ifahrentholz/eds-editorial/assets/72079771/c7991ac8-1519-4c0a-a4b2-ddb16a3a1111)



## **Function renderIcon()**

Sample renderIcon() function: 

![Screenshot 2024-04-11 at 10 15 59](https://github.com/ifahrentholz/eds-editorial/assets/72079771/37e3d580-08a8-491b-9a6c-2687137ef846)

In the above example, the renderIcon() function takes two arguments: icon and cssClasses. 
It then creates a custom HTML <icon-component> element, which is used to render icons, and passes it the appropriate css classes and the name of the icon, which will be passed as a parameter to the renderIcon() function.

In this case, our icon parameter is set to 'angle-down', and for cssClasses, it's 'icon-wc'.


## **Transfer icon to 'dist'**



The icon name "angle-down" is passed as a parameter to the renderIcon() function in our project. During compilation of the icon project, Vite automatically generates JavaScript code for the icon based on the detection of the icon named "angle down" in the source files. Each SVG file will be transpiled into a JavaScript file, which will be located in the "dist/chunks" folder (as shown in the screenshot).


![Screenshot 2024-04-11 at 13 02 43](https://github.com/ifahrentholz/eds-editorial/assets/72079771/995c5522-f1d1-4097-b8a3-aeb4a6355e40)






