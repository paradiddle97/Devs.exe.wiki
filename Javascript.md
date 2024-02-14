## Data fetching for 1 person

At first we wanted to know if fetching data from someones Github repository would work. So we started with creating a function for that. 
To get Sena's data from GitHub, we fetch the link to Sena's json file in her repo with async await function.

````
const senaData = async () => {
    try {
        const data = await fetch("https://raw.githubusercontent.com/Sensinki/web-app-from-scratch-2324/main/docs/assets/script/about.json").then((res) =>
            res.json()
        );
        // console.log(data);
        return data;
    } catch (error) {
        console.error("Error fetching data:", error);
    }
};
````
## HTML elements creation


## closeButton function

## fillButton function

## Giving user a random position each refreshing

## Random position view 

## z-index for each view

## Clicked effect

## Data fetching for each person
