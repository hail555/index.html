# index.html <!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>11th Grade Civics | Mrs. Smith</title>
    <link rel="preconnect" href="[fonts.googleapis.com](https://fonts.googleapis.com)">
    <link href="[fonts.googleapis.com](https://fonts.googleapis.com/css2?family=Inter:wght@400;600;700&display=swap)" rel="stylesheet">
    <style>
        :root {
            --primary: #1e3a5f;
            --accent: #c9302c;
            --light: #f8f9fa;
            --dark: #212529;
            --success: #28a745;
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Inter', sans-serif;
            line-height: 1.6;
            color: var(--dark);
            background: var(--light);
        }

        /* Navigation */
        nav {
            background: var(--primary);
            padding: 1rem 2rem;
            position: sticky;
            top: 0;
            z-index: 100;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
        }

        .nav-container {
            max-width: 1400px;
            margin: 0 auto;
        }

        nav ul {
            list-style: none;
            display: flex;
            justify-content: center;
            gap: 1rem;
            flex-wrap: wrap;
        }

        nav a {
            color: white;
            text-decoration: none;
            font-weight: 600;
            padding: 0.5rem 0.75rem;
            border-radius: 4px;
            transition: background 0.3s;
            font-size: 0.9rem;
        }

        nav a:hover {
            background: rgba(255,255,255,0.15);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, #2c5282 100%);
            color: white;
            padding: 4rem 2rem;
            text-align: center;
        }

        .hero h1 {
            font-size: 2.75rem;
            margin-bottom: 0.5rem;
        }

        .hero p {
            font-size: 1.2rem;
            opacity: 0.9;
            max-width: 700px;
            margin: 0 auto;
        }

        /* Main Content */
        main {
            max-width: 1200px;
            margin: 0 auto;
            padding: 2rem;
        }

        section {
            margin-bottom: 3rem;
            background: white;
            padding: 2rem;
            border-radius: 8px;
            box-shadow: 0 2px 10px rgba(0,0,0,0.05);
        }

        h2 {
            color: var(--primary);
            font-size: 1.75rem;
            margin-bottom: 1.25rem;
            padding-bottom: 0.5rem;
            border-bottom: 3px solid var(--accent);
        }

        h3 {
            color: var(--primary);
            margin-bottom: 0.75rem;
        }

        p {
            margin-bottom: 1rem;
        }

        /* Meet the Teacher */
        .teacher-profile {
            display: flex;
            gap: 2rem;
            align-items: flex-start;
            flex-wrap: wrap;
        }

        .teacher-photo {
            width: 200px;
            height: 200px;
            border-radius: 50%;
            object-fit: cover;
            border: 4px solid var(--primary);
            background: #ddd;
        }

        .teacher-info {
            flex: 1;
            min-width: 280px;
        }

        .teacher-info h3 {
            font-size: 1.5rem;
            margin-bottom: 0.5rem;
        }

        .teacher-details {
            list-style: none;
            margin-top: 1rem;
        }

        .teacher-details li {
            padding: 0.5rem 0;
            border-bottom: 1px solid #eee;
        }

        .teacher-details strong {
            color: var(--primary);
        }

        /* Card Grid */
        .card-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 1.5rem;
        }

        .card {
            background: var(--light);
            border-radius: 8px;
            padding: 1.5rem;
            border-left: 4px solid var(--accent);
            transition: transform 0.3s;
        }

        .card:hover {
            transform: translateY(-3px);
        }

        .card h3 {
            margin-bottom: 0.5rem;
        }

        /* Announcements */
        .announcement {
            background: #fff3cd;
            border: 1px solid #ffc107;
            border-radius: 8px;
            padding: 1.25rem;
            margin-bottom: 1rem;
        }

        .announcement h4 {
            color: #856404;
            margin-bottom: 0.5rem;
        }

        .announcement-date {
            font-size: 0.85rem;
            color: #856404;
            opacity: 0.8;
        }

        /* Lists */
        ul, ol {
            margin-left: 1.5rem;
            margin-bottom: 1rem;
        }

        li {
            margin-bottom: 0.5rem;
        }

        /* Tables */
        table {
            width: 100%;
            border-collapse: collapse;
            margin-bottom: 1rem;
        }

        th, td {
            padding: 0.75rem;
            text-align: left;
            border-bottom: 1px solid #ddd;
        }

        th {
            background: var(--primary);
            color: white;
        }

        tr:hover {
            background: var(--light);
        }

        /* Links */
        a {
            color: var(--primary);
            text-decoration: none;
        }

        a:hover {
            text-decoration: underline;
        }

        .link-list {
            list-style: none;
            margin-left: 0;
        }

        .link-list li {
            padding: 0.75rem 1rem;
            background: var(--light);
            margin-bottom: 0.5rem;
            border-radius: 4px;
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .link-list a {
            font-weight: 600;
        }

        /* Rules Box */
        .rules-box {
            background: linear-gradient(135deg, #e8f4f8 0%, #f0f7fa 100%);
            border-left: 4px solid var(--primary);
            padding: 1.5rem;
            border-radius: 0 8px 8px 0;
        }

        .rules-box ol {
            margin-bottom: 0;
        }

        /* Buttons */
        .btn {
            display: inline-block;
            background: var(--accent);
            color: white;
            padding: 0.75rem 1.5rem;
            border-radius: 4px;
            font-weight: 600;
            text-decoration: none;
            transition: background 0.3s;
            margin-right: 0.5rem;
            margin-bottom: 0.5rem;
        }

        .btn:hover {
            background: #a82824;
            text-decoration: none;
        }

        .btn-secondary {
            background: var(--primary);
        }

        .btn-secondary:hover {
            background: #152d4a;
        }

        /* Gallery */
        .gallery {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 1rem;
        }

        .gallery-item {
            aspect-ratio: 4/3;
            background: #ddd;
            border-radius: 8px;
            overflow: hidden;
            position: relative;
        }

        .gallery-item img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .gallery-placeholder {
            display: flex;
            align-items: center;
            justify-content: center;
            color: #888;
            font-size: 0.9rem;
        }

        /* QR Code */
        .qr-section {
            text-align: center;
            padding: 2rem;
            background: var(--light);
            border-radius: 8px;
        }

        .qr-code {
            width: 150px;
            height: 150px;
            background: white;
            border: 2px solid #ddd;
            margin: 1rem auto;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 0.8rem;
            color: #888;
        }

        /* Discussion Area */
        .discussion-form {
            background: var(--light);
            padding: 1.5rem;
            border-radius: 8px;
            margin-bottom: 1.5rem;
        }

        .discussion-form textarea {
            width: 100%;
            padding: 1rem;
            border: 2px solid #ddd;
            border-radius: 4px;
            font-family: inherit;
            font-size: 1rem;
            margin-bottom: 1rem;
            resize: vertical;
        }

        .discussion-form textarea:focus {
            outline: none;
            border-color: var(--primary);
        }

        .discussion-post {
            background: white;
            padding: 1rem;
            border-radius: 4px;
            margin-bottom: 1rem;
            border: 1px solid #eee;
        }

        .discussion-post-header {
            font-weight: 600;
            color: var(--primary);
            margin-bottom: 0.5rem;
        }

        /* FAQ Accordion */
        .faq-item {
            border: 1px solid #ddd;
            border-radius: 4px;
            margin-bottom: 0.5rem;
        }

        .faq-question {
            padding: 1rem;
            background: var(--light);
            cursor: pointer;
            font-weight: 600;
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .faq-question:hover {
            background: #e9ecef;
        }

        .faq-answer {
            padding: 1rem;
            border-top: 1px solid #ddd;
        }

        /* Contact Form */
        .contact-form {
            max-width: 600px;
        }

        .form-group {
            margin-bottom: 1.25rem;
        }

        .form-group label {
            display: block;
            margin-bottom: 0.5rem;
            font-weight: 600;
            color: var(--primary);
        }

        .form-group input,
        .form-group textarea,
        .form-group select {
            width: 100%;
            padding: 0.75rem;
            border: 2px solid #ddd;
            border-radius: 4px;
            font-family: inherit;
            font-size: 1rem;
        }

        .form-group input:focus,
        .form-group textarea:focus,
        .form-group select:focus {
            outline: none;
            border-color: var(--primary);
        }

        /* Two Column Layout */
        .two-column {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 2rem;
        }

        /* Brain Breaks */
        .brain-break-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
            gap: 1rem;
        }

        .brain-break-item {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 1.5rem;
            border-radius: 8px;
            text-align: center;
            cursor: pointer;
            transition: transform 0.3s;
        }

        .brain-break-item:hover {
            transform: scale(1.05);
        }

        .brain-break-item .icon {
            font-size: 2rem;
            margin-bottom: 0.5rem;
        }

        /* Random Student Picker */
        .picker-box {
            background: linear-gradient(135deg, var(--primary) 0%, #2c5282 100%);
            color: white;
            padding: 2rem;
            border-radius: 8px;
            text-align: center;
        }

        .picker-result {
            font-size: 2rem;
            font-weight: 700;
            margin: 1rem 0;
            min-height: 3rem;
        }

        .picker-btn {
            background: white;
            color: var(--primary);
            border: none;
            padding: 1rem 2rem;
            font-size: 1rem;
            font-weight: 700;
            border-radius: 4px;
            cursor: pointer;
            transition: transform 0.3s;
        }

        .picker-btn:hover {
            transform: scale(1.05);
        }

        /* Accessibility Info */
        .accessibility-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 1rem;
        }

        .accessibility-item {
            background: var(--light);
            padding: 1.25rem;
            border-radius: 8px;
            border-left: 4px solid var(--success);
        }

        /* Footer */
        footer {
            background: var(--primary);
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 2rem;
        }

        footer a {
            color: white;
        }

        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2rem;
            }

            nav ul {
                gap: 0.5rem;
            }

            nav a {
                padding: 0.4rem 0.5rem;
                font-size: 0.8rem;
            }

            .teacher-profile {
                flex-direction: column;
                align-items: center;
                text-align: center;
            }

            section {
                padding: 1.5rem;
            }
        }
    </style>
