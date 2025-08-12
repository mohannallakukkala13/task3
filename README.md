<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Interactive Quiz and API Fetch</title>
    <style>
        /* Reset and Base Styles */
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Arial', sans-serif;
        }

        body {
            background: #f0f4f8;
            color: #333;
            line-height: 1.6;
            min-height: 100vh;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        /* Container Styles */
        .container {
            max-width: 600px;
            margin: 2rem;
            padding: 2rem;
            background: white;
            border-radius: 8px;
            box-shadow: 0 4px 20px rgba(0, 0, 0, 0.1);
        }

        h1, h2 {
            color: #4a4a4a;
            margin-bottom: 1rem;
            text-align: center;
        }

        /* Quiz Styles */
        .quiz {
            margin-bottom: 2rem;
        }

        .question {
            margin-bottom: 1.5rem;
            padding: 1.5rem;
            background: #f9f9f9;
            border-radius: 8px;
            border: 1px solid #e2e8f0;
        }

        .options {
            list-style: none;
            padding: 0;
        }

        .options li {
            margin: 0.8rem 0;
            padding: 0.5rem;
            border-radius: 6px;
            transition: background-color 0.2s ease;
        }
        
        .options li:hover {
            background-color: #e2e8f0;
        }
        
        .options li label {
            display: flex;
            align-items: center;
            gap: 0.8rem;
            cursor: pointer;
        }

        .btn {
            background: #667eea;
            color: white;
            border: none;
            padding: 0.8rem 1.5rem;
            border-radius: 4px;
            cursor: pointer;
            width: 100%;
            font-size: 1rem;
            transition: background-color 0.3s ease;
        }

        .btn:hover {
            background: #5a6abf;
        }

        /* API Fetch Styles */
        .api-data {
            margin-top: 2rem;
            padding: 1.5rem;
            background-color: #f9f9f9;
            border-radius: 8px;
            border: 1px solid #e2e8f0;
        }

        /* Loading Indicator */
        .loading {
            display: none;
            font-size: 1.2rem;
            color: #667eea;
            text-align: center;
            margin: 1.5rem auto;
            padding: 1rem;
            background: #f0f4f8;
            border-radius: 8px;
        }

        /* Responsive Styles */
        @media (max-width: 600px) {
            .container {
                padding: 1rem;
            }

            h1 {
                font-size: 1.5rem;
            }

            h2 {
                font-size: 1.2rem;
            }

            .btn {
                width: 100%;
            }
        }
    </style>
</head>
<body>
    <div class="container">
        <h1>Web Development Quiz</h1>
        <div class="quiz">
            <div id="quizContainer"></div>
            <button id="submitQuiz" class="btn">Submit Answers</button>
            <div id="quizResult"></div>
        </div>

        <h2>Random Programming Joke</h2>
        <button id="fetchData" class="btn">Fetch Random Joke</button>
        <div id="loading" class="loading">Loading...</div>
        <div id="apiData" class="api-data"></div>
    </div>

    <script>
        // Quiz Data
        const quizQuestions = [
            {
                question: "Which programming language is known as the 'language of the web'?",
                options: ["Python", "Java", "JavaScript", "C++"],
                answer: "JavaScript"
            },
            {
                question: "What does HTML stand for?",
                options: ["Hyper Text Markup Language", "High-Tech Modern Language", "Hyperlinks and Text Markup Language", "Home Tool Markup Language"],
                answer: "Hyper Text Markup Language"
            },
            {
                question: "Which CSS property is used to change the text color?",
                options: ["text-color", "font-color", "color", "text-style"],
                answer: "color"
            },
            {
                question: "What does API stand for in web development?",
                options: ["Automated Programming Interface", "Application Programming Interface", "Advanced Programming Instruction", "All-Purpose Integration"],
                answer: "Application Programming Interface"
            }
        ];

        // Render Quiz
        const quizContainer = document.getElementById('quizContainer');
        quizQuestions.forEach((q, index) => {
            const questionDiv = document.createElement('div');
            questionDiv.className = 'question';
            questionDiv.innerHTML = `<h3>${index + 1}. ${q.question}</h3>`;
            const optionsList = document.createElement('ul');
            optionsList.className = 'options';
            q.options.forEach(option => {
                const li = document.createElement('li');
                li.innerHTML = `<label><input type="radio" name="question${index}" value="${option}"> ${option}</label>`;
                optionsList.appendChild(li);
            });
            questionDiv.appendChild(optionsList);
            quizContainer.appendChild(questionDiv);
        });

        // Submit Quiz
        document.getElementById('submitQuiz').addEventListener('click', function() {
            let score = 0;
            quizQuestions.forEach((q, index) => {
                const selectedOption = document.querySelector(`input[name="question${index}"]:checked`);
                if (selectedOption && selectedOption.value === q.answer) {
                    score++;
                }
            });
            const resultElement = document.getElementById('quizResult');
            resultElement.style.padding = '1rem';
            resultElement.style.textAlign = 'center';
            resultElement.style.fontWeight = 'bold';
            resultElement.innerHTML = `
                <p>You scored ${score} out of ${quizQuestions.length}</p>
                <p style="color: ${score === quizQuestions.length ? '#10b981' : '#f59e0b'}">
                    ${score === quizQuestions.length ? 'Perfect! 🎉' : score >= quizQuestions.length/2 ? 'Good job!' : 'Keep practicing!'}
                </p>
            `;
        });

        // Fetch Data from API
        document.getElementById('fetchData').addEventListener('click', function() {
            const loadingIndicator = document.getElementById('loading');
            loadingIndicator.style.display = 'block';
            document.getElementById('apiData').innerText = ''; // Clear previous data

            fetch('https://api.chucknorris.io/jokes/random')
                .then(response => {
                    if (!response.ok) {
                        throw new Error('Network response was not ok');
                    }
                    return response.json();
                })
                .then(data => {
                    document.getElementById('apiData').innerText = data.value;
                })
                .catch(error => {
                    document.getElementById('apiData').innerText = 'Error fetching data';
                })
                .finally(() => {
                    loadingIndicator.style.display = 'none';
                });
        });
    </script>
</body>
</html>
