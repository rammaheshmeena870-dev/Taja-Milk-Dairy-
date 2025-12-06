# Taja-Milk-Dairy-
<img src="logo.png" alt="Fresh Milk Dairy logo"><img src="logo.png" alt="Fresh Milk Dairy logo">echo "# Fresh-Milk-Dairy-" >> README.md
git init
git add README.md
git commit -m "first commit"
git branch -M main
git remote add origin https://github.com/rammaheshmeena870-dev/Fresh-Milk-Dairy-.git
git push -u origin main<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Fresh Milk Dairy - Karauli</title>
  <style>
    body { font-family: Arial, sans-serif; margin: 0; background:#f8f9fa; color:#333; }
    header { background:#2ecc71; padding:20px; text-align:center; color:#fff; font-size:28px; font-weight:bold; }
    nav { background:#27ae60; padding:10px; text-align:center; }
    nav a { color:white; margin:0 15px; text-decoration:none; font-size:18px; }
    nav a:hover{ text-decoration: underline; }

    .hero { background:url('milk_banner.jpg') no-repeat center/cover; height:350px; display:flex; justify-content:center; align-items:center; color:white; font-size:32px; font-weight:bold; text-shadow:2px 2px 5px #000; }

    .section { padding:40px; text-align:center; }
    .products { display:flex; justify-content:center; gap:20px; flex-wrap:wrap; }
    .card { width:260px; background:white; padding:20px; border-radius:15px; box-shadow:0px 4px 10px rgba(0,0,0,0.1); }
    .card img { width:100%; border-radius:10px; height:170px; object-fit:cover; }
    .card h3 { margin:10px 0; }

    .contact { background:#eaf7ed; padding:50px; text-align:center; font-size:20px; }
    footer { background:#27ae60; padding:10px; text-align:center; color:#fff; margin-top:20px; }
    button { padding:10px 20px; border:none; background:#2ecc71; color:white; font-size:18px; border-radius:8px; cursor:pointer; }
    button:hover{ background:#27ae60; }
  </style>
</head>
<body>

<header>Fresh Milk Dairy</header>
<nav>
  <a href="#home">Home</a>
  <a href="#products">Products</a>
  <a href="#contact">Contact</a>
</nav>

<div class="hero" id="home">Pure & Fresh Milk Delivered Daily!</div>

<section class="section" id="products">
  <h2>Our Products</h2>
  <p>100% Pure & Hygienic Milk - Direct from Farm</p>

  <div class="products">
    <div class="card">
      <img src="cow_milk.jpg" alt="Cow Milk">
      <h3>Cow Milk</h3>
      <p>Fresh & Pure | ₹80 / Litre</p>
      <button>Order Now</button>
    </div>

    <div class="card">
      <img src="buffalo_milk.jpg" alt="Buffalo Milk">
      <h3>Buffalo Milk</h3>
      <p>Thick & Creamy | ₹80 / Litre</p>
      <button>Order Now</button>
    </div>
  </div>
</section>

<section class="contact" id="contact">
  <h2>Contact us</h2>
  <p>Fresh Milk Dairy<br>Vivek Vihar Colony, Karauli</p>
  <p>Phone: <b>7878756724</b></p>
  <button>Call Now</button>
</section>

<footer>© 2025 Fresh Milk Dairy – All Rights Reserved</footer>
</body>
</html>


