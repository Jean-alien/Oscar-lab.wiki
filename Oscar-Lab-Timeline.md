#1. Go to your GitHub repository and copy the link to your repository. 

![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/1a2f64b1-8d7d-43d2-8765-ca2f202d3ec2)

#2. Open up your VSCode and go to Git Bash Terminal.

![image](https://github.com/barrycumbie/solid-fishstick-snowcats/assets/156375391/58ca9fb2-69be-4a24-bb4f-c682d787d76f)

#3. From the Terminal, go to the repository folder on your local computer.

![image](https://github.com/barrycumbie/solid-fishstick-snowcats/assets/156375391/ae448343-a4b0-4084-b39a-959092c870ea)

#4. Clone your GitHub Repository. 

![image](https://github.com/barrycumbie/solid-fishstick-snowcats/assets/156375391/c871ea6f-bba2-42e6-84fc-49de9c83131a)

#5. You can see the repository created. 
![image](https://github.com/barrycumbie/solid-fishstick-snowcats/assets/156375391/fad5fe9a-28d8-4135-a3e1-2a80055effff)

#6. Launch npm package. You would find _package.json_ cloned. 
![image](https://github.com/barrycumbie/solid-fishstick-snowcats/assets/156375391/65423711-3fcb-45dc-8852-a4555bad2ec9)

#7. Install express js.

![image](https://github.com/barrycumbie/solid-fishstick-snowcats/assets/156375391/685cb679-d7d2-4ad9-8d80-b60a3a3e6f76)

#8. Install ejs.

![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/722e7946-0fe5-4208-b095-50c89b08c1be)

#9. Install npm.
![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/9f71bc0d-1ed9-445e-88c5-2aa67acee4e1)


#10. Install nodemon (if you want to autostart the node).
![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/99038520-0fb6-4ab8-83ad-82e8b809401a)

#11. You can run your node by typing...
![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/43dc60b2-9528-40a8-9cf3-a96ac68aa6d5)


#12. You could create a new branch and switch to that.
![image](https://github.com/barrycumbie/solid-fishstick-snowcats/assets/156375391/eba25809-0136-420a-984c-b4b731bcfb5f)

#13. create an _app.js_ and write a code as follows. (source: https://www.npmjs.com/package/express)

````javascript

const express = require('express')
const app = express()
const port = process.env.PORT || 5500;

app.get('/', (req, res) => {
  res.send(`
  <h1>Type 9: "Peacemaker"</h1>
  <p>I am Type Nine, which is known as a mediator of a group!</p>
`);
})

app.listen(port, () => {
  console.log(`mike app listening on port ${port}`)
})

````

#10. Run the app.js. You can verify it is running. 
![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/d1649635-1f01-43e7-b8e6-328179d80681)




