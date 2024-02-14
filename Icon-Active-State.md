
<img src="https://github.com/N13L5A97/Devs.exe/assets/118130116/0608c82c-4bdc-4b4d-838e-3a1a1a79dfbf" alt="">

## What Does It Do?
<p>My function adds styling to the imageContainers icons to emphasize users that they have selected an item by either single-or-double clicking.</p>
<img width="1511" alt="Scherm­afbeelding 2024-02-14 om 15 06 44" src="https://github.com/N13L5A97/Devs.exe/assets/118130116/a2eda145-f754-4638-b780-77ab92daaae0">

## How Does It Work?

<p>Event Listener Setup: The code sets up an event listener to detect clicks on any image container (imgContainer) present on the webpage.</p>

```JS
mgContainer.addEventListener("click", () => {
      const selectedContainers = document.querySelectorAll(".imgContainer");
      selectedContainers.forEach(container => {
        if (container !== imgContainer) {
          container.classList.remove("active");

        }
      });
      imgContainer.classList.add("active");

    });

```

## Selection Logic:

<p>When a user clicks on an image container, the event listener triggers. It then searches for all image containers that were previously selected (those with the active class). If there are any previously selected containers, it removes the active class from each of them, effectively deselecting them visually.</p>

## Highlighting the Clicked Container:
<p>After deselecting previously selected containers, it adds the active class to the image container that was clicked, indicating it as the currently selected one.</p> 


## Visual Feedback 
<p>Clicking on an image container highlights it, visually indicating to the user that it's currently selected.</p>
<img width="40%" alt="Scherm­afbeelding 2024-02-14 om 14 54 30" src="https://github.com/N13L5A97/Devs.exe/assets/118130116/3bfdd350-293b-40c4-973d-1d952bae5c1f">


## User Interaction 
<p>Users can easily distinguish between selected and unselected image containers, enhancing the interactive experience of the webpage.</p>
<img width="40%" src="https://github.com/N13L5A97/Devs.exe/assets/118130116/f0e1d9cf-2116-43bd-b526-5e386b13f844" alt="">


## State Management 
<p>The code manages the state of selected image containers by adding or removing the active class, ensuring only one container is selected at a time. This functionality contributes to the overall user experience by providing intuitive interaction with the image containers.
It's a part of a larger system where users can interact with various elements on the webpage, such as viewing details or interacting with specific data associated with each image container.</p>




