At first we wanted to know if fetching data from someones Github repository would work. So we started with creating a function for that.
For this we made a async function with a try catch block so it tries to fetch the data but if it doesn't work it will catch the error and tells us whats going wrong. When we fetched the data we translated it to json and console logged it to check if it worked. It dit so we could return the data and use this function to insert the data in elements we needed.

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