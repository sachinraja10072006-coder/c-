<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">

    <title>Explore With Inside Experiment</title>

    <meta name="description"
          content="Explore With Inside Experiment - Learn C, C++, Java, Python, HTML and Electrical Science with notes, video lectures, experiments and doubt solving.">

    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
            scroll-behavior: smooth;
        }

        body {
            font-family: Arial, Helvetica, sans-serif;
            background: #f5f7fb;
            color: #222;
            line-height: 1.6;
        }

        /* NAVBAR */
        nav {
            position: sticky;
            top: 0;
            z-index: 1000;
            background: #101828;
            color: white;
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding: 15px 6%;
            box-shadow: 0 3px 15px rgba(0,0,0,0.2);
        }

        .logo {
            font-size: 22px;
            font-weight: bold;
            color: #38bdf8;
        }

        .logo span {
            color: white;
        }

        .nav-links {
            display: flex;
            gap: 20px;
            list-style: none;
        }

        .nav-links a {
            text-decoration: none;
            color: white;
            font-weight: 500;
        }

        .nav-links a:hover {
            color: #38bdf8;
        }

        .menu-btn {
            display: none;
            font-size: 25px;
            cursor: pointer;
        }

        /* HERO */
        .hero {
            min-height: 90vh;
            display: flex;
            align-items: center;
            justify-content: center;
            text-align: center;
            padding: 50px 20px;
            background:
                linear-gradient(135deg, #0f172a, #1d4ed8, #0891b2);
            color: white;
        }

        .hero-content {
            max-width: 900px;
        }

        .hero h1 {
            font-size: 52px;
            margin-bottom: 15px;
        }

        .hero h1 span {
            color: #67e8f9;
        }

        .hero p {
            font-size: 20px;
            margin-bottom: 25px;
        }

        .btn {
            display: inline-block;
            padding: 12px 22px;
            margin: 7px;
            border-radius: 8px;
            text-decoration: none;
            font-weight: bold;
            border: none;
            cursor: pointer;
        }

        .primary {
            background: #ef4444;
            color: white;
        }

        .secondary {
            background: white;
            color: #1d4ed8;
        }

        .btn:hover {
            transform: translateY(-2px);
        }

        /* SECTIONS */
        section {
            padding: 70px 7%;
        }

        .section-title {
            text-align: center;
            margin-bottom: 40px;
        }

        .section-title h2 {
            font-size: 35px;
            color: #1e3a8a;
        }

        .section-title p {
            color: #666;
        }

        /* CARDS */
        .cards {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(230px, 1fr));
            gap: 25px;
        }

        .card {
            background: white;
            border-radius: 15px;
            padding: 28px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
            transition: 0.3s;
        }

        .card:hover {
            transform: translateY(-8px);
            box-shadow: 0 10px 30px rgba(0,0,0,0.15);
        }

        .card-icon {
            font-size: 45px;
            margin-bottom: 15px;
        }

        .card h3 {
            color: #1e40af;
            margin-bottom: 10px;
        }

        .card p {
            color: #666;
            margin-bottom: 15px;
        }

        /* SEARCH */
        .search-box {
            max-width: 650px;
            margin: 0 auto 35px;
        }

        .search-box input {
            width: 100%;
            padding: 15px;
            border: 2px solid #ddd;
            border-radius: 10px;
            font-size: 16px;
            outline: none;
        }

        .search-box input:focus {
            border-color: #2563eb;
        }

        /* NOTES */
        .note-card {
            display: flex;
            flex-direction: column;
        }

        .download {
            background: #2563eb;
            color: white;
            padding: 10px 15px;
            text-decoration: none;
            border-radius: 7px;
            text-align: center;
            margin-top: auto;
        }

        /* VIDEOS */
        .video-card iframe {
            width: 100%;
            height: 210px;
            border: none;
            border-radius: 10px;
        }

        /* EXPERIMENT */
        .experiment {
            background: linear-gradient(135deg, #ecfeff, #dbeafe);
            border-radius: 15px;
        }

        /* ABOUT */
        .about-box {
            max-width: 900px;
            margin: auto;
            background: white;
            padding: 40px;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
            text-align: center;
        }

        .people {
            display: flex;
            justify-content: center;
            gap: 30px;
            margin-top: 30px;
            flex-wrap: wrap;
        }

        .person {
            padding: 25px;
            background: #eff6ff;
            border-radius: 12px;
            min-width: 250px;
        }

        .person h3 {
            color: #1d4ed8;
        }

        /* FORM */
        .form-container {
            max-width: 700px;
            margin: auto;
            background: white;
            padding: 35px;
            border-radius: 15px;
            box-shadow: 0 5px 20px rgba(0,0,0,0.08);
        }

        .form-group {
            margin-bottom: 18px;
        }

        .form-group label {
            display: block;
            font-weight: bold;
            margin-bottom: 7px;
        }

        .form-group input,
        .form-group select,
        .form-group textarea {
            width: 100%;
            padding: 13px;
            border: 1px solid #ccc;
            border-radius: 8px;
            font-size: 15px;
        }

        textarea {
            min-height: 140px;
            resize: vertical;
        }

        .submit-btn {
            width: 100%;
            background: #2563eb;
            color: white;
            padding: 14px;
            border: none;
            border-radius: 8px;
            font-size: 16px;
            cursor: pointer;
        }

        .submit-btn:hover {
            background: #1d4ed8;
        }

        /* FOOTER */
        footer {
            background: #0f172a;
            color: white;
            text-align: center;
            padding: 40px 20px;
        }

        footer h2 {
            color: #38bdf8;
            margin-bottom: 10px;
        }

        .social {
            margin: 20px 0;
        }

        .social a {
            color: white;
            text-decoration: none;
            margin: 8px;
        }

        .social a:hover {
            color: #38bdf8;
        }

        /* DARK MODE */
        body.dark {
            background: #0f172a;
            color: #e5e7eb;
        }

        body.dark .card,
        body.dark .about-box,
        body.dark .form-container {
            background: #1e293b;
            color: #e5e7eb;
        }

        body.dark .card p,
        body.dark .section-title p {
            color: #cbd5e1;
        }

        body.dark .section-title h2 {
            color: #67e8f9;
        }

        body.dark .person {
            background: #334155;
        }

        .dark-btn {
            background: #334155;
            color: white;
            border: none;
            padding: 8px 12px;
            border-radius: 7px;
            cursor: pointer;
        }

        /* MOBILE */
        @media (max-width: 768px) {

            .nav-links {
                display: none;
                position: absolute;
                top: 65px;
                left: 0;
                width: 100%;
                background: #101828;
                flex-direction: column;
                padding: 20px;
            }

            .nav-links.active {
                display: flex;
            }

            .menu-btn {
                display: block;
            }

            .hero h1 {
                font-size: 36px;
            }

            .hero p {
                font-size: 17px;
            }

            section {
                padding: 50px 5%;
            }
        }
    </style>
</head>

<body>

<!-- NAVIGATION -->
<nav>

    <div class="logo">
        Explore<span>WithInsideExperiment</span>
    </div>

    <ul class="nav-links" id="navLinks">
        <li><a href="#home">Home</a></li>
        <li><a href="#courses">Courses</a></li>
        <li><a href="#notes">Notes</a></li>
        <li><a href="#lectures">Lectures</a></li>
        <li><a href="#experiments">Experiments</a></li>
        <li><a href="#doubts">Doubt Solving</a></li>
        <li><a href="#about">About</a></li>
    </ul>

    <button class="dark-btn" onclick="toggleDarkMode()">🌙</button>

    <div class="menu-btn" onclick="toggleMenu()">☰</div>

</nav>


<!-- HOME -->
<section class="hero" id="home">

    <div class="hero-content">

        <h1>
            Explore With <span>Inside Experiment</span>
        </h1>

        <p>
            Learn • Practice • Experiment • Ask • Grow
        </p>

        <p>
            Complete learning resources for C, C++, Java, Python,
            HTML and Electrical Science.
        </p>

        <a class="btn primary"
           href="https://www.youtube.com/"
           target="_blank">
            ▶ Visit YouTube Channel
        </a>

        <a class="btn secondary" href="#courses">
            Explore Courses
        </a>

    </div>

</section>


<!-- COURSES -->
<section id="courses">

    <div class="section-title">
        <h2>📚 Our Courses</h2>
        <p>Learn programming and electrical science from basics.</p>
    </div>

    <div class="cards">

        <div class="card">
            <div class="card-icon">💻</div>
            <h3>C Programming</h3>
            <p>Learn C programming from basic syntax to advanced concepts.</p>
            <a href="#notes" class="btn primary">Learn C</a>
        </div>

        <div class="card">
            <div class="card-icon">⚙️</div>
            <h3>C++</h3>
            <p>Learn object-oriented programming using C++.</p>
            <a href="#notes" class="btn primary">Learn C++</a>
        </div>

        <div class="card">
            <div class="card-icon">☕</div>
            <h3>Java</h3>
            <p>Learn Java programming and object-oriented concepts.</p>
            <a href="#notes" class="btn primary">Learn Java</a>
        </div>

        <div class="card">
            <div class="card-icon">🐍</div>
            <h3>Python</h3>
            <p>Learn Python programming from beginner to advanced.</p>
            <a href="#notes" class="btn primary">Learn Python</a>
        </div>

        <div class="card">
            <div class="card-icon">🌐</div>
            <h3>HTML</h3>
            <p>Build websites using HTML and learn web development basics.</p>
            <a href="#notes" class="btn primary">Learn HTML</a>
        </div>

        <div class="card">
            <div class="card-icon">⚡</div>
            <h3>Electrical Science</h3>
            <p>Study electrical fundamentals and practical experiments.</p>
            <a href="#notes" class="btn primary">Learn Electrical</a>
        </div>

    </div>

</section>


<!-- NOTES -->
<section id="notes">

    <div class="section-title">
        <h2>📖 Study Notes</h2>
        <p>Subject-wise notes and learning material.</p>
    </div>

    <div class="search-box">
        <input
            type="text"
            id="noteSearch"
            placeholder="🔎 Search notes..."
            onkeyup="searchNotes()">
    </div>

    <div class="cards" id="notesContainer">

        <div class="card note-card">
            <div class="card-icon">💻</div>
            <h3>C Programming Notes</h3>
            <p>Variables, operators, loops, arrays, functions, pointers and more.</p>
            <a class="download" href="#" onclick="showMessage()">📥 Download Notes</a>
        </div>

        <div class="card note-card">
            <div class="card-icon">⚙️</div>
            <h3>C++ Notes</h3>
            <p>Classes, objects, inheritance, polymorphism and OOP concepts.</p>
            <a class="download" href="#" onclick="showMessage()">📥 Download Notes</a>
        </div>

        <div class="card note-card">
            <div class="card-icon">☕</div>
            <h3>Java Notes</h3>
            <p>Core Java, OOP, classes, objects, exceptions and collections.</p>
            <a class="download" href="#" onclick="showMessage()">📥 Download Notes</a>
        </div>

        <div class="card note-card">
            <div class="card-icon">🐍</div>
            <h3>Python Notes</h3>
            <p>Python syntax, functions, lists, dictionaries, OOP and more.</p>
            <a class="download" href="#" onclick="showMessage()">📥 Download Notes</a>
        </div>

        <div class="card note-card">
            <div class="card-icon">🌐</div>
            <h3>HTML Notes</h3>
            <p>HTML elements, forms, tables, links, multimedia and structure.</p>
            <a class="download" href="#" onclick="showMessage()">📥 Download Notes</a>
        </div>

        <div class="card note-card">
            <div class="card-icon">⚡</div>
            <h3>Electrical Science Notes</h3>
            <p>Current, voltage, resistance, circuits, AC/DC and electrical experiments.</p>
            <a class="download" href="#" onclick="showMessage()">📥 Download Notes</a>
        </div>

    </div>

</section>


<!-- VIDEO LECTURES -->
<section id="lectures">

    <div class="section-title">
        <h2>🎥 Video Lectures</h2>
        <p>Learn through video lectures and practical demonstrations.</p>
    </div>

    <div class="cards">

        <div class="card video-card">
            <h3>C Programming Lecture</h3>

            <!-- Replace VIDEO_ID with your YouTube video ID -->
            <iframe
                src="https://www.youtube.com/embed/VIDEO_ID"
                allowfullscreen>
            </iframe>

            <p>Complete beginner introduction to C programming.</p>
        </div>

        <div class="card video-card">
            <h3>Python Programming</h3>

            <iframe
                src="https://www.youtube.com/embed/VIDEO_ID"
                allowfullscreen>
            </iframe>

            <p>Learn Python programming step by step.</p>
        </div>

        <div class="card video-card">
            <h3>Electrical Experiment</h3>

            <iframe
                src="https://www.youtube.com/embed/VIDEO_ID"
                allowfullscreen>
            </iframe>

            <p>Understand electrical concepts through experiments.</p>
        </div>

    </div>

</section>


<!-- EXPERIMENTS -->
<section id="experiments">

    <div class="section-title">
        <h2>🧪 Learn With Experiments</h2>
        <p>Understand concepts through practical experiments.</p>
    </div>

    <div class="cards">

        <div class="card experiment">
            <h3>⚡ Electrical Experiments</h3>

            <p>
                Learn voltage, current, resistance, series and parallel
                circuits through practical experiments.
            </p>

            <a href="#lectures" class="btn primary">
                Watch Experiment
            </a>
        </div>

        <div class="card experiment">
            <h3>💻 Programming Experiments</h3>

            <p>
                Practice programming concepts by creating real projects
                and solving coding problems.
            </p>

            <a href="#lectures" class="btn primary">
                Watch Experiment
            </a>
        </div>

        <div class="card experiment">
            <h3>🔬 Science Experiments</h3>

            <p>
                Explore science concepts with simple practical
                demonstrations.
            </p>

            <a href="#lectures" class="btn primary">
                Explore
            </a>
        </div>

    </div>

</section>


<!-- DOUBT SOLVING -->
<section id="doubts">

    <div class="section-title">
        <h2>❓ Ask Your Question</h2>
        <p>Have a doubt? Send your question to us.</p>
    </div>

    <div class="form-container">

        <form onsubmit="submitQuestion(event)">

            <div class="form-group">
                <label>Student Name</label>

                <input
                    type="text"
                    id="studentName"
                    placeholder="Enter your name"
                    required>
            </div>

            <div class="form-group">
                <label>Select Subject</label>

                <select id="subject" required>

                    <option value="">Choose Subject</option>

                    <option>C Programming</option>
                    <option>C++</option>
                    <option>Java</option>
                    <option>Python</option>
                    <option>HTML</option>
                    <option>Electrical Science</option>

                </select>
            </div>

            <div class="form-group">
                <label>Your Question</label>

                <textarea
                    id="question"
                    placeholder="Write your doubt here..."
                    required></textarea>
            </div>

            <button class="submit-btn" type="submit">
                🚀 Submit Question
            </button>

        </form>

    </div>

</section>


<!-- ABOUT -->
<section id="about">

    <div class="section-title">
        <h2>👨‍💻 About Us</h2>
    </div>

    <div class="about-box">

        <h2>Explore With Inside Experiment</h2>

        <p>
            Explore With Inside Experiment is an educational platform
            created to help students learn programming, computer science,
            electrical science and practical concepts through notes,
            lectures and experiments.
        </p>

        <div class="people">

            <div class="person">
                <h3>👨‍💻 Founder</h3>
                <p>Arnav Singh</p>
            </div>

            <div class="person">
                <h3>👨‍🏫 Guide & Instructor</h3>
                <p>Vipul Singh</p>
            </div>

        </div>

    </div>

</section>


<!-- CONTACT -->
<section id="contact">

    <div class="section-title">
        <h2>📩 Contact & Follow</h2>
        <p>Stay connected with Explore With Inside Experiment.</p>
    </div>

    <div style="text-align:center;">

        <a
            class="btn primary"
            href="https://www.youtube.com/"
            target="_blank">
            ▶ Subscribe on YouTube
        </a>

    </div>

</section>


<!-- FOOTER -->
<footer>

    <h2>Explore With Inside Experiment</h2>

    <p>
        Learn • Practice • Experiment • Grow
    </p>

    <div class="social">

        <a href="https://www.youtube.com/" target="_blank">
            YouTube
        </a>

        <a href="#doubts">
            Ask Question
        </a>

        <a href="#notes">
            Notes
        </a>

        <a href="#lectures">
            Lectures
        </a>

    </div>

    <p>
        Founder: Arnav Singh | Guide: Vipul Singh
    </p>

    <p>
        © 2026 Explore With Inside Experiment. All Rights Reserved.
    </p>

</footer>


<script>

    /* MOBILE MENU */

    function toggleMenu() {

        document
            .getElementById("navLinks")
            .classList.toggle("active");

    }


    /* DARK MODE */

    function toggleDarkMode() {

        document.body.classList.toggle("dark");

    }


    /* SEARCH NOTES */

    function searchNotes() {

        let input =
            document.getElementById("noteSearch")
            .value
            .toLowerCase();

        let cards =
            document
            .getElementById("notesContainer")
            .getElementsByClassName("card");

        for (let i = 0; i < cards.length; i++) {

            let text =
                cards[i].innerText.toLowerCase();

            if (text.includes(input)) {

                cards[i].style.display = "";

            } else {

                cards[i].style.display = "none";

            }

        }

    }


    /* QUESTION FORM */

    function submitQuestion(event) {

        event.preventDefault();

        let name =
            document.getElementById("studentName").value;

        let subject =
            document.getElementById("subject").value;

        let question =
            document.getElementById("question").value;

        alert(
            "Thank you " + name +
            "!\n\nYour " + subject +
            " question has been received.\n\n" +
            "Question: " + question
        );

        document.querySelector("form").reset();

    }


    /* NOTE MESSAGE */

    function showMessage() {

        event.preventDefault();

        alert(
            "📚 Notes section is ready!\n\n" +
            "Replace this button link with your actual PDF file."
        );

    }

</script>

</body>
</html>