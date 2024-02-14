Giving user a random position each refreshing

```js

const randomLeft = Math.floor(Math.random() * 49);
const randomTop = Math.floor(Math.random() * 38);

imgContainer.style.left = `${randomLeft}%`;
imgContainer.style.top = `${randomTop}%`;
```