Welcome to the test wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Fancy Athletics Meet Quiz</title>
    <style>
        /* General Styling */
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            color: #333;
            margin: 0;
            padding: 0;
            background: url('https://your-image-url.com/track-field.jpg') no-repeat center center fixed;
            background-size: cover;
            position: relative;
        }

        /* Overlay to darken the background slightly */
        body::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            right: 0;
            bottom: 0;
            background: rgba(0, 0, 0, 0.5); /* Semi-transparent overlay */
            z-index: -1;
        }

        h1 {
            text-align: center;
            margin-top: 40px;
            color: #fff;
            font-size: 36px;
            text-shadow: 2px 2px 5px rgba(0, 0, 0, 0.5);
        }

        .quiz-container {
            max-width: 700px;
            margin: 40px auto;
            background-color: rgba(255, 255, 255, 0.9); /* Slight transparency */
            padding: 20px;
            border-radius: 12px;
            box-shadow: 0 10px 25px rgba(0, 0, 0, 0.2);
            position: relative;
            z-index: 1;
        }

        .question {
            margin-bottom: 30px;
        }

        .question h3 {
            margin-bottom: 10px;
            color: #333;
            font-size: 20px;
            font-weight: bold;
        }

        label {
            display: block;
            font-size: 16px;
            margin-bottom: 12px;
            padding: 12px;
            background-color: #f5f5f5;
            border-radius: 6px;
            cursor: pointer;
            transition: background-color 0.3s ease, transform 0.3s ease;
            box-shadow: 0 4px 6px rgba(0, 0, 0, 0.1);
        }

        label:hover {
            background-color: #e0e0e0;
            transform: translateY(-2px);
        }

        input[type="radio"] {
            margin-right: 10px;
        }

        button {
            display: inline-block;
            padding: 12px 20px;
            font-size: 16px;
            background-color: #007bff;
            color: white;
            border: none;
            border-radius: 6px;
            cursor: pointer;
            transition: background-color 0.3s ease, transform 0.3s ease;
            box-shadow: 0 4px 10px rgba(0, 0, 0, 0.2);
            margin-top: 20px;
        }

        button:hover {
            background-color: #0056b3;
            transform: translateY(-2px);
        }

        /* Progress Bar */
        .progress-bar {
            margin-top: 20px;
            background-color: #e9ecef;
            border-radius: 10px;
            overflow: hidden;
            height: 20px;
            width: 100%;
        }

        .progress-bar-fill {
            display: block;
            height: 100%;
            width: 0;
            background-color: #28a745;
            transition: width 0.5s ease;
        }

        /* Result */
        .result {
            margin-top: 20px;
            padding: 20px;
            border-radius: 10px;
            text-align: center;
            font-size: 18px;
            display: none;
        }

        .result.correct {
            background-color: #d4edda;
            color: #155724;
        }

        .result.incorrect {
            background-color: #f8d7da;
            color: #721c24;
        }

        /* Footer */
        footer {
            text-align: center;
            margin-top: 40px;
            color: #fff;
            font-size: 14px;
        }

        /* Mobile Responsiveness */
        @media (max-width: 768px) {
            .quiz-container {
                margin: 20px;
                padding: 15px;
            }

            label {
                font-size: 14px;
                padding: 8px;
            }

            button {
                width: 100%;
                font-size: 14px;
                padding: 10px;
            }
        }

    </style>
