# Lazy Loading
![Lazy Loading](./images/Lazy_Loading.png)

There are a couple of ways to load images and video lazy, this means that the performance of a website will be greatly enhanced because the website doesn't have the load all images and videos of the website at once, first impressions count!

## Browser lazy loading
When using browser lazy loading it is as simple as setting the [loading attribute](https://www.w3schools.com/tags/att_img_loading.asp) to lazy:
```html
<img loading='lazy'>
```
When setting this attribute to lazy the images will load when the viewport approaches the image where the attribute is set, it will not load on the initial load and will greatly enhance the first load speed.

## [Intersection Observer](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)
With [Intersection Observer](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) in Javascript it is possible to track if an element is in the viewport or not, when an element is intersecting we can set the images to be loaded, it is a way to do it with elements that do not containe the loading attribute but I greatly advice to use browser lazy loading instead of using Javascript for it, because of the learning curve to use the [Intersection Observer](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API) and because of the speed, setting the attribute in Browser lazy loading is much faster than using the [Intersection Observer](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API).

## Lazy loading videos
When using video's that do not autoplay it can be nice to use the [preload](https://www.w3schools.com/tags/att_preload.asp#:~:text=The%20preload%20attribute%20specifies%20if,be%20ignored%20in%20some%20instances.) attribute, set it to none and load it only when the user interacts with the video, for video's that do autoplay and repeat try to swap that image for a GIF we can then set the GIF to lazy loading and we do not need to load a whole video that also contains an audio track.

## Lazysizes package
When not wanting to use all of the above we can use a package that is widely used along websites to lazyloading all images and videos.
It's called [lazysizes](https://github.com/aFarkas/lazysizes) and can be easily used be just setting the class 'lazysizes' to an element either an image or a video it only loads images and videos when in the viewport.

## Sources
- https://web.dev/fast/#lazy-load-images-and-video
- https://web.dev/lazy-loading/
- https://web.dev/lazy-loading-images/
- https://web.dev/lazy-loading-video/
- https://web.dev/browser-level-image-lazy-loading/
- https://web.dev/use-lazysizes-to-lazyload-images/
- https://github.com/aFarkas/lazysizes