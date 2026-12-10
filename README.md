
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <meta name="description" content="Discover HIDENTITY LUXE FASHION. Premium streetwear, designer T-shirts and denim. Made in Nigeria.">
  <title>HIDENTITY LUXE FASHION | Official Store</title>

  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }

    html { scroll-behavior: smooth; }

    body {
      background: #fff;
      color: #111;
      font-family: Arial, Helvetica, sans-serif;
    }

    a { color: inherit; text-decoration: none; }

    header {
      background: #080808;
      color: white;
      padding: 18px 7%;
      display: flex;
      justify-content: space-between;
      align-items: center;
      gap: 20px;
    }

    .logo img { width: 145px; max-height: 65px; object-fit: contain; }

    nav { display: flex; gap: 28px; font-size: 12px; letter-spacing: 1.5px; }
    nav a:hover { color: #aaa; }

    .hero {
      min-height: 570px;
      background: #171717 url("hidentity-campaign.webp") center 40% / cover no-repeat;
      color: white;
      display: flex;
      align-items: end;
      padding: 70px 8%;
      position: relative;
    }

    .hero::before {
      content: "";
      position: absolute;
      inset: 0;
      background: linear-gradient(0deg, rgba(0,0,0,.8), transparent 85%);
    }

    .hero-content { position: relative; max-width: 650px; }

    .eyebrow {
      font-size: 11px;
      letter-spacing: 4px;
      margin-bottom: 18px;
    }

    .hero h1 {
      font-size: clamp(48px, 9vw, 100px);
      line-height: .9;
      letter-spacing: -5px;
      font-weight: 900;
    }

    .hero p {
      margin: 22px 0;
      font-size: 13px;
      letter-spacing: 2px;
    }

    .btn {
      display: inline-block;
      background: white;
      color: black;
      padding: 16px 28px;
      font-size: 11px;
      font-weight: bold;
      letter-spacing: 2px;
      transition: .2s;
    }

    .btn:hover { background: #ccc; }

    .section { padding: 85px 7%; }

    .section-heading {
      display: flex;
      justify-content: space-between;
      align-items: end;
      margin-bottom: 35px;
      gap: 15px;
    }

    .section-heading h2 {
      font-size: clamp(30px, 5vw, 48px);
      letter-spacing: -2px;
    }

    .section-heading p {
      font-size: 11px;
      letter-spacing: 2px;
      color: #777;
    }

    .products {
      display: grid;
      grid-template-columns: repeat(2, minmax(0, 1fr));
      gap: 25px;
    }

    .product-image {
      background: #f2f2f2;
      overflow: hidden;
      aspect-ratio: 4 / 5;
    }

    .product-image img {
      width: 100%;
      height: 100%;
      object-fit: cover;
      transition: transform .5s;
    }

    .product-card:hover .product-image img { transform: scale(1.04); }

    .product-info { padding: 18px 0; }

    .product-info h3 {
      font-size: 16px;
      margin-bottom: 9px;
      text-transform: uppercase;
    }

    .price { font-size: 15px; font-weight: bold; }

    .sizes {
      color: #777;
      font-size: 12px;
      margin: 9px 0 16px;
    }

    .order {
      display: inline-block;
      background: #080808;
      color: white;
      padding: 13px 20px;
      font-size: 10px;
      letter-spacing: 1.5px;
      font-weight: bold;
    }

    .order:hover { background: #444; }

    .campaign {
      background: #101010;
      color: white;
      display: grid;
      grid-template-columns: 1fr 1fr;
      align-items: center;
    }

    .campaign img { width: 100%; height: 100%; object-fit: cover; }

    .campaign-copy { padding: 60px 12%; }

    .campaign-copy h2 {
      font-size: clamp(35px, 5vw, 65px);
      line-height: .95;
      margin: 18px 0;
    }

    .campaign-copy p {
      color: #bbb;
      line-height: 1.8;
      font-size: 14px;
      margin-bottom: 25px;
    }

    .about { text-align: center; background: #f4f4f4; }

    .about h2 {
      font-size: clamp(35px, 6vw, 65px);
      margin-bottom: 20px;
    }

    .about p {
      max-width: 650px;
      margin: auto;
      color: #555;
      line-height: 1.9;
      font-size: 14px;
    }

    footer {
      background: #080808;
      color: white;
      padding: 55px 7% 25px;
      text-align: center;
    }

    footer h2 { letter-spacing: 4px; font-size: 24px; }
    footer p { color: #aaa; font-size: 12px; margin: 15px 0; }
    footer .footer-link { display: inline-block; margin: 12px; font-size: 12px; }

    .copyright {
      border-top: 1px solid #333;
      padding-top: 22px;
      margin-top: 30px;
    }

    @media (max-width: 650px) {
      header { padding: 15px 5%; }
      .logo img { width: 110px; }
      nav { gap: 13px; font-size: 10px; }
      .hero { min-height: 490px; padding: 45px 6%; }
      .hero h1 { letter-spacing: -3px; }
      .section { padding: 60px 5%; }
      .products { gap: 13px; }
      .product-info h3 { font-size: 13px; line-height: 1.4; }
      .product-info { padding-top: 12px; }
      .order { padding: 12px 10px; font-size: 9px; }
      .campaign { grid-template-columns: 1fr; }
      .campaign img { max-height: 440px; }
      .campaign-copy { padding: 45px 7%; }
    }
  </style>
</head>

<body>

<header>
  <a class="logo" href="#home">
    <img src="hidentity-logo.webp" alt="HIDENTITY logo">
  </a>

  <nav>
    <a href="#home">HOME</a>
    <a href="#shop">SHOP</a>
    <a href="#about">ABOUT</a>
  </nav>
</header>

<section class="hero" id="home">
  <div class="hero-content">
    <div class="eyebrow">HIDENTITY LUXE FASHION</div>
    <h1>PROTECTION<br>& EXPRESSION.</h1>
    <p>STREETWEAR WITHOUT LIMITS.</p>
    <a class="btn" href="#shop">SHOP COLLECTION</a>
  </div>
</section>

<section class="section" id="shop">
  <div class="section-heading">
    <div>
      <p>THE HIDENTITY COLLECTION</p>
      <h2>NEW ARRIVALS.</h2>
    </div>
  </div>

  <div class="products">

    <article class="product-card">
      <div class="product-image">
        <img src="hidentity-stripped-tee.webp"
             alt="Hidentity Stripped Tee">
      </div>
      <div class="product-info">
        <h3>Hidentity Stripped Tee</h3>
        <div class="price">₦20,000</div>
        <p class="sizes">Available sizes: L, XL, XXL</p>
        <a class="order"
           href="https://wa.me/2348083094092?text=Hello%20HIDENTITY%2C%20I%20want%20to%20order%20the%20Hidentity%20Stripped%20Tee%20for%20N20%2C000."
           target="_blank" rel="noopener">
          ORDER ON WHATSAPP
        </a>
      </div>
    </article>

    <article class="product-card">
      <div class="product-image">
        <img src="hidentity-stoned-denim-jeans.webp"
             alt="Hidentity Stoned Denim Jeans">
      </div>
      <div class="product-info">
        <h3>Hidentity Stoned Denim Jeans</h3>
        <div class="price">₦30,000</div>
        <p class="sizes">Waist sizes: 30, 32, 34, 36, 38</p>
        <a class="order"
           href="https://wa.me/2348083094092?text=Hello%20HIDENTITY%2C%20I%20want%20to%20order%20the%20Hidentity%20Stoned%20Denim%20Jeans%20for%20N30%2C000."
           target="_blank" rel="noopener">
          ORDER ON WHATSAPP
        </a>
      </div>
    </article>

  </div>
</section>

<section class="campaign">
  <img src="hidentity-campaign.webp" alt="HIDENTITY streetwear campaign">
  <div class="campaign-copy">
    <div class="eyebrow">HIDENTITY WORLDWIDE</div>
    <h2>MORE THAN<br>FASHION.</h2>
    <p>
      Style is identity. HIDENTITY represents individuality,
      confidence and self-expression through streetwear.
      Made in Nigeria.
    </p>
    <a class="btn" href="#shop">EXPLORE COLLECTION</a>
  </div>
</section>

<section class="section about" id="about">
  <p>OUR IDENTITY</p>
  <h2>WEAR YOUR IDENTITY.</h2>
  <p>
    HIDENTITY LUXE FASHION is a streetwear brand focused on
    distinctive style, bold expression and contemporary fashion.
    Discover our collection and express yourself.
  </p>
</section>

<footer>
  <h2>HIDENTITY</h2>
  <p>HIDENTITY LUXE FASHION</p>
  <p>WORLDWIDE — MADE IN NIGERIA</p>

  <a class="footer-link"
     href="https://wa.me/2348083094092"
     target="_blank" rel="noopener">
    CONTACT / WHATSAPP
  </a>

  <div class="copyright">
    <p>© 2026 HIDENTITY. ALL RIGHTS RESERVED.</p>
  </div>
</footer>

</body>
</html>
