# Ex02 Commercial Website
## Date: 06.12.2026

## AIM
To create a commercial website using CSS Flexbox.

## ALGORITHM
### STEP 1
Create an HTML file (index.html)

### STEP 2
Create a CSS file (style.css)

### STEP 3
Include a navigation bar with links to different sections.

### STEP 4
Add structured sections for Homepage, Products / Services, About Us, Contact Details and User Account.

### STEP 5
Include social media links at the footer with copyright information.

### STEP 6
Define global styles for fonts, colors, and layout.

### STEP 7
Style the header, navigation bar, and sections.

### STEP 8
Use Flexbox for layout design.

### STEP 9
Add hover effects and transitions for interactivity.

### STEP 10
Add Images and Media.

### STEP 11
Use optimized images for a professional look.

### STEP 12
Open the HTML file in a browser to check layout and functionality.

### STEP 13
Fix styling issues and refine content placement.

### STEP 14
Deploy the website.

### STEP 15
Upload to GitHub Pages for free hosting.

## PROGRAM

### index.html

```html

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>ShopEase - Online Shopping</title>
    <link rel="stylesheet" href="style.css">
</head>

<body>

    <!-- Navigation Bar -->
    <header>
        <nav class="navbar">
            <h1 class="logo">ShopEase</h1>

            <ul class="nav-links">
                <li><a href="#home">Home</a></li>
                <li><a href="#categories">Categories</a></li>
                <li><a href="#products">Products</a></li>
                <li><a href="#about">About Us</a></li>
                <li><a href="#contact">Contact</a></li>
                <li><a href="#account">Account</a></li>
            </ul>

            <a href="#products" class="nav-btn">Shop Now</a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero" id="home">
        <div class="hero-content">
            <h2>Discover Your Style</h2>
            <p>
                Explore the latest trends and enjoy
                amazing deals on your favourite products.
            </p>
            <a href="#products" class="shop-btn">
                Explore Products
            </a>
        </div>
    </section>

    <!-- Categories Section -->
    <section class="categories" id="categories">
        <h2>Shop By Category</h2>

        <div class="category-container">

            <div class="category">
                <span>👗</span>
                <h3>Fashion</h3>
            </div>

            <div class="category">
                <span>📱</span>
                <h3>Electronics</h3>
            </div>

            <div class="category">
                <span>⌚</span>
                <h3>Accessories</h3>
            </div>

            <div class="category">
                <span>🏠</span>
                <h3>Home Decor</h3>
            </div>

        </div>
    </section>

    <!-- Products Section -->
    <section class="products" id="products">
        <h2>Featured Products</h2>
        <p class="section-desc">
            Explore our popular products and exclusive offers.
        </p>

        <div class="product-container">

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1542291026-7eec264c27ff?w=500"
                     alt="Red sports shoes">
                <h3>Sports Shoes</h3>
                <p>Comfortable and stylish footwear.</p>
                <h4>₹1,499</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1505740420928-5e560c06d30e?w=500"
                     alt="Wireless headphones">
                <h3>Headphones</h3>
                <p>Enjoy high-quality wireless sound.</p>
                <h4>₹2,299</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1523275335684-37898b6baf30?w=500"
                     alt="Wrist watch">
                <h3>Classic Watch</h3>
                <p>Elegant design for everyday style.</p>
                <h4>₹1,899</h4>
                <button>Add to Cart</button>
            </div>

            <div class="product-card">
                <img src="https://images.unsplash.com/photo-1548036328-c9fa89d128fa?w=500"
                     alt="Fashion handbag">
                <h3>Handbag</h3>
                <p>Trendy handbag with premium design.</p>
                <h4>₹1,699</h4>
                <button>Add to Cart</button>
            </div>

        </div>
    </section>

    <!-- About Us Section -->
    <section class="about" id="about">
        <h2>About Us</h2>
        <p>
            ShopEasy provides quality products at affordable prices.
            We aim to make online shopping simple, convenient and enjoyable.
        </p>
    </section>

    <!-- User Account Section -->
    <section class="account" id="account">
        <h2>User Account</h2>
        <p>Login or register to enjoy a better shopping experience.</p>
        <button>Login</button>
        <button>Register</button>
    </section>

    <!-- Promotional Section -->
    <section class="offer">
        <h2>Special Weekend Sale!</h2>
        <p>Get up to 40% OFF on selected products.</p>
        <a href="#products">Grab Your Deals</a>
    </section>

    <!-- Footer -->
    <footer id="contact">
        <h2>ShopEasy</h2>
        <p>Your favourite destination for online shopping.</p>

        <p>Contact: support@shopeasy.com</p>
        <p>Phone: 9876543210</p>

        <p class="social">
            Follow us:
            <a href="https://www.facebook.com/">Facebook</a> |
            <a href="https://www.instagram.com/">Instagram</a> |
            <a href="https://www.youtube.com/">YouTube</a>
        </p>



        <p class="copyright">
            &copy; 2026 ShopEasy. Developed by Meril Goldlina A (212224040189). All Rights Reserved.
        </p>
    </footer>

</body>
</html>

```

### style.css

