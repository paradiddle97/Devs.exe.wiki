## closeButton function
We are creating a button like Windows95:
![close](https://github.com/N13L5A97/Devs.exe/blob/main/assets/closeButton.png)


After clicking this button on the top right of the window view, the user will no longer see the window. We used the following code to do this.

Here we are creating a button element in HTML:
```JS
const closeButton = document.createElement("button");
```

Here we are creating an img element in the button in HTML:
```JS
const closeImage = document.createElement("img");
closeImage.src = "./assets/closeButton.png";
closeImage.alt = "close button";
```

And now we need to give parent to the image:
```JS
closeButton.appendChild(closeImage);
```

The button should also be in the button container:
```JS
buttonContainer.appendChild(closeButton);
```

With this function we added a click event listener to the button. So when the button is clicked, the function should display the view:
```JS
closeButton.addEventListener("click", () => {
   view.style.display = "none";
});
```


***

## fillButton function

We are creating a button like Windows95:
![close](https://github.com/N13L5A97/Devs.exe/blob/main/assets/fillButton.png)


After clicking this second button on the top right of the window view, the user will see the window in full page. We used the following code to do this.

Here we are creating a button element for filling button in HTML:
```JS
const fillButton = document.createElement("button");
```

Here we are creating an img element in the button in HTML:
```JS
const fillImage = document.createElement("img");
fillImage.src = "./assets/fillButton.png";
fillImage.alt = "fill button";
```

And now we need to give parent to the image:
```JS
fillButton.appendChild(fillImage);
```

The button should also be in the button container:
```JS
buttonContainer.appendChild(fillButton);
```

With this function, we have added a click event listener to the button. So when the button is clicked, the function should make the window full page:
```JS
// when fill button is pressed fill the right view
            let isFull = false;

fillButton.addEventListener("click", () => {
    if (isFull === false) {
        //find the right view and dataContainer
        const view = document.getElementById(member.firstName);
        const dataContainer = document.getElementById(member.firstName).querySelector(".dataContainer");

        isFull = true;
        console.log(isFull);

        dataContainer.style.height = "100vh";
        dataContainer.style.width = "99vw";
        view.style.left = "0";
        view.style.top = "0";
        // console.log(member.firstName);
   } else {
         //find the right view and dataContainer
         const view = document.getElementById(member.firstName);
         const dataContainer = document.getElementById(member.firstName).querySelector(".dataContainer");

         isFull = false;
         console.log(isFull);

         dataContainer.style.height = "50vh";
         dataContainer.style.width = "50vw";

         const randomLeft = Math.floor(Math.random() * 49);
         const randomTop = Math.floor(Math.random() * 38);

         view.style.left = `${randomLeft}%`;
         view.style.top = `${randomTop}%`;
    }
});
```