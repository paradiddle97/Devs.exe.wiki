We are creating a button like Windows95:

![close](https://github.com/N13L5A97/Devs.exe/blob/main/assets/closeButton.png)

Here we are creating a button element in HTML:
````
const closeButton = document.createElement("button");
````

Here we are creating an img element in the button in HTML:
````
const closeImage = document.createElement("img");
closeImage.src = "./assets/closeButton.png";
closeImage.alt = "close button";
````

And now we need to give parent to the image:
````
closeButton.appendChild(closeImage);
````

The button should also be in the button container:
````
buttonContainer.appendChild(closeButton);
````

With this function we added a click event listener to the button. So when the button is clicked, the function should display the view:
````
closeButton.addEventListener("click", () => {
   view.style.display = "none";
});
````