# Ex07 Smiley Drawing using HTML5 Canvas
## Date:02-12-2026
## AIM:
To design a web application to draw a smiley face using HTML5 Canvas and JavaScript.
## DESIGN STEPS:
### Step 1:
Create an HTML5 web page with a Canvas element for drawing the smiley face.

### Step 2:
Set the width and height of the Canvas and define its drawing area.

### Step 3:
Use JavaScript to obtain the Canvas context and draw the circular face using the arc() method.

### Step 4:
Use different colors and drawing methods to create the face, eyes, nose and smiling mouth.

### Step 5:
Use CSS to create an attractive webpage and properly align the Canvas.

### Step 6:
Validate the HTML and CSS code and execute the web application in Localhost.

## PROGRAM
```
<html>
    <head>
        <style>
            canvas {
                border: 1px solid black;
                background-color: aquamarine;
                
            }
            footer{
            position: fixed;
            bottom: 0;
            padding:20px;
            background-color: orange;
            width: 100%;
            text-align: center;

            }
            
            
        </style>
    </head>
    <body>
        
        <canvas id="smilie" width="1500" height="650"></canvas>
        <script>
            var c = document.getElementById("smilie");
            var ctx = c.getContext("2d");
            ctx.font = "40px Arial";
            ctx.textAlign = "center";
            ctx.fillStyle = "black";
            ctx.fillText("PARTHIV S S (26017549)", 750, 100);
            ctx.beginPath();
            ctx.arc(750, 350, 200, 0, 2 * Math.PI);
            ctx.strokeStyle = "black";
            ctx.fillStyle = "yellow";
            ctx.lineWidth = 5;
            ctx.stroke();
            ctx.fill();
            ctx.beginPath();
            ctx.arc(650, 300, 30, 0, 2 * Math.PI);
            ctx.strokeStyle = "black";
            ctx.stroke();
            ctx.fillStyle = "black";
            ctx.fill();
            ctx.beginPath();
            ctx.arc(850, 300, 30, 0, 2 * Math.PI);
            ctx.strokeStyle = "black";
            ctx.stroke();
            ctx.fillStyle = "black";
            ctx.fill();
            ctx.beginPath();
            ctx.arc(750, 400, 100, 0, Math.PI);
            ctx.strokeStyle = "black";
            ctx.stroke();
            ctx.fillStyle = "red";
            ctx.fill();
            
        </script>  
        <footer>
            Made by: PARTHIV S S &copy; 26017549
        </footer> 
    </body>
</html>

```



## OUTPUT
![alt text](<Smiley screenshot.png>)


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
