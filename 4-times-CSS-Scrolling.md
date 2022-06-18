# 4 times CSS Scrolling
![Four times CSS Scrolling](./images/4_Times_CSS_Scrolling.png)


## Scroll behavior
The [scroll-behavior](https://css-tricks.com/almanac/properties/s/scroll-behavior/) property in CSS is short but very nice to use, it takes care of the scrolling on a website when jumping to a different part of the website.
When scroll-behavior is set to none or not declared the website will jump to the new location on the website. But when [scroll-behavior](https://css-tricks.com/almanac/properties/s/scroll-behavior/) is set to smooth the website will smoothly decline or incline to the part of the website that the link links to.

## Overflow
The [overflow property](https://www.w3schools.com/cssref/pr_pos_overflow.asp) defines what will happen in content breaks the normal boundaries of a container.
The property has 7 values that it can be set to:
- Visible;
When visible content is not clipped and will just be shown outside the container that it's in, when set it will push the website out of it's bounderies sometimes and then you will have the posiblity to scroll on the x or y axis, sometimes not wanted.
- Hidden;
When Hidden is set the content will be hidden from the outside of the container, the content that fits inside the container will show but everything outside of that container will be hidden and can also not be scrolled to.
- Scroll;
When scroll is set the content will be scrollable to, all content outside of the container will be reachable by scrolling on the x or y axis, the content will be there.
- Auto;
if the content extends outside of its box then that content will be hidden whilst a scroll bar should be visible for users to read the rest of the content.
- Initial;
Uses the default value which is visible.
- Inherit.
Sets the overflow to the value of the parent that it's in.<br><br>

The overflow property can also be used seperatly from the x or y axis of a website. It is then written as:
- overflow-x;
- overflow-y;

## Scroll snap
Scroll snap allows you to lock the viewport to certain elements or locations after a user has finished scrolling.
It's great for when using scrolling on the x or y axis, when you want a element fully visible even when the user only scrolled a bit to the certain element. Scroll snap is widely support by all browsers and therefore really nice to use and create a good user experience.

Scroll snap is set when setting [scroll-snap-type](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-snap-type) on the parent and scroll-snap-align is set on the child elements.
There are different kind of values a [scroll-snap-type](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-snap-type) can contain:
- x proximity
- x mandatory
- y proximity
- y mandatory
- both mandatory

And [scroll-snap-align](https://developer.mozilla.org/en-US/docs/Web/CSS/scroll-snap-align) can be set to:
- start
- center
- end

## Scroll timeline
[Scroll timeline](https://drafts.csswg.org/scroll-animations-1/#:~:text=A%20scroll%20timeline%20is%20an,a%20scroll%20timeline%20is%20100%25.) is not supported by all browsers but will be in the future, scroll timeline defines an [AnimationTimeline](https://developer.mozilla.org/en-US/docs/Web/API/AnimationTimeline) whose time values are determined by scrolling progress on the website, on both the x and y axis, it can then be set to an animation, this means that we can set animation based on the depth that a user has scrolled to. This allows for really nice animation and interactivity with the website, it will open a lot of new doors.

## Sources
- https://css-tricks.com/almanac/properties/s/scroll-behavior/
- https://www.w3schools.com/cssref/pr_pos_overflow.asp
- https://developer.mozilla.org/en-US/docs/Web/CSS/@scroll-timeline
- https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Scroll_Snap