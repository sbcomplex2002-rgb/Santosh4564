<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Valentine's Day Proposal</title>
    <style>
        /* General styling for body */
        body {
            margin: 0;
            padding: 0;
            font-family: 'Arial', sans-serif;
            background-color: #fff0f6;
            overflow: hidden;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            flex-direction: column;
            position: relative;
        }

        /* Heart emoji floating animation */
        @keyframes floatHearts {
            0% { transform: translateY(0); }
            50% { transform: translateY(-20px); }
            100% { transform: translateY(0); }
        }

        .heart {
            position: absolute;
            font-size: 2rem;
            animation: floatHearts 3s infinite ease-in-out;
        }

        /* Styling for the proposal text */
        .proposal-text {
            font-size: 2.5rem;
            font-weight: bold;
            text-align: center;
            color: #e63946;
            font-family: 'Courier New', Courier, monospace;
            text-transform: uppercase;
        }

        /* Styling for the buttons */
        .btn-container {
            margin-top: 20px;
            display: flex;
            gap: 20px;
        }

        .btn {
            padding: 15px 30px;
            font-size: 1.5rem;
            border: none;
            background-color: #ff9a8b;
            color: white;
            cursor: pointer;
            border-radius: 25px;
            font-family: 'Arial', sans-serif;
            transition: 0.3s ease-in-out;
        }

        .btn:hover {
            transform: scale(1.1);
        }

        .no-btn:hover {
            transform: translateX(50px);
        }

        /* Hidden after YES click */
        .yes-message {
            display: none;
            font-size: 1.8rem;
            text-align: center;
            font-family: 'Arial', sans-serif;
            color: #d4a5a5;
            padding: 30px;
        }

        .heart-floating {
            position: absolute;
            font-size: 4rem;
            animation: floatHearts 5s infinite ease-in-out;
        }

        /* Responsive mobile view */
        @media (max-width: 600px) {
            .proposal-text {
                font-size: 2rem;
            }

            .btn {
                font-size: 1.2rem;
                padding: 10px 20px;
            }

            .yes-message {
                font-size: 1.5rem;
            }
        }

    </style>
</head>
<body>
    <div class="heart" style="left: 5%; animation-delay: 0s;">💖</div>
    <div class="heart" style="left: 15%; animation-delay: 1s;">❤️</div>
    <div class="heart" style="left: 25%; animation-delay: 2s;">💘</div>
    <div class="heart" style="left: 35%; animation-delay: 3s;">💝</div>
    <div class="heart" style="left: 45%; animation-delay: 4s;">💗</div>

    <div class="proposal-text">JESSU, WILL YOU BE MY VALENTINES??</div>

    <div class="btn-container">
        <button class="btn yes-btn" onclick="showYesMessage()">YES</button>
        <button class="btn no-btn" onclick="moveNoButton()" id="no-btn">NO</button>
    </div>

    <div class="yes-message" id="yes-message">
        <p>I KNEW YOU LOVE ME 🫶</p>
        <p>प्रिय तिमी मेरो जीवनको एउटा यस्तो फूल हौ जसलाई म जीवनभरी मेरो मुटुमा सजाएर राख्न चाहन्छु । तिमी मेरो सुख दुःख को साथि हौ । तिमी संग बिताएको समय मेरो लागि महत्वपूर्ण छ । मेरो पूजा गर्ने देवताको अर्को रुप हौ तिमी । हाम्रो दूरी टाढा भए पनि मेरो माया सधैं तिम्रो नजिक छ । म तिम्रो छाया बनी सधैं तिमीसँगै हुनेछु । तिम्रो अंगालोको स्पर्स र तिम्रो काखको न्यानोपन मेरो लागि सबैथोक हो । UMMMMMAAAA BABE. 💋</p>
    </div>

    <script>
        // Function to show YES message and animations after clicking YES
        function showYesMessage() {
            document.querySelector('.yes-message').style.display = 'block';
            document.querySelector('.btn-container').style.display = 'none';
            document.body.style.backgroundColor = '#ffccd5'; // Change background color
            const hearts = document.querySelectorAll('.heart');
            hearts.forEach(heart => {
                heart.style.animation = 'floatHearts 2s infinite ease-in-out';
            });
            const heartEmoji = document.createElement('div');
            heartEmoji.classList.add('heart-floating');
            heartEmoji.innerText = '💖';
            document.body.appendChild(heartEmoji);
            setTimeout(() => {
                heartEmoji.style.animation = 'floatHearts 5s infinite ease-in-out';
            }, 100);
        }

        // Function to move the NO button
        function moveNoButton() {
            const noButton = document.getElementById('no-btn');
            noButton.style.transform = 'translateX(50px)';
            noButton.disabled = true;
        }
    </script>
</body>
</html>
