# Simple ecommerce website Look
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Simple E-commerce Site</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f8f8f8;
        }

        header {
            background-color: #333;
            color: #fff;
            padding: 15px 30px;
            text-align: center;
        }

        header h1 {
            margin: 0;
            font-size: 28px;
        }

        .product-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
            padding: 40px;
        }

        .product-card {
            background-color: #fff;
            border: 1px solid #ddd;
            border-radius: 8px;
            padding: 15px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            transition: transform 0.2s;
        }

        .product-card:hover {
            transform: scale(1.02);
        }

        .product-card img {
            width: 100%;
            height: 200px;
            object-fit: cover;
            border-radius: 5px;
        }

        .product-card h3 {
            margin: 15px 0 10px;
            font-size: 20px;
        }

        .product-card p {
            color: #555;
            font-size: 14px;
        }

        .price {
            font-weight: bold;
            color: #e91e63;
            margin-top: 10px;
            font-size: 16px;
        }

        .buy-button {
            display: inline-block;
            margin-top: 10px;
            padding: 8px 12px;
            background-color: #28a745;
            color: #fff;
            text-decoration: none;
            border-radius: 4px;
        }

        .buy-button:hover {
            background-color: #218838;
        }

        footer {
            background-color: #333;
            color: #fff;
            text-align: center;
            padding: 15px;
            margin-top: 40px;
        }
    </style>
</head>
<body>

    <header>
        <h1>My Simple E-commerce Store</h1>
    </header>

    <section class="product-grid">
        <div class="product-card">
            <img src="https://via.placeholder.com/300x200" alt="Product 1">
            <h3>Product 1</h3>
            <p>A short description of product 1.</p>
            <div class="price">$19.99</div>
            <a href="#" class="buy-button">Buy Now</a>
        </div>

        <div class="product-card">
            <img src="https://via.placeholder.com/300x200" alt="Product 2">
            <h3>Product 2</h3>
            <p>A short description of product 2.</p>
            <div class="price">$24.99</div>
            <a href="#" class="buy-button">Buy Now</a>
        </div>

        <div class="product-card">
            <img src="https://via.placeholder.com/300x200" alt="Product 3">
            <h3>Product 3</h3>
            <p>A short description of product 3.</p>
            <div class="price">$15.99</div>
            <a href="#" class="buy-button">Buy Now</a>
        </div>
    </section>

    <footer>
        &copy; 2025 My Simple Store. All rights reserved.
    </footer>

</body>
</html>