</head>
<body>

    <!-- Navigation -->
    <nav>
        <div class="nav-container">
            <ul>
                <li><a href="#home">Home</a></li>
                <li><a href="#meet-teacher">About Me</a></li>
                <li><a href="#announcements">News</a></li>
                <li><a href="#schedule">Schedule</a></li>
                <li><a href="#homework">Homework</a></li>
                <li><a href="#rules">Rules</a></li>
                <li><a href="#resources">Resources</a></li>
                <li><a href="#families">Families</a></li>
                <li><a href="#field-trips">Field Trips</a></li>
                <li><a href="#gallery">Gallery</a></li>
                <li><a href="#discussion">Discussion</a></li>
                <li><a href="#contact">Contact</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <header class="hero" id="home">
        <h1>🏛️ 11th Grade Civics</h1>
        <p>Understanding our government, rights, and responsibilities as citizens in a democratic society.</p>
    </header>

    <main>

        <!-- Meet the Teacher -->
        <section id="meet-teacher">
            <h2>👩‍🏫 Meet the Teacher</h2>
            <div class="teacher-profile">
                <div class="teacher-photo gallery-placeholder">
                    [Your Photo Here]
                </div>
                <div class="teacher-info">
                    <h3>Mrs. Jane Smith</h3>
                    <p>Welcome to 11th Grade Civics! I'm excited to explore the foundations of American democracy with you this year. My goal is to help you become informed, engaged citizens who understand how government works and how you can make a difference in your community.</p>
                    <ul class="teacher-details">
                        <li><strong>Subject:</strong> Civics / U.S. Government</li>
                        <li><strong>Grade Level:</strong> 11th Grade</li>
                        <li><strong>School:</strong> Lincoln High School</li>
                        <li><strong>Room:</strong> 215</li>
                        <li><strong>Email:</strong> jsmith@lincolnhs.edu</li>
                        <li><strong>Office Hours:</strong> Tues & Thurs, 3:00–4:00 PM</li>
                        <li><strong>Education:</strong> M.A. Political Science, State University</li>
                        <li><strong>Years Teaching:</strong> 8 years</li>
                    </ul>
                </div>
            </div>
        </section>

        <!-- Announcements -->
        <section id="announcements">
            <h2>📢 Announcements</h2>
            <div class="announcement">
                <span class="announcement-date">April 30, 2026</span>
                <h4>Unit 3 Test - Friday, May 2nd</h4>
                <p>The test will cover the Constitution, Bill of Rights, and Federalism. Study guide available in Resources below.</p>
            </div>
            <div class="announcement">
                <span class="announcement-date">April 28, 2026</span>
                <h4>Mock Congress Project Due - May 9th</h4>
                <p>Submit your bill proposal and prepare your 3-minute floor speech. See rubric in Resources.</p>
            </div>
            <div class="announcement">
                <span class="announcement-date">April 25, 2026</span>
                <h4>Voter Registration Drive - May 15th</h4>
                <p>Seniors turning 18 can register to vote during lunch in the main lobby!</p>
            </div>
        </section>

        <!-- Class Schedule / Daily Routine -->
        <section id="schedule">
            <h2>📅 Class Schedule & Daily Routine</h2>
            
            <h3>Weekly Schedule</h3>
            <table>
                <thead>
                    <tr>
                        <th>Day</th>
                        <th>Focus</th>
                        <th>Activities</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td><strong>Monday</strong></td>
                        <td>Lecture & Discussion</td>
                        <td>New content introduction, guided notes</td>
                    </tr>
                    <tr>
                        <td><strong>Tuesday</strong></td>
                        <td>Primary Source Analysis</td>
                        <td>Document study, annotation practice</td>
                    </tr>
                    <tr>
                        <td><strong>Wednesday</strong></td>
                        <td>Socratic Seminar</td>
                        <td>Student-led discussion, debate</td>
                    </tr>
                    <tr>
                        <td><strong>Thursday</strong></td>
                        <td>Current Events</td>
                        <td>News analysis, real-world connections</td>
                    </tr>
                    <tr>
                        <td><strong>Friday</strong></td>
                        <td>Review & Assessment</td>
                        <td>Quiz, reflection journal, project work</td>
                    </tr>
                </tbody>
            </table>

            <h3>Daily Class Routine</h3>
            <ol>
                <li><strong>Bell Ringer (5 min)</strong> — Warm-up question on the board</li>
                <li><strong>Review (5 min)</strong> — Quick recap of previous lesson</li>
                <li><strong>Instruction (20 min)</strong> — Lecture, video, or reading</li>
                <li><strong>Activity (15 min)</strong> — Group work, discussion, or practice</li>
                <li><strong>Wrap-Up (5 min)</strong> — Exit ticket and homework preview</li>
            </ol>
        </section>

        <!-- Homework Information -->
        <section id="homework">
            <h2>📝 Homework Information</h2>
            
            <h3>Current Assignments</h3>
            <table>
                <thead>
                    <tr>
                        <th>Assignment</th>
                        <th>Due Date</th>
                        <th>Points</th>
                    </tr>
                </thead>
                <tbody>
                    <tr>
                        <td>Chapter 5 Reading Questions</td>
                        <td>May 1</td>
                        <td>20</td>
                    </tr>
                    <tr>
                        <td>Bill of Rights Case Study</td>
                        <td>May 3</td>
                        <td>30</td>
                    </tr>
                    <tr>
                        <td>Mock Congress Bill Draft</td>
                        <td>May 9</td>
                        <td>50</td>
                    </tr>
                    <tr>
                        <td>Current Events Summary #8</td>
                        <td>May 8</td>
                        <td>15</td>
                    </tr>
                </tbody>
            </table>

            <h3>Homework Policy</h3>
            <ul>
                <li>All assignments posted on Google Classroom</li>
                <li><strong>Late work:</strong> 10% off per day, up to 3 days late</li>
                <li><strong>Missing work:</strong> Check the "Missing Work" folder in class</li>
                <li><strong>Extra help:</strong> Available during office hours or by appointment</li>
            </ul>
        </section>

        <!-- Classroom Rules / Behavior Plan -->
        <section id="rules">
            <h2>📋 Classroom Rules & Behavior Plan</h2>
            
            <div class="two-column">
                <div>
                    <h3>Classroom Expectations</h3>
                    <div class="rules-box">
                        <ol>
                            <li><strong>Be Respectful</strong> — Treat everyone with dignity; listen when others speak</li>
                            <li><strong>Be Prepared</strong> — Bring materials, complete homework, arrive on time</li>
                            <li><strong>Be Engaged</strong> — Participate actively, ask questions, stay focused</li>
                            <li><strong>Be Responsible</strong> — Own your actions, meet deadlines, seek help when needed</li>
                            <li><strong>Be a Good Citizen</strong> — Model the civic virtues we study</li>
                        </ol>
                    </div>
                </div>
                <div>
                    <h3>Behavior Plan</h3>
                    <p><strong>Positive Reinforcement:</strong></p>
                    <ul>
                        <li>Verbal praise and recognition</li>
                        <li>Citizenship points toward extra credit</li>
                        <li>Weekly "Civic Leader" shout-outs</li>
                    </ul>
                    <p><strong>Consequences:</strong></p>
                    <ol>
                        <li>Verbal warning</li>
                        <li>Private conference with student</li>
                        <li>Parent/guardian contact</li>
                        <li>Office referral (if necessary)</li>
                    </ol>
                </div>
            </div>
        </section>

        <!-- Supply List -->
        <section id="supplies">
            <h2>🎒 Supply List</h2>
            <div class="two-column">
                <div>
                    <h3>Required Supplies</h3>
                    <ul>
                        <li>3-ring binder (1.5 inch) with dividers</li>
                        <li>Loose-leaf paper or spiral notebook</li>
                        <li>Blue or black pens</li>
                        <li>Highlighters (at least 2 colors)</li>
                        <li>Pencils for tests/quizzes</li>
                        <li>Charged Chromebook daily</li>
                    </ul>
                </div>
                <div>
                    <h3>Optional but Helpful</h3>
                    <ul>
                        <li>Index cards for vocabulary</li>
                        <li>Colored pencils for mapping activities</li>
                        <li>Pocket folder for handouts</li>
                        <li>Personal earbuds/headphones</li>
                    </ul>
                </div>
            </div>
        </section>

        <!-- Grading Policies -->
        <section id="grading">
            <h2>📊 Grading Policies</h2>
            
            <div class="two-column">
                <div>
                    <h3>Grade Breakdown</h3>
                    <table>
                        <tr>
                            <td>Tests & Quizzes</td>
                            <td><strong>35%</strong></td>
                        </tr>
                        <tr>
                            <td>Projects & Essays</td>
                            <td><strong>25%</strong></td>
                        </tr>
                        <tr>
                            <td>Homework & Classwork</td>
                            <td><strong>20%</strong></td>
                        </tr>
                        <tr>
                            <td>Participation & Discussion</td>
                            <td><strong>15%</strong></td>
                        </tr>
                        <tr>
                            <td>Citizenship/Conduct</td>
                            <td><strong>5%</strong></td>
                        </tr>
                    </table>
                </div>
                <div>
                    <h3>Grading Scale</h3>
                    <table>
                        <tr><td>A</td><td>90–100%</td></tr>
                        <tr><td>B</td><td>80–89%</td></tr>
                        <tr><td>C</td><td>70–79%</td></tr>
                        <tr><td>D</td><td>60–69%</td></tr>
                        <tr><td>F</td><td>Below 60%</td></tr>
                    </table>
                    <p style="margin-top: 1rem;"><strong>Retakes:</strong> Students may retake one test per quarter within one week of receiving the grade. Maximum retake score: 85%.</p>
                </div>
            </div>
        </section>

        <!-- Course Units & Subject Links -->
        <section id="units">
            <h2>📚 Course Units & Subject Resources</h2>
            
            <div class="card-grid">
                <div class="card">
                    <h3>Unit 1: Foundations of Government</h3>
                    <p>Political philosophy, natural rights, social contract theory, and the origins of democratic government.</p>
                </div>
                <div class="card">
                    <h3>Unit 2: The Constitution</h3>
                    <p>Structure, principles, Articles, and the amendment process.</p>
                </div>
                <div class="card">
                    <h3>Unit 3: Federalism</h3>
                    <p>Division of power between federal, state, and local governments.</p>
                </div>
                <div class="card">
                    <h3>Unit 4: Civil Rights & Liberties</h3>
                    <p>Bill of Rights, landmark Supreme Court cases, equal protection.</p>
                </div>
                <div class="card">
                    <h3>Unit 5: The Three Branches</h3>
                    <p>Congress, the Presidency, the Courts, and checks & balances.</p>
                </div>
                <div class="card">
                    <h3>Unit 6: Elections & Political Participation</h3>
                    <p>Voting, campaigns, political parties, and civic engagement.</p>
                </div>
            </div>

            <h3 style="margin-top: 2rem;">Subject & Topic Links</h3>
            <ul class="link-list">
                <li>📜 <a href="[archives.gov](https://www.archives.gov/founding-docs/constitution)" target="_blank">U.S. Constitution — National Archives</a></li>
                <li>⚖️ <a href="[oyez.org](https://www.oyez.org/)" target="_blank">Oyez — Supreme Court Case Database</a></li>
                <li>🏛️ <a href="[congress.gov](https://www.congress.gov/)" target="_blank">Congress.gov — Legislation Tracker</a></li>
                <li>🗳️ <a href="[usa.gov](https://www.usa.gov/voting)" target="_blank">USA.gov — Voting Information</a></li>
            </ul>
        </section>

        <!-- Illinois State Standards -->
        <section id="standards">
            <h2>🎯 Illinois Learning Standards</h2>
            <p>This course aligns with the <strong>Illinois Social Science Standards</strong> for high school civics:</p>
            <ul class="link-list">
                <li>📄 <a href="[isbe.net](https://www.isbe.net/Documents/SS-Standards-Civics.pdf)" target="_blank">Illinois Civics Standards (PDF)</a></li>
                <li>📄 <a href="[isbe.net](https://www.isbe.net/Pages/Social-Science.aspx)" target="_blank">ISBE Social Science Standards Page</a></li>
            </ul>
            
            <h3 style="margin-top: 1.5rem;">Key Standards Addressed</h3>
            <ul>
                <li><strong>SS.CV.1.9-12:</strong> Distinguish the powers and responsibilities of local, state, national, and international civic institutions.</li>
                <li><strong>SS.CV.2.9-12:</strong> Evaluate the opportunities and limitations of participation in elections, voting, and the electoral process.</li>
                <li><strong>SS.CV.3.9-12:</strong> Analyze the impact of constitutions, laws, and institutions on society.</li>
                <li><strong>SS.CV.6.9-12:</strong> Analyze how people use and challenge local, state, national, and international laws to address problems.</li>
            </ul>
        </section>

        <!-- Virtual Field Trips -->
        <section id="field-trips">
            <h2>🌎 Virtual Field Trips</h2>
            <p>Explore these interactive virtual experiences to bring civics to life:</p>
            
            <div class="card-grid">
                <div class="card">
                    <h3>🏛️ U.S. Capitol Virtual Tour</h3>
                    <p>Walk through the halls of Congress from your device.</p>
                    <a href="[visitthecapitol.gov](https://www.visitthecapitol.gov/explore)" target="_blank" class="btn">Take the Tour</a>
                </div>
                <div class="card">
                    <h3>🏠 White House Tour</h3>
                    <p>Explore the executive mansion room by room.</p>
                    <a href="[whitehouse.gov](https://www.whitehouse.gov/about-the-white-house/tours-events/)" target="_blank" class="btn">Explore</a>
                </div>
                <div class="card">
                    <h3>⚖️ Supreme Court</h3>
                    <p>Visit the highest court in the land virtually.</p>
                    <a href="[supremecourt.gov](https://www.supremecourt.gov/visiting/virtual-tour.aspx)" target="_blank" class="btn">Visit</a>
                </div>
                <div class="card">
                    <h3>📜 National Archives</h3>
                    <p>See the original Constitution, Bill of Rights, and Declaration.</p>
                    <a href="[archives.gov](https://www.archives.gov/museum/virtual-tours)" target="_blank" class="btn">View Documents</a>
                </div>
            </div>
        </section>

        <!-- Resources -->
        <section id="resources">
            <h2>📁 Class Resources</h2>
            <ul class="link-list">
                <li>📄 <a href="#">Course Syllabus (PDF)</a></li>
                <li>📄 <a href="#">Unit 3 Study Guide</a></li>
                <li>📄 <a href="#">Mock Congress Project Guidelines</a></li>
                <li>📄 <a href="#">Essay Rubric</a></li>
                <li>📄 <a href="#">Discussion Participation Rubric</a></li>
                <li>📄 <a href="#">Vocabulary List — All Units</a></li>
                <li>📄 <a href="#">Constitution Quick Reference</a></li>
            </ul>
        </section>

        <!-- Resources for Families -->
        <section id="families">
            <h2>👨‍👩‍👧 Resources for Families</h2>
            
            <div class="two-column">
                <div>
                    <h3>Study Tips for Parents</h3>
                    <ul>
                        <li>Ask your student to explain concepts in their own words</li>
                        <li>Watch the news together and discuss current events</li>
                        <li>Review notes and study guides before tests</li>
                        <li>Check Google Classroom for assignments and grades</li>
                        <li>Encourage reading beyond the textbook</li>
                    </ul>
                    
                    <h3 style="margin-top: 1.5rem;">Helpful Links</h3>
                    <ul>
                        <li><a href="[khanacademy.org](https://www.khanacademy.org/humanities/us-government-and-civics)" target="_blank">Khan Academy — U.S. Government</a></li>
                        <li><a href="[icivics.org](https://www.icivics.org/)" target="_blank">iCivics — Games & Lessons</a></li>
                    </ul>
                </div>
                <div>
                    <h3>Recursos en Español</h3>
                    <p>Materiales disponibles para familias hispanohablantes:</p>
                    <ul>
                        <li><a href="[uscis.gov](https://www.uscis.gov/es/ciudadania)" target="_blank">USCIS — Ciudadanía (Español)</a></li>
                        <li><a href="[usa.gov](https://www.usa.gov/espanol/)" target="_blank">USA.gov en Español</a></li>
                        <li><a href="#">Syllabus del Curso (Español) — PDF</a></li>
                    </ul>
                    <p style="margin-top: 1rem;">Si necesita un intérprete para conferencias, por favor contácteme.</p>
                </div>
            </div>
        </section>

        <!-- Calendar / Newsletter -->
        <section id="calendar">
            <h2>🗓️ Calendar & Newsletter</h2>
            
            <div class="two-column">
                <div>
                    <h3>Upcoming Dates</h3>
                    <table>
                        <tr><td>May 2</td><td>Unit 3 Test</td></tr>
                        <tr><td>May 9</td><td>Mock Congress Project Due</td></tr>
                        <tr><td>May 15</td><td>Voter Registration Drive</td></tr>
                        <tr><td>May 20</td><td>Unit 4 Begins</td></tr>
                        <tr><td>May 26</td><td>No School — Memorial Day</td></tr>
                    </table>
                </div>
                <div>
                    <h3>Weekly Newsletter</h3>
                    <p>Stay updated with our weekly newsletter sent every Friday:</p>
                    <a href="#" class="btn">View Latest Newsletter</a>
                    <a href="#" class="btn btn-secondary">Newsletter Archive</a>
                </div>
            </div>
        </section>

        <!-- Lunch Menu -->
        <section id="lunch">
            <h2>🍽️ Lunch Menu</h2>
            <p>Access the school cafeteria menu:</p>
            <a href="#" class="btn">View This Week's Menu</a>
            <a href="#" class="btn btn-secondary">Full Month Menu (PDF)</a>
            <p style="margin-top: 1rem;"><em>Menu provided by Lincoln High School Food Services. Free/reduced lunch applications available in the main office.</em></p>
        </section>

        <!-- Photo Gallery -->
        <section id="gallery">
            <h2>📸 Class Gallery</h2>
            <p>Highlights from our class activities, projects, and student work:</p>
            
            <div class="gallery">
                <div class="gallery-item gallery-placeholder">[Mock Congress 2026]</div>
                <div class="gallery-item gallery-placeholder">[Constitution Day]</div>
                <div class="gallery-item gallery-placeholder">[Student Debate]</div>
                <div class="gallery-item gallery-placeholder">[Voter Registration]</div>
                <div class="gallery-item gallery-placeholder">[Guest Speaker]</div>
                <div class="gallery-item gallery-placeholder">[Project Showcase]</div>
            </div>
            <p style="margin-top: 1rem;"><em>Photos used with permission. Contact me to opt out.</em></p>
        </section>

        <!-- Brain Breaks -->
        <section id="brain-breaks">
            <h2>🧠 Brain Breaks</h2>
            <p>Quick activities to refresh and refocus:</p>
            
            <div class="brain-break-grid">
                <div class="brain-break-item">
                    <div class="icon">🎵</div>
                    <div>Music Break</div>
                </div>
                <div class="brain-break-item">
                    <div class="icon">🧘</div>
                    <div>Breathing Exercise</div>
                </div>
                <div class="brain-break-item">
                    <div class="icon">💪</div>
                    <div>Stretch Break</div>
                </div>
                <div class="brain-break-item">
                    <div class="icon">🎯</div>
                    <div>Quick Trivia</div>
                </div>
                <div class="brain-break-item">
                    <div class="icon">🎲</div>
                    <div>Would You Rather</div>
                </div>
                <div class="brain-break-item">
                    <div class="icon">✍️</div>
                    <div>Doodle Time</div>
                </div>
            </div>
        </section>

        <!-- Random Student Picker -->
        <section id="picker">
            <h2>🎯 Calling on Students</h2>
            <p>Fair and random student selection for participation:</p>
            
            <div class="picker-box">
                <p>Click to randomly select a student:</p>
                <div class="picker-result" id="pickerResult">???</div>
                <button class="picker-btn" onclick="pickStudent()">Pick a Student!</button>
            </div>
            
            <script>
                const students = [
                    "Student 1", "Student 2", "Student 3", "Student 4", "Student 5",
                    "Student 6", "Student 7", "Student 8", "Student 9", "Student 10",
                    "Student 11", "Student 12", "Student 13", "Student 14", "Student 15"
                ];
                
                function pickStudent() {
                    const result = document.getElementById('pickerResult');
                    let counter = 0;
                    const interval = setInterval(() => {
                        result.textContent = students[Math.floor(Math.random() * students.length)];
                        counter++;
                        if (counter > 15) {
                            clearInterval(interval);
                        }
                    }, 100);
                }
            </script>
        </section>

        <!-- FAQ -->
        <section id="faq">
            <h2>❓ Frequently Asked Questions</h2>
            
            <div class="faq-item">
                <div class="faq-question">What if I miss class? <span>▼</span></div>
                <div class="faq-answer">Check Google Classroom for notes and assignments. Visit the "Missing Work" folder in class. You have 3 days to make up work for excused absences.</div>
            </div>
            <div class="faq-item">
                <div class="faq-question">Can I retake tests? <span>▼</span></div>
                <div class="faq-answer">Yes! You may retake one test per quarter within one week of receiving your grade. Maximum retake score is 85%. See me during office hours to schedule.</div>
            </div>
            <div class="faq-item">
                <div class="faq-question">How do I check my grade? <span>▼</span></div>
                <div class="faq-answer">Grades are posted in Skyward. Log in with your school credentials. I update grades within one week of assignment submission.</div>
            </div>
            <div class="faq-item">
                <div class="faq-question">What's the late work policy? <span>▼</span></div>
                <div class="faq-answer">Late work loses 10% per day, up to 3 days. After 3 days, assignments receive a maximum of 50%. Extenuating circumstances? Talk to me.</div>
            </div>
            <div class="faq-item">
                <div class="faq-question">Do you offer extra credit? <span>▼</span></div>
                <div class="faq-answer">Occasionally. Civic engagement activities (attending town halls, writing to representatives) can earn citizenship points. See me for pre-approval.</div>
            </div>
        </section>

        <!-- QR Code -->
        <section id="qr">
            <h2>📱 QR Code</h2>
            <div class="qr-section">
                <p>Scan to access Google Classroom or share this website:</p>
                <div class="qr-code">[QR Code Image]</div>
                <p><small>Generate your QR code at <a href="[qr-code-generator.com](https://www.qr-code-generator.com/)" target="_blank">qr-code-generator.com</a></small></p>
            </div>
        </section>

        <!-- Discussion Area -->
        <section id="discussion">
            <h2>💬 Discussion Board</h2>
            <p>Weekly discussion question — respond thoughtfully and respectfully:</p>
            
            <div class="announcement">
                <h4>This Week's Question:</h4>
                <p><em>"Should voting be mandatory in the United States? Why or why not?"</em></p>
            </div>
            
            <div class="discussion-form">
                <label for="discussionPost"><strong>Post Your Response:</strong></label>
                <textarea id="discussionPost" rows="4" placeholder="Share your thoughts..."></textarea>
                <button class="btn" onclick="alert('In a real site, this would submit to Google Forms or a backend.')">Submit Response</button>
            </div>
            
            <h3>Recent Posts</h3>
            <div class="discussion-post">
                <div class="discussion-post-header">Sample Student — April 29</div>
                <p>I think voting should remain a choice because forcing people to vote doesn't mean they'll make informed decisions...</p>
            </div>
            <div class="discussion-post">
                <div class="discussion-post-header">Another Student — April 29</div>
                <p>Mandatory voting could increase civic engagement and make politicians more responsive to all citizens, not just likely voters...</p>
            </div>
            
            <p style="margin-top: 1rem;"><small><em>For graded discussions, use Google Classroom.</em></small></p>
        </section>

        <!-- Assistive Devices & Accessibility -->
        <section id="accessibility">
            <h2>♿ Assistive Devices & Accessibility</h2>
            <p>Our classroom supports all learners. Available accommodations include:</p>
            
            <div class="accessibility-grid">
                <div class="accessibility-item">
                    <h3>📖 Text-to-Speech</h3>
                    <p>All digital materials compatible with screen readers. Chrome Read Aloud extension available.</p>
                </div>
                <div class="accessibility-item">
                    <h3>🎧 Audio Support</h3>
                    <p>Recordings of lectures available upon request. FM system compatible.</p>
                </div>
                <div class="accessibility-item">
                    <h3>📝 Note-Taking</h3>
                    <p>Guided notes provided. Peer note-sharing available.</p>
                </div>
                <div class="accessibility-item">
                    <h3>⏰ Extended Time</h3>
                    <p>Testing accommodations per IEP/504 plans honored.</p>
                </div>
                <div class="accessibility-item">
                    <h3>🖥️ Visual Supports</h3>
                    <p>Large print materials, preferential seating, and visual schedules available.</p>
                </div>
                <div class="accessibility-item">
                    <h3>🌐 Translation</h3>
                    <p>Materials can be translated. Google Translate integration available.</p>
                </div>
            </div>
            <p style="margin-top: 1rem;">Contact me or your case manager to discuss individual accommodations.</p>
        </section>

        <!-- Assessment Platform Links -->
        <section id="platforms">
            <h2>💻 Assessment & Learning Platforms</h2>
            <ul class="link-list">
                <li>📚 <a href="[classroom.google.com](https://classroom.google.com/)" target="_blank">Google Classroom</a> — Assignments, materials, grades</li>
                <li>📊 <a href="#" target="_blank">Skyward</a> — Official gradebook</li>
                <li>📝 <a href="[quizizz.com](https://quizizz.com/)" target="_blank">Quizizz</a> — Practice quizzes and review games</li>
                <li>🎮 <a href="[kahoot.com](https://kahoot.com/)" target="_blank">Kahoot!</a> — In-class review games</li>
                <li>📖 <a href="[icivics.org](https://www.icivics.org/)" target="_blank">iCivics</a> — Civics games and simulations</li>
                <li>🃏 <a href="[quizlet.com](https://quizlet.com/)" target="_blank">Quizlet</a> — Flashcards and study sets</li>
            </ul>
        </section>

        <!-- Contact -->
        <section id="contact">
            <h2>✉️ Contact Me</h2>
            
            <div class="two-column">
                <div>
                    <h3>Get in Touch</h3>
                    <ul class="teacher-details">
                        <li><strong>Email:</strong> jsmith@lincolnhs.edu</li>
                        <li><strong>Phone:</strong> (555) 123-4567 ext. 215</li>
                        <li><strong>Room:</strong> 215</li>
                        <li><strong>Office Hours:</strong> Tues & Thurs, 3:00–4:00 PM</li>
                    </ul>
                    <p>I respond to emails within 24 hours on school days. For urgent matters, contact the main office.</p>
                </div>
                <div>
                    <h3>Send a Message</h3>
                    <form class="contact-form" action="#" method="POST">
                        <div class="form-group">
                            <label for="name">Your Name</label>
                            <input type="text" id="name" name="name" required>
                        </div>
                        <div class="form-group">
                            <label for="email">Email</label>
                            <input type="email" id="email" name="email" required>
                        </div>
                        <div class="form-group">
                            <label for="subject">Subject</label>
                            <select id="subject" name="subject">
                                <option>General Question</option>
                                <option>Homework Help</option>
                                <option>Grade Inquiry</option>
                                <option>Absence/Makeup Work</option>
                                <option>Parent Conference Request</option>
                                <option>Other</option>
                            </select>
                        </div>
                        <div class="form-group">
                            <label for="message">Message</label>
                            <textarea id="message" name="message" rows="4" required></textarea>
                        </div>
                        <button type="submit" class="btn">Send Message</button>
                    </form>
                </div>
            </div>
        </section>

    </main>

    <!-- Footer -->
    <footer>
        <p><strong>Mrs. Jane Smith | 11th Grade Civics</strong></p>
        <p>Lincoln High School | Room 215</p>
        <p><a href="mailto:jsmith@lincolnhs.edu">jsmith@lincolnhs.edu</a></p>
        <p style="margin-top: 1rem; opacity: 0.8;">© 2026 | <a href="#">Back to Top</a></p>
    </footer>

</body>
</html>
