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

Now we're ready to start debugging. Go ahead and hit F5 and watch the magic happen. You'll in the debug console that express is now listening on the port you specified. Then go and hit the page in the browser.

We can also debug our server. Stick a break point on the response.end line and refresh your page. The breakpoint should hit. You can inspect the request and see the data about the request you made.

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fvscode-setup-launch-config-4.png?alt=media)

## Host our app
Right now we're just returning the same string for every url, however we really want to host our app. Let's modify our server file to allow us to serve assets by adding the following line after we create an express instance.
```js
//Specifing a directory for static files
server.use(express.static("./dist"));
``` 

This line configures express to server static assets out of our dist directory. If a url matches a path here that file will be returned. 

If you still have parcel watching your server file, it'll be automatically rebuilt for you. If not you can just run this command again:
```
#> parcel watch src\server.js --target node
```

After the server package is built, restart your web server and go take a look at the root url.
http://localhost:8000

This time instead of seeing "Hello from express" you see the application displayed. Hooray!

Do you still have the break point in the request handler? You'll notice it's still getting hit. However let's check the url:
![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Ffav-icon-request.png?alt=media)

I found this to be super annoying since every request gets doubled. Let's make this go away by adding a handler for it.
```js
//Handle favicon requests
server.get("/favicon.ico", (request,response) => {
    response.status(404).end("Stop hounding me for a fav icon!");
});
```

Now when we refresh (after restarting express), we see that we're now returning a 404:
![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Ffav-icon-request-handling.png?alt=media)

Feel free to play around with this and perhaps try returning a base64 image or something like that. 

## src\server.js
Lets modify our handler to actually read and return the contents our index.html file. This so we've got control over what we're returning, this is the first step to getting server side rendering working.

On our server.js file lets add a reference to node's file stream.
```js
import fileStream from "fs";
```

Then we can modify our handler to read in the file and return it like this:
```js
//Listen for all (*) requests
server.get("*", (request, response) => {
    const htmlText = fileStream.readFileSync('./dist/index.html', 'utf-8');
    response.end(htmlText);
});
```

Now let's restart and checkout out our work! Now any url that's not a satic file and not the favicon will get our app.


## Serving, but not serving
Now we've got a subtle problem that can confusing to even notice. Put a breakpoint in the handler above and try to inspect the text read from the file. If you navigate to the root, you'll notice that your breakpoint will not be hit but the page still loads. What's going on here?  

The problem is that the static asset, index.html, is overriding our handler. I'm sure there's multitude of ways to solve this, for the purposes of our simple example here I'm opting to disable index resolution. Let's add this bit of configuration to our static files declaration:
```js
//Specifing a directory for static files
server.use(express.static("./dist", {
    index: false
}));
```

If you're interested in more static asset options, you can check them out here:
[https://expressjs.com/en/resources/middleware/serve-static.html](https://expressjs.com/en/resources/middleware/serve-static.html)

Ok, now restart and hit the root again and we should hit our breakpoint.

At this point we've now got express setup and serving our content. The next step is to add server side rendering.