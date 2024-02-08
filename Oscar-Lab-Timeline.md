**#1**. Go to your GitHub repository and copy the link to your repository. 

![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/6e528950-327f-433d-8452-b0564f29e86e)

**#2**. Open up your VSCode and go to Git Bash Terminal.

![image](https://github.com/barrycumbie/solid-fishstick-snowcats/assets/156375391/58ca9fb2-69be-4a24-bb4f-c682d787d76f)

**#3**. From the Terminal, go to the repository directory on your local computer.

![image](https://github.com/barrycumbie/solid-fishstick-snowcats/assets/156375391/ae448343-a4b0-4084-b39a-959092c870ea)

#4. Clone your GitHub Repository to your local directory. 

![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/8d82d0b6-4d20-481a-b65d-0600f5085473)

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

#13. create an _app.js_ and write a code as follows. 
* This code defines the app listening on port 5500. If it is successfully connected, it sends out a message on the console.
* This code also sets EJS as the view engine for the Express application and it will send the view to the user run by the view engine. 

(source: https://www.digitalocean.com/community/tutorials/how-to-use-ejs-to-template-your-node-application?utm_medium=affiliates&utm_source=impact&utm_campaign=123201&utm_content=234017&irgwc=1&irclickid=XQuwnQw-3xyPUCywlIR00XKGUkHwNCyaQxdvQY0)

````javascript

const express = require('express')
const app = express()
const port = process.env.PORT || 5500;
// set the view engine to ejs
let path = require('path');
app.set('view engine', 'ejs');
app.set('views', path.join(__dirname, 'views'));

// use res.render to load up an ejs view file

let myTypeServer = "a Peacemaker";

app.get('/', function(req, res) {

  res.render('index', {
   
    myTypeClient: myTypeServer 

  });
  
});


app.get('/send', function (req, res) {
  
    res.send('Hello World from Express <br><a href="/">home</a>')
})

app.listen(port, () => {
  console.log(`nov app listening on port ${port}`)
})

````


#14. Create a views directory
![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/75d9a96b-ffd7-4fdd-9ec2-199e4d7214b2)

#15. Create an index.ejs under the views directory and type the following code.
* This code posts your personality test result in HTML format. 

````javascript
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8">
</head>
<h1><center>Hello World from Express</center></h1>
<body>
    <main>
        <h2><center>I'm Kaitlin Renfroe</center></h2>
        <h3>Enneagram Test Results:</h3>
            <p><li> I am a type one on the Enneagram test</li>
            <li>Type one people have a good eye for detail when working in dev groups</li>
            <li>Type one people need to watch out for being too worried about making a mistake when working in dev groups</li></p> 
    </main>
  </body>
</html>
````

#16. Check the Modification status. 

![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/9ee0e719-e8a2-4aa8-b1b0-f8ce23a7ed78)

#17. Save all modifications.

![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/44489297-8564-4647-8c95-4ab1ae9599a7)

#18. Add a message to modified files.

![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/fad6504f-a59e-4e3c-8949-1db7e6d3a6bc)

#19. Push modified files to GitHub. 

![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/f5caf39f-3f8f-4baf-ab18-43b894bf0581)

#20. You can see the files uploaded on my GitHub repository (yes your cloud repository). 

![image](https://github.com/Jean-alien/Oscar-lab/assets/156375391/eb31b12c-40fd-418a-be02-b1c3666712bf)