```css

/* General Styling */
* {
    margin: 0;
    padding: 0;
    box-sizing: border-box;
    font-family: Arial, sans-serif;
}

html {
    scroll-behavior: smooth;
}

body {
    background-color: #f8f9fa;
    color: #333;
}

/* Navigation Bar */
.navbar {
    display: flex;
    justify-content: space-between;
    align-items: center;
    padding: 20px 8%;
    background-color: white;
    flex-wrap: wrap;
    gap: 15px;
}

.logo {
    color: #ff6b35;
    font-size: 28px;
    font-weight: bold;
}

.nav-links {
    display: flex;
    list-style: none;
    gap: 25px;
    flex-wrap: wrap;
}

.nav-links a {
    text-decoration: none;
    color: #333;
    font-weight: bold;
}

.nav-links a:hover {
    color: #ff6b35;
    transition: 0.3s;
}

.nav-btn {
    text-decoration: none;
    background-color: #ff6b35;
    color: white;
    padding: 10px 20px;
    border-radius: 5px;
}

/* Hero Section */
.hero {
    min-height: 380px;
    background: linear-gradient(90deg, #fff0e8, #ffe0ce);
    display: flex;
    align-items: center;
    padding: 60px 10%;
}

.hero-content {
    max-width: 550px;
}

.hero h2 {
    font-size: 45px;
    color: #292929;
    margin-bottom: 15px;
}

.hero p {
    font-size: 18px;
    line-height: 1.6;
    margin-bottom: 25px;
}

.shop-btn {
    display: inline-block;
    background-color: #ff6b35;
    color: white;
    text-decoration: none;
    padding: 13px 25px;
    border-radius: 5px;
}

/* Categories Section */
.categories,
.products {
    padding: 55px 8%;
    text-align: center;
}

.categories h2,
.products h2 {
    font-size: 30px;
    margin-bottom: 30px;
}

.category-container {
    display: flex;
    justify-content: center;
    gap: 25px;
    flex-wrap: wrap;
}

.category {
    flex: 1 1 180px;
    max-width: 230px;
    padding: 25px;
    background-color: white;
    border-radius: 10px;
    box-shadow: 0 3px 12px #00000010;
    transition: transform 0.3s;
}

.category:hover {
    transform: translateY(-5px);
}

.category span {
    font-size: 40px;
}

.category h3 {
    margin-top: 12px;
}

/* Products Section */
.products {
    background-color: #fff;
}

.section-desc {
    margin-bottom: 30px;
    color: #777;
}

.product-container {
    display: flex;
    justify-content: center;
    align-items: stretch;
    flex-wrap: wrap;
    gap: 25px;
}

.product-card {
    flex: 1 1 220px;
    max-width: 270px;
    background-color: #fff;
    border-radius: 10px;
    padding: 15px;
    box-shadow: 0 3px 15px #00000015;
    transition: transform 0.3s;
}

.product-card:hover {
    transform: translateY(-7px);
}

.product-card img {
    width: 100%;
    height: 190px;
    object-fit: cover;
    border-radius: 8px;
}

.product-card h3 {
    margin: 15px 0 10px;
}

.product-card p {
    color: #777;
    font-size: 14px;
    margin-bottom: 12px;
}

.product-card h4 {
    color: #ff6b35;
    font-size: 20px;
    margin-bottom: 15px;
}

.product-card button,
.account button {
    width: 100%;
    padding: 12px;
    border: none;
    background-color: #ff6b35;
    color: white;
    border-radius: 5px;
    cursor: pointer;
    font-size: 15px;
}

.product-card button:hover,
.account button:hover {
    background-color: #e65320;
}

/* About Us and Account */
.about,
.account {
    padding: 45px 8%;
    text-align: center;
    background-color: white;
    margin: 20px;
    border-radius: 10px;
}

.about h2,
.account h2 {
    margin-bottom: 15px;
}

.about p,
.account p {
    line-height: 1.6;
}

.account button {
    width: auto;
    margin: 15px 5px 0;
    padding: 12px 25px;
}

/* Promotional Section */
.offer {
    text-align: center;
    padding: 50px 20px;
    background-color: #292929;
    color: white;
}

.offer h2 {
    font-size: 30px;
    margin-bottom: 12px;
}

.offer p {
    margin-bottom: 22px;
}

.offer a {
    display: inline-block;
    padding: 12px 25px;
    background-color: #ff6b35;
    color: white;
    text-decoration: none;
    border-radius: 5px;
}

/* Footer */
footer {
    background-color: #171717;
    color: white;
    text-align: center;
    padding: 35px 15px;
}

footer h2 {
    color: #ff6b35;
    margin-bottom: 12px;
}

footer p {
    margin: 10px 0;
}

footer a {
    color: #ff6b35;
    text-decoration: none;
}

footer a:hover {
    color: white;
}

.student-details {
    margin: 20px 0;
    font-weight: bold;
}

.copyright {
    color: #aaa;
    font-size: 13px;
}

/* Responsive Design */
@media (max-width: 768px) {

    .navbar {
        flex-direction: column;
        text-align: center;
    }

    .nav-links {
        justify-content: center;
        gap: 15px;
    }

    .hero {
        text-align: center;
        justify-content: center;
    }

    .hero h2 {
        font-size: 34px;
    }

    .product-card {
        flex: 1 1 220px;
    }
}

@media (max-width: 480px) {

    .navbar {
        padding: 18px 5%;
    }

    .nav-links {
        flex-direction: column;
        gap: 12px;
    }

    .hero {
        padding: 45px 6%;
    }

    .hero h2 {
        font-size: 28px;
    }

    .categories,
    .products {
        padding: 40px 5%;
    }

    .product-card {
        flex: 1 1 100%;
        max-width: 100%;
    }
}
```
## OUTPUT

<img width="1920" height="1200" alt="image" src="https://github.com/user-attachments/assets/2429a165-ab1f-4b08-9064-75e89001168c" />


<img width="1920" height="1200" alt="Screenshot 2026-12-14 101728" src="https://github.com/user-attachments/assets/ce0dee51-9d5b-49cd-b8ae-12883ee6de96" />

<img width="1920" height="1200" alt="Screenshot 2026-12-14 101941" src="https://github.com/user-attachments/assets/6d6d77fc-8796-4d0f-b8a0-548085f44c99" />


## RESULT
The program for creating commercial website using CSS Flexbox is executed successfully.
