# HTML & CSS

The first part of creating the page was pretty easy. Windows 95 has a solid greenish background with a grey bar at the bottom. So we started with making the desktop background first.

## HTML

In the main section we are going to insert items for each member of our team so we left this empty. The footer represents the taskbar with the start button.

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Devs.exe</title>
    <link rel="stylesheet" href="./styles/styles.css">
</head>
<body>
    <main>
    </main>
    <footer>
        <button>
            <img id="startButton" src="./assets/startButton.png" alt="start button">
        </button>
    </footer>

    <!-- <script src="./script.js"></script> -->
    <script src="./script.js"></script>
</body>
</html>
```

## CSS of Static Content

For the styling we started with making some variables for the Windows 95 design and making sure the browser margin and padding are 0. 

```css
:root {
  --background-color: #008080;
  --text-color-dark: #000;
  --text-color-light: #fff;

  --taskbar-color: #d9d9d9;
  --title-background-color: #000080;
}

* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}
```
We give the body the greenish background by using the background variable and make the height of the body the whole screen. For the main we need to make sure it has the height of the screen minus the height of the footer. We give the footer a position absolute to make sure it always stays at the bottom of the screen and make is display flex so the items in the footer will go from left to right.

```css
body {
  background-color: var(--background-color);
  color: var(--text-color);
  height: 100vh;
  overflow: hidden;
}

main{
    width: 100vw;
    height: calc(100vh - 3rem);
}

footer {
  position: absolute;
  bottom: 0;
  z-index: 10;

  display: flex;
  flex-direction: row;

  padding: 0.5rem;
  height: 3rem;
  width: 100vw;

  background-color: var(--taskbar-color);
}
```

Buttons always have their own browser styling so we need to remove this first. When we click the button we want this to have a little motion. Therefor we use the transform attribute and translate the element 1px on the y axis. 

```css
button {
  border: none;
  background-color: transparent;
  height: min-content;
}

button:active {
  transform: translateY(1px);
}
```

With this styling we have an empty Windows 95 desktop like this:
![Wiindows desktop with html and css](https://github.com/N13L5A97/Devs.exe/blob/main/docs/windowsDesktop.png)

## CSS of Dynamic Content

Later we are going to create elements for all the users that are fetched in the background. For each user we want a desktop icon/file and when opening this there should open a window with personal information. This are elements created in Javascript but still have to be styled in css. So for that we create classes that we can add later on in the javascript. To make sure this would work we made some empty elements in html that later on would be removed.

### User Icon

In this case we used Sena's data for the user icon. We created this icon in the html to test the css on it.
We use a class for the image container, the avatar and the file name.

```html
    <main>
      <article class="imgContainer">
        <img 
         src="https://raw.githubusercontent.com/Sensinki/web-app-from-scratch- 
         2324/main/docs/assets/images/avatarsena.png" 
         alt="avatar" 
         class="avatar">
        <p class="fileName">Sena.exe</p>
      </article>
    </main>
```
In the css make sure the elements of the icon are placed below each other with display flex. We give everything a specific height so all the icons will later on be the same size. With the before pseudo selector we place the arrow we designed earlier on top of the icon. We also give the icon a position absolute so we can place the icons with Javascript on a random position. 

```css
.imgContainer {
  display: flex;
  flex-direction: column;
  align-items: center;
  height: 5em;
  width: 5em;
  margin: 1em;

  position: absolute;
  left: 0;
  top: 0;
  padding: 0.2em;
}

.imgContainer:before {
  content: "";
  display: block;
  height: 1em;
  width: 1em;
  background-size: contain;
  background-image: url(../assets/arrow.png);
  position: absolute;
  bottom: 0.2em;
  left: 0;
}

.avatar {
  height: 100%;
}
```

<p>The icon ended up looking like this:</p>
<img src="https://github.com/N13L5A97/Devs.exe/blob/main/docs/senaIcon.png" alt="">

### Window Element

For the window element we also created some html we are going to delete later. We created a section called view with a section title and a article called data container. In the title section we will place the pathname with our user name and the buttons to minimize, maximize and close the view. In the article we will place our json with all our personal data.

```html
<section class="view">
  <section class="title">
    <h2>C:\Windows\system32\Sena.exe</h2>
    <div class="buttonContainer">
      <button>
        <img src="./assets/minButton.png" alt="minus button">
      </button>
      <button>
        <img src="./assets/fillButton.png" alt="fill button">
      </button>
      <button>
        <img src="./assets/closeButton.png" alt="close button">
      </button>
    </div>
  </section>
  <article class="dataContainer">
    <pre>
       personal data
    </pre>
  </article>
</section>
```

We already created css for the buttons, so this can stay the same. We give the view a position absolute so we can give it a random position in Javacript. The title is the blue border on top of the view where the pathname and the buttons are displayed. We want the buttons to be on the right so we give it a display flex with a justify content space between. We give the data container a overflow scroll so when the text is overlapping the container you have to scroll when you want to see the rest.

```css
.view {
  position: absolute;
  top: 10%;
  left: 10%;

  z-index: 1;
  background-color: var(--taskbar-color);

  display: none;
}

.title {
  background-color: var(--title-background-color);
  color: var(--text-color-light);
  height: 1.5rem;
  display: flex;
  justify-content: space-between;
  padding: 0.5em;
  gap: 3em;
  font-size: 0.6rem;
}

.buttonContainer {
  margin-bottom: -0.25rem;
  display: flex;
  align-items: center;
}

.dataContainer {
  margin: 0.5em;
  padding: 0.5em;
  background-color: var(--text-color-dark);
  color: var(--text-color-light);
  height: 50vh;
  width: 50vw;
  overflow: scroll;
}
```

