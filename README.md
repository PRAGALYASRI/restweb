# Ex.07 Restaurant Website
## Date:08-12-2026

## AIM:
To develop a static Restaurant website to display the food items and services provided by them.

## DESIGN STEPS:

### Step 1:
Requirement collection.

### Step 2:
Creating the layout using HTML and CSS.

### Step 3:
Updating the sample content.

### Step 4:
Choose the appropriate style and color scheme.

### Step 5:
Validate the layout in various browsers.

### Step 6:
Validate the HTML code.

### Step 7:
Publish the website in the given URL.

## PROGRAM:

<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Namma Virundhu | Tamil Cuisine</title>

<style>
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
}

body {
    background-color: #f7f3e9;
    font-family: Georgia, serif;
    color: #29251f;
}

/* HEADER */
header {
    text-align: center;
    padding: 30px 15px;
}

.logo {
    font-size: 48px;
    color: #355344;
    font-weight: bold;
    letter-spacing: 5px;
}

.tagline {
    color: #a45b32;
    font-size: 15px;
    letter-spacing: 3px;
    margin-top: 8px;
}

/* NAVIGATION */
nav {
    background-color: #293b32;
    margin: 10px 4%;
    padding: 18px;
    border-radius: 18px;
    display: flex;
    justify-content: space-around;
    flex-wrap: wrap;
    gap: 15px;
}

nav a {
    color: white;
    text-decoration: none;
    font-size: 19px;
    font-weight: bold;
}

nav a:hover {
    color: #e9b875;
}

/* HERO BANNER */
.hero {
    margin: 40px 4%;
    height: 260px;
    border-radius: 22px;
    background:
    linear-gradient(rgba(0,0,0,0.5), rgba(0,0,0,0.5)),
    url("https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=1500&q=85");
    background-size: cover;
    background-position: center;
    display: flex;
    flex-direction: column;
    justify-content: center;
    padding: 35px;
    color: white;
}

.hero h1 {
    font-size: 42px;
    margin-bottom: 15px;
}

.hero p {
    font-size: 17px;
    line-height: 1.7;
    max-width: 750px;
}

/* FOOD SECTION */
.food-section {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 25px;
    margin: 20px 4%;
}

.food-card {
    background-color: #f1e2ce;
    padding: 22px;
    border-radius: 22px;
    transition: 0.3s;
}

.food-card:hover {
    transform: translateY(-7px);
    box-shadow: 0 8px 20px rgba(0,0,0,0.12);
}

.food-card h2 {
    font-size: 25px;
    margin-bottom: 22px;
    color: #344c3d;
}

.food-card img {
    width: 100%;
    height: 210px;
    object-fit: cover;
    border-radius: 8px;
}

.food-card p {
    font-size: 16px;
    line-height: 1.7;
    margin-top: 18px;
}

.food-card a {
    display: inline-block;
    margin-top: 20px;
    color: #9c492b;
    font-weight: bold;
    font-size: 16px;
}

/* FOOTER */
footer {
    margin: 35px 4% 15px;
    padding: 25px;
    background-color: #293b32;
    color: white;
    text-align: center;
    border-radius: 15px;
}

footer p {
    line-height: 1.8;
}

/* MOBILE RESPONSIVENESS */
@media (max-width: 850px) {
    .food-section {
        grid-template-columns: 1fr 1fr;
    }
}

@media (max-width: 550px) {
    .food-section {
        grid-template-columns: 1fr;
    }

    .hero h1 {
        font-size: 30px;
    }

    .logo {
        font-size: 32px;
    }

    nav {
        flex-direction: column;
        align-items: center;
    }
}
</style>
</head>

<body>

<!-- HEADER -->
<header>
    <div class="logo">🍃 NAMMA VIRUNDHU</div>
    <div class="tagline">
        A TASTE OF TRADITION • A TOUCH OF LOVE
    </div>
</header>

<!-- NAVIGATION -->
<nav>
    <a href="#home">Home</a>
    <a href="#menu">Our Menu</a>
    <a href="#about">About Us</a>
    <a href="#contact">Contact</a>
</nav>

<!-- HERO SECTION -->
<section class="hero" id="home">
    <h1>Experience the Taste of Tamil Nadu!</h1>
    <p>
        From crispy golden dosas to traditional Chettinad flavours,
        discover the authentic taste of South Indian cooking.
        Every dish tells a story of tradition and happiness.
    </p>
</section>

<!-- FOOD CARDS -->
<section class="food-section" id="menu">

    <!-- CARD 1 -->
    <div class="food-card">
        <h2>Traditional Breakfast</h2>

        <img src="https://images.unsplash.com/photo-1630383249896-424e482df921?auto=format&fit=crop&w=800&q=85"
        alt="South Indian dosa">

        <p>
            Begin your morning with crispy dosa, soft idlis
            and delicious sambar. Served with freshly prepared
            coconut chutney for the perfect South Indian breakfast.
        </p>

        <a href="#contact">Explore Breakfast →</a>
    </div>

    <!-- CARD 2 -->
    <div class="food-card">
        <h2>Chettinad Specials</h2>

        <img src="https://images.unsplash.com/photo-1603894584373-5ac82b2ae398?auto=format&fit=crop&w=800&q=85"
        alt="Indian spicy curry">

        <p>
            Discover the rich and aromatic flavours of Chettinad
            cuisine. Prepared with traditional spices, authentic
            recipes and the perfect blend of flavours.
        </p>

        <a href="#contact">Explore Specials →</a>
    </div>

    <!-- CARD 3 -->
    <div class="food-card">
        <h2>Authentic Tamil Meals</h2>

        <img src="https://images.unsplash.com/photo-1547592180-85f173990554?auto=format&fit=crop&w=800&q=85"
        alt="Traditional Indian meal">

        <p>
            Enjoy a wholesome traditional South Indian meal
            served with rice, sambar, rasam, vegetables,
            poriyal and delicious accompaniments.
        </p>

        <a href="#contact">Explore Meals →</a>
    </div>

</section>

<!-- ABOUT SECTION -->
<footer id="about">
    <h2>Our Story</h2>
    <p>
        At Namma Virundhu, we celebrate the heritage of Tamil Nadu
        through food. Our passion is to bring traditional flavours
        and homely cooking together.
    </p>

    <br>

    <h3 id="contact">Visit Us | Contact Us</h3>
    <p>
        Experience the real taste of Tamil Nadu.<br>
        Made with Tradition. Served with Love.
    </p>

    <br>
    <p>© 2026 Namma Virundhu | All Rights Reserved</p>
</footer>

</body>
</html>


## OUTPUT:
![
](<Screenshot 2026-12-08 152434.png>)
![alt text](<Screenshot 2026-12-08 152453.png>)

## RESULT:
The program for designing software company website using HTML and CSS is completed successfully.
