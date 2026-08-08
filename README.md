<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>My Portfolio</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
        }
        body {
            background-color: #f4f7f6;
            color: #333;
            line-height: 1.6;
        }
        header {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 60px 20px;
            text-align: center;
        }
        header h1 {
            font-size: 2.5rem;
            margin-bottom: 10px;
        }
        header p {
            font-size: 1.2rem;
            opacity: 0.9;
        }
        .container {
            max-width: 800px;
            margin: 30px auto;
            padding: 20px;
        }
        .card {
            background: white;
            padding: 25px;
            margin-bottom: 20px;
            border-radius: 8px;
            box-shadow: 0 4px 6px rgba(0,0,0,0.05);
        }
        .card h2 {
            color: #4a5568;
            margin-bottom: 15px;
            border-bottom: 2px solid #edf2f7;
            padding-bottom: 8px;
        }
        .skills-list {
            display: flex;
            gap: 10px;
            flex-wrap: wrap;
            list-style: none;
            padding: 0;
        }
        .skills-list li {
            background: #ebf4ff;
            color: #3182ce;
            padding: 8px 15px;
            border-radius: 20px;
            font-weight: bold;
            font-size: 0.9rem;
        }
        .btn {
            display: inline-block;
            background: #48bb78;
            color: white;
            padding: 10px 20px;
            border-radius: 5px;
            text-decoration: none;
            font-weight: bold;
            margin-top: 10px;
            transition: background 0.3s;
        }
        .btn:hover {
            background: #38a169;
        }
        footer {
            text-align: center;
            padding: 20px;
            color: #718096;
            font-size: 0.9rem;
        }
    </style>
</head>
<body>

    <header>
        <h1>Hello, I'm [Aapka Naam]</h1>
        <p>Web Developer & Tech Enthusiast</p>
    </header>

    <div class="container">
        <!-- About Section -->
        <div class="card">
            <h2>About Me</h2>
            <p>Main ek passionate learner aur developer hoon. Mujhe nayi technologies sikhna aur clean, user-friendly websites banana pasand hai. Yeh meri pehli website hai!</p>
        </div>

        <!-- Skills Section -->
        <div class="card">
            <h2>My Skills</h2>
            <ul class="skills-list">
                <li>HTML5</li>
                <li>CSS3</li>
                <li>JavaScript</li>
                <li>Responsive Design</li>
            </ul>
        </div>

        <!-- Contact Section -->
        <div class="card">
            <h2>Contact Me</h2>
            <p>Agar aap mujhse baat karna chahte hain ya koi project discuss karna chahte hain, toh aap mujhe email kar sakte hain.</p>
            <a href="mailto:your_email@example.com" class="btn">Send Email</a>
        </div>
    </div>

    <footer>
        <p>&copy; 2026 [Aapka Naam]. All Rights Reserved.</p>
    </footer>

</body>
</html>