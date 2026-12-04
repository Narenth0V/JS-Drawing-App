# Ex07 Smiley Drawing using HTML5 Canvas
## Date:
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

## PROGRAM:
```
<!DOCTYPE html>
<html>
<head>
  <title>Smiley</title>
  <style>
    body { text-align: center; background: #eef; }
    canvas { border: 2px solid black; background: white; }
  </style>
</head>
<body>
  <h1>Smiley Face</h1>
  <canvas id="c" width="300" height="300"></canvas>

  <script>
    var ctx = document.getElementById("c").getContext("2d");

    // Face
    ctx.beginPath();
    ctx.arc(150, 150, 100, 0, Math.PI * 2);
    ctx.fillStyle = "yellow";
    ctx.fill();
    ctx.stroke();

    // Eyes
    ctx.fillStyle = "black";
    ctx.beginPath();
    ctx.arc(115, 120, 10, 0, Math.PI * 2);
    ctx.fill();
    ctx.beginPath();
    ctx.arc(185, 120, 10, 0, Math.PI * 2);
    ctx.fill();

    // Nose
    ctx.fillStyle = "orange";
    ctx.beginPath();
    ctx.moveTo(150, 130);
    ctx.lineTo(140, 160);
    ctx.lineTo(160, 160);
    ctx.closePath();
    ctx.fill();

    // Mouth
    ctx.beginPath();
    ctx.arc(150, 160, 55, 0, Math.PI);
    ctx.stroke();ss
  </script>
</body>
</html>

```


## OUTPUT:
<<<<<<< HEAD

![alt text](image.png)
=======
<img width="1920" height="1080" alt="smiley" src="https://github.com/user-attachments/assets/88948d29-98ea-426d-b0b7-c96ece2b040f" />

>>>>>>> 850b7381012e201b5246bd3c15020b24c466d8e7



## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
