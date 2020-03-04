## Vuex
This will my take on what I learned from this page in the docs:
[https://ssr.vuejs.org/guide/data.html#data-store](https://ssr.vuejs.org/guide/data.html#data-store)

We'll use Vuex to manage access to some data we'll fetch from api, and we'll use axios to do the fetching. 

If you're not familiar with Vuex you can learn about it from their site:
[https://vuex.vuejs.org/](https://vuex.vuejs.org/)

Same with axios. The nice thing about axios is it runs on node and in the browser, which is very beneficial for us.
[https://github.com/axios/axios](https://github.com/axios/axios)

## Dependencies
First we'll install vuex and axios:
```
#> npm install vuex axios
```

## src\db\store.js
Next we'll make a file called store.js under our db directory. This hold our data access logic and state. Think of this like the observable data object in vue components, but accessible application wide. We'll import vuex and axios and then add the code below.
```js
import Vue from "vue/dist/vue";
import Vuex from "vuex";
import axios from "axios";

Vue.use(Vuex);

export default () => new Vuex.Store({
    state: () => ({
        vueLinks: []
    }),
    mutations: {
        setVueLinks(state, links) {
            state.vueLinks = links;
        }
    },
    actions: {
    }
});
``` 

Here we just create a Vuex store and added a field, `vueLinks: []` to hold our link collection we'll be getting.

## Fetching Data
We'll be fetching our data from this file I'm sharing out through firebase:
[vue-links.json](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fvue-links.json?alt=media)

Nothing special here, just a list of links to various VueJS libraries. 

Since we'll be running in the browser, we'll need to deal with CORS. I'd rather not deal with that, so we'll use cors anywhere to get around that pesky problem.
[https://cors-anywhere.herokuapp.com/](https://cors-anywhere.herokuapp.com/)

Let's add an action into the actions property to fetch our data, then commit the mutation to set the vueLinks property.
```js
"vueLinks.fetchAll": function(context) {
    var url = "https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fvue-links.json?alt=media";

    try {
        if (document)
            url = "https://cors-anywhere.herokuapp.com/" + url;
    } catch {
        //document doesn't exist on the server and we don't need
        //to worry about cors on the server
    }

    return axios
        .get(url)
        .then(response => context.commit("setVueLinks", response.data.vueDocumentaionReferences));
}
```

## src\app-start.js
Head on over to app-start and we'll reference our data access. We're pretty much doing the same thing we did routes here:
```js
import Vue from "vue/dist/vue";

import createRouter from "./routes/routes";
import createStore from "./db/store";
import AppContainer from "./pages/AppContainer";

export default () => {
    const router = createRouter();
    const store = createStore();

    var vueInstance = new Vue({
        render: createElement => createElement(AppContainer),
        router,
        store
    });

    //Provides a global reference to your vue instance 
    global.app = vueInstance;

    return { vueInstance, router, store };
}
```


## src\pages\Home.js
Now that we've added some data, a way to get it, and a way to access it, we'll get it on the page. So let's add this little bit of code:
```html
<template>
    <div>
        <h2>{{message}}</h2>
        <ul>
            <li v-for="link in vueLinks" :key="link">
                <a :href="link.url" target="_blank" v-text="link.title"></a>
            </li>
        </ul>
    </div>
</template>

<script>
export default {
    name: "Home",
    data: () => ({
        message: "Vue Documentation Links"
    }),
    computed: {
        vueLinks() {
            return this.$store.state.vueLinks;
        }
    },
    methods: {
        getLinks() {
            return this.$store.dispatch("vueLinks.fetchAll");
        }
    },
    mounted() {
        this.getLinks();
    }
}
</script>
```

This will request that the store fetch the data once the component is loaded. The computed property will allow us to easily bind to the data we've pulled back.

## Validate it's working do far
Let's rebuild and restart express. Then check to make sure we're getting data client. Hopefully you see something like this:

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-8-client-data-fetching.png?alt=media)

## Server Side Data Fetching
Now we're getting data on the client but to get true server side rendering we need to do this on the server. We can do this easily by making use of the newish Vue feature in components, the serverPrefetch method. In Home.vue we'll add the following after our mounted method:
```js
serverPrefetch() {
    return this.getLinks();
}
``` 

That's it, rebuild restart, refresh and view source. We should now see our data returned from the server like so.

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-8-ssr-data-in-source.png?alt=media)

## Getting the data on the server to the client
The next step will be passing the retrieved data to the client so they don't have to fetch it. We'll be implementing this:
[https://ssr.vuejs.org/guide/data.html#final-state-injection](https://ssr.vuejs.org/guide/data.html#final-state-injection)

Let's jump right into server-entry.js, we'll modify the onReady handler in the createVueInstanceAndSetRouterUrl method.
```js
//Once a route has been found and the router is ready
router.onReady(() => {
        //Set the state so it can be passed to the client
        context.rendered = () => {
            context.state = store.state;
        }

        resolve({ context, vueInstance, router });
    }, 
    reject);
```

Rebuild, Restart, and Refresh the source and we should see our state in there now.

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-8-ssr-data-for-client-in-source.png?alt=media)

## src\client-entry.js
Now we just need to pick up the state on the client. We'll modify this file to this:
```js
import appStart from "./app-start";

const { vueInstance, store } = appStart();

if (window.__INITIAL_STATE__) {
    // We initialize the store state with the data injected from the server
    store.replaceState(window.__INITIAL_STATE__)
};

vueInstance.$mount("#app");
```

We're just injecting the data from the server into the vuex store on the client. Lets check how things are working now:

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-8-still-making-request-for-data-we-have.png?alt=media)

Ahh, there's one more problem to solve, we're still making a network request that for data that we already have. 

## src\db\store.js
In our case here, all we have to do is just return if we already have the data. Here's the update:
```js
"vueLinks.fetchAll": function(context) {
    if (!context.state.vueLinks.length)
        return Promise.resolve();

    var url = "https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fvue-links.json?alt=media";

    try {
        if (document)
            url = "https://cors-anywhere.herokuapp.com/" + url;
    } catch {
        //document doesn't exist on the server and we don't need
        //to worry about cors on the server
    }

    return axios
        .get(url)
        .then(response => context.commit("setVueLinks", response.data.vueDocumentaionReferences));
}
```

And rebuild, restart, refresh and we'll check our network requests again:

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-8-complete-and-optimized.png?alt=media)

And we're done here! We're fetching data and rendering server side, we're not redrawing the page on the client and we're not re-fetching data we already have. This is pretty sweet!