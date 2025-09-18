<!DOCTYPE html>
<html>
<head>
    <title>Spin the Wheel!</title>
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <style>
        body {
            font-family: Arial, sans-serif;
            text-align: center;
            background-color: #f0f0f0;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
        }

        #canvasContainer {
            position: relative;
            width: 90%;
            max-width: 500px;
            margin-bottom: 20px;
        }

        #wheelCanvas {
            width: 100%;
            height: auto;
        }

        #spinButton {
            font-size: 1.5em;
            padding: 15px 30px;
            border: none;
            border-radius: 10px;
            background-color: #4CAF50;
            color: white;
            cursor: pointer;
            transition: background-color 0.3s ease;
        }

        #spinButton:hover {
            background-color: #45a049;
        }

        #spinButton:disabled {
            background-color: #ccc;
            cursor: not-allowed;
        }

        #result {
            font-size: 1.8em;
            font-weight: bold;
            color: #333;
            margin-top: 20px;
        }

        img.pointer {
            position: absolute;
            top: 50%;
            left: 50%;
            transform: translate(-50%, -50%);
            width: 10%;
        }
    </style>
</head>
<body>

    <h1>Spin for a Prize!</h1>

    <div id="canvasContainer">
        <canvas id="wheelCanvas" width="500" height="500"></canvas>
        <img class="pointer" src="data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><path d='M50 0L80 30H20L50 0Z' fill='red'/></svg>">
    </div>

    <button id="spinButton">Spin!</button>
    
    <div id="result"></div>

    <script src="https://cdnjs.cloudflare.com/ajax/libs/gsap/1.20.3/TweenMax.min.js"></script>
    <script src="https://cdnjs.cloudflare.com/ajax/libs/Winwheel.js/4.3.0/Winwheel.min.js"></script>

    <script>
        // Use an array to store your unique ticket codes.
        // You would replace these with your actual codes.
        const tickets = [
            "TICKET-A1", "TICKET-B2", "TICKET-C3", "TICKET-D4",
            "TICKET-E5", "TICKET-F6", "TICKET-G7", "TICKET-H8"
        ];

        // Create the segments for the wheel.
        // The more tickets you have, the smaller the segments will be.
        const segments = tickets.map(ticket => ({
            text: "Win!", // All segments say "Win!" to make it a guaranteed prize
            fillStyle: "#"+Math.floor(Math.random()*16777215).toString(16), // A random color for each segment
            textFillStyle: "white"
        }));

        let theWheel = new Winwheel({
            'outerRadius': 212,
            'innerRadius': 75,
            'textFontSize': 18,
            'textOrientation': 'horizontal',
            'numSegments': segments.length,
            'segments': segments,
            'animation': {
                'type': 'spinToStop',
                'duration': 5,
                'spins': 8,
                'callbackFinished': alertPrize
            }
        });

        // Event listener for the spin button.
        const spinButton = document.getElementById('spinButton');
        spinButton.addEventListener('click', spinWheel);

        function spinWheel() {
            spinButton.disabled = true;
            theWheel.startAnimation();
        }

        function alertPrize(indicatedSegment) {
            // Get the winning ticket code based on the segment number.
            const winningTicket = tickets[theWheel.get
            WinningSegmentNumber() - 1];
            
            // Display the result on the page.
            document.getElementById('result').innerHTML = "Your ticket is: <br><strong>" + winningTicket + "</strong>";
        }
    </script>
</body>
</html>
