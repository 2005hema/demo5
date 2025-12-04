# demo5

<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple Shopping Site</title>

    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background-color: #f4f4f4;
        }

        /* Navigation Bar */
        .navbar {
            background-color: #333;
            padding: 15px;
            color: white;
            text-align: center;
        }

        .navbar a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        .navbar a:hover {
            color: yellow;
        }

        /* Banner */
        .banner {
            background: url('https://via.placeholder.com/1200x300') no-repeat center;
            background-size: cover;
            height: 300px;
        }

        /* Product Container */
        .products {
            display: flex;
            justify-content: space-around;
            flex-wrap: wrap;
            padding: 20px;
        }

        .product {
            background: white;
            padding: 15px;
            width: 250px;
            margin: 15px;
            border-radius: 8px;
            box-shadow: 0 0 8px rgba(0,0,0,0.2);
            text-align: center;
        }

        .product img {
            width: 100%;
            border-radius: 8px;
        }

        .product button {
            padding: 10px 15px;
            background: #333;
            color: white;
            border: none;
            margin-top: 10px;
            cursor: pointer;
            border-radius: 5px;
        }

        .product button:hover {
            background: #555;
        }

        /* Footer */
        .footer {
            text-align: center;
            background: #333;
            color: white;
            padding: 10px;
            margin-top: 20px;
        }
    </style>
</head>

<body>

    <!-- Navigation -->
    <div class="navbar">
        <a href="#">Home</a>
        <a href="#">Products</a>
        <a href="#">Offers</a>
        <a href="#">Contact</a>
    </div>

    <!-- Banner -->
    <div class="banner"></div>

    <!-- Products Section -->
    <h2 style="text-align:center; padding-top:20px;">Featured Products</h2>

    <div class="products">

        <div class="product">
            <img src="https://via.placeholder.com/250x200" alt="Product 1">
            <h3>Smart Watch</h3>
            <p>₹1,299</p>
            <button>Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://via.placeholder.com/250x200" alt="Product 2">
            <h3>Wireless Earbuds</h3>
            <p>₹899</p>
            <button>Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://via.placeholder.com/250x200" alt="Product 3">
            <h3>Casual Shoes</h3>
            <p>₹1,499</p>
            <button>Add to Cart</button>
        </div>

        <div class="product">
            <img src="https://via.placeholder.com/250x200" alt="Product 4">
            <h3>Backpack</h3>
            <p>₹799</p>
            <button>Add to Cart</button>
        </div>

    </div>

    <!-- Footer -->
    <div class="footer">
        © 2025 Simple Shopping Site | All Rights Reserved
    </div>

</body>
</html>
