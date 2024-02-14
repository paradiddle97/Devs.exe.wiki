hallo 


```js
let z = 1;
```


```js
view.addEventListener("click", () => {
    view.style.zIndex = z;
    z++;
});
```

```js
imgContainer.addEventListener("dblclick", (event) => {

    const viewId = imgContainer.id;
    const view = document.getElementById(viewId);
    view.style.zIndex = z;
    z++;

    if (view.style.display !== "block") {
      view.style.display = "block";

      view.querySelector(".buttonContainer button:last-child").addEventListener("click", () => {
        imgContainer.classList.remove("fullScreen");
      });
    }
});
```
