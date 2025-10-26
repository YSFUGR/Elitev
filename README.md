<!DOCTYPE html>
<html lang="tr">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Elitev | Ev Dekorasyon</title>
  <style>
    * { margin: 0; padding: 0; box-sizing: border-box; }
    body { font-family: 'Poppins', sans-serif; background: #fafafa; color: #333; }

    header {
      background: #fff;
      padding: 20px 40px;
      display: flex;
      justify-content: space-between;
      align-items: center;
      box-shadow: 0 2px 5px rgba(0,0,0,0.1);
      position: sticky; top: 0; z-index: 1000;
    }
    header h1 { color: #444; font-size: 1.6em; }
    nav a {
      margin-left: 20px;
      text-decoration: none;
      color: #555;
      font-weight: 500;
      transition: 0.2s;
    }
    nav a:hover { color: #000; }

    .hero {
      background: url('https://images.unsplash.com/photo-1600585154340-be6161a56a0c') center/cover;
      height: 60vh;
      display: flex;
      align-items: center;
      justify-content: center;
      flex-direction: column;
      color: white;
      text-align: center;
    }
    .hero h2 { font-size: 3em; }
    .hero p { font-size: 1.2em; margin-top: 10px; }

    section { padding: 60px 40px; }
    h2.section-title { text-align: center; margin-bottom: 40px; font-size: 2em; }

    .products {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
      gap: 20px;
    }
    .product {
      background: #fff;
      border-radius: 10px;
      overflow: hidden;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      transition: transform 0.3s;
    }
    .product:hover { transform: translateY(-5px); }
    .product img { width: 100%; height: 250px; object-fit: cover; }
    .product-info { padding: 20px; text-align: center; }
    .product-info h3 { margin-bottom: 10px; }
    .price { color: #b8860b; font-weight: bold; }
    .add-btn {
      margin-top: 10px;
      background: #b8860b;
      color: white;
      border: none;
      padding: 10px 15px;
      border-radius: 5px;
      cursor: pointer;
      transition: 0.3s;
    }
    .add-btn:hover { background: #a37a0a; }

    /* Sepet Bölümü */
    #cart {
      max-width: 800px;
      margin: 0 auto;
      background: #fff;
      border-radius: 10px;
      box-shadow: 0 2px 10px rgba(0,0,0,0.1);
      padding: 20px;
    }
    #cart table { width: 100%; border-collapse: collapse; }
    #cart th, #cart td {
      padding: 12px;
      text-align: center;
      border-bottom: 1px solid #eee;
    }
    #cart tfoot td { font-weight: bold; }

    footer {
      background: #333;
      color: white;
      text-align: center;
      padding: 20px;
      margin-top: 50px;
    }
  </style>
</head>
<body>

  <header>
    <h1>Elitev</h1>
    <nav>
      <a href="#home">Ana Sayfa</a>
      <a href="#products">Ürünler</a>
      <a href="#cart-section">Sepet</a>
    </nav>

