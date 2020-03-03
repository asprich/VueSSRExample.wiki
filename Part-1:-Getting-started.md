## Knitting (as in init-ing)

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fknitting.jpg?alt=media&v=2)

To start you'll want to create a directory for your app and open it in VS Code.

You can run the following from the VS Code Terminal (which you can jump to with Ctrl+`):
```
#> git init
#> npm init
```
While git is optional and you're probably not planning on sharing this with others, I'd recommend using it when going through tutorials as a way create save points with noted for yourself. 

You'll want to add a .gitignore file, feel free to copy mine which I copied from somewhere else.

This will also add our package.json file, which is where we'll keep track of packages we add.


## Folder Structure
The folder structure for our application will be simple and look like this:

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Ffolder-structure.png?alt=media)

These are pretty self explanatory, but to avoid confusion I'll state the obvious
* **src** - This will house all our application code (the code we'll be writing), start up code files will also be directly under this directory
* **db** - Our data access logic
* **pages** - The pages of our application (pages meaning vue components with routes)
* **routes** - Our Route Config

For now just create the folder structure we'll add the files as we get to them.


## Dependencies
Lets go ahead and get some dependencies installed, first of which is parcel. Parcel is our build tool. If you don't have it you should install it globally:
```
#> npm install -g parcel
```

Next is vue and vue router:
```
#> npm install vue vue-router
```

That's it for part 1, at this point you should have the folder structure and packages installed.