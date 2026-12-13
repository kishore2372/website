# Ex.05 Restaurant Website

# Date: 16.11.2026

# AIM:
To develop a static Restaurant website to display the food items and services provided by them.

# DESIGN STEPS:
## Step 1:
Requirement collection.

## Step 2:
Creating the layout using HTML and CSS.

## Step 3:
Updating the sample content.

## Step 4:
Choose the appropriate style and color scheme.

## Step 5:
Validate the layout in various browsers.

## Step 6:
Validate the HTML code.

## Step 7:
Publish the website in the given URL.

# PROGRAM:
```
index.html

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tamil Restaurant | Home</title>
<style>

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-image: url(https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=1600&q=80);
    background-repeat: no-repeat;
    background-size: cover;
    margin: 0;
    padding: 18px;
}

.logo-container {
    display: inline-flex;
    align-items: center;
    gap: 15px;
}

header {
    background-color: #493b32;
    color: #ffffff;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 30px;
    border-radius: 14px;
    border-bottom: 4px solid #cd914b;
    margin-bottom: 20px;
}

.logo-text {
    font-family: Georgia, 'Times New Roman', serif;
    font-size: 28px;
    letter-spacing: 4px;
    color: #ffffff;
    font-weight: normal;
}

nav {
    background-color: #493b32;
    border-radius: 14px;
    padding: 12px 0;
    margin-bottom: 25px;
    border: 2px solid #cd914b;
}

nav ul {
    list-style: none;
    display: flex;
    justify-content: center;
    gap: 50px;
}

nav a {
    color: #FFFFFF;
    text-decoration: none;
    font-size: 20px;
    font-weight: 500;
    transition: color 0.3s;
}

nav a:hover {
    color: #cd914b;
}

.hero-banner {
    position: relative;
    background-image: linear-gradient(rgba(0, 0, 0, 0.5), rgba(0, 0, 0, 0.5)), url(https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1600&q=80);
    background-size: cover;
    background-position: center;
    border-radius: 14px;
    padding: 50px 30px;
    color: #FFFFFF;
    margin-bottom: 25px;
}

.hero-banner h1 {
    font-size: 36px;
    margin-bottom: 18px;
}

.hero-banner p {
    font-size: 15px;
    line-height: 1.5;
    max-width: 85%;
}

.features {
    display: flex;
    gap: 25px;
    margin-bottom: 35px;
}

.card {
    flex: 1;
    background-color: #f2e1cc;
    border-radius: 16px;
    padding: 22px;
    display: flex;
    flex-direction: column;
    transition: transform 0.3s, box-shadow 0.3s;
}

.card:hover {
    transform: translateY(-5px);
    box-shadow: 0 8px 16px rgba(0,0,0,0.2);
}

.card h2 {
    font-size: 24px;
    color: #000000;
    margin-bottom: 15px;
}

.card img {
    width: 100%;
    height: 180px;
    object-fit: cover;
    border-radius: 4px;
    margin-bottom: 15px;
}

.card p {
    font-size: 14px;
    line-height: 1.5;
    color: #000000;
    margin-bottom: 18px;
}

.card a {
    display: inline-block;
    margin-top: 12px;
    padding: 8px 16px;
    background-color: #493b32;
    color: #ffffff;
    font-size: 14px;
    text-decoration: none;
    border-radius: 6px;
    font-weight: bold;
}

.card a:hover {
    background-color: #cd914b;
    color: #333;
}

.hours-list {
    list-style: none;
    font-size: 14px;
    line-height: 1.6;
    padding-left: 25px;
    color: #6d6258;
}

.feedback-section {
    background: #f2e1cc;
    border-radius: 14px;
    padding: 25px;
    margin: 25px 0;
    color: #493b32;
}

.feedback-section h2 {
    margin-bottom: 10px;
}

@media (max-width: 700px) {
    body {
        padding: 10px;
    }

    .features {
        flex-direction: column;
    }

    nav ul {
        gap: 15px;
        flex-wrap: wrap;
    }

    nav a {
        font-size: 16px;
    }

    .logo-text {
        font-size: 22px;
        letter-spacing: 3px;
    }
}

@media (max-width: 520px) {
    header {
        padding: 14px 16px;
    }
}

</style>
</head>

<body>

<header class="brand-header">
    <div class="logo-container">
        <span class="logo-text">TAMIL RESTAURANT</span>
    </div>
</header>

<nav class="site-nav">
    <ul>
        <li><a href="index.html">HOME</a></li>
        <li><a href="menu.html">MENU</a></li>
        <li><a href="index.html#offers">OFFERS</a></li>
        <li><a href="index.html#contact">CONTACT</a></li>
        <li><a href="index.html#feedback">FEEDBACK</a></li>
    </ul>
</nav>

<main id="home">

    <section class="hero-banner" id="offers">
        <h1>25% Off This Weekend</h1>
        <p>
            Craving something delicious? Enjoy 25% off our entire Non-Veg and Veg menu all week! Valid on all biriyanis, starters, and rice meals—order now before the offer ends.
        </p>
    </section>

    <section class="features">

        <article class="card">
            <h2>Our New Menu</h2>
            <img src="https://images.unsplash.com/photo-1633945274405-b6c8069047b0?auto=format&fit=crop&w=700&q=80" alt="Restaurant food">
            <p>
                Craving something delicious? Discover our freshly crafted menu featuring authentic Non-Veg and Veg favorites. Indulge in aromatic Chicken, Mutton, and Prawn Biriyanis, crispy Chicken 65, spicy Fish with Rice, and wholesome South Indian rice meals—all available at 30% off this week!
            </p>
            <a href="menu.html">See our new menu</a>
        </article>

        <article class="card" id="book">
            <h2>Book a table</h2>
            <img src="https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=700&q=80" alt="Restaurant interior">
            <p>
                Reserve your spot ahead of time for a relaxed dining experience with family and friends. Whether you are planning a quick lunch break or a weekend feast, booking early guarantees your seat during peak hours.
            </p>
            <a href="#book">Book your table now</a>
        </article>

        <article class="card" id="contact">
            <h2>Opening Hours</h2>
            <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?auto=format&fit=crop&w=700&q=80" alt="Restaurant opening sign">
            <p>
                Open every day from 8:30 AM to 10:30 PM for lunch, evening snacks, and dinner. Stop by any day this week to enjoy freshly prepared dishes and the 25% off offer.
            </p>
            <ul style="list-style:none; padding-left:20px; margin-top:10px; line-height:1.6;">
                <li><strong>Mon - Fri:</strong> 6.30 AM - 12.30 PM</li>
                <li><strong>Sat - Sun:</strong> 8.30 AM - 11.30 PM</li>
            </ul>
        </article>

    </section>

    <section class="feedback-section" id="feedback">
        <h2>We Value Your Feedback</h2>
        <p>Thank you for visiting Tamil Restaurant. We hope you enjoy your meal!</p>
    </section>

</main>

<script>
document.querySelectorAll('img').forEach(function (img) {
    img.addEventListener('error', function () {
        if (!img.dataset.fallback) {
            img.dataset.fallback = "1";
            img.src = "https://images.unsplash.com/photo-1633945274405-b6c8069047b0?auto=format&fit=crop&w=600&q=80";
        }
    });
});
</script>

</body>
</html>




menu.html


<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Tamil Restaurant | Menu</title>
<style>

* {
    box-sizing: border-box;
    margin: 0;
    padding: 0;
    font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
}

body {
    background-image: url(https://images.unsplash.com/photo-1414235077428-338989a2e8c0?auto=format&fit=crop&w=1600&q=80);
    background-repeat: no-repeat;
    background-size: cover;
    margin: 0;
    padding: 18px;
}

.logo-container {
    display: inline-flex;
    align-items: center;
    gap: 15px;
}

header {
    background-color: #493b32;
    color: #ffffff;
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 15px 30px;
    border-radius: 14px;
    border-bottom: 4px solid #cd914b;
    margin-bottom: 20px;
}

.logo-text {
    font-family: Georgia, 'Times New Roman', serif;
    font-size: 28px;
    letter-spacing: 4px;
    color: #ffffff;
    font-weight: normal;
}

nav {
    background-color: #493b32;
    border-radius: 14px;
    padding: 12px 0;
    margin-bottom: 25px;
    border: 2px solid #cd914b;
}

nav ul {
    list-style: none;
    display: flex;
    justify-content: center;
    gap: 50px;
}

nav a {
    color: #FFFFFF;
    text-decoration: none;
    font-size: 20px;
    font-weight: 500;
    transition: color 0.3s;
}

nav a:hover {
    color: #cd914b;
}

.menu-section .row {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
    justify-content: center;
    margin-bottom: 25px;
}

.menu-section .item {
    height: auto;
    width: 240px;
    display: flex;
    flex-direction: column;
    align-items: center;
    border-radius: 20px;
    border: 3px solid #cd914b;
    padding: 12px;
    text-align: center;
    background: #fff7eb;
    box-shadow: 0 5px 14px rgba(35, 22, 12, 0.22);
}

.menu-section .item img {
    width: 100%;
    height: 135px;
    object-fit: cover;
    border-radius: 12px;
}

.menu-section .item h1 {
    width: 100%;
    color: #493b32;
    background: #f2e1cc;
    border: 1px solid #dfbd91;
    border-radius: 25px;
    padding: 9px 4px;
    font-size: 19px;
    margin: 2px 0 10px;
}

.menu-section .item p {
    display: inline-block;
    min-width: 88px;
    margin: 12px 0 2px;
    padding: 8px 18px;
    border-radius: 999px;
    background: #493b32;
    color: #ffffff !important;
    border: 2px solid #cd914b;
    font-size: 21px;
    font-weight: 800;
    line-height: 1.2;
    text-align: center;
    box-shadow: 0 2px 6px rgba(0,0,0,.18);
}

.menu-section .top {
    background-color: #493b32;
    border-radius: 14px;
    padding: 12px 0;
    margin-bottom: 25px;
    border: 2px solid #cd914b;
    list-style: none;
    display: flex;
    justify-content: center;
    gap: 50px;
}

.menu-section .top h2 {
    color: #f4d6a0;
    font-size: 27px;
    margin: 5px;
}

.menu-section .link {
    display: flex;
    flex-wrap: wrap;
    gap: 20px;
}

.menu-section .link a {
    color: #f4d6a0;
    text-decoration: none;
    font-size: 20px;
    font-weight: 500;
    transition: color 0.3s;
}

.menu-section .main {
    position: relative;
    background-image: linear-gradient(rgba(0, 0, 0, 0.45), rgba(0, 0, 0, 0.45)), url(https://images.unsplash.com/photo-1517248135467-4c7edcad34c4?auto=format&fit=crop&w=1600&q=80);
    background-size: cover;
    background-position: center;
    border-radius: 16px;
    padding: 35px 30px;
    color: #FFFFFF;
    margin-bottom: 25px;
}

.menu-section .title {
    font-family: Georgia, 'Times New Roman', serif;
    font-size: 26px;
    font-weight: bold;
    letter-spacing: 2px;
    text-transform: uppercase;
    color: #fff8ef;
    margin: 40px 25px 20px;
    padding: 10px 18px;
    border-radius: 6px;
    display: flex;
    align-items: center;
    gap: 12px;
    background-image: linear-gradient(rgba(73,59,50,.92), rgba(73,59,50,.92)), url(https://images.unsplash.com/photo-1504674900247-0877df9cc836?auto=format&fit=crop&w=1200&q=80);
    background-size: cover;
    background-position: center;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.05);
}

.menu-section .title::before {
    content: "";
    display: inline-block;
    width: 14px;
    height: 14px;
    border-radius: 50%;
}

.menu-section .title.non-veg {
    border-left: 6px solid #ebe8e7;
}

.menu-section .title.non-veg::before {
    background-color: #a94f35;
}

.menu-section .title.veg {
    border-left: 6px solid #557a46;
}

.menu-section .title.veg::before {
    background-color: #557a46;
}

.menu-section .title.snacks {
    border-left: 6px solid #c27b35;
}

.menu-section .title.snacks::before {
    background-color: #c27b35;
}

.menu-section {
    margin-top: 35px;
    padding-top: 10px;
    scroll-margin-top: 20px;
}

@media (max-width: 700px) {
    body {
        padding: 10px;
    }

    nav ul {
        gap: 15px;
        flex-wrap: wrap;
    }

    nav a {
        font-size: 16px;
    }

    .logo-text {
        font-size: 22px;
        letter-spacing: 3px;
    }

    .menu-section .item {
        width: min(100%, 300px);
    }
}

@media (max-width: 520px) {
    header {
        padding: 14px 16px;
    }

    .menu-section .main {
        padding: 24px 14px;
    }

    .menu-section .item {
        width: min(100%, 340px);
    }

    .menu-section .title {
        margin-left: 4px;
        margin-right: 4px;
    }
}

</style>
</head>

<body>

<header class="brand-header">
    <div class="logo-container">
        <span class="logo-text">TAMIL RESTAURANT</span>
    </div>
</header>

<nav class="site-nav">
    <ul>
        <li><a href="index.html">HOME</a></li>
        <li><a href="menu.html">MENU</a></li>
        <li><a href="index.html#offers">OFFERS</a></li>
        <li><a href="index.html#contact">CONTACT</a></li>
        <li><a href="index.html#feedback">FEEDBACK</a></li>
    </ul>
</nav>

<section id="menu" class="menu-section">

    <h1 class="main">MENU LIST</h1>

    <h2 class="title non-veg">NON-VEG</h2>

    <div class="row">

        <div class="item">
            <h1>BIRIYANI</h1>
            <img src="https://images.unsplash.com/photo-1633945274405-b6c8069047b0?auto=format&fit=crop&w=600&q=80" alt="Biriyani">
            <p>₹250</p>
        </div>

        <div class="item">
            <h1>CHICKEN 65</h1>
            <img src="https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?auto=format&fit=crop&w=600&q=80" alt="Chicken 65">
            <p>₹150</p>
        </div>

        <div class="item">
            <h1>FISH WITH RICE</h1>
            <img src="images/fish-with-rice.webp" alt="Fish with rice">
            <p>₹180</p>
        </div>

        <div class="item">
            <h1>MUTTON BRIYANI</h1>
            <img src="images/mutton-biryani.jpg" alt="Mutton biriyani">
            <p>₹350</p>
        </div>

        <div class="item">
            <h1>TANDOORI</h1>
            <img src="https://images.unsplash.com/photo-1599487488170-d11ec9c172f0?auto=format&fit=crop&w=600&q=80" alt="Tandoori">
            <p>₹250</p>
        </div>

    </div>

    <h2 class="title veg">VEG</h2>

    <div class="row">

        <div class="item">
            <h1>VEG-BIRIYANI</h1>
            <img src="https://images.unsplash.com/photo-1589302168068-964664d93dc0?auto=format&fit=crop&w=600&q=80" alt="Veg biriyani">
            <p>₹180</p>
        </div>

        <div class="item">
            <h1>VEG-FRIED RICE</h1>
            <img src="https://images.unsplash.com/photo-1603133872878-684f208fb84b?auto=format&fit=crop&w=600&q=80" alt="Veg fried rice">
            <p>₹150</p>
        </div>

        <div class="item">
            <h1>SAMBAR RICE</h1>
            <img src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=600&q=80" alt="Sambar rice">
            <p>₹100</p>
        </div>

        <div class="item">
            <h1>CURD RICE</h1>
            <img src="https://images.unsplash.com/photo-1512621776951-a57141f2eefd?auto=format&fit=crop&w=600&q=80" alt="Curd rice">
            <p>₹80</p>
        </div>

        <div class="item">
            <h1>GOBI 65</h1>
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?auto=format&fit=crop&w=600&q=80" alt="Gobi 65">
            <p>₹90</p>
        </div>

    </div>

    <h2 class="title snacks">SNACKS</h2>

    <div class="row">

        <div class="item">
            <h1>ICE CREAMS</h1>
            <img src="https://images.unsplash.com/photo-1501446529957-6226bd447c46?auto=format&fit=crop&w=600&q=80" alt="Ice creams">
            <p>₹90</p>
        </div>

        <div class="item">
            <h1>PANI PURI</h1>
            <img src="https://images.unsplash.com/photo-1601050690117-94f5f6fa8bd7?auto=format&fit=crop&w=600&q=80" alt="Pani puri">
            <p>₹50</p>
        </div>

        <div class="item">
            <h1>SAMOSA</h1>
            <img src="https://images.unsplash.com/photo-1601050690597-df0568f70950?auto=format&fit=crop&w=600&q=80" alt="Samosa">
            <p>₹50</p>
        </div>

        <div class="item">
            <h1>PIZZA</h1>
            <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?auto=format&fit=crop&w=600&q=80" alt="Pizza">
            <p>₹120</p>
        </div>

        <div class="item">
            <h1>FRIES</h1>
            <img src="https://images.unsplash.com/photo-1573080496219-bb080dd4f877?auto=format&fit=crop&w=600&q=80" alt="Fries">
            <p>₹50</p>
        </div>

    </div>

</section>

<script>
document.querySelectorAll('img').forEach(function (img) {
    img.addEventListener('error', function () {
        if (!img.dataset.fallback) {
            img.dataset.fallback = "1";
            img.src = "https://images.unsplash.com/photo-1633945274405-b6c8069047b0?auto=format&fit=crop&w=600&q=80";
        }
    });
});
</script>

</body>
</html>





```
# OUTPUT:

![alt text](<Screenshot 2026-12-12 200538.png>)
![alt text](<Screenshot 2026-12-12 200557.png>)
![alt text](<Screenshot 2026-12-12 200607.png>)


# RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
