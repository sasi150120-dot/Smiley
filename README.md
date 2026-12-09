# Ex07 Smiley Drawing using HTML5 Canvas
## Date:09/12/2026
## Name:SASIKALA D
## Ref.mo:26018114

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
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>JavaScript Drawing Application</title>

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: Arial, sans-serif;
            background: #eef2f7;
            padding: 20px;
        }

        h1 {
            text-align: center;
            color: #243b55;
            margin-bottom: 20px;
        }

        .container {
            max-width: 1000px;
            margin: auto;
            background: white;
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 4px 15px rgba(0,0,0,0.12);
        }

        .toolbar {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            align-items: center;
            margin-bottom: 18px;
        }

        button {
            padding: 10px 16px;
            border: none;
            border-radius: 6px;
            background: #2878d0;
            color: white;
            cursor: pointer;
            font-size: 14px;
        }

        button:hover {
            background: #165ca8;
        }

        button.active {
            background: #123d69;
        }

        .control {
            display: flex;
            align-items: center;
            gap: 6px;
        }

        label {
            font-size: 14px;
            font-weight: bold;
            color: #333;
        }

        input[type="color"] {
            width: 40px;
            height: 35px;
            cursor: pointer;
        }

        input[type="range"] {
            width: 100px;
            cursor: pointer;
        }

        #sizeValue {
            min-width: 20px;
        }

        .canvas-container {
            width: 100%;
            border: 2px solid #2878d0;
            border-radius: 6px;
            overflow: hidden;
            background: white;
        }

        canvas {
            display: block;
            width: 100%;
            height: 500px;
            cursor: crosshair;
            touch-action: none;
        }

        .clear-btn {
            background: #e53935;
        }

        .clear-btn:hover {
            background: #b71c1c;
        }

        .eraser-btn {
            background: #6c757d;
        }

        .eraser-btn:hover {
            background: #495057;
        }

        .footer {
            text-align: center;
            margin-top: 15px;
            color: #777;
            font-size: 13px;
        }

        @media(max-width: 600px) {
            canvas {
                height: 400px;
            }

            .toolbar {
                gap: 8px;
            }

            button {
                padding: 9px 12px;
            }
        }
    </style>
</head>

