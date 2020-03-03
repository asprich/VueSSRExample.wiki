## Express
Thus far we've been running our site using parcel's development server. Now we're going to move running a webserver ourselves.

We'll first need to install express:
```
#> npm install express --save-dev
```

Using the save dev options, keeps this library out of the compiled web code. You're effectively telling bundlers (parcel in our case) this is only needed in a development setting and does not need to be included in compiled packages. 

## src\server.js
Let's create a file for our web server. This will be similar to self hosting a .net core web app. 
```js
import express from "express";

//Instantiate the server
const server = express();

//Listen for all (*) requests
server.get("*", (request, response) => {
    response.end("Hello from express");
});

//Set the port and start the server
const port = 8000;
server.listen(port, () => console.log(`Listening on port ${port}`));
```

Here we've created a simple server that will return the same string for every response.

Next, we'll build our server package:
```
#> parcel watch src\server.js --target node
```

This is similar to the command we ran earlier however in this case parcel will only watch the files we're working on, when a file is save it will automatically recompile the server bundle.

## Running and Debugging Express in VSCode
Next let's set up debugging, head over to the debug panel and opt to set up a launch configuration.

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fvscode-setup-launch-config-1.png?alt=media)

Then select the node option

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fvscode-setup-launch-config-2.png?alt=media)

You'll VSCode created a launch.json file for you in it's special configuration directory. We'll need to update this file to point to our compiled server file.

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fvscode-setup-launch-config-3.png?alt=media)

Now we're ready to start debugging. Go ahead and hit F5 and watch the magic happen. You'll in the debug console that express is now listening on the port you specified. 
