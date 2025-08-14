<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta http-equiv="X-UA-Compatible" content="ie=edge">
    <title>iOS Fluid Design Sample</title>
    <link rel="stylesheet" href="styles.css">
</head>
<body>
    <header class="header">
        <h1>Fluid Design</h1>
    </header>

    <nav class="menu">
        <ul>
            <li><a href="#section1">Section 1</a></li>
            <li><a href="#section2">Section 2</a></li>
            <li><a href="#section3">Section 3</a></li>
            <li><a href="#section4">Section 4</a></li>
        </ul>
    </nav>

    <main>
        <section id="section1" class="section">
            <h2>Sample Section 1</h2>
            <p>This is a sample text for section 1. The design is fluid with animations and a smooth experience.</p>
        </section>

        <section id="section2" class="section">
            <h2>Sample Section 2</h2>
            <p>This section has similar styling with iOS fluid design elements. The content transitions smoothly.</p>
        </section>

        <section id="section3" class="section">
            <h2>Sample Section 3</h2>
            <p>Fluid design and transitions are key components of the iOS look. Sections should animate as you scroll.</p>
        </section>

        <section id="section4" class="section">
            <h2>Sample Section 4</h2>
            <p>Final section of the content. This will also have smooth transitions and a fluid interface.</p>
        </section>
    </main>

    <footer class="footer">
        <p>&copy; 2025 Fluid Design Sample</p>
    </footer>

    <script src="script.js"></script>
</body>
</html>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    font-family: 'Helvetica Neue', Arial, sans-serif;
    background-color: #f0f1f6;
    color: #333;
    line-height: 1.6;
}

header {
    background-color: #007aff;
    color: white;
    text-align: center;
    padding: 20px;
    font-size: 2em;
    border-bottom: 3px solid #005bb5;
}

.menu {
    background-color: white;
    display: flex;
    justify-content: center;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.1);
}

.menu ul {
    list-style: none;
    display: flex;
}

.menu li {
    margin: 15px;
}

.menu a {
    color: #007aff;
    text-decoration: none;
    font-size: 1.1em;
    transition: color 0.3s ease;
}

.menu a:hover {
    color: #005bb5;
}

section {
    padding: 40px;
    margin: 20px auto;
    max-width: 800px;
    background-color: white;
    border-radius: 12px;
    box-shadow: 0 4px 10px rgba(0, 0, 0, 0.05);
    opacity: 0;
    transform: translateY(50px);
    animation: fadeInUp 1s ease-out forwards;
}

section h2 {
    font-size: 2em;
    margin-bottom: 10px;
}

section p {
    font-size: 1.1em;
}

footer {
    background-color: #333;
    color: white;
    text-align: center;
    padding: 10px;
    margin-top: 40px;
}

@keyframes fadeInUp {
    to {
        opacity: 1;
        transform: translateY(0);
    }
}

@media (max-width: 768px) {
    header {
        font-size: 1.5em;
    }

    .menu ul {
        flex-direction: column;
        padding: 20px;
    }

    .menu li {
        margin: 10px 0;
    }

    section {
        margin: 10px;
        padding: 20px;
    }
}
// Smooth Scroll Effect for navigation
const menuLinks = document.querySelectorAll('.menu a');

menuLinks.forEach(link => {
    link.addEventListener('click', function(e) {
        e.preventDefault();
        const targetId = this.getAttribute('href').slice(1);
        const targetSection = document.getElementById(targetId);
        window.scrollTo({
            top: targetSection.offsetTop - 60, // Adjust for fixed header
            behavior: 'smooth'
        });
    });
});
