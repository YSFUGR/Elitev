<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Ev Dekorasyon | Vitrin Sitesi</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Poppins', sans-serif; background: #fafafa; color: #333; }

    header {
      background: #fff;
      padding: 20px 50px;
      display: flex; justify-content: space-between; align-items: center;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
    }

    header h1 { color: #444; }
    nav a { margin: 0 15px; text-decoration: none; color: #555; font-weight: 500; }
    nav a:hover { color: #000; }

    .hero {
      background: url('https://images.unsplash.com/photo-1600585154340-be6161a56a0c') center/cover;
      color: white;
      height: 70vh;
      display: flex; flex-direction: column; justify-content: center; align-items: center;
      text-align: center;
    }
    .hero h2 { font-size: 3em; margin-bottom: 10px; }
    .hero p { font-size: 1.2em; max-width: 600px; }

    section { padding: 60px 50px; }
    h2.section-title { text-align: center; margin-bottom: 40px; font-size: 2em; }

    .products {
      display: grid; grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }

    .product {
      background: #fff;
      border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      overflow: hidden;
      transition: transform 0.3s;
    }
    .product:hover { transform: translateY(-5px); }
    .product img { width: 100%; height: 250px; object-fit: cover; }
    .product-info { padding: 20px; text-align: center; }
    .product-info h3 { margin-bottom: 10px; }
    .product-info p { color: #666; }
    .price { color: #b8860b; font-weight: bold; }

    .contact {
      background: #fff;
      padding: 40px;
      border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      max-width: 600px;
      margin: 0 auto;
      text-align: center;
    }

    footer {
      background: #333; color: #fff;
      text-align: center; padding: 20px;
      margin-top: 40px;
    }
  </style>
</head>
<body>
  <header>
    <h1>EvDekor</h1>
    <nav>
      <a href="#home">Ana Sayfa</a>
      <a href="#products">Ürünler</a>
      <a href="#contact">İletişim</a>
    </nav>
  </header>

  <section id="home" class="hero">
    <h2>Evine Şıklık Kat</h2>
    <p>Modern, doğal ve sıcak dekorasyon ürünleriyle yaşam alanını güzelleştir.</p>
  </section>

  <section id="products">
    <h2 class="section-title">Popüler Ürünler</h2>
    <div class="products">
      <div class="product">
        <img src="https://images.unsplash.com/photo-1616628188599-84b94f6c3778" alt="">
        <div class="product-info">
          <h3>Ahşap Masa Lambası</h3>
          <p class="price">₺450</p>
        </div>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1582719478250-c89cae4dc85b" alt="">
        <div class="product-info">
          <h3>Seramik Vazo</h3>
          <p class="price">₺250</p>
        </div>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1505691938895-1758d7feb511" alt="">
        <div class="product-info">
          <h3>Dekoratif Ayna</h3>
          <p class="price">₺700</p>
        </div>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1598300056393-e9b8f6f4d0c6" alt="">
        <div class="product-info">
          <h3>Doğal Ahşap Raf</h3>
          <p class="price">₺380</p>
        </div>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1600585154356-596af9009f97" alt="">
        <div class="product-info">
          <h3>Keten Yastık Takımı</h3>
          <p class="price">₺290</p>
        </div>
      </div>
      <div class="product">
        <img src="https://images.unsplash.com/photo-1616627569401-f42d9b0798a4" alt="">
        <div class="product-info">
          <h3>Bambu Saksı</h3>
          <p class="price">₺320</p>
        </div>
      </div>
    </div>
  </section>

  <section id="contact">
    <h2 class="section-title">İletişim</h2>
    <div class="contact">
      <p>Bizimle iletişime geçmek için e-posta gönder:</p>
      <p><strong>iletisim@evdekor.com</strong></p>
      <p>veya Instagram’da bizi takip et: <strong>@evdekor</strong></p>
    </div>
  </section>

  <footer>
    <p>© 2025 EvDekor | Tüm hakları saklıdır.</p>
  </footer>
</body>
</html>
