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
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>VintageCorner.cy</title>

<style>
body {
    font-family: Arial;
    margin: 0;
    background: #f4f4f4;
}

header {
    background: #222;
    color: white;
    padding: 15px;
    text-align: center;
}

.container {
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px,1fr));
    gap: 20px;
    padding: 20px;
}

.card {
    background: white;
    padding: 15px;
    border-radius: 10px;
    text-align: center;
}

button {
    padding: 10px;
    background: black;
    color: white;
    border: none;
    cursor: pointer;
}

.cart {
    position: fixed;
    right: 0;
    top: 0;
    width: 300px;
    height: 100%;
    background: white;
    border-left: 2px solid #ccc;
    padding: 15px;
    overflow-y: auto;
}

.cart h2 {
    text-align: center;
}

.cart-item {
    margin-bottom: 10px;
    border-bottom: 1px solid #ccc;
    padding-bottom: 5px;
}
</style>
</head>

<body>

<header>
    <h1>VintageCorner.cy</h1>
</header>

<div class="container" id="products"></div>

<div class="cart">
    <h2>Cart</h2>
    <div id="cartItems"></div>
    <h3>Total: ₹<span id="total">0</span></h3>
</div>

<script>
const products = [
    {name: "Vintage Jacket", price: 1999},
    {name: "Retro Watch", price: 1499},
    {name: "Classic Shoes", price: 2499}
];

let cart = [];

function displayProducts() {
    const container = document.getElementById("products");
    container.innerHTML = "";

    products.forEach((p, index) => {
        container.innerHTML += `
            <div class="card">
                <h3>${p.name}</h3>
                <p>₹${p.price}</p>
                <button onclick="addToCart(${index})">Add</button>
            </div>
        `;
    });
}

function addToCart(index) {
    const item = products[index];
    const existing = cart.find(c => c.name === item.name);

    if(existing) {
        existing.qty++;
    } else {
        cart.push({...item, qty: 1});
    }

    updateCart();
}

function updateCart() {
    const cartDiv = document.getElementById("cartItems");
    cartDiv.innerHTML = "";

    let total = 0;

    cart.forEach((item, i) => {
        total += item.price * item.qty;

        cartDiv.innerHTML += `
            <div class="cart-item">
                ${item.name} x${item.qty}
                <br>₹${item.price * item.qty}
                <br>
                <button onclick="removeItem(${i})">Remove</button>
            </div>
        `;
    });

    document.getElementById("total").innerText = total;
}

function removeItem(i) {
    cart.splice(i, 1);
    updateCart();
}

displayProducts();
</script>

</body>
</html>
