Giving user a random position each refreshing

```js

const randomLeft = Math.floor(Math.random() * 75);
const randomTop = Math.floor(Math.random() * 75);

imgContainer.style.left = `${randomLeft}%`;
imgContainer.style.top = `${randomTop}%`;
```