# Svelte
![Svelte](./images/Svelte.png)

Svelte _'CYBERNETICALLY ENHANCED WEB APPS'_ or in the other way: _Attractively thin, graceful, and stylish_ a Javascript tool to build basic UI components like the competing frameworks React, Angular and Vue. Svelte is not like the frameworks named a Javascript runtimer but a compiler, this means that it ships a small package of code to the browser which means that it's high performance. Besides that it's actually really easy to use compared to all the for example React Hooks that you need to learn. 

## Svelte file structure
The .svelte file has a clear structure that should be used everytime when using svelte files, it has 3 main parts:
1. A script tag for all the Javascript, TypeScript supported!
```svelte
<script lang="js/ts">
  // Script tag for Javascript
</script>
```
2. A style tag for all styling, CSS preprocessor supported!
```svelte
<style lang="scss">
  // Style tag for all styling purposes
</style>
```

3. And below all that HTML that is enhanced by Svelte
By enhanced i mean:
- Easy to update state with a function and a variable bound to an event.
```svelte
<script lang="js">
let counter = 0;

function add() {
  counter++
}
</script>

<p>Clicked {counter} times</p>
<button on:click={add}></button>
```
- Conditional logic or loops
```svelte
{#each products as product}
<Product {product} />
{/each}
```

## Routing
Svelte has a really easy to use file structure that makes routing easy peasy, it's as easy as creating a map called 'routes' and adding files to that that end with .svelte and BAM! that's your route created.

It is as easy as creating an ```<a></a>``` tag with the href attribute to go to a route.

## Sending data between different components
Parent to child data is passed by using export for more advanced passing data a [setContext](https://svelte.dev/tutorial/context-api) is used for sending data same as [observable stores](https://svelte.dev/tutorial/writable-stores) created by Svelte. In the template you can subscribe to a store and then your data will be served to you.

## Compiling
After all that you can use the Svelte compiler to compile it all to basic JS and if you did build a big app then [Svelte Kit](https://kit.svelte.dev/) is advised to use because of server side rendering, routing and code splitting.

## Sources
- https://svelte.dev/
- https://svelte.dev/blog/write-less-code
- https://beeproger.com/blog/wat-is-svelte/
- https://github.com/sveltejs/svelte
- https://dictionary.cambridge.org/dictionary/english/svelte
- https://www.youtube.com/watch?v=rv3Yq-B8qp4
- https://kit.svelte.dev/
- https://kit.svelte.dev/docs/routing