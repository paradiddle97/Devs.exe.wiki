At first we wanted to know if fetching data from someones Github repository would work. So we started with creating a function for that.
For this we made a async function with a try catch block so it tries to fetch the data but if it doesn't work it will catch the error and tells us whats going wrong. When we fetched the data we translated it to json and console logged it to check if it worked. It dit so we could return the data and use this function to insert the data in elements we needed.

```js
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
```

When everyone had their data in their own info.json file we could fetch everyones data the same as we did for Sena:

```js
// fetch Sena Data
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

// fetch Fayaaz Data
const fayaazData = async () => {
    try {
        const data = await fetch("https://raw.githubusercontent.com/Fayaaz036/WAPS/master/data.json").then((res) => res.json());
        // console.log(data);
        return data;
    } catch (error) {
        console.error("Error fetching data:", error);
    }
};

// fetch Niels data
const nielsData = async () => {
    try {
        const data = await fetch("https://raw.githubusercontent.com/N13L5A97/web-app-from-scratch-2324/main/public/assets/data/data.json").then((res) =>
            res.json()
        );
        // console.log(data)
        return data;
    } catch (error) {
        console.error("Error fetching data:", error);
    }
};

// fetch Ali data
const aliData = async () => {
    try {
        const data = await fetch("https://raw.githubusercontent.com/AliAhmed205/web-app-from-scratch-2324/main/docs/scripts/data.json").then((res) =>
            res.json()
        );

        // console.log(data);
        return data;
    } catch (error) {
        console.error("Error fetching data:", error);
    }
};

// fetch Ufuk data
const ufukData = async () => {
    try {
        const data = await fetch("https://raw.githubusercontent.com/h1bba/web-app-from-scratch-2324/main/data/info.json").then((res) => res.json());

        console.log(data);
        return data;
    } catch (error) {
        console.error("Error fetching data:", error);
    }
};
```