## scr\index.html
The first file we'll create will be directly under src, and it's index.html

If you just type "html" in VS Code, you can use the emmit auto-complete:

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Findex-emmit.png?alt=media)

We'll add an entry point div and a script reference to our next file:
```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vue SSR Example</title>
</head>
<body>
    <div id="app"></div>
    <script src="app-start.js"></script>
</body>
</html>
```

## src\app-start.js
This will be the entry point for our application. Here we'll instantiate our Vue instance:
```js
import Vue from "vue/dist/vue";

var AppContainer = Vue.component("app-container", {
    template: `<div>Hello</div>`
});

var vueInstance = new Vue({
    render: createElement => createElement(AppContainer)
}).$mount("#app");

//Provides a global reference to your vue instance 
global.vueInstance = vueInstance;
```

We're adding a component that will just print hello to the screen.

This is a good first step, let's go ahead run the site to make sure everything is working. We'll do this with parcel:
```
#> parcel src\index.html
```

If everything builds successfully, you should see this in the console:

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Ffirst-parcel-build.png?alt=media)

Open a browser to the url and see "Hello".

## src\pages\app.vue
Let's go ahead and move app container to it's own file under pages. (though this isn't really a true page)

Since we're getting into single file vue components with VSCode you'll want to make sure you have the Vuture plug-in
[https://marketplace.visualstudio.com/items?itemName=octref.vetur](https://marketplace.visualstudio.com/items?itemName=octref.vetur)

Here's the single file component contents:
```html
<template>
    <div>
        <div>
            <a href="/">Home</a>
            <a href="/about">About</a>
        </div>

        <div>{{futurePageContents}}</div>
    </div>
</template>

<script>
export default {
    name: "AppContainer",
    data: () => ({
        futurePageContents: "Page contents goes here"
    })
}
</script>
```

Then jump back over to your app-start file and modify it like this:
```js
import Vue from "vue/dist/vue";

import AppContainer from "./pages/AppContainer";

var vueInstance = new Vue({
    render: createElement => createElement(AppContainer)
}).$mount("#app");

//Provides a global reference to your vue instance 
global.app = vueInstance;
```

You'll want to stop and then restart parcel. When it's done doing it's thing, browse to the page and now we should see something like this:

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-2-complete.png?alt=media)

## Parcel
Let's take a few moments and talk about how awesome parcel is. You probably didn't even notice it, but parcel automagically did a few things. Check out your package.json file. You'll notice these three packages have been added:

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-2-package-json.png?alt=media)

The hot reload is what enables parcel to auto refresh the components on the page as you update them. The other two enable the use of the .vue files. They're what handles compiling these templates to js the browser can understand. I'm sure this seems simple, but go try and do this in webpack. You'll be very appreciative of the parcel team! :D

That's it for Part 2, Next will be routing. Then after that we'll get to the server side.