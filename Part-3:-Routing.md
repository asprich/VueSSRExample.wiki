## Routing 
Here in part 3 we'll add 2 pages and some simple routing using vue-router. We'll be opting for history over the hashtag since we're wanting this eventually run server side.

## src\Home.vue and src\About.vue
Let's go ahead and make our two pages, starting with home.

Here's the content:
```html
<template>
    <div>
        {{message}}
    </div>
</template>

<script>
export default {
    name: "Home",
    data: () => ({
        message: "This is the home content!"
    })
}
</script>
```

For about replace "home" with "about". Nothing complicated.


## src/routes/routes.js
Let's go ahead and create our routes file. We'll register the plugin, specify the history mode then add the our 2 routes:
```js
import Vue from "vue/dist/vue";
import VueRouter from "vue-router";

import Home from "../pages/Home";
import About from "../pages/About";

//Register the plugin with Vue
Vue.use(VueRouter);

export default new VueRouter({
    mode: "history",
    routes: [
        { path: "/", component: Home },
        { path: "/about", component: About }
    ]
})
```

## src\app-start.js
Back in our app-start file, we'll import our router and add it to our vue instance.

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-3-adding-routes.png?alt=media)

## src\pages\AppContainer.vue
Then back over to our app container to make the magic happen. We'll start by exchanging our a tags for router links. Then replacing the page content variable with router view. So now our file looks like this:
```html
<template>
    <div>
        <div>
            <router-link to="/">Home</router-link>
            <router-link to="/about">About</router-link>
        </div>

        <div>
            <router-view></router-view>
        </div>
    </div>
</template>

<script>
export default {
    name: "AppContainer",
    data: () => ({
    })
}
</script>
```

That's it for part 3, now you can go check out your changes. You can no click on the links they will take to each page. Feel free to alter the page content up a little bit to make it more obvious when your changing pages. 


