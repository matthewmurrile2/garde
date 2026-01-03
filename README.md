<!DOCTYPE html>
<html lang="en">
<head>
    <!-- PayPal SDK is loaded dynamically in the script section -->
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="Gardemart - Your go-to store for rare Pokémon cards and sealed products.">
        <!--
            Optional: when hosting this page on static hosting (TinyHost) and the backend elsewhere,
            set this to your backend base URL, e.g. https://api.yourdomain.com
        -->
        <meta name="api-base" content="">
    <link rel="icon" href="data:image/svg+xml,<svg xmlns='http://www.w3.org/2000/svg' viewBox='0 0 100 100'><text y='.9em' font-size='90'>🛒</text></svg>">
    <title>Gardemart | Rare Pokémon Cards & Sealed Products</title>
    

    <style>
        body {
            --primary: #ff69b4;
            --primary-hover: #ff1493;
            --bg-body: #fff0f5;
            --bg-card: #ffffff;
            --text-main: #333333;
            --text-muted: #888888;
            --accent: #87ceeb;
            --price: #ff4500;
            --transition: all 0.3s cubic-bezier(0.4, 0, 0.2, 1);
            --border-radius: 25px;
            background-color: var(--bg-body);
            color: var(--text-main);
            font-family: "Times New Roman", Times, serif;
            margin: 0;
            min-height: 100vh;
            transition: background-color 0.3s ease;
        }

        :focus-visible {
            outline: 3px solid var(--accent);
            outline-offset: 3px;
        }

        body.cart-open {
            overflow: hidden;
        }

        body.dark-mode {
            --bg-body: #0f111a;
            --bg-card: #1c1f2b;
            --text-main: #ffffff;
            --text-muted: #a0a0a0;
            --accent: #006188;
            --price: #00ff88;
        }

        header {
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            padding: 1rem 5%;
            display: flex;
            justify-content: space-between;
            align-items: center;
            box-shadow: 0 4px 12px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 1000;
            border-radius: 0 0 var(--border-radius) var(--border-radius);
        }

        header h1 { margin: 0; font-size: 1.5rem; letter-spacing: 2px; color: white; }

        .hero {
            background: linear-gradient(135deg, var(--primary) 0%, var(--accent) 100%);
            color: white;
            text-align: center;
            padding: 4rem 2rem;
            margin-bottom: 2rem;
            border-radius: var(--border-radius);
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
        }

        .cart-trigger {
            background: white;
            color: var(--primary);
            border: none;
            padding: 10px 20px;
            border-radius: 50px;
            font-weight: bold;
            cursor: pointer;
            transition: var(--transition);
        }

        .cart-close {
            align-self: flex-end;
            background: none;
            border: none;
            font-size: 1.5rem;
            cursor: pointer;
            color: var(--text-main);
        }

        .cart-remove {
            background: none;
            border: none;
            color: red;
            cursor: pointer;
            padding: 0 6px;
        }

        .nav-controls {
            display: flex;
            gap: 12px;
            justify-content: center;
            padding: 2rem 1rem;
            flex-wrap: wrap;
        }

        .btn-filter {
            background: var(--bg-card);
            color: var(--text-main);
            border: 2px solid var(--accent);
            padding: 8px 20px;
            border-radius: 20px;
            cursor: pointer;
        }

        .btn-filter.active { background: var(--accent); color: #fff; }

        .container {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 30px;
            max-width: 1200px;
            margin: 0 auto 50px;
            padding: 0 20px;
        }

        .card {
            background: var(--bg-card);
            border-radius: var(--border-radius);
            padding: 24px;
            border: 2px solid rgba(255,255,255,0.5);
            box-shadow: 0 8px 20px rgba(0,0,0,0.1);
            display: flex;
            flex-direction: column;
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .card:hover { transform: translateY(-8px) rotate(1deg); }

        .img-container {
            background: rgba(128, 128, 128, 0.05);
            border-radius: 20px;
            height: 220px;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-bottom: 20px;
            border: 2px solid var(--accent);
        }

        .img-container img { width: 160px; height: 160px; object-fit: contain; }

        .price-row { display: flex; justify-content: space-between; align-items: center; margin-top: auto; }
        .price { color: var(--price); font-weight: 800; font-size: 1.4rem; }

        .btn-add {
            background: linear-gradient(135deg, var(--primary), var(--accent));
            color: white;
            border: none;
            padding: 10px 18px;
            border-radius: 20px;
            font-weight: bold;
            cursor: pointer;
        }

        #cartSidebar {
            position: fixed;
            top: 0;
            right: -400px;
            width: 380px;
            height: 100vh;
            height: 100dvh;
            background: var(--bg-card);
            box-shadow: -10px 0 30px rgba(0,0,0,0.5);
            z-index: 2000;
            transition: right 0.4s ease;
            display: flex;
            flex-direction: column;
            padding: 30px;
            box-sizing: border-box;
            color: var(--text-main);
            overflow-y: auto;
            -webkit-overflow-scrolling: touch;
            overscroll-behavior: contain;
            padding-bottom: calc(30px + env(safe-area-inset-bottom));
        }

        #cartSidebar.open { right: 0; }
        .cart-items-list { flex-grow: 0; overflow: visible; margin-top: 20px; }
        .cart-item { display: flex; justify-content: space-between; padding: 10px 0; border-bottom: 1px solid rgba(128,128,128,0.2); }
    </style>
</head>
<body id="mainBody">

<header>
    <h1>GARDEMART 🛒✨</h1>
    <button id="cartButton" class="cart-trigger" type="button" onclick="toggleCart()" aria-controls="cartSidebar" aria-expanded="false">
        🛒 Cart (<span id="cartCount">0</span>)
    </button>
</header>

<div id="cartSidebar" role="dialog" aria-modal="true" aria-label="Shopping cart" tabindex="-1">
    <button class="cart-close" type="button" onclick="toggleCart()" aria-label="Close cart">✕</button>
    <h2>Your Cart</h2>
    <div class="cart-items-list" id="cartList"></div>
    <div style="margin-top: 20px; border-top: 1px solid #ccc; padding-top: 20px;">
        <h3>Total: $<span id="cartTotal">0.00</span></h3>
        <div id="paypal-button-container" style="margin-top: 16px;"></div>
        <div id="paypal-status" style="margin-top: 12px; font-size: 0.9rem; color: var(--text-muted);"></div>
    </div>
</div>

<div class="hero">
    <h2>Welcome to Gardemart 🛍️✨</h2>
    <p>Discover rare Pokémon cards and sealed products. 🌟</p>
</div>

<div class="nav-controls">
    <button class="btn-filter" type="button" onclick="toggleMode()">🌙 Dark Mode</button>
    <button class="btn-filter active" type="button" onclick="filterItems('all', this)">All</button>
    <button class="btn-filter" type="button" onclick="filterItems('sealed product', this)">Sealed Product</button>
    <button class="btn-filter" type="button" onclick="filterItems('graded', this)">Graded</button>
    <button class="btn-filter" type="button" onclick="filterItems('singles', this)">Singles</button>
</div>

<div class="container" id="productGrid">
    <div class="card" data-cat="sealed product">
        <div class="img-container">
            <img src="https://placehold.co/160x160?text=Sealed+Product" alt="Sealed Item" loading="lazy" decoding="async" width="160" height="160">
        </div>
        <span style="color:var(--accent); font-size: 0.7rem; text-transform: uppercase; font-weight: bold;">Sealed Product</span>
        <h3 style="margin: 5px 0;">Booster Box</h3>
        <p style="color:var(--text-muted); font-size: 0.9rem;">Factory Sealed.</p>
        <div class="price-row">
            <span class="price">$100.00</span>
            <button class="btn-add" type="button" onclick="addToCart('Booster Box', 100.00)">Add +</button>
        </div>
    </div>
</div>

<script>
    // Product Grids
    const grid = document.getElementById('productGrid');
    // Sealed Products Example Data
    const sealedProducts = [
        { name: 'Phantasmal Booster Box', img: 'https://th.bing.com/th/id/OIP.rXh1IV39ZPkWv4LsWHWcWgHaHa?w=200&h=200&c=7&r=0&o=7&pid=1.7&rm=3', desc: '6 booster packs', price: 40.00, stock: 1 },
        { name: 'Lost Origin Elite Trainer Box', img: 'https://th.bing.com/th/id/OIP.4N3QzkZ0WHXvJ2Ot-HrlgAHaHa?w=195&h=195&c=7&r=0&o=7&pid=1.7&rm=3', desc: '8 booster packs(facory sealed)', price: 120, stock: 1 },
        { name: 'Single Phantasmal Pack', img: 'https://th.bing.com/th/id/OIP.v6sfyuuXfC1csov2hbXynAHaHa?w=200&h=200&c=7&r=0&o=7&pid=1.7&rm=3', desc: 'booster pack with 10 cards', price: 6.50, stock: 1 },
        { name: 'Mega Battle Deck—Mega Diancie ex', img: 'https://archives.bulbagarden.net/media/upload/thumb/f/fa/Mega_Battle_Deck_Mega_Diancie_ex_box_art.jpg/270px-Mega_Battle_Deck_Mega_Diancie_ex_box_art.jpg', desc: '', price: 15.00, stock: 1 },
    ];
    // Singles Example Data
    const singlesProducts = [
        { name: 'Pikachu', img: 'https://commondatastorage.googleapis.com/images.pricecharting.com/8759ff2a3879304cd32c48caa8f4dedc126432cd1a3c3b22ea9d7dc4c399db5f/1600.jpg', desc: 'promo #88.', price: 15.00, stock: 2 },
        { name: 'Ionos Killowattrel', img: 'https://tcgplayer-cdn.tcgplayer.com/product/623590_in_1000x1000.jpg', desc: '163/159 JTG', price: 4.50, stock: 1 },
        { name: 'Keldeo', img: 'https://th.bing.com/th/id/OIP.NmErwpoWaiVsTnEebVu8TgHaKV?w=186&h=260&c=7&r=0&o=7&pid=1.7&rm=3', desc: '159/086 WHT', price: 2.50, stock: 1 },
        { name: 'Jynx EX', img: 'data:image/webp;base64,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', desc: '191/165 MEWSSW', price: 5.00, stock: 1 },
        { name: 'Galarian Articuno', img: 'https://tcgplayer-cdn.tcgplayer.com/product/488271_in_1000x1000.jpg', desc: 'SWSH282', price: 4.00, stock: 1 },
        { name: 'Caretaker', img: 'https://th.bing.com/th/id/OIP.mQPXPd2kTNwZ7LEDh3FvVQHaKW?w=186&h=260&c=7&r=0&o=7&pid=1.7&rm=3', desc: '203/167 TWIM', price: 1.00, stock: 1 },
        { name: 'Yanmega EX', img: 'https://th.bing.com/th/id/OIP.YkWkkWvyopikcFEeNhFiTAHaKS?w=186&h=258&c=7&r=0&o=7&pid=1.7&rm=3', desc: '003/182 DRI', price: 1.50, stock: 3 },
        { name: 'Alcremie EX', img: 'data:image/webp;base64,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', desc: '075/159 JTG', price: 1.00, stock: 2},
        { name: 'Amoonguss EX', img: 'https://th.bing.com/th/id/OIP.xj4lO4OwYJJyYY84KF9WGgHaKT?w=186&h=259&c=7&r=0&o=7&pid=1.7&rm=3', desc: '011/159 JTG', price:  1.00, stock: 4 },
        { name: 'Mega Diancie EX', img: 'https://th.bing.com/th/id/OIP.yPoptTzrlal48gN1AxLq4wHaKV?w=186&h=260&c=7&r=0&o=7&pid=1.7&rm=3', desc: '041/094 PFL', price: 1.00, stock: 2 },
        { name: 'Stevens Metagross EX', img: 'https://th.bing.com/th/id/OIF.iRMTXEd0DpY0ojjjMqZzTw?w=186&h=258&c=7&r=0&o=7&pid=1.7&rm=3', desc: '145/182 DRI', price: 1.00, stock: 1 },
        { name: 'Bouffalant EX', img: 'https://th.bing.com/th/id/OIP.oBeu1_4EBmn3fkzX3nmqEAFrH0?w=186&h=256&c=7&r=0&o=7&pid=1.7&rm=3', desc: '077/086 WHT', price: .25, stock: 1 },
        { name: 'Mega Lucario EX', img: 'https://th.bing.com/th/id/OIP.a7H8SQ80PjF7kY_9XXh2vgAAAA?w=186&h=259&c=7&r=0&o=7&pid=1.7&rm=3', desc: '077/132 MEG', price: 1.00, stock: 2 },
        { name: 'Espeon EX', img: 'https://th.bing.com/th/id/OIP.BMmE3aIbPpo_a8wrhTQMZwHaKT?w=186&h=259&c=7&r=0&o=7&pid=1.7&rm=3', desc: '034/131 PRE', price: 3.00, stock: 1 },
        { name: 'Sinistea', img: 'https://product-images.tcgplayer.com/526638.jpg', desc: 'promo #062', price: .50, stock: 2 },
        { name: 'Cottonee', img: 'https://i.ebayimg.com/images/g/KDcAAeSwagNpHCjn/s-l1600.jpg', desc: 'promo #018', price: .20, stock: 4 },
        { name: 'Whimsicott', img: 'https://pkmncards.com/wp-content/uploads/mebsp_en_019_std.jpg', desc: 'promo #19', price: .25, stock: 2 },
        { name: 'Aipom (JP)', img: 'https://tcgplayer-cdn.tcgplayer.com/product/566035_in_800x800.jpg', desc: 'sv4M', price: 4.50, stock: 1 },
        { name: 'Nidokin (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10012097.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '174/165', price: 5.00, stock: 1 },
        { name: 'Braviary (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10028725.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '157/086', price: 5.00, stock: 1 },
        { name: 'Heatmor (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10028669.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '101/086', price: 4.37, stock: 1 },
        { name: 'Timburr (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10028523.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '131/086', price: 4.75, stock: 1 },
        { name: 'Boldor (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10028694.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '126/086', price: 5.00, stock: 1 },
        { name: 'Snorlax (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10012104.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '181/165', price: 10.00, stock: 1 },
        { name: 'Quaxwell (CN)', img: 'https://public.getcollectr.com/public-assets/products/product_10027397.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '0608/08', price: .47, stock: 1 },
        { name: 'Cetitan EX', img: 'https://th.bing.com/th/id/OIP.Ua4G_pYsMDSfNuypUr-UhgHaKS?w=134&h=186&c=7&r=0&o=7&pid=1.7&rm=3', desc: '065/182 DRI', price: .47, stock: 1 },
        { name: 'Litwick (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10028492.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '100/086', price: 6.59, stock: 1 },
        { name: 'Machoke (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10012100.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '177/165', price: 4.50, stock: 1 },
        { name: 'Shuckle', img: 'https://public.getcollectr.com/public-assets/products/product_654475.jpg?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '136/132', price: 4.00, stock: 1 },
        { name: 'Shiinotic (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10016259.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '066/064', price: 4.00, stock: 1 },
        { name: 'Castform Sunny Form (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10016260.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '131/086', price: 6.39, stock: 1 },
        { name: 'Bruxish (JP)', img: 'https://public.getcollectr.com/public-assets/products/product_10016261.png?optimizer=image&format=webp&width=1200&quality=80&strip=metadata', desc: '068/064', price: 2.00, stock: 1 },
        { name: 'Pack of 50 random bulk', img: 'https://th.bing.com/th/id/OIP.5YQu5kI5VI1EPV-28H_gYgHaHs?w=167&h=180&c=7&r=0&o=7&pid=1.7&rm=3', desc: 'Random Pack of 50 Bulk', price: 5, stock: 10 },
        { name: 'pack of 100 random bulk', img: 'https://th.bing.com/th/id/OIP.dFT8UuCVu5KSqro3SvviSQHaHa?w=189&h=189&c=7&r=0&o=7&pid=1.7&rm=3', desc: 'Random Pack of 100 Bulk', price: 10, stock: 12 },
    ];

    // Graded Example Data (7 items)
    const gradedProducts = [
        { name: 'Mimikyu EX (CGC Gem Mint 10)', img: 'https://ccg-imaging-cgc-tradingcards-production.s3.amazonaws.com/17550980-1201-4152-bddc-e96c3ac115fa/TN_CAR6073559-202_OBV.jpg', desc: '', price: 22.00, stock: 1 },
        { name: 'Feraligatr (CGC Gem Mint 10)', img: 'https://ccg-imaging-cgc-tradingcards-production.s3.amazonaws.com/17509390-63df-45ed-9414-141ee6510040/TN_CAR6060961-226_OBV.jpg', desc: '', price: 25.00, stock: 1 },
        { name: 'Lugia EX (CGC Gem Mint 10)', img: 'https://ccg-imaging-cgc-tradingcards-production.s3.amazonaws.com/17376644-989e-422d-be9f-f8a120108335/TN_CAR6022715-240_OBV.jpg', desc: '', price: 30.00, stock: 1 },
        { name: 'Veluza (CGC NM, Mint 8)', img: 'https://ccg-imaging-cgc-tradingcards-production.s3.amazonaws.com/17489644-42cc-4d12-9435-3827c6237ccc/TN_CAR6044526-081_OBV.jpg', desc: '', price: 15.00, stock: 1 },
        { name: 'Morpeko V-UNION (CGC Gem Mint 10)', img: 'https://ccg-imaging-cgc-tradingcards-production.s3.amazonaws.com/17550340-80a4-45f4-b8b5-6d81e05ce10c/TN_CAR6072351-131_OBV.jpg', desc: '', price: 20.00, stock: 1 },
        { name: 'Rotom (PSA 9)', img: 'https://d1htnxwo4o0jhw.cloudfront.net/cert/184669302/small/lslZ5xIa8UqUoU7ctfFxsw.jpg', desc: '', price: 15.00, stock: 1 },
        { name: 'Ns reshiram (PSA 8)', img: 'https://d1htnxwo4o0jhw.cloudfront.net/cert/184669301/small/f5gBLoOU-0W418qIswXeuA.jpg', desc: '', price: 10.00, stock: 1 },
    ];
    function renderProducts(category = 'all') {
        grid.innerHTML = '';
        if (category === 'all' || category === 'sealed product') {
            sealedProducts.forEach((product, idx) => {
                grid.innerHTML += `
                <div class="card" data-cat="sealed product">
                    <div class="img-container">
                        <img src="${product.img}" alt="${product.name}" loading="lazy" decoding="async" width="160" height="160">
                    </div>
                    <span style="color:var(--accent); font-size: 0.7rem; text-transform: uppercase; font-weight: bold;">Sealed Product</span>
                    <h3 style="margin: 5px 0;">${product.name}</h3>
                    <p style="color:var(--text-muted); font-size: 0.9rem;">${product.desc}</p>
                    <div class="price-row">
                        <span class="price">$${product.price.toFixed(2)}</span>
                        <span class="stock" style="margin-left:10px; color:var(--text-muted); font-size:0.85rem;">Stock: ${product.stock}</span>
                        ${product.stock > 0
                            ? `<button class=\"btn-add\" type=\"button\" onclick=\"addToCartSealed(${idx})\">Add +</button>`
                            : `<button class=\"btn-add\" disabled style=\"background: #ccc; cursor: not-allowed;\">Out of Stock</button>`}
                    </div>
                </div>`;
            });
        }
        if (category === 'all' || category === 'graded') {
            gradedProducts.forEach((product, idx) => {
                grid.innerHTML += `
                <div class="card" data-cat="graded">
                    <div class="img-container">
                        <img src="${product.img}" alt="${product.name}" loading="lazy" decoding="async" width="160" height="160">
                    </div>
                    <span style="color:var(--accent); font-size: 0.7rem; text-transform: uppercase; font-weight: bold;">Graded</span>
                    <h3 style="margin: 5px 0;">${product.name}</h3>
                    <p style="color:var(--text-muted); font-size: 0.9rem;">${product.desc}</p>
                    <div class="price-row">
                        <span class="price">$${product.price.toFixed(2)}</span>
                        <span class="stock" style="margin-left:10px; color:var(--text-muted); font-size:0.85rem;">Stock: ${product.stock}</span>
                        ${product.stock > 0
                            ? `<button class=\"btn-add\" type=\"button\" onclick=\"addToCartGraded(${idx})\">Add +</button>`
                            : `<button class=\"btn-add\" disabled style=\"background: #ccc; cursor: not-allowed;\">Out of Stock</button>`}
                    </div>
                </div>`;
            });
        }

        if (category === 'all' || category === 'singles') {
            singlesProducts.forEach((product, idx) => {
                grid.innerHTML += `
                <div class="card" data-cat="singles">
                    <div class="img-container">
                        <img src="${product.img}" alt="${product.name}" loading="lazy" decoding="async" width="160" height="160">
                    </div>
                    <span style="color:var(--accent); font-size: 0.7rem; text-transform: uppercase; font-weight: bold;">Singles</span>
                    <h3 style="margin: 5px 0;">${product.name}</h3>
                    <p style="color:var(--text-muted); font-size: 0.9rem;">${product.desc}</p>
                    <div class="price-row">
                        <span class="price">$${product.price.toFixed(2)}</span>
                        <span class="stock" style="margin-left:10px; color:var(--text-muted); font-size:0.85rem;">Stock: ${product.stock}</span>
                        ${product.stock > 0
                            ? `<button class=\"btn-add\" type=\"button\" onclick=\"addToCart('${product.name}', ${product.price}, ${idx})\">Add +</button>`
                            : `<button class=\"btn-add\" disabled style=\"background: #ccc; cursor: not-allowed;\">Out of Stock</button>`}
                    </div>
                </div>`;
            });
        }
    }
    renderProducts();
    

    let cart = [];

    function getInCartQty(type, idx) {
        if (typeof idx !== 'number') return 0;
        return cart.reduce((count, item) => {
            if (item && item.type === type && item.idx === idx) return count + 1;
            return count;
        }, 0);
    }

    function canAddToCart(type, idx, stock) {
        if (typeof idx !== 'number') return false;
        const inCartQty = getInCartQty(type, idx);
        return (stock - inCartQty) > 0;
    }

    function toggleMode() {
        document.body.classList.toggle('dark-mode');
    }

    const cartSidebar = document.getElementById('cartSidebar');
    const cartButton = document.getElementById('cartButton');
    let lastFocusedEl = null;

    function setCartOpen(isOpen) {
        cartSidebar.classList.toggle('open', isOpen);
        document.body.classList.toggle('cart-open', isOpen);
        cartButton?.setAttribute('aria-expanded', String(isOpen));

        if (isOpen) {
            lastFocusedEl = document.activeElement;
            const focusable = cartSidebar.querySelector('button, [href], input, select, textarea, [tabindex]:not([tabindex="-1"])');
            (focusable || cartSidebar).focus?.();
        } else {
            if (lastFocusedEl && typeof lastFocusedEl.focus === 'function') lastFocusedEl.focus();
            lastFocusedEl = null;
        }
    }

    function toggleCart() {
        const willOpen = !cartSidebar.classList.contains('open');
        setCartOpen(willOpen);
    }

    document.addEventListener('keydown', (e) => {
        if (e.key === 'Escape' && cartSidebar.classList.contains('open')) {
            e.preventDefault();
            setCartOpen(false);
        }
    });

    function addToCart(name, price, idx) {
        if (typeof idx === 'number' && canAddToCart('singles', idx, singlesProducts[idx].stock)) {
            cart.push({name, price, type: 'singles', idx});
            updateCartUI();
            renderProducts(currentCategory);
        }
    }
    function addToCartSealed(idx) {
        if (canAddToCart('sealed', idx, sealedProducts[idx].stock)) {
            cart.push({name: sealedProducts[idx].name, price: sealedProducts[idx].price, type: 'sealed', idx});
            updateCartUI();
            renderProducts(currentCategory);
        }
    }

    function addToCartGraded(idx) {
        if (canAddToCart('graded', idx, gradedProducts[idx].stock)) {
            cart.push({name: gradedProducts[idx].name, price: gradedProducts[idx].price, type: 'graded', idx});
            updateCartUI();
            renderProducts(currentCategory);
        }
    }

    // Fixed: Function moved outside updateCartUI so it can be called by the buttons
    function removeFromCart(idx) {
        cart.splice(idx, 1);
        updateCartUI();
        renderProducts(currentCategory);
    }

    function finalizePurchaseAndClearCart() {
        // Decrement stock only when payment succeeds.
        for (const item of cart) {
            if (!item || typeof item.idx !== 'number') continue;
            if (item.type === 'singles' && singlesProducts[item.idx]) {
                singlesProducts[item.idx].stock = Math.max(0, singlesProducts[item.idx].stock - 1);
            } else if (item.type === 'sealed' && sealedProducts[item.idx]) {
                sealedProducts[item.idx].stock = Math.max(0, sealedProducts[item.idx].stock - 1);
            } else if (item.type === 'graded' && gradedProducts[item.idx]) {
                gradedProducts[item.idx].stock = Math.max(0, gradedProducts[item.idx].stock - 1);
            }
        }

        cart = [];
        updateCartUI();
        renderProducts(currentCategory);
    }

    function updateCartUI() {
        document.getElementById('cartCount').innerText = cart.length;
        const list = document.getElementById('cartList');
        list.innerHTML = '';
        let total = 0;
        cart.forEach((item, idx) => {
            total += item.price;
            list.innerHTML += `<div class="cart-item"><span>${item.name}</span><span>$${item.price.toFixed(2)}</span> <button class="cart-remove" type="button" onclick="removeFromCart(${idx})">remove</button></div>`;
        });
        document.getElementById('cartTotal').innerText = total.toFixed(2);
    }

    let currentCategory = 'all';
    function filterItems(category, btn) {
        document.querySelectorAll('.btn-filter').forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        currentCategory = category;
        renderProducts(category);
    }

    // PayPal Checkout integration (client-side)
    // IMPORTANT: For a real store, don't trust browser totals.
    // This page now asks the local Express server for the PayPal client id,
    // and asks the server to create/capture orders (so totals are validated server-side).
    const paypalStatus = document.getElementById('paypal-status');

    // If you host the HTML on TinyHost and the API on a separate domain,
    // put the backend URL in the meta tag: <meta name="api-base" content="https://api.example.com">
    const API_BASE = (() => {
        const meta = document.querySelector('meta[name="api-base"]');
        const v = (meta?.content || '').trim();
        return v ? v.replace(/\/+$/, '') : '';
    })();

    function apiUrl(pathname) {
        if (!pathname.startsWith('/')) throw new Error('apiUrl expects a leading /');
        return API_BASE ? `${API_BASE}${pathname}` : pathname;
    }

    function buildCheckoutItemsFromCart() {
        // Aggregate cart array into quantities for server validation
        const counts = new Map();
        for (const item of cart) {
            if (!item || typeof item.idx !== 'number' || !item.type) continue;
            const key = `${item.type}:${item.idx}`;
            const prev = counts.get(key) || { type: item.type, idx: item.idx, qty: 0 };
            prev.qty += 1;
            counts.set(key, prev);
        }
        return Array.from(counts.values());
    }

    async function apiJson(url, body) {
        const res = await fetch(apiUrl(url), {
            method: 'POST',
            headers: { 'Content-Type': 'application/json' },
            body: JSON.stringify(body)
        });
        const data = await res.json().catch(() => ({}));
        if (!res.ok) {
            const msg = data?.error || data?.details || `HTTP ${res.status}`;
            throw new Error(msg);
        }
        return data;
    }

    function loadPayPalSdk() {
        return new Promise((resolve, reject) => {
            if (window.paypal) return resolve();
            (async () => {
                try {
                    const cfgRes = await fetch(apiUrl('/api/paypal-client-id'));
                    const cfg = await cfgRes.json().catch(() => ({}));
                    if (!cfgRes.ok || !cfg?.clientId) {
                        throw new Error('PayPal is not configured on the server. Set PAYPAL_CLIENT_ID/SECRET in server/.env');
                    }
                    const script = document.createElement('script');
                    script.src = `https://www.paypal.com/sdk/js?client-id=${encodeURIComponent(cfg.clientId)}&currency=USD&intent=capture`;
                    script.onload = () => resolve();
                    script.onerror = () => reject(new Error('Failed to load PayPal SDK'));
                    document.head.appendChild(script);
                } catch (e) {
                    reject(e);
                }
            })();
        });
    }

    async function initPayPalButtons() {
        try {
            await loadPayPalSdk();
            window.paypal.Buttons({
                createOrder: (data, actions) => {
                    const items = buildCheckoutItemsFromCart();
                    if (!items.length) {
                        throw new Error('Your cart is empty. Add items before checking out.');
                    }
                    // Server computes/validates total from catalog
                    return apiJson('/api/paypal/create-order', { items }).then(r => r.id);
                },
                onApprove: async (data, actions) => {
                    paypalStatus.textContent = 'Processing PayPal payment…';
                    paypalStatus.style.color = 'var(--text-muted)';
                    const orderID = data?.orderID;
                    const result = await apiJson('/api/paypal/capture-order', { orderID });

                    const captureId = result?.captureId;
                    const orderId = result?.orderId;
                    const name = result?.payerName || 'there';

                    finalizePurchaseAndClearCart();

                    const idText = captureId ? `Transaction ID: ${captureId}` : (orderId ? `Order ID: ${orderId}` : '');
                    paypalStatus.style.whiteSpace = 'pre-line';
                    paypalStatus.textContent = idText
                        ? `Payment completed. Thanks, ${name}!
${idText}`
                        : `Payment completed. Thanks, ${name}!`;
                    paypalStatus.style.color = 'green';
                },
                onError: (err) => {
                    paypalStatus.textContent = 'PayPal error: ' + (err?.message || String(err));
                    paypalStatus.style.color = 'red';
                }
            }).render('#paypal-button-container');
        } catch (e) {
            paypalStatus.textContent = 'PayPal is not configured: ' + e.message;
            paypalStatus.style.color = 'red';
        }
    }

    initPayPalButtons();
</script>

</body>
</html>
