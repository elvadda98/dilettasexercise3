<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Vocabulary Game: Everyday & Sports Terms</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: linear-gradient(135deg, #6a93cb 0%, #a4bfef 100%);
            min-height: 100vh;
            padding: 20px;
            color: #2c3e50;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .container {
            max-width: 1000px;
            width: 100%;
            background: white;
            border-radius: 20px;
            box-shadow: 0 15px 35px rgba(0,0,0,0.2);
            overflow: hidden;
        }

        .header {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 30px;
            text-align: center;
            position: relative;
        }

        .header h1 {
            font-size: 2.5em;
            margin-bottom: 10px;
            position: relative;
            z-index: 1;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.2);
        }

        .header p {
            font-size: 1.2em;
            opacity: 0.9;
            position: relative;
            z-index: 1;
        }

        .nav-buttons {
            display: flex;
            justify-content: center;
            gap: 10px;
            padding: 20px;
            background: #f8f9fa;
            flex-wrap: wrap;
        }

        .nav-btn {
            padding: 12px 24px;
            border: none;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(0,0,0,0.1);
        }

        .nav-btn.active {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .nav-btn:not(.active) {
            background: white;
            color: #666;
        }

        .nav-btn:hover:not(.active) {
            background: #e9ecef;
            transform: translateY(-1px);
        }

        .game-section {
            display: none;
            padding: 30px;
            min-height: 400px;
        }

        .game-section.active {
            display: block;
            animation: fadeIn 0.5s ease-in;
        }

        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }

        .word-bank {
            background: linear-gradient(135deg, #f5f7fa, #e8f4f2);
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 25px;
            border: 2px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .word-bank h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            text-align: center;
            font-size: 1.4em;
        }

        .word-options {
            display: flex;
            flex-wrap: wrap;
            gap: 12px;
            justify-content: center;
        }

        .word-option {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 16px;
            box-shadow: 0 3px 10px rgba(74, 111, 165, 0.3);
            transition: all 0.3s ease;
            cursor: default;
        }

        .word-option:hover {
            transform: translateY(-2px);
            box-shadow: 0 5px 15px rgba(74, 111, 165, 0.4);
        }

        .question {
            background: #f8f9fa;
            padding: 25px;
            border-radius: 15px;
            margin-bottom: 20px;
            border-left: 5px solid #4a6fa5;
            box-shadow: 0 4px 15px rgba(0,0,0,0.05);
        }

        .question h3 {
            color: #4a6fa5;
            margin-bottom: 15px;
            font-size: 1.3em;
        }

        .fill-blank {
            background: #fff;
            border: 2px solid #ddd;
            border-radius: 8px;
            padding: 8px 12px;
            font-size: 16px;
            margin: 0 5px;
            min-width: 120px;
            transition: border-color 0.3s ease;
        }

        .fill-blank.correct {
            border-color: #4CAF50;
            background: #e8f5e8;
        }

        .fill-blank.incorrect {
            border-color: #f44336;
            background: #ffeaea;
        }

        .options {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 15px;
            margin-top: 15px;
        }

        .option {
            padding: 15px 20px;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .option:hover {
            border-color: #4a6fa5;
            transform: translateY(-2px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .option.selected {
            background: #4a6fa5;
            color: white;
            border-color: #4a6fa5;
        }

        .option.correct {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
        }

        .option.incorrect {
            background: #f44336;
            color: white;
            border-color: #f44336;
        }

        .matching-container {
            display: grid;
            grid-template-columns: 1fr 1fr;
            gap: 30px;
            margin-top: 20px;
        }

        .match-column h4 {
            text-align: center;
            margin-bottom: 15px;
            color: #4a6fa5;
            font-size: 1.2em;
        }

        .match-item {
            padding: 15px;
            margin: 8px 0;
            border: 2px solid #ddd;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s ease;
            background: white;
            text-align: center;
            font-weight: 500;
        }

        .match-item:hover {
            border-color: #4a6fa5;
            transform: translateY(-1px);
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.2);
        }

        .match-item.selected {
            background: #e8f4f2;
            border-color: #4a6fa5;
        }

        .match-item.matched {
            background: #4CAF50;
            color: white;
            border-color: #4CAF50;
            cursor: default;
        }

        .check-btn {
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 20px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
        }

        .check-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(74, 111, 165, 0.4);
        }

        .reset-btn {
            background: linear-gradient(135deg, #f44336, #ff7961);
            color: white;
            border: none;
            padding: 15px 30px;
            border-radius: 25px;
            cursor: pointer;
            font-size: 16px;
            font-weight: bold;
            margin: 10px auto;
            display: block;
            transition: all 0.3s ease;
            box-shadow: 0 4px 15px rgba(244, 67, 54, 0.3);
        }

        .reset-btn:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 20px rgba(244, 67, 54, 0.4);
        }

        .feedback {
            margin-top: 15px;
            padding: 15px;
            border-radius: 10px;
            font-weight: bold;
            text-align: center;
            animation: slideIn 0.3s ease;
        }

        @keyframes slideIn {
            from { transform: translateX(-20px); opacity: 0; }
            to { transform: translateX(0); opacity: 1; }
        }

        .feedback.correct {
            background: #d4edda;
            color: #155724;
            border: 1px solid #c3e6cb;
        }

        .feedback.incorrect {
            background: #f8d7da;
            color: #721c24;
            border: 1px solid #f5c6cb;
        }

        .score {
            position: fixed;
            top: 20px;
            right: 20px;
            background: linear-gradient(135deg, #4a6fa5, #6a93cb);
            color: white;
            padding: 15px 20px;
            border-radius: 25px;
            font-weight: bold;
            box-shadow: 0 4px 15px rgba(74, 111, 165, 0.3);
            z-index: 1000;
        }

        .icon {
            font-size: 24px;
            margin-right: 10px;
            vertical-align: middle;
        }

        /* Vocabulary List Styles */
        .vocabulary-list {
            padding: 20px;
        }

        .vocabulary-item {
            margin-bottom: 25px;
            padding: 20px;
            border-radius: 10px;
            background: #f8f9fa;
            box-shadow: 0 4px 10px rgba(0,0,0,0.05);
        }

        .vocabulary-item h3 {
            color: #4a6fa5;
            margin-bottom: 10px;
            font-size: 1.4em;
            border-bottom: 2px solid #4a6fa5;
            padding-bottom: 8px;
        }

        .vocabulary-item p {
            margin-bottom: 8px;
            line-height: 1.6;
        }

        .example {
            font-style: italic;
            color: #555;
            padding-left: 15px;
            border-left: 3px solid #4a6fa5;
            margin-top: 10px;
        }

        @media (max-width: 768px) {
            .matching-container {
                grid-template-columns: 1fr;
                gap: 20px;
            }
            
            .nav-buttons {
                flex-direction: column;
                align-items: center;
            }
            
            .nav-btn {
                width: 200px;
            }
            
            .score {
                position: static;
                margin: 20px auto;
                display: block;
                width: fit-content;
            }
        }
    </style>
</head>
<body>
    <div class="score">Score: <span id="score">0</span>/12</div>
    
    <div class="container">
        <div class="header">
            <h1><i class="fas fa-book icon"></i> Vocabulary Game: Everyday & Sports Terms</h1>
            <p>Test your knowledge of these English terms and expressions!</p>
        </div>

        <div class="nav-buttons">
            <button class="nav-btn active" onclick="showSection('vocabulary')">Vocabulary List</button>
            <button class="nav-btn" onclick="showSection('fill-gaps')">Fill in the Gaps</button>
            <button class="nav-btn" onclick="showSection('matching')">Match Definitions</button>
            <button class="nav-btn" onclick="showSection('multiple-choice')">Multiple Choice</button>
        </div>

        <!-- Vocabulary List Section -->
        <div id="vocabulary" class="game-section active">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Vocabulary Explanations</h2>
            
            <div class="vocabulary-list">
                <div class="vocabulary-item">
                    <h3>from now on</h3>
                    <p><strong>Definition:</strong> Starting at this moment and continuing into the future.</p>
                    <p><strong>Usage:</strong> Indicates a change that begins immediately and continues.</p>
                    <p class="example"><strong>Example:</strong> "From now on, I will exercise every morning before work."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>once</h3>
                    <p><strong>Definition:</strong> On one occasion only; at some time in the past.</p>
                    <p><strong>Usage:</strong> Can also mean "as soon as" when used as a conjunction.</p>
                    <p class="example"><strong>Example:</strong> "I visited Paris once when I was a teenager."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>striker</h3>
                    <p><strong>Definition:</strong> An attacking player in soccer/football whose main role is to score goals.</p>
                    <p><strong>Usage:</strong> Also called a forward or attacker in football terminology.</p>
                    <p class="example"><strong>Example:</strong> "The team's striker scored three goals in the match."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>won't</h3>
                    <p><strong>Definition:</strong> Contraction of "will not"; used to express future refusal or negative intention.</p>
                    <p><strong>Usage:</strong> Common contraction in spoken and written English.</p>
                    <p class="example"><strong>Example:</strong> "I won't be able to attend the meeting tomorrow."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>missed</h3>
                    <p><strong>Definition:</strong> Failed to hit, reach, or make contact with something aimed at.</p>
                    <p><strong>Usage:</strong> In sports, refers to failing to score when there was an opportunity.</p>
                    <p class="example"><strong>Example:</strong> "The striker missed an easy goal in the final minutes of the game."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>heating</h3>
                    <p><strong>Definition:</strong> The system or process of making a building or room warm.</p>
                    <p><strong>Usage:</strong> Refers to heating systems in homes and buildings.</p>
                    <p class="example"><strong>Example:</strong> "We need to turn on the heating because it's getting cold."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>mold</h3>
                    <p><strong>Definition:</strong> A type of fungus that grows in damp conditions and appears as a fuzzy coating.</p>
                    <p><strong>Usage:</strong> Can also mean a hollow container used to give shape to molten or hot liquid material.</p>
                    <p class="example"><strong>Example:</strong> "There was mold growing on the walls of the damp basement."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>independent house</h3>
                    <p><strong>Definition:</strong> A standalone residential building not attached to other houses.</p>
                    <p><strong>Usage:</strong> Also called a detached house or single-family home.</p>
                    <p class="example"><strong>Example:</strong> "They bought an independent house with a large garden."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>move</h3>
                    <p><strong>Definition:</strong> To transfer one's residence from one place to another.</p>
                    <p><strong>Usage:</strong> The process of changing homes, including packing and transporting belongings.</p>
                    <p class="example"><strong>Example:</strong> "We need to move to a bigger apartment before the baby arrives."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>lay</h3>
                    <p><strong>Definition:</strong> To put something down carefully in a flat position.</p>
                    <p><strong>Usage:</strong> Often used when placing something horizontally or preparing to rest.</p>
                    <p class="example"><strong>Example:</strong> "She decided to lay down for a short nap after lunch."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>retire</h3>
                    <p><strong>Definition:</strong> To leave one's job and cease to work, typically upon reaching a certain age.</p>
                    <p><strong>Usage:</strong> Can also mean to go to bed or withdraw from a situation.</p>
                    <p class="example"><strong>Example:</strong> "My father plans to retire when he turns 65 next year."</p>
                </div>
                
                <div class="vocabulary-item">
                    <h3>fulfilled</h3>
                    <p><strong>Definition:</strong> Satisfied or happy because of fully developing one's abilities or character.</p>
                    <p><strong>Usage:</strong> Describes a sense of satisfaction and completion.</p>
                    <p class="example"><strong>Example:</strong> "She felt fulfilled after completing her lifelong dream of writing a novel."</p>
                </div>
            </div>
        </div>

        <!-- Fill in the Gaps Section -->
        <div id="fill-gaps" class="game-section">
            <div class="word-bank">
                <h3><i class="fas fa-list-ul icon"></i> Word Bank - Choose from these words:</h3>
                <div class="word-options">
                    <span class="word-option">from now on</span>
                    <span class="word-option">once</span>
                    <span class="word-option">striker</span>
                    <span class="word-option">won't</span>
                    <span class="word-option">missed</span>
                    <span class="word-option">heating</span>
                    <span class="word-option">mold</span>
                    <span class="word-option">independent house</span>
                    <span class="word-option">move</span>
                    <span class="word-option">lay</span>
                    <span class="word-option">retire</span>
                    <span class="word-option">fulfilled</span>
                </div>
            </div>

            <div id="fill-gaps-container">
                <!-- Sentences will be dynamically inserted here -->
            </div>

            <button class="check-btn" onclick="checkFillBlanks()">Check Answers</button>
            <button class="reset-btn" onclick="resetFillBlanks()">Reset Answers</button>
        </div>

        <!-- Matching Section -->
        <div id="matching" class="game-section">
            <h2 style="text-align: center; margin-bottom: 20px; color: #4a6fa5;">Match the words with their definitions</h2>
            <div class="matching-container">
                <div class="match-column">
                    <h4>Vocabulary Words</h4>
                    <div class="match-item" data-word="from now on" onclick="selectMatch(this)">from now on</div>
                    <div class="match-item" data-word="once" onclick="selectMatch(this)">once</div>
                    <div class="match-item" data-word="striker" onclick="selectMatch(this)">striker</div>
                    <div class="match-item" data-word="won't" onclick="selectMatch(this)">won't</div>
                    <div class="match-item" data-word="missed" onclick="selectMatch(this)">missed</div>
                    <div class="match-item" data-word="heating" onclick="selectMatch(this)">heating</div>
                    <div class="match-item" data-word="mold" onclick="selectMatch(this)">mold</div>
                    <div class="match-item" data-word="independent house" onclick="selectMatch(this)">independent house</div>
                    <div class="match-item" data-word="move" onclick="selectMatch(this)">move</div>
                    <div class="match-item" data-word="lay" onclick="selectMatch(this)">lay</div>
                    <div class="match-item" data-word="retire" onclick="selectMatch(this)">retire</div>
                    <div class="match-item" data-word="fulfilled" onclick="selectMatch(this)">fulfilled</div>
                </div>
                <div class="match-column">
                    <h4>Definitions</h4>
                    <div id="meanings-container">
                        <!-- Meanings will be dynamically inserted here -->
                    </div>
                </div>
            </div>
            <div class="feedback" id="matching-feedback" style="display: none;"></div>
            <button class="check-btn" onclick="checkMatching()">Check Matching</button>
            <button class="reset-btn" onclick="resetMatching()">Reset Matching</button>
        </div>

        <!-- Multiple Choice Section -->
        <div id="multiple-choice" class="game-section">
            <div class="question">
                <h3>Question 1: What does "from now on" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">In the distant past</div>
                    <div class="option" onclick="selectOption(this, true)">Starting at this moment and continuing into the future</div>
                    <div class="option" onclick="selectOption(this, false)">Only for a short time</div>
                    <div class="option" onclick="selectOption(this, false)">Occasionally</div>
                </div>
                <div class="feedback" id="mc-feedback-1" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 2: What does "once" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Many times</div>
                    <div class="option" onclick="selectOption(this, true)">On one occasion only; at some time in the past</div>
                    <div class="option" onclick="selectOption(this, false)">Never</div>
                    <div class="option" onclick="selectOption(this, false)">Always</div>
                </div>
                <div class="feedback" id="mc-feedback-2" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 3: What is a "striker" in football?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A defensive player</div>
                    <div class="option" onclick="selectOption(this, true)">An attacking player whose main role is to score goals</div>
                    <div class="option" onclick="selectOption(this, false)">The team captain</div>
                    <div class="option" onclick="selectOption(this, false)">The goalkeeper</div>
                </div>
                <div class="feedback" id="mc-feedback-3" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 4: What does "won't" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Will definitely</div>
                    <div class="option" onclick="selectOption(this, true)">Will not; contraction expressing future refusal</div>
                    <div class="option" onclick="selectOption(this, false)">Might possibly</div>
                    <div class="option" onclick="selectOption(this, false)">Has already</div>
                </div>
                <div class="feedback" id="mc-feedback-4" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 5: What does "missed" mean in sports context?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Scored successfully</div>
                    <div class="option" onclick="selectOption(this, true)">Failed to hit, reach, or make contact with something aimed at</div>
                    <div class="option" onclick="selectOption(this, false)">Won the game</div>
                    <div class="option" onclick="selectOption(this, false)">Played exceptionally well</div>
                </div>
                <div class="feedback" id="mc-feedback-5" style="display: none;"></div>
            </div>

            <div class="question">
                <h3>Question 6: What is "heating"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A cooling system</div>
                    <div class="option" onclick="selectOption(this, true)">The system or process of making a building warm</div>
                    <div class="option" onclick="selectOption(this, false)">A type of food</div>
                    <div class="option" onclick="selectOption(this, false)">A sports activity</div>
                </div>
                <div class="feedback" id="mc-feedback-6" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 7: What is "mold"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">A type of metal</div>
                    <div class="option" onclick="selectOption(this, true)">A type of fungus that grows in damp conditions</div>
                    <div class="option" onclick="selectOption(this, false)">A heating system</div>
                    <div class="option" onclick="selectOption(this, false)">A type of house</div>
                </div>
                <div class="feedback" id="mc-feedback-7" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 8: What is an "independent house"?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">An apartment in a building</div>
                    <div class="option" onclick="selectOption(this, true)">A standalone residential building not attached to other houses</div>
                    <div class="option" onclick="selectOption(this, false)">A temporary shelter</div>
                    <div class="option" onclick="selectOption(this, false)">A government housing</div>
                </div>
                <div class="feedback" id="mc-feedback-8" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 9: What does "move" mean in residential context?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To clean a house</div>
                    <div class="option" onclick="selectOption(this, true)">To transfer one's residence from one place to another</div>
                    <div class="option" onclick="selectOption(this, false)">To repair a building</div>
                    <div class="option" onclick="selectOption(this, false)">To decorate a room</div>
                </div>
                <div class="feedback" id="mc-feedback-9" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 10: What does "lay" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To stand up quickly</div>
                    <div class="option" onclick="selectOption(this, true)">To put something down carefully in a flat position</div>
                    <div class="option" onclick="selectOption(this, false)">To run fast</div>
                    <div class="option" onclick="selectOption(this, false)">To throw something</div>
                </div>
                <div class="feedback" id="mc-feedback-10" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 11: What does "retire" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">To start a new job</div>
                    <div class="option" onclick="selectOption(this, true)">To leave one's job and cease to work</div>
                    <div class="option" onclick="selectOption(this, false)">To get promoted</div>
                    <div class="option" onclick="selectOption(this, false)">To change careers</div>
                </div>
                <div class="feedback" id="mc-feedback-11" style="display: none;"></div>
            </div>
            
            <div class="question">
                <h3>Question 12: What does "fulfilled" mean?</h3>
                <div class="options">
                    <div class="option" onclick="selectOption(this, false)">Disappointed and unsatisfied</div>
                    <div class="option" onclick="selectOption(this, true)">Satisfied or happy because of developing one's abilities</div>
                    <div class="option" onclick="selectOption(this, false)">Tired and exhausted</div>
                    <div class="option" onclick="selectOption(this, false)">Angry and frustrated</div>
                </div>
                <div class="feedback" id="mc-feedback-12" style="display: none;"></div>
            </div>
            
            <button class="reset-btn" onclick="resetMultipleChoice()">Reset Answers</button>
        </div>
    </div>

    <script>
        let score = 0;
        let selectedWord = null;
        let selectedMeaning = null;
        let matchedPairs = [];
        
        // Track correct answers for each section
        let fillBlanksCorrect = 0;
        let matchingCorrect = 0;
        let multipleChoiceCorrect = 0;
        
        // Definitions for the matching game
        const definitions = [
            { meaning: "from now on", text: "Starting at this moment and continuing into the future" },
            { meaning: "once", text: "On one occasion only; at some time in the past" },
            { meaning: "striker", text: "An attacking player in football whose main role is to score goals" },
            { meaning: "won't", text: "Will not; contraction expressing future refusal" },
            { meaning: "missed", text: "Failed to hit, reach, or make contact with something aimed at" },
            { meaning: "heating", text: "The system or process of making a building warm" },
            { meaning: "mold", text: "A type of fungus that grows in damp conditions" },
            { meaning: "independent house", text: "A standalone residential building not attached to other houses" },
            { meaning: "move", text: "To transfer one's residence from one place to another" },
            { meaning: "lay", text: "To put something down carefully in a flat position" },
            { meaning: "retire", text: "To leave one's job and cease to work" },
            { meaning: "fulfilled", text: "Satisfied or happy because of developing one's abilities" }
        ];

        // Sentences for the fill-in-the-blanks game
        const sentences = [
            { text: "<input type='text' class='fill-blank' data-answer='from now on' placeholder='answer'>, I will exercise every morning before work.", answer: "from now on" },
            { text: "I visited Paris <input type='text' class='fill-blank' data-answer='once' placeholder='answer'> when I was a teenager.", answer: "once" },
            { text: "The team's <input type='text' class='fill-blank' data-answer='striker' placeholder='answer'> scored three goals in the match.", answer: "striker" },
            { text: "I <input type='text' class='fill-blank' data-answer='won&apos;t' placeholder='answer'> be able to attend the meeting tomorrow.", answer: "won't" },
            { text: "The striker <input type='text' class='fill-blank' data-answer='missed' placeholder='answer'> an easy goal in the final minutes of the game.", answer: "missed" },
            { text: "We need to turn on the <input type='text' class='fill-blank' data-answer='heating' placeholder='answer'> because it's getting cold.", answer: "heating" },
            { text: "There was <input type='text' class='fill-blank' data-answer='mold' placeholder='answer'> growing on the walls of the damp basement.", answer: "mold" },
            { text: "They bought an <input type='text' class='fill-blank' data-answer='independent house' placeholder='answer'> with a large garden.", answer: "independent house" },
            { text: "We need to <input type='text' class='fill-blank' data-answer='move' placeholder='answer'> to a bigger apartment before the baby arrives.", answer: "move" },
            { text: "She decided to <input type='text' class='fill-blank' data-answer='lay' placeholder='answer'> down for a short nap after lunch.", answer: "lay" },
            { text: "My father plans to <input type='text' class='fill-blank' data-answer='retire' placeholder='answer'> when he turns 65 next year.", answer: "retire" },
            { text: "She felt <input type='text' class='fill-blank' data-answer='fulfilled' placeholder='answer'> after completing her lifelong dream of writing a novel.", answer: "fulfilled" },
            { text: "<input type='text' class='fill-blank' data-answer='from now on' placeholder='answer'>, all employees must wear identification badges.", answer: "from now on" },
            { text: "I've only been to London <input type='text' class='fill-blank' data-answer='once' placeholder='answer'>, but I'd love to visit again.", answer: "once" }
        ];

        // Function to shuffle array (Fisher-Yates algorithm)
        function shuffleArray(array) {
            for (let i = array.length - 1; i > 0; i--) {
                const j = Math.floor(Math.random() * (i + 1));
                [array[i], array[j]] = [array[j], array[i]];
            }
            return array;
        }

        // Initialize the fill-in-the-blanks game with shuffled sentences
        function initFillBlanks() {
            const container = document.getElementById('fill-gaps-container');
            container.innerHTML = '';
            
            // Shuffle the sentences
            const shuffledSentences = shuffleArray([...sentences]);
            
            // Create and append the sentence elements
            shuffledSentences.forEach((sentence, index) => {
                const div = document.createElement('div');
                div.className = 'question';
                div.innerHTML = `
                    <h3>Question ${index + 1}:</h3>
                    <p>${sentence.text}</p>
                    <div class="feedback" id="feedback-${index + 1}" style="display: none;"></div>
                `;
                container.appendChild(div);
            });
        }

        // Initialize the matching game with shuffled definitions
        function initMatchingGame() {
            const meaningsContainer = document.getElementById('meanings-container');
            meaningsContainer.innerHTML = '';
            
            // Shuffle the definitions
            const shuffledDefinitions = shuffleArray([...definitions]);
            
            // Create and append the definition elements
            shuffledDefinitions.forEach(def => {
                const div = document.createElement('div');
                div.className = 'match-item';
                div.setAttribute('data-meaning', def.meaning);
                div.onclick = function() { selectMatch(this); };
                div.textContent = def.text;
                meaningsContainer.appendChild(div);
            });
        }

        function showSection(sectionId) {
            // Hide all sections
            document.querySelectorAll('.game-section').forEach(section => {
                section.classList.remove('active');
            });
            
            // Remove active class from all buttons
            document.querySelectorAll('.nav-btn').forEach(btn => {
                btn.classList.remove('active');
            });
            
            // Show selected section
            document.getElementById(sectionId).classList.add('active');
            
            // Add active class to clicked button
            event.target.classList.add('active');
            
            // If showing fill-in-the-blanks section, reinitialize with shuffled sentences
            if (sectionId === 'fill-gaps') {
                initFillBlanks();
            }
            
            // If showing matching section, reinitialize with shuffled definitions
            if (sectionId === 'matching') {
                initMatchingGame();
                // Reset matching game state
                document.querySelectorAll('.match-item').forEach(item => {
                    item.classList.remove('selected', 'matched');
                });
                selectedWord = null;
                selectedMeaning = null;
                matchedPairs = [];
                document.getElementById('matching-feedback').style.display = 'none';
            }
            
            // Update score display
            updateScore();
        }

        function checkFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            let correctCount = 0;
            
            blanks.forEach((blank, index) => {
                const userAnswer = blank.value.toLowerCase().trim();
                const correctAnswer = blank.dataset.answer.toLowerCase();
                
                if (userAnswer === correctAnswer) {
                    blank.classList.remove('incorrect');
                    blank.classList.add('correct');
                    correctCount++;
                } else {
                    blank.classList.remove('correct');
                    blank.classList.add('incorrect');
                }
                
                // Show feedback for each question
                const feedback = document.getElementById(`feedback-${index+1}`);
                if (userAnswer === correctAnswer) {
                    feedback.textContent = '✅ Correct!';
                    feedback.className = 'feedback correct';
                } else {
                    feedback.textContent = `❌ Incorrect. The correct answer is: "${blank.dataset.answer}"`;
                    feedback.className = 'feedback incorrect';
                }
                feedback.style.display = 'block';
            });
            
            fillBlanksCorrect = correctCount;
            updateScore();
        }

        function resetFillBlanks() {
            const blanks = document.querySelectorAll('.fill-blank');
            blanks.forEach(blank => {
                blank.value = '';
                blank.classList.remove('correct', 'incorrect');
            });
            
            const feedbacks = document.querySelectorAll('#fill-gaps .feedback');
            feedbacks.forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            fillBlanksCorrect = 0;
            updateScore();
        }

        function selectMatch(element) {
            if (element.classList.contains('matched')) return;
            
            if (element.dataset.word) {
                // Word selected
                if (selectedWord) selectedWord.classList.remove('selected');
                selectedWord = element;
                element.classList.add('selected');
            } else {
                // Meaning selected
                if (selectedMeaning) selectedMeaning.classList.remove('selected');
                selectedMeaning = element;
                element.classList.add('selected');
            }
            
            // Check if we have both word and meaning selected
            if (selectedWord && selectedMeaning) {
                checkMatch();
            }
        }

        function checkMatch() {
            const feedback = document.getElementById('matching-feedback');
            
            if (selectedWord.dataset.word === selectedMeaning.dataset.meaning) {
                // Correct match
                selectedWord.classList.remove('selected');
                selectedWord.classList.add('matched');
                selectedMeaning.classList.remove('selected');
                selectedMeaning.classList.add('matched');
                
                matchedPairs.push(selectedWord.dataset.word);
                
                feedback.textContent = '✅ Correct match!';
                feedback.className = 'feedback correct';
                
                // Check if all matches are complete
                if (matchedPairs.length === definitions.length) {
                    feedback.textContent = '🎉 Congratulations! You matched all terms correctly!';
                }
            } else {
                // Incorrect match
                feedback.textContent = '❌ Incorrect match. Try again.';
                feedback.className = 'feedback incorrect';
            }
            
            feedback.style.display = 'block';
            selectedWord = null;
            selectedMeaning = null;
            
            matchingCorrect = matchedPairs.length;
            updateScore();
        }

        function checkMatching() {
            const allMatches = document.querySelectorAll('.match-item[data-word]');
            let allCorrect = true;
            
            allMatches.forEach(item => {
                if (!item.classList.contains('matched')) {
                    allCorrect = false;
                }
            });
            
            const feedback = document.getElementById('matching-feedback');
            if (allCorrect) {
                feedback.textContent = '🎉 Excellent! All matches are correct!';
                feedback.className = 'feedback correct';
            } else {
                const unmatchedCount = definitions.length - matchedPairs.length;
                feedback.textContent = `You have ${unmatchedCount} unmatched pair${unmatchedCount !== 1 ? 's' : ''}. Keep trying!`;
                feedback.className = 'feedback incorrect';
            }
            feedback.style.display = 'block';
        }

        function resetMatching() {
            document.querySelectorAll('.match-item').forEach(item => {
                item.classList.remove('selected', 'matched');
            });
            
            initMatchingGame();
            
            selectedWord = null;
            selectedMeaning = null;
            matchedPairs = [];
            
            document.getElementById('matching-feedback').style.display = 'none';
            
            matchingCorrect = 0;
            updateScore();
        }

        function selectOption(element, isCorrect) {
            // Remove selection from all options in this question
            const options = element.parentElement.querySelectorAll('.option');
            options.forEach(opt => {
                opt.classList.remove('selected');
                opt.classList.remove('correct');
                opt.classList.remove('incorrect');
            });
            
            // Mark the selected option
            element.classList.add('selected');
            
            const questionNumber = element.closest('.question').querySelector('h3').textContent.match(/\d+/)[0];
            const feedback = document.getElementById(`mc-feedback-${questionNumber}`);
            
            if (isCorrect) {
                element.classList.add('correct');
                feedback.textContent = '✅ Correct!';
                feedback.className = 'feedback correct';
            } else {
                element.classList.add('incorrect');
                feedback.textContent = '❌ Incorrect. Try again.';
                feedback.className = 'feedback incorrect';
                
                // Show the correct answer
                options.forEach(opt => {
                    if (opt.onclick.toString().includes('true')) {
                        opt.classList.add('correct');
                    }
                });
            }
            
            feedback.style.display = 'block';
            
            // Count correct answers in multiple choice
            multipleChoiceCorrect = document.querySelectorAll('#multiple-choice .option.correct.selected').length;
            updateScore();
        }

        function resetMultipleChoice() {
            document.querySelectorAll('#multiple-choice .option').forEach(option => {
                option.classList.remove('selected', 'correct', 'incorrect');
            });
            
            document.querySelectorAll('#multiple-choice .feedback').forEach(feedback => {
                feedback.style.display = 'none';
            });
            
            multipleChoiceCorrect = 0;
            updateScore();
        }

        function updateScore() {
            // Total score
            score = fillBlanksCorrect + matchingCorrect + multipleChoiceCorrect;
            document.getElementById('score').textContent = score;
        }
        
        // Initialize the page
        window.onload = function() {
            initFillBlanks();
            initMatchingGame();
        }
    </script>
</body>
</html>
