## Server Side Rendering Vue
Most of I learned was straight out of the documentation. I strongly recommend reading through it after getting through this tutorial.
[https://ssr.vuejs.org/](https://ssr.vuejs.org/)

## Dependencies
We'll need to a new dependency which is of course the magic package which handles the server side rendering.
```
#> npm install vue-server-renderer --save-dev
```

## Preperation, src\app-start.js
In order to render our vue components on the server we'll have to first spit up how we're starting view. 
We'll maintain the logic that our app-start.js is responsible for instantiating Vue, regardless of where it's running at. 

Let's update app-start.js to the following:
```js
import Vue from "vue/dist/vue";

import router from "./routes/routes";
import AppContainer from "./pages/AppContainer";

export default () => {
    var vueInstance = new Vue({
        render: createElement => createElement(AppContainer),
        router
    });

    //Provides a global reference to your vue instance 
    global.app = vueInstance;

    return { vueInstance };
}
```

We're effectively wrapping our vue instance in a function which can be invoked from calling code. The other key piece to notice is that we're removed the call to $mount("#app"). This is because the server will not have access to the dom, thus there's nothing to mount to.

## src\client-entry.js
Since we removed the entry point, we'll to create 2 new entry-points; one for the server and one for the client. Create the client-entry.js file under src. It'll be small file containing a reference to app-start. It'll create vue instance using the method we're bringing then it'll mount Vue to dom element. It can do that since this will be running only on the client (users web browser).
```js
import appStart from "./app-start";

appStart().vueInstance.$mount("#app");
```
Next update your index.html file to point to client-entry.js instead of app-start.js.

Now rebuild the client package using parcel build:
```
#> parcel build src\index.html
```

Then debug again and validate that everything is still working.


## src\server-entry.js
Now the start up logic has been placed in an environment independent location, we're ready to move on the server entry point. Let's add a server-entry.js file.
```js
import fileStream from "fs";
import appStart from "./app-start";

//Use require because for some reason this doesn't work with the import statement
const vueServerRenderer = require("vue-server-renderer");

//Grab the contents of our index file
const htmlTemplate = fileStream.readFileSync('./dist/index.html', 'utf-8');

//Create an instance of our renderer
var renderer = vueServerRenderer.createRenderer({
    //template: htmlTemplate
});

//Export a request handler
export default (request, responseCallback) => {
    //Set up a context for the renderer
    const context = { url: request.url };

    //Instantiate the vue instance
    const { vueInstance } = appStart();
    
    renderer.renderToString(vueInstance, context, responseCallback);
}
```

I've got the template setting commented out, we'll come back to that.

## src\server.js
Now that we've got our handler create will start our application lets add that to our server configuration.
We can replace the file stream reference with a reference to our handler, then update our catch all handler:
```js
import express from "express";
import appHandler from "./server-entry";

... other code ...

//Listen for all (*) requests
server.get("*", (request, response) => {
    appHandler(request, (err,html) => {
        //If there's an error handle it
        if (err) 
            if (err.code === 404)
                response.status(404).end('Page not found')
            else
                response.status(500).end('Internal Server Error')
        else
            //Otherwise pass the rendered html
            //to the output
            response.end(html)
    });
});
```
This will give us nice separation and allow us to handle the rendering configuration in the server-entry file and the server configuration here.

Now we should be able to run rebuild and run the application again. As a reminder the parcel command here is:
```
#> parcel build src\server.js --target node
```
You'll probably notice right away we're missing some things on the page. Go ahead view source:
![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-5-server-rendered-source.png?alt=media)

You'll the app has been rendered, however it's not usable at all. The wrapping index html is missing.

## SSR with a Template
Next we'll add a template, aka our site wrapper, in order to do this we'll have to update our index.html file with special comment so the SSR (server side rendering) knows where to put the rendered output. Stick this comment in the #app div.
```html
<div id="app"><!--vue-ssr-outlet--></div>
```

Then we'll head back to our server-entry.js file and uncomment the template like this:
```js
//Create an instance of our renderer
var renderer = vueServerRenderer.createRenderer({
    template: htmlTemplate
});
```

Now rebuild both the index file and the server file:
```
parcel build src\index.html
parcel build src\server.js --target node
```

Then run the site again. Check the debug console and you'll find this aren't working correctly:
![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-5-oops-comment-not-found.png?alt=media)

Looking at the message it says the comment isn't found!?! Hey that's not right we just put that in there.

Let's debug and check this out:
![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-5-comment-debug.png?alt=media)

Ah the minification process is stripping out the comments. 

While we could turn off comment removal in parcel that seems silly to do just because we don't want 1 comment removed. We'll just add it back in after we read in the file in server-entry.js like so:
```js
const htmlTemplate = fileStream
    .readFileSync('./dist/index.html', 'utf-8')
    .replace('<div id="app"></div>','<div id="app"><!--vue-ssr-outlet--></div>');
``` 

There's probably better ways to solve this. But this work and is easy. :D

Ok, now lets rebuild and run again.

Sweet now everything is working again! We can see the vue app is loading and functioning, clicking between home and about. If you view source you'll see we are getting our rendered vue app. 
![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-5-complete.png?alt=media)

Now we've got server side rendering kinda working! You'll notice it's not totally working yet because when you view the source for about you'll find it's the exact same as for home and the page specific content isn't being rendered. This is because vue-router has no idea what the url is on the server. We'll tackle this next.
