## One at a Time

For each user that is found we want to create an icon/file on the desktop and a window with user information. To make this work we start with the data of one user just to check if this works. 

In this function we await the data from Sena. We need the data and a string of the json so we make a new variable for that.
We make the elements for the view, title, pathname, button container, all the buttons of the view, the data container and the pre formatted text box. when that is done we insert Sena's data into the right elements. We used the console.log function to check which data should be in it.

```js
const createElements = async () => {
  // turn data into json
  const data = await senaData();

  // stringify json
  const senaJson = JSON.stringify(data, null, 2);

  // create section element (view)
  const view = document.createElement("section");
  view.classList.add("view");

  // create section element (title)
  const title = document.createElement("section");
  title.classList.add("title");

  // create h2 element
  const pathName = document.createElement("h2");
  pathName.innerHTML = `C:\\Windows\\system32\\${data.name}.exe`;

  // create div element (buttonContainer)
  const buttonContainer = document.createElement("div");
  buttonContainer.classList.add("buttonContainer");

  //create button (minusButton)
  const minusButton = document.createElement("button");

  //create button (fillButton)
  const fillButton = document.createElement("button");

  //create button (closeButton)
  const closeButton = document.createElement("button");

  //create image (minusImage)
  const minusImage = document.createElement("img");
  minusImage.src = "./assets/minButton.png";
  minusImage.alt = "minus button";

  //create image (fillImage)
  const fillImage = document.createElement("img");
  fillImage.src = "./assets/fillButton.png";
  fillImage.alt = "fill button";

  //create image (closeImage)
  const closeImage = document.createElement("img");
  closeImage.src = "./assets/closeButton.png";
  closeImage.alt = "close button";

  // create article element (dataContainer)
  const dataContainer = document.createElement("article");
  dataContainer.classList.add("dataContainer");

  const userData = document.createElement("pre");
  userData.innerHTML = senaJson;

  //put image in buttons
  minusButton.appendChild(minusImage);
  fillButton.appendChild(fillImage);
  closeButton.appendChild(closeImage);

  //put userData in dataContainer
  dataContainer.appendChild(userData);

  //put pathname and buttons in title
  title.appendChild(pathName);
  title.appendChild(buttonContainer);
```
when all the data is in the right position we can insert the elements in to the html. To insert it into the html we first had to assign the main section and tell the function to insert it in there.

```js
  //put buttons in button container
  buttonContainer.appendChild(minusButton);
  buttonContainer.appendChild(fillButton);
  buttonContainer.appendChild(closeButton);

  view.appendChild(title);
  view.appendChild(dataContainer);

  const main = document.querySelector("main");
  main.appendChild(view);
};

createElements();
```

Sena's view ended up looking like this:
![image of sena's view](https://github.com/N13L5A97/Devs.exe/blob/main/docs/senaView.png)


## Combining Data 

Now we can create an element for Sena, but we need to have a function that can create these elements for each team member it can find. Therefore we had to create a function to joint all the data into another array. This was pretty easy with the Promise all function. When we typed a comment with "// put members data in one array" Github Copilot created this function and it worked immediately. With this array we can create a forEach loop.

```js
// put members data in one array
const combineFunction = async () => {
    try {
        const combinedData = await Promise.all([senaData(), nielsData(), aliData(), ufukData(), fayaazData()]);

        console.log(combinedData);

        return combinedData;
    } catch (error) {
        console.error("Error combining data:", error);
    }
};
```

## Elements for all the Members

In this function we await the combined data function and tell it that for each member in that array we have to create the exact same elements we created for Sena.

```js
const createViewElements = async () => {
    try {
        const data = await combineFunction();
        // console.log(data);

        data.forEach((member) => {
            const dataString = JSON.stringify(member, null, 2);

       //create same elements as Sena
}
```

Now we created a view element for all our team members but we also need an icon for everyone. This works exactly the same as creating a view but for the icon we need an article, an image, a paragraph. In these elements we will insert the avatar, and the name of the member and insert the elements into the main of the html.

```js
const createIcon = async () => {
    try {
        const data = await combineFunction();
        // console.log(data[1].firstName);

        data.forEach((member) => {
            console.log(member.avatar_url);

            const imgContainer = document.createElement("article");
            imgContainer.classList.add("imgContainer");
            imgContainer.id = member.firstName;

            const avatar = document.createElement("img");
            avatar.src = member.avatar_url;
            avatar.alt = "avatar";
            avatar.classList.add("avatar");

            const fileName = document.createElement("p");
            fileName.classList.add("fileName");
            fileName.innerHTML = `${member.firstName}.exe`;

            imgContainer.appendChild(avatar);
            imgContainer.appendChild(fileName);

            const main = document.querySelector("main");
            main.appendChild(imgContainer);
}
```

Now everyone has a icon and a view, the view is set to display none so we can enable the view when the icon is double clicked. The end result looks like this:

![image of the home with icons](https://github.com/N13L5A97/Devs.exe/blob/main/docs/home.png)
