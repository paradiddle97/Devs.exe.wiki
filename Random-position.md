We want the icn=ons and the windows to have a random position every time the page refreshes and when someone pressed the start button. For this we use the math.random function. This function give back a random number and the math.floor makes it a round number. We generate a random number from 0 to 75 for the x axis and the y axis in percentage and put this in the left and top attribute of the imgContainer (the icon) and to the view.

giving items a random position 
```js
const randomLeft = Math.floor(Math.random() * 75);
const randomTop = Math.floor(Math.random() * 75);

imgContainer.style.left = `${randomLeft}%`;
imgContainer.style.top = `${randomTop}%`;
```

giving view random position
```js
const randomLeft = Math.floor(Math.random() * 49);
const randomTop = Math.floor(Math.random() * 38);

view.style.left = `${randomLeft}%`;
view.style.top = `${randomTop}%`;
```

We also want the icons to switch to a random place when we press the start button. For this we have to create an event listener. every time we click the start button we want to generate 2 random numbers and give them to the icon.

```js
    const startButton = document.querySelector("#startButton");
    startButton.addEventListener("click", () => {

      console.log("start button is clicked")
      const randomLeft = Math.floor(Math.random() * 75);
      const randomTop = Math.floor(Math.random() * 75);

      imgContainer.style.left = `${randomLeft}%`;
      imgContainer.style.top = `${randomTop}%`;
    });
```



