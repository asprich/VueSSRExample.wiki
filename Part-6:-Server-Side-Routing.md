## src\routes\routes.js
In preparation for routing on the server we need to first make some adjustments to routes.js. We'll want to return a constructor so each new vue instance gets it's own instance of vue router. If we don't do this we'll have one instance of the routing for every request and things will get screwed up.

See [Vue SSR Routing](https://ssr.vuejs.org/guide/routing.html) for more details.

Here's our code changes, we'll just `() =>` before the `new VueRouter` part, thus creating a function:
```js
export default () => new VueRouter({
    mode: "history",
    routes: [
        { path: "/", component: Home },
        { path: "/about", component: About }
    ]
})
```

## src\app-start.js
Since we changed the routes file, we'll next have to update our app-start.js to account for our changes:
```js
import Vue from "vue/dist/vue";

import createRouter from "./routes/routes";
import AppContainer from "./pages/AppContainer";

export default () => {
    const router = createRouter();

    var vueInstance = new Vue({
        render: createElement => createElement(AppContainer),
        router
    });

    //Provides a global reference to your vue instance 
    global.app = vueInstance;

    return { vueInstance, router };
}
```

We've changed the import variable name to make it more indicative that it's a function. Then added a call to it before creating our vue instance. We also added the routes instance into our return object.

Now we should be back to function, feel free to rebuild and test.

## src\server-entry.js
Back in our server-entry file, we can now add support for routing. We'll set up some functions to make this easy to break up the code and make it easier to understand. You place these one after the other after the render declaration.

### createVueInstanceAndSetRouterUrl
This function will be responsible for instantiating the vue instance and setting passing the route url to vue router.
```js
function createVueInstanceAndSetRouterUrl(context) {
    return new Promise((resolve, reject) => {
        //Instantiate the vue instance
        const { vueInstance, router } = appStart();

        //Make the vue router aware of the url
        router.push(context.url).catch(err => {
            if (!/NavigationDuplicated/.test(err.name)) 
                console.log(err);
        }); 
            
        //Once a route has been found and the router is ready
        router.onReady(() => 
            resolve({ context, vueInstance, router }), 
            reject);
    });
}
``` 

### verifyComponentExistsForRoute
This function is responsible for making sure the route matches up with a component. If a component is not found for the route then we should 404 the request.
```js
function verifyComponentExistsForRoute({ context, vueInstance, router }) {
    return new Promise((resolve, reject) => {
        //Look for matching components
        const matchedComponents = router.getMatchedComponents();

        //If none are found 404
        if (!matchedComponents.length)
            return reject({ code: 404 });

        //Otherwise continue to the next step
        resolve({ context, vueInstance});
    });
}
```

### renderVueComponentToString
Now that we have the vue instance created, and the route has been identified we'll need a function to handle rendering the result to a string.
```js
function renderVueComponentToString({ context, vueInstance }) {
    return new Promise((resolve, reject) => {
        renderer.renderToString(vueInstance, context, (err, html) => {
            if (err)
                reject(err);
            else 
                resolve(html);
        });
    });
}
```

### export default
Now that we have our complicated code divided into easy to understand functions, we'll update the original handler function to look like this:
```js
//Export a request handler
export default request => {
    //Set up a context for the renderer
    const context = { url: request.url };

    //Handle request
    return createVueInstanceAndSetRouterUrl(context)
        .then(verifyComponentExistsForRoute)
        .then(renderVueComponentToString);
}
```

You'll notice we removed the call back parameter. Since we're now returning a promise, the calling code doesn't have to pass that in. It's one of the nice things about using promises.

## Side Note: Object Destructuring Syntax
Once of the cool new features in ES6 is object destructuring, which I'm making use of about... the weird use of curly braces around the parameters. This is good article explaining what this is all about: 
[https://wesbos.com/destructuring-objects/](https://wesbos.com/destructuring-objects/)

If you just want a code sample, open the browser js console and run this:
```js
function printName({ firstName, lastName}) { 
    console.log(firstName + " " + lastName);
}

var assistantToTheRegionalManager = { firstName: "Dwight", lastName: "Schrute" };

printName(assistantToTheRegionalManager);
```

Pretty handy right! 

## src\server.js
Now we can update our server configuration and account for the promise we're now returning:
```js
//Listen for all (*) requests
server.get("*", (request, response) => {
    appHandler(request)
        .then(html => response.end(html))
        .catch(err => {
            if (err.code === 404)
                response.status(404).end('Page not found')
            else
                response.status(500).end('Internal Server Error')
        });
});
```

## Part 6 Complete!
That's it, now we can rebuild and run it again. This time when we view source we'll see that the home component is return as well. 

Home:

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-6-complete-home.png?alt=media)

About: 

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-6-complete-home.png?alt=media)

It's really starting to feel like we've got server rendering working! But there's still more to do! Next we'll focus on client side hydration.