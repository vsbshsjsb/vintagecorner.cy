# vintagecorner.cy
Shopping website 
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VintageCorner.cy</title>

<style>
body {
    margin: 0;
    font-family: Arial, sans-serif;
    background: #f5f5f5;
}

header {
    background: #2c2c2c;
    color: white;
    padding: 15px;
    text-align: center;
}

nav {
    background: #444;
    padding: 10px;
    text-align: center;
}

nav a {
    color: white;
    margin: 0 10px;
    text-decoration: none;
}

.container {
    padding: 20px;
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 20px;
}

.card {
    background: white;
    padding: 15px;
    border-radius: 10px;
    text-align: center;
    box-shadow: 0 2px 5px rgba(0,0,0,0.2);
}

.card img {
    width: 100%;
    border-radius: 10px;
}

button {
    background: #2c2c2c;
    color: white;
    border: none;
    padding: 10px;
    margin-top: 10px;
    cursor: pointer;
}

button:hover {
    background: #555;
}

footer {
    text-align: center;
    padding: 15px;
    background: #2c2c2c;
    color: white;
    margin-top: 20px;
}
</style>
</head>

<body>

<header>
    <h1>VintageCorner.cy</h1>
    <p>Classic Style. Timeless Fashion.</p>
</header>

<nav>
    <a href="#">Home</a>
    <a href="#">Shop</a>
    <a href="#">Contact</a>
</nav>

<div class="container">

    <div class="card">
        <img src="https://via.placeholder.com/200" alt="Vintage Jacket">
        <h3>Vintage Jacket</h3>
        <p>₹1999</p>
        <button onclick="addToCart('Vintage Jacket')">Add to Cart</button>
    </div>

    <div class="card">
        <img src="https://via.placeholder.com/200" alt="Retro Watch">
        <h3>Retro Watch</h3>
        <p>₹1499</p>
        <button onclick="addToCart('Retro Watch')">Add to Cart</button>
    </div>

    <div class="card">
        <img src="https://via.placeholder.com/200" alt="Classic Shoes">
        <h3>Classic Shoes</h3>
        <p>₹2499</p>
        <button onclick="addToCart('Classic Shoes')">Add to Cart</button>
    </div>

</div>

<footer>
    <p>© 2026 VintageCorner.cy | All Rights Reserved</p>
</footer>

<script>
function addToCart(product) {
    alert(product + " added to cart!");
}
</script>

</body>
</html>
