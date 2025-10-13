# Frontend Mentor - NFT preview card component solution

This is a solution to the [NFT preview card component challenge on Frontend Mentor](https://www.frontendmentor.io/challenges/nft-preview-card-component-SbdUL_w0U). Frontend Mentor challenges help you improve your coding skills by building realistic projects. 

## Table of contents

- [Overview](#overview)
  - [The challenge](#the-challenge)
  - [Screenshot](#screenshot)
  - [Links](#links)
- [My process](#my-process)
  - [Built with](#built-with)
  - [What I learned](#what-i-learned)
  - [Useful resources](#useful-resources)
- [Author](#author)

## Overview

### The challenge

Users should be able to:

- View the optimal layout depending on their device's screen size
- See hover states for interactive elements

### Screenshot

![](images/screenshot.png)

### Links

- Solution URL: [NFT Preview Card – Hover Overlay and Flexbox Layout](https://www.frontendmentor.io/solutions/nft-preview-card-hover-overlay-and-flexbox-layout-qnxjPb79hW)
- Live Site URL: [GitHub Pages](https://outstandinggirl13.github.io/nft-preview-card-component-main/)

## My process

### Built with

- Semantic HTML5 markup
- CSS custom properties
- Flexbox

### What I learned

1. I liked how I used:
```css
.card__nft-component {
    ...
    width: min-content;
}
```
It tells the browser: “Make this element just wide enough to fit its longest piece of content without wrapping.”

So the card shrinks or grows to fit its children. In my case, that means the card width is determined by the image width (since it’s fixed in rems). If text is longer than the image width, it will wrap to stay inside.

Pros of width: min-content:
- Keeps the card tightly wrapped around its content.
- Prevents extra empty space inside the card.
- Good for fixed-size cards like your NFT preview.

Potential issues:

- On very small screens, the fixed image size (18.875rem) + min-content means the card won’t shrink — it might cause horizontal overflow if the viewport is narrower than the image.

2. For blue overlay I used a well-known pattern with a slight adjuctments (reference at useful resources):

```html
<div class="card__nft-component__container">
    <img src="images/image-equilibrium.jpg" class="card__nft-component__img" alt="NFT token picture">
    <div class="card__nft-component__overlay">
      <a href="#" class="card__nft-component__icon" title="User Profile">
        <svg width="48" height="48" xmlns="http://www.w3.org/2000/svg"><g fill="none" fill-rule="evenodd"><path d="M0 0h48v48H0z"/><path d="M24 9C14 9 5.46 15.22 2 24c3.46 8.78 12 15 22 15 10.01 0 18.54-6.22 22-15-3.46-8.78-11.99-15-22-15Zm0 25c-5.52 0-10-4.48-10-10s4.48-10 10-10 10 4.48 10 10-4.48 10-10 10Zm0-16c-3.31 0-6 2.69-6 6s2.69 6 6 6 6-2.69 6-6-2.69-6-6-6Z" fill="#FFF" fill-rule="nonzero"/></g></svg>
      </a>
    </div>
</div>
```
```css
.card__nft-component__container {
    position: relative;
    margin: 1.5rem 0;
    border-radius: 8px;
    overflow: hidden;
}

.card__nft-component__img {
    height: 18.875rem;
    width: 18.875rem;
    object-fit: cover;
    display: block;
}

.card__nft-component__overlay {
    position: absolute;
    top: 0;
    left: 0;
    height: 100%;
    width: 100%;
    opacity: 0;
    transition: .3s ease;
    background-color: rgba(0, 255, 247, 0.5);
}

.card__nft-component__container:hover .card__nft-component__overlay {
    opacity: 1;
}

.card__nft-component__icon {
    color: var(--white);
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translate(-50%, -50%);
}
```
- The ```.card__nft-component__container``` wraps the image and the overlay.
- Inside the overlay, there’s a link (```<a>```) containing an SVG icon.
- ```position: relative;``` makes this container the reference point for absolutely positioned children (the overlay + icon).
- ```border-radius: 8px;``` overflow: hidden; ensures both the image and overlay inherit rounded corners.
- The image has fixed dimensions.
- ```object-fit: cover;``` makes sure the image fills the box without distortion (cropping if needed).
- ```display: block;``` removes unwanted whitespace below images.
- ```position: absolute;``` + ```top: 0; left: 0; height: 100%; width: 100%;``` makes the overlay cover the entire container.
- ```background-color: rgba(0, 255, 247, 0.5);``` gives it a semi-transparent cyan tint.
- ```opacity: 0;``` hides it by default.
- ```transition: .3s ease;``` ensures smooth fade-in/out when opacity changes.
- When the user hovers over the container, the ```.overlay``` becomes visible (```opacity: 1```).
- ```position: absolute;``` places the icon relative to the overlay.
- ```top: 50%; left: 50%;``` moves its top-left corner to the middle of the overlay.
- ```transform: translate(-50%, -50%);``` shifts it back by half its width/height → perfectly centered.


3. I used:

```css
.section__cards {
    display: flex;
    justify-content: center;
    align-items: center;
    min-height: 100vh;
}
```
It is better than ```height: 100vh``` because:

- ```height: 100vh``` forces the section to always match the viewport height, which can cut off content on smaller screens if the content is taller than the viewport.
- ```min-height: 100vh``` ensures the section is at least the full viewport height, but it can grow naturally if the content is taller, allowing scrolling.

Also:

- ```display: flex; justify-content: center; align-items: center;``` keeps the card vertically and horizontally centered on larger screens.




### Useful resources

- [How TO - Image Overlay Icon](https://www.w3schools.com/howto/howto_css_image_overlay_icon.asp) - This resource helped me implement the overlay effect, and I plan to reuse this pattern in future projects.

## Author

- Website - [Outstandinggirl13](https://github.com/Outstandinggirl13)
- Frontend Mentor - [@Outstandinggirl13](https://www.frontendmentor.io/profile/Outstandinggirl13)