


````
const closeButton = document.createElement("button");
````

````
const closeImage = document.createElement("img");
closeImage.src = "./assets/closeButton.png";
closeImage.alt = "close button";
````

````
closeButton.appendChild(closeImage);
````

````
buttonContainer.appendChild(closeButton);
````

````
// when close button pressed close the right view
//little help from copilot
closeButton.addEventListener("click", () => {
   view.style.display = "none";
});
````