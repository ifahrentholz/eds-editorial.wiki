Based on the example below, you can see how the icons were implemented in the project.

## **Custom Component**

As you can see in the posted image below, on the left ( highlighted in blue ) is the name of the icon, which as input will be passed on. 

![Screenshot 2024-04-11 at 09 54 40](https://github.com/ifahrentholz/eds-editorial/assets/72079771/900b8afd-ba20-45c1-a5d7-6d2362f261df)


Then in our project we create a block named 'features' and in it we create a template for our table.  

![Screenshot 2024-04-11 at 10 02 57](https://github.com/ifahrentholz/eds-editorial/assets/72079771/c7991ac8-1519-4c0a-a4b2-ddb16a3a1111)



## **Function renderIcon()**

Sample renderIcon() function: 

![Screenshot 2024-04-11 at 10 15 59](https://github.com/ifahrentholz/eds-editorial/assets/72079771/37e3d580-08a8-491b-9a6c-2687137ef846)

In the above example, the renderIcon() function takes two arguments: icon and cssClasses. 
It then creates a custom HTML <icon-component> element, which is used to render icons, and passes it the appropriate css classes and the name of the icon, which will be passed as a parameter to the renderIcon() function.

In this case, our icon parameter is set to 'building-storefront', and for cssClasses, it's 'icon-wc'.

## **icon-overview**


## **Transfer icon to 'dist' **