<body>

    <h1>JavaScript Drawing Application</h1>

    <div class="container">

        <div class="toolbar">

            <button class="tool active" data-tool="freehand">
                Pencil
            </button>

            <button class="tool" data-tool="line">
                Line
            </button>

            <button class="tool" data-tool="rectangle">
                Rectangle
            </button>

            <button class="tool" data-tool="circle">
                Circle
            </button>

            <button class="tool eraser-btn" data-tool="eraser">
                Eraser
            </button>

            <div class="control">
                <label for="color">Color:</label>
                <input type="color" id="color" value="#000000">
            </div>

            <div class="control">
                <label for="size">Width:</label>
                <input type="range" id="size"
                       min="1" max="30" value="3">
                <span id="sizeValue">3</span>
            </div>

            <button class="clear-btn" id="clear">
                Clear Canvas
            </button>

        </div>

        <div class="canvas-container">
            <canvas id="drawingCanvas"></canvas>
        </div>

        <div class="footer">
            Draw anything you like using the available tools!
        </div>

    </div>

    <script>

        // Get canvas and context
        const canvas = document.getElementById("drawingCanvas");
        const ctx = canvas.getContext("2d");

        // Get toolbar elements
        const colorPicker = document.getElementById("color");
        const sizePicker = document.getElementById("size");
        const sizeValue = document.getElementById("sizeValue");
        const clearButton = document.getElementById("clear");

        // Drawing variables
        let drawing = false;
        let currentTool = "freehand";

        let startX = 0;
        let startY = 0;

        let previousImage = null;

        // Set canvas resolution
        function resizeCanvas() {
            const oldCanvas = document.createElement("canvas");

            oldCanvas.width = canvas.width;
            oldCanvas.height = canvas.height;

            oldCanvas.getContext("2d").drawImage(canvas, 0, 0);

            const rect = canvas.getBoundingClientRect();
            const dpr = window.devicePixelRatio || 1;

            canvas.width = Math.round(rect.width * dpr);
            canvas.height = Math.round(rect.height * dpr);

            ctx.setTransform(dpr, 0, 0, dpr, 0, 0);

            if (oldCanvas.width > 0 && oldCanvas.height > 0) {
                ctx.drawImage(
                    oldCanvas,
                    0, 0, oldCanvas.width, oldCanvas.height,
                    0, 0, rect.width, rect.height
                );
            }
        }

        resizeCanvas();

        // Get mouse or touch position
        function getPosition(event) {
            const rect = canvas.getBoundingClientRect();

            return {
                x: event.clientX - rect.left,
                y: event.clientY - rect.top
            };
        }

        // Select drawing tool
        document.querySelectorAll(".tool").forEach(button => {

            button.addEventListener("click", function() {

                document.querySelectorAll(".tool").forEach(btn => {
                    btn.classList.remove("active");
                });

                this.classList.add("active");

                currentTool = this.dataset.tool;
            });

        });

        // Change brush size
        sizePicker.addEventListener("input", function() {
            sizeValue.textContent = this.value;
        });

        // Start drawing
        canvas.addEventListener("pointerdown", function(event) {

            event.preventDefault();

            drawing = true;

            canvas.setPointerCapture(event.pointerId);

            const pos = getPosition(event);

            startX = pos.x;
            startY = pos.y;

            previousImage = ctx.getImageData(
                0, 0, canvas.width, canvas.height
            );

            ctx.beginPath();
            ctx.moveTo(startX, startY);

            if (currentTool === "freehand" ||
                currentTool === "eraser") {

                ctx.beginPath();
                ctx.moveTo(startX, startY);
            }

        });

        // Draw while moving pointer
        canvas.addEventListener("pointermove", function(event) {

            if (!drawing) return;

            event.preventDefault();

            const pos = getPosition(event);

            if (currentTool === "freehand" ||
                currentTool === "eraser") {

                ctx.beginPath();

                ctx.moveTo(startX, startY);
                ctx.lineTo(pos.x, pos.y);

                ctx.lineWidth = currentTool === "eraser"
                    ? 20
                    : sizePicker.value;

                ctx.strokeStyle = currentTool === "eraser"
                    ? "#ffffff"
                    : colorPicker.value;

                ctx.lineCap = "round";
                ctx.lineJoin = "round";

                ctx.stroke();

                startX = pos.x;
                startY = pos.y;

            } else {

                // Restore canvas before previewing shape
                ctx.putImageData(previousImage, 0, 0);

                ctx.lineWidth = sizePicker.value;
                ctx.strokeStyle = colorPicker.value;

                ctx.beginPath();

                if (currentTool === "line") {

                    ctx.moveTo(startX, startY);
                    ctx.lineTo(pos.x, pos.y);

                }

                else if (currentTool === "rectangle") {

                    ctx.rect(
                        startX,
                        startY,
                        pos.x - startX,
                        pos.y - startY
                    );

                }

                else if (currentTool === "circle") {

                    const radius = Math.sqrt(
                        Math.pow(pos.x - startX, 2) +
                        Math.pow(pos.y - startY, 2)
                    );

                    ctx.arc(
                        startX,
                        startY,
                        radius,
                        0,
                        Math.PI * 2
                    );

                }

                ctx.stroke();

            }

        });

        // Stop drawing
        function stopDrawing() {

            if (!drawing) return;

            drawing = false;

            if (previousImage &&
                currentTool !== "freehand" &&
                currentTool !== "eraser") {

                // Final shape is already displayed
                previousImage = null;

            }

            ctx.beginPath();
        }

        canvas.addEventListener("pointerup", stopDrawing);
        canvas.addEventListener("pointercancel", stopDrawing);
        canvas.addEventListener("lostpointercapture", stopDrawing);

        // Clear canvas
        clearButton.addEventListener("click", function() {

            ctx.clearRect(
                0,
                0,
                canvas.width,
                canvas.height
            );

        });

    </script>

</body>
</html>


## OUTPUT
```
<img width="1920" height="1080" alt="Screenshot (10)" src="https://github.com/user-attachments/assets/27a8fbcc-389a-45b2-85cd-5df7efb63a1a" />

```


## RESULT
Thus the program for creating Smiley using HTML5 Canvas graphics is successfully executed.
