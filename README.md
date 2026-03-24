# Ayoubparfum
موقع بيع العطور 
<!DOCTYPE html>
<html lang="ar" dir="rtl">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>أيوب Parfum - عطور ربع 150DH توصيل مجاني</title>
    <link href="https://fonts.googleapis.com/css2?family=Cairo:wght@300;400;600;700&display=swap" rel="stylesheet">
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        body {
            font-family: 'Cairo', sans-serif;
            line-height: 1.6;
            color: #333;
            overflow-x: hidden;
        }
        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }
        /* Header */
        header {
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 50%, #0f3460 100%);
            color: white;
            padding: 1rem 0;
            position: fixed;
            width: 100%;
            top: 0;
            z-index: 1000;
            box-shadow: 0 2px 10px rgba(0,0,0,0.3);
        }
        nav {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        .logo {
            display: flex;
            align-items: center;
            font-size: 1.8rem;
            font-weight: 700;
            color: #ffd700;
            text-decoration: none;
        }
        .logo-icon {
            width: 50px;
            height: 50px;
            background: linear-gradient(45deg, #ffd700, #ffed4e);
            border-radius: 50%;
            display: flex;
            align-items: center;
            justify-content: center;
            margin-left: 10px;
            font-size: 1.5rem;
            color: #1a1a2e;
            box-shadow: 0 5px 20px rgba(255,215,0,0.5);
        }
        .phone {
            background: linear-gradient(45deg, #ffd700, #ffed4e);
            color: #1a1a2e;
            padding: 15px 30px;
            border-radius: 50px;
            font-weight: 700;
            font-size: 1.2rem;
            text-decoration: none;
            transition: all 0.3s;
            box-shadow: 0 5px 20px rgba(255,215,0,0.4);
            display: flex;
            align-items: center;
            gap: 10px;
        }
        .phone:hover {
            transform: translateY(-3px);
            box-shadow: 0 8px 25px rgba(255,215,0,0.6);
        }
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(0,0,0,0.75), rgba(0,0,0,0.75)), url('https://images.unsplash.com/photo-1571771894821-ce9b6c119a0f?ixlib=rb-4.0.3&auto=format&fit=crop&w=2070&q=80');
            background-size: cover;
            background-position: center;
            height: 100vh;
            display: flex;
            align-items: center;
            text-align: center;
            color: white;
            margin-top: 80px;
        }
        .hero-content h1 {
            font-size: 4rem;
            margin-bottom: 1.5rem;
            text-shadow: 3px 3px 6px rgba(0,0,0,0.8);
            background: linear-gradient(45deg, #ffd700, #fff);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
        }
        .hero-content .offer {
            font-size: 2rem;
            background: linear-gradient(45deg, #ffd700, #ffed4e);
            color: #1a1a2e;
            padding: 15px 30px;
            border-radius: 50px;
            display: inline-block;
            margin-bottom: 2rem;
            font-weight: 700;
            box-shadow: 0 10px 30px rgba(255,215,0,0.5);
        }
        .cta-btn {
            background: linear-gradient(45deg, #ffd700, #ffed4e);
            color: #1a1a2e;
            padding: 20px 50px;
            font-size: 1.4rem;
            border: none;
            border-radius: 50px;
            font-weight: 700;
            cursor: pointer;
            transition: all 0.3s;
            text-decoration: none;
            display: inline-block;
            box-shadow: 0 10px 30px rgba(255,215,0,0.4);
        }
        .cta-btn:hover {
            transform: scale(1.05);
            box-shadow: 0 15px 40px rgba(255,215,0,0.6);
        }
        /* Products Section */
        .products {
            padding: 120px 0;
            background: #f8f9fa;
        }
        .section-title {
            text-align: center;
            font-size: 3rem;
            margin-bottom: 4rem;
            color: #1a1a2e;
            position: relative;
        }
        .section-title::after {
            content: '';
            width: 100px;
            height: 4px;
            background: linear-gradient(45deg, #ffd700, #ffed4e);
            position: absolute;
            bottom: -10px;
            right: 50%;
            transform: translateX(50%);
            border-radius: 2px;
        }
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
            gap: 40px;
        }
        .product-card {
            background: white;
            border-radius: 25px;
            overflow: hidden;
            box-shadow: 0 15px 50px rgba(0,0,0,0.1);
            transition: all 0.4s;
            text-align: center;
            padding: 30px;
            position: relative;
            border: 3px solid transparent;
        }
        .product-card:hover {
            transform: translateY(-20px);
            box-shadow: 0 30px 80px rgba(0,0,0,0.25);
            border-color: #ffd700;
        }
        .product-img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            border-radius: 20px;
            margin-bottom: 25px;
            transition: transform 0.4s;
        }
        .product-card:hover .product-img {
            transform: scale(1.08);
        }
        .product-title {
            font-size: 1.5rem;
            color: #1a1a2e;
            margin-bottom: 15px;
            font-weight: 700;
        }
        .product-price {
            font-size: 2.5rem;
            background: linear-gradient(45deg, #ffd700, #ffed4e);
            color: #1a1a2e;
            font-weight: 800;
            padding: 15px 30px;
            border-radius: 50px;
            margin-bottom: 20px;
            display: inline-block;
            box-shadow: 0 8px 25px rgba(255,215,0,0.4);
        }
        .duration {
            color: #28a745;
            font-size: 1.2rem;
            font-weight: 700;
            margin-bottom: 25px;
            text-shadow: 1px 1px 2px rgba(0,0,0,0.1);
        }
        .delivery {
            color: #17a2b8;
            font-size: 1.1rem;
            margin-bottom: 20px;
            font-weight: 600;
        }
        /* Contact Section */
        .contact {
            padding: 120px 0;
            background: linear-gradient(135deg, #1a1a2e 0%, #16213e 100%);
            color: white;
            text-align: center;
        }
        .phone-big {
            font-size: 4rem;
            background: linear-gradient(45deg, #ffd700, #ffed4e);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
            background-clip: text;
            display: inline-block;
            margin: 30px 0;
            text-decoration: none;
            font-weight: 800;
        }
        /* Responsive */
        @media (max-width: 768px) {
            .hero-content h1 { font-size: 2.8rem; }
            .hero-content .offer { font-size: 1.5rem; }
            .section-title { font-size: 2.2rem; }
            .phone-big { font-size: 3rem; }
        }
        /* WhatsApp */
        .whatsapp-float {
            position: fixed;
            width: 70px;
            height: 70px;
            bottom: 30px;
            left: 30px;
            background: linear-gradient(45deg, #25d366, #128c7e);
            color: #FFF;
            border-radius: 50px;
            text-align: center;
            font-size: 35px;
            box-shadow: 0 5px 20px rgba(37,211,102,0.5);
            z-index: 100;
            animation: whatsapp-blink 2s infinite;
            transition: all 0.3s;
        }
        .whatsapp-float:hover {
            transform: scale(1.15);
            box-shadow: 0 8px 30px rgba(37,211,102,0.7);
        }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <nav class="container">
            <a href="#" class="logo">
                <div class="logo-icon">
                    <i class="fas fa-crown"></i>
                </div>
                أيوب Parfum
            </a>
            <a href="tel:0625571732" class="phone">
                <i class="fas fa-phone"></i>
                0625571732
            </a>
        </nav>
    </header>

    <!-- Hero Section -->
    <section class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>أيوب Parfum</h1>
                <div class="offer">
                    <i class="fas fa-star"></i> عطور ربع 150DH فقط <i class="fas fa-star"></i>
                </div>
                <p>توصيل مجاني لجميع أنحاء المغرب</p>
                <a href="tel:0625571732" class="cta-btn">
                    <i class="fas fa-phone"></i> اطلب الآن 0625571732
                </a>
            </div>
        </div>
    </section>

    <!-- Products Section -->
    <section class="products">
        <div class="container">
            <h2 class="section-title">أجود الروائح المتوفرة</h2>
            <div class="products-grid">
                <!-- Strong You Inesly -->
                <div class="product-card">
                    <img src="https://m.media-amazon.com/images/I/71k+9z8zJ+L._AC_SL1500_.jpg" alt="Strong You Inesly" class="product-img">
                    <h3 class="product-title">Strong You Inesly</h3>
                    <div class="product-price">150 DH</div>
                    <div class="duration"><i class="fas fa-clock"></i> 48 ساعة ثبات</div>
                    <div class="delivery"><i class="fas fa-truck"></i> توصيل مجاني</div>
                    <a href="tel:0625571732" class="cta-btn">اطلب الآن</a>
                </div>

                <!-- Dior Sauvage -->
                <div class="product-card">
                    <img src="https://m.media-amazon.com/images/I/71p+3Qe5+JL._AC_SL1500_.jpg" alt="Dior Sauvage" class="product-img">
                    <h3 class="product-title">Dior Sauvage</h3>
                    <div class="product-price">150 DH</div>
                    <div class="duration"><i class="fas fa-clock"></i> 48 ساعة ثبات</div>
                    <div class="delivery"><i class="fas fa-truck"></i> توصيل مجاني</div>
                    <a href="tel:0625571732" class="cta-btn">اطلب الآن</a>
                </div>

                <!-- Bleu de Chanel -->
                <div class="product-card">
                    <img src="https://m.media-amazon.com/images/I/81X+Z0H7R+L._AC_SL1500_.jpg" alt="Bleu de Chanel" class="product-img">
                    <h3 class="product-title">Bleu de Chanel</h3>
                    <div class="product-price">150 DH</div>
                    <div class="duration"><i class="fas fa-clock"></i> 48 ساعة ثبات</div>
                    <div class="delivery"><i class="fas fa-truck"></i> توصيل مجاني</div>
                    <a href="tel:0625571732" class="cta-btn">اطلب الآن</a>
                </div>

                <!-- Versace Eros -->
                <div class="product-card">
                    <img src="https://m.media-amazon.com/images/I/81Y+9z8zJ+L._AC_SL1500_.jpg" alt="Versace Eros" class="product-img">
                    <h3 class="product-title">Versace Eros</h3>
                    <div class="product-price">150 DH</div>
                    <div class="duration"><i class="fas fa-clock"></i> 48 ساعة ثبات</div>
                    <div class="delivery"><i class="fas fa-truck"></i> توصيل مجاني</div>
                    <a href="tel:0625571732" class="cta-btn">اطلب الآن</a>
                </div>

                <!-- Tom Ford -->
                <div class="product-card">
                    <img src="https://m.media-amazon.com/images/I/71Y+9z8zJ+L._AC_SL1500_.jpg" alt="Tom Ford" class="product-img">
                    <h3 class="product-title">Tom Ford Oud Wood</h3>
                    <div class="product-price">150 DH</div>
                    <div class="duration"><i class="fas fa-clock"></i> 48 ساعة ثبات</div>
                    <div class="delivery"><i class="fas fa-truck"></i> توصيل مجاني</div>
                    <a href="tel:0625571732" class="cta-btn">اطلب الآن</a>
                </div>

                <!-- Creed Aventus -->
                <div class="product-card">
                    <img src="https://m.media-amazon.com/images/I/81X+Z0H7R+L._AC_SL1500_.jpg" alt="Creed Aventus" class="product-img">
                    <h3 class="product-title">Creed Aventus</h3>
                    <div class="product-price">150 DH</div>
                    <div class="duration"><i class="fas fa-clock"></i> 48 ساعة ثبات</div>
                    <div class="delivery"><i class="fas fa-truck"></i> توصيل مجاني</div>
                    <a href="tel:0625571732" class="cta-btn">اطلب الآن</a>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section class="contact">
        <div class="container">
            <h2 class="section-title" style="color: white;">اطلب عطرك المفضل الآن</h2>
            <a href="tel:0625571732" class="phone-big">0625571732</a>
            <p style="font-size: 1.5rem;">
                <i class="fas fa-shipping-fast"></i> توصيل مجاني لكل المغرب 
                <span style="color: #ffd700;">| </span>
                <i class="fas fa-money-bill-wave"></i> دفع عند الاستلام
            </p>
        </div>
    </section>

    <!-- Footer -->
    <footer style="background: #1a1a2e; color: white; text-align: center; padding: 40px 0;">
        <div class="container">
            <div style="font-size: 1.3rem; margin-bottom: 20px;">
                <i class="fas fa-crown"></i> أيوب Parfum
            </div>
            <p>عطور ربع 150DH - توصيل مجاني لجميع أنحاء المغرب | 48 ساعة ثبات مضمون</p>
        </div>
    </footer>

    <!-- WhatsApp Float Button -->
    <a href="https://wa.me/212625571732" class="whatsapp-float" target="_blank" title="واتساب أيوب Parfum">
        <i class="fab fa-whatsapp"></i>
    </a>

    <script>
        // Phone click animation
        document.querySelectorAll('a[href^="tel:"]').forEach(link => {
            link.addEventListener('click', function(e) {
                e.preventDefault();
                window.location.href = 'tel:0625571732';
                this.style.transform = 'scale(0.95)';
                setTimeout(() => {
                    this.style.transform = '';
                }, 200);
            });
        });

        // Scroll animations
        window.addEventListener('scroll',
