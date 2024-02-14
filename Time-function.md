# Time function

We have built a digital clock within our website.

![Code snippet](https://github.com/N13L5A97/Devs.exe/assets/60386159/c6cf8729-26c2-4ee3-bb57-a8e68f040fff)

The function itself is pretty simple, JavaScript has a **built in Date(); functionality** from which we can retrieve any date data.
As you can see we use a so called padstart of 2. With padstart we can make sure that we have 2 numbers in place. For example without padstart, 25/02 would be 25/2.
We also use toString, because the data itself is in integers, we transform it to "text" so we can add padstart.

We're retrieving the 
- **Hours**: 
`const hours = now.getHours().toString().padStart(2, '0');`
- **Minutes**: 
`const minutes = now.getMinutes().toString().padStart(2, '0');`

We put this together and add a ":" in the middle to make a digital clock.

For the date, we used:
`const options = { year: 'numeric', month: 'numeric', day: 'numeric' };`
With this we are calling the:
- **Year**
- **Month**
- **Day**
By writing 'numeric' instead of 'long', the date will be written in a number, for example /02/ and not Februari.

To have the correct alignment that we in europe use, we used: `const dateString = now.toLocaleDateString('en-NL', options);
  document.getElementById('date').textContent = dateString;}`

What is happening here is that toLocaleDateString has a set property of en-NL, this means that it will structure itself like this: DAY/MONTH/YEAR.

We ofcourse need to check and update the time too, since it is not static :), to achieve this; were using setInterval. With this we can achieve a timer effect, that in this case will update every second (1000ms = 1 sec). 

`setInterval(updateDateTime, 1000);`

# Result:
![result](https://github.com/N13L5A97/Devs.exe/assets/60386159/5884f36d-5177-4e7e-be4a-d44e41d684e2)


Logic inspired by: https://www.linkedin.com/pulse/creating-customizable-digital-clock-html-css-mahesh-kumar-manoharan