</head>
<body>

    <h1>Athletics Meet Quiz</h1>

    <div class="quiz-container" id="quizContainer">
        <button onclick="startQuiz()">Generate New Quiz</button>
        <div id="questionContainer"></div>
        <div class="progress-bar" id="progressBar">
            <span class="progress-bar-fill" id="progressBarFill"></span>
        </div>
        <button id="submitBtn" onclick="submitQuiz()" style="display:none;">Submit Quiz</button>
        <div id="resultContainer" class="result"></div>
    </div>

    <script>
        // Full pool of questions
        const questionPool = [
            {
                question: "What must a teacher in charge of an athletics meet possess?",
                options: ["A valid first aid certificate", "Relevant training and experience", "A degree in physical education", "Approval from the principal"],
                correctAnswer: "Relevant training and experience"
            },
            {
                question: "How many individual events can a student participate in on any one day?",
                options: ["2", "3", "4", "5"],
                correctAnswer: "3"
            },
            {
                question: "What should be done if it rains during a High Jump event?",
                options: ["Continue the event", "Postpone or cancel the event", "Move the event indoors", "Use umbrellas for competitors"],
                correctAnswer: "Postpone or cancel the event"
            },
            {
                question: "Who should provide first aid services during the meet?",
                options: ["The school nurse", "Qualified first aid teams", "Parents", "Teachers"],
                correctAnswer: "Qualified first aid teams"
            },
            {
                question: "What must competitors do before entering the throwing circle?",
                options: ["Make sure that the area is clear", "Throw the implement", "Run after the implement", "Enter the sector"],
                correctAnswer: "Make sure that the area is clear"
            },
            {
                question: "When must the Athletics Meet be cancelled or postponed?",
                options: ["When it is windy", "When the AQHI reaches 10+", "When the sky is cloudy", "When it's too hot"],
                correctAnswer: "When the AQHI reaches 10+"
            },
            {
                question: "What should be done before each hurdle race?",
                options: ["Check the counterweight of hurdles", "Ensure the track is clear", "Measure the track", "Warm up"],
                correctAnswer: "Check the counterweight of hurdles"
            }
        ];

        const selectedQuestions = [];
        const totalQuestions = 3;

        function startQuiz() {
            // Clear previous quiz
            document.getElementById('questionContainer').innerHTML = '';
            document.getElementById('resultContainer').style.display = 'none';
            document.getElementById('submitBtn').style.display = 'block';
            document.getElementById('progressBarFill').style.width = '0%';

            selectedQuestions.length = 0; // Clear the selected questions array
            const usedIndexes = new Set();  // To track already selected questions

            // Randomly select questions
            while (selectedQuestions.length < totalQuestions) {
                const randomIndex = Math.floor(Math.random() * questionPool.length);
                if (!usedIndexes.has(randomIndex)) {
                    usedIndexes.add(randomIndex);
                    selectedQuestions.push(questionPool[randomIndex]);
                }
            }

            // Display the selected questions
            selectedQuestions.forEach((questionObj, index) => {
                const questionDiv = document.createElement('div');
                questionDiv.classList.add('question');

                const questionTitle = document.createElement('h3');
                questionTitle.innerText = `Q${index + 1}: ${questionObj.question}`;
                questionDiv.appendChild(questionTitle);

                questionObj.options.forEach(option => {
                    const label = document.createElement('label');
                    const input = document.createElement('input');
                    input.type = 'radio';
                    input.name = `question${index}`;
                    input.value = option;

                    label.appendChild(input);
                    label.appendChild(document.createTextNode(option));
                    questionDiv.appendChild(label);
                });

                document.getElementById('questionContainer').appendChild(questionDiv);
            });
        }

        function submitQuiz() {
            let score = 0;

            selectedQuestions.forEach((questionObj, index) => {
                const selectedOption = document.querySelector(`input[name="question${index}"]:checked`);
                if (selectedOption && selectedOption.value === questionObj.correctAnswer) {
                    score++;
                }
            });

            const resultContainer = document.getElementById('resultContainer');
            resultContainer.style.display = 'block';
            resultContainer.innerHTML = `You got ${score} out of ${totalQuestions} correct!`;

            if (score === totalQuestions) {
                resultContainer.classList.remove('incorrect');
                resultContainer.classList.add('correct');
            } else {
                resultContainer.classList.remove('correct');
                resultContainer.classList.add('incorrect');
            }

            // Update the progress bar
            const progressBarFill = document.getElementById('progressBarFill');
            const progressPercentage = (score / totalQuestions) * 100;
            progressBarFill.style.width = `${progressPercentage}%`;
        }
    </script>

    <footer>
        <p>© 2024 Athletics Meet Quiz. All Rights Reserved.</p>
    </footer>

</body>
</html>