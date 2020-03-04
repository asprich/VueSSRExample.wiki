## What is Hydration
To help illustrate the problem we're going to address, let's modify Home.vue to mimic us waiting on UI to load. We'll also add this serverPrefetch method, but I'm not going to explain that now. We'll cover in the next part. So just add it and don't think too much on it.
```js
export default {
    name: "Home",
    data: () => ({
        message: null
    }),
    mounted() {
        setTimeout(() => this.message = "This is the home content!", 1500);
    },
    serverPrefetch() {
        this.message = "This is the home content!";
    }
}
```

Then rebuild index, restart express and checkout what we did. You'll notice on the client it'll now take a few moments for the text to pop-up. However if you view source it'll be there immediately. This illustrates the problem. We've already got the rendered html, we should have to re-render it on the client. It would be great if the Vue could kinda just pick up where the server left of. This is what client side hydration is.

## Problems with the docs
The docs for [Client Side Hydration](https://ssr.vuejs.org/guide/hydration.html) are pretty good, but definitely leave some important information out. For one based on the docs this should already be working, but it's not. If you read the Hydration Caveats at the end it talks about how Vue will re-render if the virtual dom doesn't match the dom on page. This is problem we're actually having.

Let's take a look first at what the html looks like when we're not going through the server and purely hitting the html page. Conveniently you can do this by browsing to the index.html file directly, browse source if you don't believe me.

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-7-no-ssr-inspection.png?alt=media)

You'll notice there's no home content, that's because "/index.html" doesn't route to any components, only specifically "/" routes to home. So just ignore that part, as this is not where the problem is.

Here's the code from the server:

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-7-with-ssr-inspection.png?alt=media)

If you want to inspect and see this, you'll have to breakpoint prior to the instantiation of vue. Because as soon as that happens, the dom is re-rendered of course and you won't see this. :D

You can see the server rendered application html is sitting inside of our `<div id="app></div>` tag, while the client rendered version replaces that tag entirely. 

So seems simple enough, we'll just modify that replace statement in our server-entry file and remove the wrapping div... problem solved right! Not so fast, this will cause another problem we'll need to address. The client side vue is looking for a tag with the id of "#app", the server rendered html doesn't contain this. So client won't have anything to mount to. We'll need to also add the same id there.

I feel like this should be easier. I'm not sure why it's not. :/ Let's go ahead and make the changes

## src\server-entry.js
Here's we're just going to remove the wrapper from our replacement:
```js
//Grab the contents of our index file
const htmlTemplate = fileStream
    .readFileSync('./dist/index.html', 'utf-8')
    .replace('<div id="app"></div>','<!--vue-ssr-outlet-->');
```

## src\pages\AppContainer.vue
Here we're just adding `id="app"`:
```html
<template>
    <div id="app">
        <div>
            <router-link to="/">Home</router-link>
            <router-link to="/about">About</router-link>
        </div>

        <div>
            <router-view></router-view>
        </div>
    </div>
</template>
```

## Checking Client Side Hydration
Rebuild both the index and the server file, then restart the server. And we'll check again.

![](https://firebasestorage.googleapis.com/v0/b/ams-examples.appspot.com/o/vue-ssr-example%2Fpart-7-complete-comparison.png?alt=media)

Yeah, they match! However you'll see the flicker because this doesn't actually solve the flicker we're causing lol. The flicker client side hydration addresses is caused by re-rendering lots UI with nested components which we don't have. 

Next we'll take a look at how to fetch data and pass it to the client so the client doesn't have to go re-fetch the same data.