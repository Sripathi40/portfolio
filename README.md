<!DOCTYPE html>
<html lang="en">
<head>

  <title>Movo - Book Your Ride</title>
  <style>
    body {
      margin: 0;
      font-family: Arial, sans-serif;
      background-color: #986969;
      color: #333;
    }

    header {
      background-color: #ffffff;
      padding: 15px 30px;
      text-align: center;
    }

    .logo {
      font-size: 32px;
      font-weight: bold;
      background: linear-gradient(90deg, #ff4081, #00c853);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent; 
      display: inline-block;
      margin-bottom: 10px;
      
    }

    nav a {
      margin: 0 15px;
      text-decoration: none;
      color: #555;
    }

    .hero {
      padding: 50px 20px;
      text-align: center;
      background-color: #eee;
    }

    .hero input {
      padding: 12px;
      margin: 10px;
      width: 250px;
    }

    .hero button {
      padding: 14px 30px;
      background-color: #00c853;
      color: white;
      border: none;
      border-radius: 5px;
      cursor: pointer;
    }

    .services {
      padding: 40px 20px;
      text-align: center;
    }

    .services h2 {
      margin-bottom: 20px;
    }

    .services .service-list {
      display: flex;
      justify-content: center;
      gap: 20px;
      flex-wrap: wrap;
    }

    .services .service-item {
      padding: 20px;
      background: white;
      border-radius: 10px;
      box-shadow: 0 2px 6px rgba(0,0,0,0.1);
      width: 150px;
    }

    .section {
      padding: 40px 20px;
      text-align: center;
    }

    .black-footer {
      background-color: #000;
      color: white;
      padding: 30px 20px;
      text-align: center;
    }

    .black-footer .social-icons img {
      width: 24px;
      margin: 0 10px;
      vertical-align: middle;
    }

    .footer-links {
      padding: 20px;
      text-align: center;
      background: #111;
      color: #ccc;
    }

    .footer-links a {
      margin: 0 10px;
      color: #ccc;
      text-decoration: none;
    }
  </style>
</head>
<body>
  <header>
    <div class="logo">Movo</div>
    <nav>
      <a href="#">Contact Us</a>
      <a href="#">Help</a>
      <a href="#">Safety</a>
    </nav>
  </header>

  <section class="hero">
    <input type="text" placeholder="Enter Pickup Location">
    <input type="text" placeholder="Enter Drop Location">
    <br>
    <button>Book Ride</button>
  </section>

  <section class="services">
    <h2>Our Services</h2>
    <div class="service-list">
      <div class="service-item">Bike</div>
      <div class="service-item">Auto</div>
      <div class="service-item">Car</div>
      <div class="service-item">Car Premium</div>
    </div>
  </section>

  <section class="section">
    <h2>Get Quick Rides, Low Fares</h2>
    <p>We offer fast, reliable rides at affordable prices for everyone, everywhere.</p>
  </section>

  <section class="section">
    <h2>Flexible Hours, High Earnings</h2>
    <p>Drive with Movo and earn on your schedule. Start earning today!</p>
  </section>

  <section class="section">
    <h2>Travel Safely with Movo</h2>
    <p>Your safety is our priority. All rides are tracked and verified for a secure journey.</p>
  </section>

  <section class="section">
    <h2>Download the Movo App</h2>
    <p>Get the app from the Okay Store and enjoy easy booking, real-time tracking, and more!</p>
  </section>

  <div class="black-footer">
    <p>Download App from Okay Store</p>
    <div class="social-icons">
      <img src="twitter-icon.png" alt="Twitter">
      <img src="whatsapp-icon.png" alt="WhatsApp">
      <img src="instagram-icon.png" alt="Instagram">
    </div>
  </div>

  <div class="footer-links">
    <a href="#">Home</a>
    <a href="#">About</a>
    <a href="#">Careers</a>
    <a href="#">Privacy Policy</a>
    <a href="#">Blog</a>
  </div>
</body>
</html>
