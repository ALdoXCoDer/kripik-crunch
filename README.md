
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <meta name="description" content="KRIPIK CRUNCH - Keripik singkong renyah tanpa bahan pengawet dengan 3 varian rasa favorit: Original, Balado Pedas, dan Keju Gurih.">
    <title>KRIPIK CRUNCH | Keripik Singkong Renyah & Tanpa Pengawet</title>
    
    <!-- Google Fonts: Playfair Display untuk kesan premium/hangat & Plus Jakarta Sans untuk keterbacaan modern -->
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,600;0,700;0,800;1,600&family=Plus+Jakarta+Sans:wght@400;500;600;700;800&display=swap" rel="stylesheet">

    <style>
        /* ==========================================================================
           1. VARIABEL WARNA & RESET DASAR (PALET MERAH TUA, MARUN, KREM, EMAS)
           ========================================================================== */
        :root {
            --color-maroon-dark: #4A0A0B;
            --color-maroon: #6B0F11;
            --color-red-deep: #8C1619;
            --color-cream-light: #FDF9F3;
            --color-cream: #F6EDE0;
            --color-cream-dark: #EADBC8;
            --color-gold: #D4AF37;
            --color-gold-light: #E8C75A;
            --color-gold-dark: #B38E22;
            --color-text-dark: #2C1212;
            --color-text-muted: #664C4C;
            --color-white: #FFFFFF;
            --color-whatsapp: #25D366;
            --color-whatsapp-dark: #1EBE5D;

            --font-heading: 'Playfair Display', Georgia, serif;
            --font-body: 'Plus Jakarta Sans', -apple-system, BlinkMacSystemFont, sans-serif;

            --shadow-sm: 0 4px 12px rgba(74, 10, 11, 0.06);
            --shadow-md: 0 10px 28px rgba(74, 10, 11, 0.12);
            --shadow-lg: 0 20px 45px rgba(74, 10, 11, 0.18);
            --shadow-gold: 0 10px 25px rgba(212, 175, 55, 0.28);

            --radius-sm: 10px;
            --radius-md: 16px;
            --radius-lg: 24px;
            --radius-full: 9999px;

            --transition: all 0.32s cubic-bezier(0.25, 0.8, 0.25, 1);
        }

        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        html {
            scroll-behavior: smooth;
            font-size: 16px;
        }

        body {
            font-family: var(--font-body);
            background-color: var(--color-cream-light);
            color: var(--color-text-dark);
            line-height: 1.65;
            overflow-x: hidden;
        }

        img {
            max-width: 100%;
            display: block;
        }

        a {
            text-decoration: none;
            color: inherit;
        }

        ul {
            list-style: none;
        }

        .container {
            width: 100%;
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 1.25rem;
        }

        section {
            padding: 5.5rem 0;
            position: relative;
        }

        /* ==========================================================================
           2. TIPOGRAFI & KOMPONEN UMUM
           ========================================================================== */
        .section-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: rgba(212, 175, 55, 0.16);
            color: var(--color-maroon);
            border: 1px solid rgba(212, 175, 55, 0.45);
            padding: 0.4rem 1rem;
            border-radius: var(--radius-full);
            font-size: 0.85rem;
            font-weight: 700;
            letter-spacing: 0.04em;
            text-transform: uppercase;
            margin-bottom: 1rem;
        }

        .section-header {
            text-align: center;
            max-width: 680px;
            margin: 0 auto 3.5rem;
        }

        .section-title {
            font-family: var(--font-heading);
            font-size: clamp(2rem, 4vw, 2.85rem);
            font-weight: 800;
            color: var(--color-maroon-dark);
            line-height: 1.2;
            margin-bottom: 1rem;
        }

        .section-title span {
            color: var(--color-red-deep);
            position: relative;
        }

        .section-subtitle {
            color: var(--color-text-muted);
            font-size: 1.05rem;
        }

        /* Tombol Utama */
        .btn {
            display: inline-flex;
            align-items: center;
            justify-content: center;
            gap: 0.6rem;
            padding: 0.9rem 1.75rem;
            border-radius: var(--radius-full);
            font-weight: 700;
            font-size: 0.98rem;
            cursor: pointer;
            transition: var(--transition);
            border: 2px solid transparent;
            text-align: center;
        }

        .btn-gold {
            background: linear-gradient(135deg, var(--color-gold-light), var(--color-gold));
            color: var(--color-maroon-dark);
            box-shadow: var(--shadow-gold);
        }

        .btn-gold:hover {
            transform: translateY(-3px);
            box-shadow: 0 14px 30px rgba(212, 175, 55, 0.42);
            background: linear-gradient(135deg, #F2D675, var(--color-gold-light));
        }

        .btn-maroon {
            background: linear-gradient(135deg, var(--color-red-deep), var(--color-maroon-dark));
            color: var(--color-cream-light);
            box-shadow: var(--shadow-md);
        }

        .btn-maroon:hover {
            transform: translateY(-3px);
            box-shadow: var(--shadow-lg);
            border-color: var(--color-gold);
        }

        .btn-outline-cream {
            background: rgba(253, 249, 243, 0.08);
            color: var(--color-cream-light);
            border-color: rgba(212, 175, 55, 0.6);
            backdrop-filter: blur(6px);
        }

        .btn-outline-cream:hover {
            background: var(--color-cream-light);
            color: var(--color-maroon-dark);
            border-color: var(--color-cream-light);
            transform: translateY(-3px);
        }

        .btn-wa {
            background: linear-gradient(135deg, var(--color-whatsapp), var(--color-whatsapp-dark));
            color: #FFFFFF;
            box-shadow: 0 8px 20px rgba(37, 211, 102, 0.3);
        }

        .btn-wa:hover {
            transform: translateY(-2px);
            box-shadow: 0 12px 26px rgba(37, 211, 102, 0.45);
        }

        /* ==========================================================================
           3. NAVBAR RESPONSIF
           ========================================================================== */
        .navbar {
            position: fixed;
            top: 0;
            left: 0;
            width: 100%;
            z-index: 1000;
            background: rgba(74, 10, 11, 0.94);
            backdrop-filter: blur(12px);
            border-bottom: 1px solid rgba(212, 175, 55, 0.25);
            transition: var(--transition);
        }

        .navbar.scrolled {
            background: rgba(74, 10, 11, 0.98);
            box-shadow: 0 8px 25px rgba(0, 0, 0, 0.25);
            padding: 0.15rem 0;
        }

        .nav-container {
            display: flex;
            align-items: center;
            justify-content: space-between;
            height: 76px;
        }

        .brand-logo {
            display: flex;
            align-items: center;
            gap: 0.7rem;
            color: var(--color-cream-light);
        }

        .brand-icon {
            width: 42px;
            height: 42px;
            background: linear-gradient(135deg, var(--color-gold-light), var(--color-gold));
            border-radius: 12px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: var(--color-maroon-dark);
            box-shadow: 0 4px 12px rgba(212, 175, 55, 0.35);
            transform: rotate(-4deg);
            transition: var(--transition);
        }

        .brand-logo:hover .brand-icon {
            transform: rotate(0deg) scale(1.05);
        }

        .brand-text {
            display: flex;
            flex-direction: column;
            line-height: 1.1;
        }

        .brand-name {
            font-family: var(--font-heading);
            font-weight: 800;
            font-size: 1.35rem;
            letter-spacing: 0.03em;
            color: var(--color-gold-light);
        }

        .brand-tagline {
            font-size: 0.7rem;
            letter-spacing: 0.12em;
            text-transform: uppercase;
            color: var(--color-cream-dark);
            opacity: 0.85;
        }

        .nav-menu {
            display: flex;
            align-items: center;
            gap: 2rem;
        }

        .nav-link {
            color: var(--color-cream-light);
            font-weight: 500;
            font-size: 0.95rem;
            position: relative;
            padding: 0.35rem 0;
            transition: var(--transition);
        }

        .nav-link::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 0;
            width: 0;
            height: 2px;
            background: var(--color-gold);
            transition: var(--transition);
        }

        .nav-link:hover,
        .nav-link.active {
            color: var(--color-gold-light);
        }

        .nav-link:hover::after,
        .nav-link.active::after {
            width: 100%;
        }

        .nav-actions {
            display: flex;
            align-items: center;
            gap: 1rem;
        }

        .nav-cta {
            padding: 0.6rem 1.25rem;
            font-size: 0.88rem;
        }

        .hamburger {
            display: none;
            flex-direction: column;
            gap: 5px;
            background: none;
            border: none;
            cursor: pointer;
            padding: 0.5rem;
        }

        .hamburger span {
            width: 26px;
            height: 2.5px;
            background-color: var(--color-gold-light);
            border-radius: 3px;
            transition: var(--transition);
        }

        /* ==========================================================================
           4. HERO SECTION
           ========================================================================== */
        .hero {
            padding-top: 8.5rem;
            padding-bottom: 6rem;
            background: radial-gradient(circle at 80% 25%, #8C1619 0%, #5E0C0E 48%, #3B0708 100%);
            color: var(--color-cream-light);
            position: relative;
            overflow: hidden;
        }

        /* Aksen Pola Dekoratif Latar */
        .hero::before {
            content: '';
            position: absolute;
            top: -120px;
            right: -120px;
            width: 460px;
            height: 460px;
            border-radius: 50%;
            background: radial-gradient(circle, rgba(212, 175, 55, 0.16) 0%, transparent 70%);
            pointer-events: none;
        }

        .hero::after {
            content: '';
            position: absolute;
            bottom: -2px;
            left: 0;
            width: 100%;
            height: 60px;
            background: var(--color-cream-light);
            clip-path: ellipse(55% 100% at 50% 100%);
        }

        .hero-grid {
            display: grid;
            grid-template-columns: 1.1fr 0.9fr;
            gap: 3.5rem;
            align-items: center;
            position: relative;
            z-index: 2;
        }

        .hero-badge {
            display: inline-flex;
            align-items: center;
            gap: 0.5rem;
            background: rgba(212, 175, 55, 0.15);
            border: 1px solid rgba(212, 175, 55, 0.5);
            color: var(--color-gold-light);
            padding: 0.45rem 1.1rem;
            border-radius: var(--radius-full);
            font-size: 0.85rem;
            font-weight: 700;
            margin-bottom: 1.35rem;
        }

        .hero-title {
            font-family: var(--font-heading);
            font-size: clamp(2.4rem, 5vw, 3.8rem);
            font-weight: 800;
            line-height: 1.14;
            margin-bottom: 1.35rem;
            color: var(--color-cream-light);
        }

        .hero-title span {
            color: var(--color-gold-light);
            display: inline-block;
        }

        .hero-desc {
            font-size: 1.1rem;
            color: var(--color-cream-dark);
            margin-bottom: 2rem;
            max-width: 560px;
            opacity: 0.95;
        }

        .hero-buttons {
            display: flex;
            flex-wrap: wrap;
            gap: 1rem;
            margin-bottom: 2.5rem;
        }

        .hero-trust {
            display: flex;
            flex-wrap: wrap;
            gap: 1.75rem;
            padding-top: 1.5rem;
            border-top: 1px solid rgba(253, 249, 243, 0.15);
        }

        .trust-item {
            display: flex;
            align-items: center;
            gap: 0.65rem;
        }

        .trust-icon {
            width: 36px;
            height: 36px;
            border-radius: 50%;
            background: rgba(212, 175, 55, 0.2);
            color: var(--color-gold-light);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 800;
            font-size: 0.9rem;
        }

        .trust-text strong {
            display: block;
            font-size: 0.95rem;
            color: var(--color-cream-light);
        }

        .trust-text span {
            font-size: 0.8rem;
            color: var(--color-cream-dark);
            opacity: 0.8;
        }

        /* Visual Foto Produk Hero */
        .hero-visual {
            position: relative;
            display: flex;
            justify-content: center;
            align-items: center;
        }

        .hero-image-frame {
            position: relative;
            width: 100%;
            max-width: 470px;
            aspect-ratio: 4 / 4.2;
            border-radius: 32px;
            padding: 12px;
            background: linear-gradient(145deg, rgba(212, 175, 55, 0.65), rgba(212, 175, 55, 0.12));
            box-shadow: 0 25px 60px rgba(0, 0, 0, 0.45);
            animation: floatSlow 5s ease-in-out infinite;
        }

        .hero-image-inner {
            width: 100%;
            height: 100%;
            border-radius: 24px;
            overflow: hidden;
            position: relative;
            background: #2C0708;
        }

        .hero-image-inner img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.6s ease;
        }

        .hero-image-frame:hover .hero-image-inner img {
            transform: scale(1.05);
        }

        .floating-card {
            position: absolute;
            background: var(--color-cream-light);
            color: var(--color-maroon-dark);
            padding: 0.85rem 1.15rem;
            border-radius: var(--radius-md);
            box-shadow: 0 14px 30px rgba(0, 0, 0, 0.3);
            display: flex;
            align-items: center;
            gap: 0.75rem;
            border: 1.5px solid var(--color-gold);
            z-index: 3;
        }

        .floating-card.top-left {
            top: 22px;
            left: -24px;
            animation: floatReverse 4.5s ease-in-out infinite;
        }

        .floating-card.bottom-right {
            bottom: 28px;
            right: -20px;
            animation: floatSlow 4.8s ease-in-out infinite;
        }

        .floating-emoji {
            font-size: 1.65rem;
            line-height: 1;
        }

        .floating-info strong {
            display: block;
            font-size: 0.92rem;
            font-weight: 800;
            color: var(--color-maroon-dark);
        }

        .floating-info span {
            font-size: 0.78rem;
            color: var(--color-text-muted);
            font-weight: 600;
        }

        @keyframes floatSlow {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(-10px); }
        }

        @keyframes floatReverse {
            0%, 100% { transform: translateY(0); }
            50% { transform: translateY(8px); }
        }

        /* ==========================================================================
           5. KEUNGGULAN PRODUK
           ========================================================================== */
        .features {
            background-color: var(--color-cream-light);
        }

        .features-grid {
            display: grid;
            grid-template-columns: repeat(4, 1fr);
            gap: 1.5rem;
        }

        .feature-card {
            background: var(--color-white);
            border: 1px solid var(--color-cream-dark);
            border-radius: var(--radius-lg);
            padding: 2rem 1.5rem;
            text-align: center;
            box-shadow: var(--shadow-sm);
            transition: var(--transition);
            position: relative;
            overflow: hidden;
        }

        .feature-card::before {
            content: '';
            position: absolute;
            top: 0;
            left: 0;
            width: 100%;
            height: 4px;
            background: linear-gradient(90deg, var(--color-maroon), var(--color-gold));
            transform: scaleX(0);
            transition: var(--transition);
        }

        .feature-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-md);
            border-color: var(--color-gold);
        }

        .feature-card:hover::before {
            transform: scaleX(1);
        }

        .feature-icon-wrap {
            width: 68px;
            height: 68px;
            margin: 0 auto 1.35rem;
            border-radius: 20px;
            background: linear-gradient(135deg, rgba(107, 15, 17, 0.08), rgba(212, 175, 55, 0.18));
            color: var(--color-maroon);
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
        }

        .feature-card:hover .feature-icon-wrap {
            background: linear-gradient(135deg, var(--color-maroon), var(--color-red-deep));
            color: var(--color-gold-light);
            transform: rotate(-5deg) scale(1.06);
        }

        .feature-card h3 {
            font-family: var(--font-heading);
            font-size: 1.25rem;
            font-weight: 700;
            color: var(--color-maroon-dark);
            margin-bottom: 0.65rem;
        }

        .feature-card p {
            font-size: 0.92rem;
            color: var(--color-text-muted);
        }

        /* ==========================================================================
           6. PILIHAN PRODUK (3 VARIAN RASA)
           ========================================================================== */
        .products {
            background-color: var(--color-cream);
            position: relative;
        }

        .products-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 2rem;
        }

        .product-card {
            background: var(--color-white);
            border-radius: var(--radius-lg);
            overflow: hidden;
            border: 1.5px solid var(--color-cream-dark);
            box-shadow: var(--shadow-sm);
            transition: var(--transition);
            display: flex;
            flex-direction: column;
        }

        .product-card:hover {
            transform: translateY(-10px);
            box-shadow: var(--shadow-lg);
            border-color: var(--color-gold);
        }

        .product-img-box {
            position: relative;
            height: 245px;
            overflow: hidden;
            background: var(--color-maroon-dark);
        }

        .product-img-box img {
            width: 100%;
            height: 100%;
            object-fit: cover;
            transition: transform 0.55s ease;
        }

        .product-card:hover .product-img-box img {
            transform: scale(1.08);
        }

        .flavor-tag {
            position: absolute;
            top: 1rem;
            left: 1rem;
            padding: 0.38rem 0.95rem;
            border-radius: var(--radius-full);
            font-size: 0.78rem;
            font-weight: 800;
            letter-spacing: 0.03em;
            text-transform: uppercase;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
        }

        .tag-original {
            background: var(--color-cream-light);
            color: var(--color-maroon-dark);
            border: 1px solid var(--color-gold);
        }

        .tag-balado {
            background: #B91C1C;
            color: #FFFFFF;
        }

        .tag-keju {
            background: linear-gradient(135deg, var(--color-gold-light), var(--color-gold));
            color: var(--color-maroon-dark);
        }

        .weight-badge {
            position: absolute;
            bottom: 1rem;
            right: 1rem;
            background: rgba(44, 18, 18, 0.85);
            color: var(--color-cream-light);
            backdrop-filter: blur(4px);
            padding: 0.28rem 0.75rem;
            border-radius: var(--radius-full);
            font-size: 0.78rem;
            font-weight: 600;
        }

        .product-body {
            padding: 1.75rem;
            display: flex;
            flex-direction: column;
            flex-grow: 1;
        }

        .product-title {
            font-family: var(--font-heading);
            font-size: 1.45rem;
            font-weight: 800;
            color: var(--color-maroon-dark);
            margin-bottom: 0.5rem;
        }

        .product-desc {
            font-size: 0.93rem;
            color: var(--color-text-muted);
            margin-bottom: 1.35rem;
            flex-grow: 1;
        }

        .product-meta {
            display: flex;
            align-items: center;
            justify-content: space-between;
            padding-top: 1rem;
            border-top: 1px dashed var(--color-cream-dark);
            margin-bottom: 1.25rem;
        }

        .price-label {
            font-size: 0.78rem;
            color: var(--color-text-muted);
            display: block;
        }

        .price-value {
            font-size: 1.35rem;
            font-weight: 800;
            color: var(--color-maroon);
        }

        .spice-meter {
            font-size: 0.82rem;
            font-weight: 700;
            color: var(--color-maroon-dark);
            background: var(--color-cream);
            padding: 0.3rem 0.75rem;
            border-radius: var(--radius-full);
        }

        .product-btn {
            width: 100%;
        }

        /* ==========================================================================
           7. TENTANG KAMI / CERITA BRAND
           ========================================================================== */
        .about {
            background-color: var(--color-cream-light);
        }

        .about-grid {
            display: grid;
            grid-template-columns: 0.95fr 1.05fr;
            gap: 4rem;
            align-items: center;
        }

        .about-visual {
            position: relative;
        }

        .about-main-img {
            border-radius: var(--radius-lg);
            overflow: hidden;
            box-shadow: var(--shadow-lg);
            border: 4px solid var(--color-white);
            aspect-ratio: 4 / 4.3;
        }

        .about-main-img img {
            width: 100%;
            height: 100%;
            object-fit: cover;
        }

        .about-badge-box {
            position: absolute;
            bottom: -22px;
            right: -18px;
            background: linear-gradient(135deg, var(--color-maroon-dark), var(--color-red-deep));
            color: var(--color-cream-light);
            padding: 1.35rem 1.65rem;
            border-radius: var(--radius-md);
            border: 2px solid var(--color-gold);
            box-shadow: var(--shadow-lg);
            text-align: center;
        }

        .about-badge-box strong {
            display: block;
            font-family: var(--font-heading);
            font-size: 2rem;
            color: var(--color-gold-light);
            line-height: 1.1;
        }

        .about-badge-box span {
            font-size: 0.82rem;
            letter-spacing: 0.04em;
            text-transform: uppercase;
        }

        .about-content .section-title {
            text-align: left;
        }

        .about-text {
            color: var(--color-text-muted);
            margin-bottom: 1.2rem;
            font-size: 1.02rem;
        }

        .about-highlights {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 1rem;
            margin: 1.75rem 0 2rem;
        }

        .highlight-item {
            display: flex;
            align-items: flex-start;
            gap: 0.7rem;
            background: var(--color-white);
            padding: 0.9rem 1rem;
            border-radius: var(--radius-sm);
            border: 1px solid var(--color-cream-dark);
        }

        .highlight-check {
            width: 24px;
            height: 24px;
            border-radius: 50%;
            background: var(--color-gold);
            color: var(--color-maroon-dark);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 800;
            font-size: 0.8rem;
            flex-shrink: 0;
            margin-top: 2px;
        }

        .highlight-item span {
            font-size: 0.9rem;
            font-weight: 600;
            color: var(--color-maroon-dark);
        }

        /* ==========================================================================
           8. TESTIMONI PELANGGAN
           ========================================================================== */
        .testimonials {
            background: linear-gradient(180deg, var(--color-maroon-dark) 0%, #3A0708 100%);
            color: var(--color-cream-light);
        }

        .testimonials .section-badge {
            background: rgba(212, 175, 55, 0.18);
            color: var(--color-gold-light);
        }

        .testimonials .section-title {
            color: var(--color-cream-light);
        }

        .testimonials .section-title span {
            color: var(--color-gold-light);
        }

        .testimonials .section-subtitle {
            color: var(--color-cream-dark);
            opacity: 0.9;
        }

        .testimonials-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 1.75rem;
        }

        .testimonial-card {
            background: rgba(253, 249, 243, 0.06);
            border: 1px solid rgba(212, 175, 55, 0.28);
            border-radius: var(--radius-lg);
            padding: 2rem;
            backdrop-filter: blur(8px);
            transition: var(--transition);
            display: flex;
            flex-direction: column;
            justify-content: space-between;
        }

        .testimonial-card:hover {
            transform: translateY(-6px);
            border-color: var(--color-gold);
            background: rgba(253, 249, 243, 0.1);
        }

        .stars {
            color: var(--color-gold-light);
            font-size: 1.15rem;
            letter-spacing: 2px;
            margin-bottom: 1rem;
        }

        .quote-text {
            font-size: 0.98rem;
            color: var(--color-cream-light);
            font-style: italic;
            margin-bottom: 1.5rem;
            line-height: 1.7;
        }

        .reviewer {
            display: flex;
            align-items: center;
            gap: 0.9rem;
            padding-top: 1rem;
            border-top: 1px solid rgba(253, 249, 243, 0.12);
        }

        .avatar {
            width: 46px;
            height: 46px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--color-gold-light), var(--color-gold));
            color: var(--color-maroon-dark);
            font-weight: 800;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 1rem;
            flex-shrink: 0;
        }

        .reviewer-info strong {
            display: block;
            color: var(--color-gold-light);
            font-size: 0.98rem;
        }

        .reviewer-info span {
            font-size: 0.82rem;
            color: var(--color-cream-dark);
            opacity: 0.85;
        }

        /* ==========================================================================
           9. HARGA & PROMO PAKET HEMAT
           ========================================================================== */
        .bundles {
            background-color: var(--color-cream);
        }

        .bundles-grid {
            display: grid;
            grid-template-columns: repeat(3, 1fr);
            gap: 2rem;
            align-items: stretch;
        }

        .bundle-card {
            background: var(--color-white);
            border-radius: var(--radius-lg);
            padding: 2.25rem 1.85rem;
            border: 1.5px solid var(--color-cream-dark);
            box-shadow: var(--shadow-sm);
            transition: var(--transition);
            display: flex;
            flex-direction: column;
            position: relative;
        }

        .bundle-card:hover {
            transform: translateY(-8px);
            box-shadow: var(--shadow-lg);
        }

        .bundle-card.popular {
            background: linear-gradient(180deg, #580B0D 0%, #3D0708 100%);
            color: var(--color-cream-light);
            border: 2.5px solid var(--color-gold);
            box-shadow: var(--shadow-lg);
            transform: scale(1.03);
        }

        .bundle-card.popular:hover {
            transform: scale(1.03) translateY(-8px);
        }

        .popular-ribbon {
            position: absolute;
            top: -14px;
            left: 50%;
            transform: translateX(-50%);
            background: linear-gradient(135deg, var(--color-gold-light), var(--color-gold));
            color: var(--color-maroon-dark);
            font-size: 0.78rem;
            font-weight: 800;
            padding: 0.35rem 1.15rem;
            border-radius: var(--radius-full);
            text-transform: uppercase;
            letter-spacing: 0.05em;
            box-shadow: 0 4px 12px rgba(0, 0, 0, 0.25);
            white-space: nowrap;
        }

        .bundle-name {
            font-family: var(--font-heading);
            font-size: 1.5rem;
            font-weight: 800;
            margin-bottom: 0.35rem;
            color: var(--color-maroon-dark);
        }

        .bundle-card.popular .bundle-name {
            color: var(--color-gold-light);
        }

        .bundle-target {
            font-size: 0.88rem;
            color: var(--color-text-muted);
            margin-bottom: 1.35rem;
        }

        .bundle-card.popular .bundle-target {
            color: var(--color-cream-dark);
        }

        .bundle-pricing {
            margin-bottom: 1.5rem;
            padding-bottom: 1.25rem;
            border-bottom: 1px dashed var(--color-cream-dark);
        }

        .bundle-card.popular .bundle-pricing {
            border-bottom-color: rgba(212, 175, 55, 0.3);
        }

        .old-price {
            font-size: 0.95rem;
            text-decoration: line-through;
            opacity: 0.65;
            display: block;
        }

        .new-price {
            font-size: 2.15rem;
            font-weight: 800;
            color: var(--color-maroon);
            line-height: 1.2;
        }

        .bundle-card.popular .new-price {
            color: var(--color-cream-light);
        }

        .save-pill {
            display: inline-block;
            margin-top: 0.35rem;
            background: rgba(212, 175, 55, 0.2);
            color: var(--color-maroon-dark);
            font-size: 0.78rem;
            font-weight: 700;
            padding: 0.2rem 0.65rem;
            border-radius: var(--radius-full);
        }

        .bundle-card.popular .save-pill {
            background: rgba(212, 175, 55, 0.25);
            color: var(--color-gold-light);
        }

        .bundle-list {
            margin-bottom: 2rem;
            flex-grow: 1;
        }

        .bundle-list li {
            display: flex;
            align-items: center;
            gap: 0.65rem;
            margin-bottom: 0.8rem;
            font-size: 0.94rem;
        }

        .bundle-list li svg {
            color: var(--color-gold-dark);
            flex-shrink: 0;
        }

        .bundle-card.popular .bundle-list li svg {
            color: var(--color-gold-light);
        }

        /* ==========================================================================
           10. FAQ (PERTANYAAN UMUM)
           ========================================================================== */
        .faq {
            background-color: var(--color-cream-light);
        }

        .faq-container {
            max-width: 820px;
            margin: 0 auto;
        }

        .faq-item {
            background: var(--color-white);
            border: 1.5px solid var(--color-cream-dark);
            border-radius: var(--radius-md);
            margin-bottom: 1rem;
            overflow: hidden;
            transition: var(--transition);
        }

        .faq-item.active {
            border-color: var(--color-gold);
            box-shadow: var(--shadow-sm);
        }

        .faq-question {
            width: 100%;
            background: none;
            border: none;
            padding: 1.25rem 1.5rem;
            text-align: left;
            font-family: var(--font-body);
            font-size: 1.05rem;
            font-weight: 700;
            color: var(--color-maroon-dark);
            display: flex;
            align-items: center;
            justify-content: space-between;
            gap: 1rem;
            cursor: pointer;
            transition: var(--transition);
        }

        .faq-question:hover {
            color: var(--color-red-deep);
        }

        .faq-icon {
            width: 30px;
            height: 30px;
            border-radius: 50%;
            background: var(--color-cream);
            color: var(--color-maroon);
            display: flex;
            align-items: center;
            justify-content: center;
            font-weight: 800;
            flex-shrink: 0;
            transition: var(--transition);
        }

        .faq-item.active .faq-icon {
            background: var(--color-maroon);
            color: var(--color-gold-light);
            transform: rotate(45deg);
        }

        .faq-answer {
            max-height: 0;
            overflow: hidden;
            transition: max-height 0.35s ease, padding 0.35s ease;
            padding: 0 1.5rem;
            color: var(--color-text-muted);
            font-size: 0.96rem;
        }

        .faq-item.active .faq-answer {
            max-height: 260px;
            padding: 0 1.5rem 1.35rem;
        }

        /* ==========================================================================
           11. CTA BANNER & FOOTER
           ========================================================================== */
        .cta-banner {
            background: linear-gradient(135deg, var(--color-red-deep) 0%, var(--color-maroon-dark) 100%);
            border-radius: var(--radius-lg);
            padding: 3.5rem 2.5rem;
            text-align: center;
            color: var(--color-cream-light);
            border: 2px solid var(--color-gold);
            box-shadow: var(--shadow-lg);
            margin-bottom: -3rem;
            position: relative;
            z-index: 5;
        }

        .cta-banner h2 {
            font-family: var(--font-heading);
            font-size: clamp(1.8rem, 3.5vw, 2.5rem);
            color: var(--color-gold-light);
            margin-bottom: 0.85rem;
        }

        .cta-banner p {
            max-width: 600px;
            margin: 0 auto 1.85rem;
            color: var(--color-cream-dark);
            font-size: 1.05rem;
        }

        .footer {
            background-color: #2B0506;
            color: var(--color-cream-dark);
            padding: 6.5rem 0 2rem;
            border-top: 3px solid var(--color-gold);
        }

        .footer-grid {
            display: grid;
            grid-template-columns: 1.3fr 0.8fr 1fr 1.1fr;
            gap: 2.5rem;
            padding-bottom: 3rem;
            border-bottom: 1px solid rgba(253, 249, 243, 0.12);
        }

        .footer-desc {
            margin: 1rem 0 1.5rem;
            font-size: 0.93rem;
            opacity: 0.88;
        }

        .social-links {
            display: flex;
            gap: 0.75rem;
        }

        .social-link {
            width: 40px;
            height: 40px;
            border-radius: 50%;
            background: rgba(253, 249, 243, 0.08);
            border: 1px solid rgba(212, 175, 55, 0.35);
            color: var(--color-gold-light);
            display: flex;
            align-items: center;
            justify-content: center;
            transition: var(--transition);
        }

        .social-link:hover {
            background: var(--color-gold);
            color: var(--color-maroon-dark);
            transform: translateY(-3px);
        }

        .footer-title {
            font-family: var(--font-heading);
            font-size: 1.18rem;
            color: var(--color-gold-light);
            margin-bottom: 1.2rem;
        }

        .footer-links li {
            margin-bottom: 0.65rem;
        }

        .footer-links a {
            font-size: 0.92rem;
            opacity: 0.85;
            transition: var(--transition);
        }

        .footer-links a:hover {
            color: var(--color-gold-light);
            padding-left: 5px;
            opacity: 1;
        }

        .footer-contact li {
            display: flex;
            align-items: flex-start;
            gap: 0.75rem;
            margin-bottom: 0.9rem;
            font-size: 0.92rem;
        }

        .footer-contact svg {
            color: var(--color-gold-light);
            flex-shrink: 0;
            margin-top: 3px;
        }

        .footer-bottom {
            padding-top: 1.75rem;
            display: flex;
            flex-wrap: wrap;
            justify-content: space-between;
            align-items: center;
            gap: 1rem;
            font-size: 0.86rem;
            opacity: 0.8;
        }

        /* ==========================================================================
           12. TOMBOL WHATSAPP MELAYANG (FLOATING WA)
           ========================================================================== */
        .floating-wa {
            position: fixed;
            bottom: 24px;
            right: 24px;
            z-index: 999;
            display: flex;
            align-items: center;
            gap: 0.75rem;
        }

        .wa-tooltip {
            background: var(--color-white);
            color: var(--color-maroon-dark);
            padding: 0.55rem 1rem;
            border-radius: var(--radius-full);
            font-size: 0.85rem;
            font-weight: 700;
            box-shadow: var(--shadow-md);
            border: 1.5px solid var(--color-gold);
            opacity: 0;
            transform: translateX(10px);
            pointer-events: none;
            transition: var(--transition);
        }

        .floating-wa:hover .wa-tooltip {
            opacity: 1;
            transform: translateX(0);
        }

        .wa-float-btn {
            width: 60px;
            height: 60px;
            border-radius: 50%;
            background: linear-gradient(135deg, var(--color-whatsapp), var(--color-whatsapp-dark));
            color: #FFFFFF;
            display: flex;
            align-items: center;
            justify-content: center;
            box-shadow: 0 10px 25px rgba(37, 211, 102, 0.45);
            position: relative;
            transition: var(--transition);
        }

        .wa-float-btn::before {
            content: '';
            position: absolute;
            inset: -4px;
            border-radius: 50%;
            border: 2px solid var(--color-whatsapp);
            animation: pulseRing 2s infinite;
        }

        .wa-float-btn:hover {
            transform: scale(1.1);
        }

        @keyframes pulseRing {
            0% { transform: scale(0.95); opacity: 0.8; }
            70% { transform: scale(1.28); opacity: 0; }
            100% { transform: scale(1.28); opacity: 0; }
        }

        /* ==========================================================================
           13. ANIMASI SCROLL REVEAL
           ========================================================================== */
        .reveal {
            opacity: 0;
            transform: translateY(28px);
            transition: opacity 0.7s ease, transform 0.7s ease;
        }

        .reveal.visible {
            opacity: 1;
            transform: translateY(0);
        }

        /* ==========================================================================
           14. RESPONSIVE BREAKPOINTS (TABLET & HP)
           ========================================================================== */
        @media (max-width: 1024px) {
            .hero-grid,
            .about-grid {
                grid-template-columns: 1fr;
                gap: 3rem;
            }

            .hero {
                padding-top: 7.5rem;
                text-align: center;
            }

            .hero-desc {
                margin-left: auto;
                margin-right: auto;
            }

            .hero-buttons,
            .hero-trust {
                justify-content: center;
            }

            .features-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .products-grid,
            .testimonials-grid,
            .bundles-grid {
                grid-template-columns: repeat(2, 1fr);
            }

            .bundle-card.popular {
                transform: none;
            }

            .bundle-card.popular:hover {
                transform: translateY(-8px);
            }

            .footer-grid {
                grid-template-columns: repeat(2, 1fr);
            }
        }

        @media (max-width: 768px) {
            section {
                padding: 4rem 0;
            }

            .hamburger {
                display: flex;
            }

            .nav-menu {
                position: fixed;
                top: 76px;
                left: 0;
                width: 100%;
                background: var(--color-maroon-dark);
                flex-direction: column;
                padding: 1.75rem 1.5rem;
                gap: 1.25rem;
                border-bottom: 2px solid var(--color-gold);
                transform: translateY(-130%);
                opacity: 0;
                transition: var(--transition);
                pointer-events: none;
            }

            .nav-menu.open {
                transform: translateY(0);
                opacity: 1;
                pointer-events: auto;
            }

            .nav-cta {
                display: none;
            }

            .floating-card.top-left {
                left: 8px;
                top: 12px;
                padding: 0.65rem 0.9rem;
            }

            .floating-card.bottom-right {
                right: 8px;
                bottom: 12px;
                padding: 0.65rem 0.9rem;
            }

            .features-grid,
            .products-grid,
            .testimonials-grid,
            .bundles-grid,
            .footer-grid {
                grid-template-columns: 1fr;
            }

            .about-highlights {
                grid-template-columns: 1fr;
            }

            .about-badge-box {
                right: 12px;
                bottom: -14px;
                padding: 1rem 1.25rem;
            }

            .wa-tooltip {
                display: none;
            }

            .floating-wa {
                bottom: 18px;
                right: 18px;
            }
        }
    </style>
</head>
<body>

    <!-- ======================================================================
         1. NAVBAR
         ====================================================================== -->
    <header class="navbar" id="navbar">
        <div class="container nav-container">
            <!-- Logo Brand -->
            <a href="#beranda" class="brand-logo" aria-label="Beranda KRIPIK CRUNCH">
                <div class="brand-icon">
                    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3" stroke-linecap="round" stroke-linejoin="round">
                        <path d="M12 2C7 2 3 6.5 3 12c0 5.5 4 10 9 10s9-4.5 9-10c0-2.5-1-4.8-2.6-6.5"/>
                        <path d="M8 10c1.5-1.5 4.5-1.5 6 0"/>
                        <path d="M7 14c2.5-1.5 6.5-1.5 9 0"/>
                        <circle cx="17.5" cy="5.5" r="2" fill="currentColor"/>
                    </svg>
                </div>
                <div class="brand-text">
                    <span class="brand-name">KRIPIK CRUNCH</span>
                    <span class="brand-tagline">Renyah Alami Nusantara</span>
                </div>
            </a>

            <!-- Menu Navigasi -->
            <nav>
                <ul class="nav-menu" id="navMenu">
                    <li><a href="#beranda" class="nav-link active">Beranda</a></li>
                    <li><a href="#produk" class="nav-link">Produk</a></li>
                    <li><a href="#tentang-kami" class="nav-link">Tentang Kami</a></li>
                    <li><a href="#testimoni" class="nav-link">Testimoni</a></li>
                    <li><a href="#kontak" class="nav-link">Kontak</a></li>
                </ul>
            </nav>

            <!-- Tombol Aksi & Hamburger Mobile -->
            <div class="nav-actions">
                <a href="#" class="btn btn-gold nav-cta wa-order-trigger" data-message="Halo KRIPIK CRUNCH! Saya ingin memesan keripik singkong renyahnya.">
                    <svg width="18" height="18" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M20.52 3.48A11.86 11.86 0 0 0 12.06 0C5.5 0 .16 5.34.16 11.9c0 2.1.55 4.15 1.6 5.95L0 24l6.33-1.66a11.86 11.86 0 0 0 5.73 1.46h.01c6.55 0 11.9-5.34 11.9-11.9 0-3.18-1.24-6.17-3.45-8.42zM12.07 21.8h-.01a9.87 9.87 0 0 1-5.03-1.38l-.36-.21-3.76.98 1-3.66-.24-.38a9.86 9.86 0 0 1-1.51-5.25c0-5.45 4.44-9.89 9.9-9.89 2.64 0 5.13 1.03 7 2.9a9.83 9.83 0 0 1 2.9 7c0 5.46-4.44 9.89-9.89 9.89zm5.43-7.41c-.3-.15-1.76-.87-2.03-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.17-.17.2-.35.22-.65.07-.3-.15-1.26-.46-2.4-1.48-.89-.79-1.49-1.77-1.66-2.07-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.08-.15-.67-1.61-.92-2.21-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.79.37-.27.3-1.04 1.02-1.04 2.48 0 1.46 1.07 2.88 1.21 3.07.15.2 2.1 3.2 5.08 4.49.71.31 1.26.49 1.69.63.71.23 1.36.2 1.87.12.57-.09 1.76-.72 2.01-1.41.25-.7.25-1.29.17-1.41-.07-.13-.27-.2-.57-.35z"/>
                    </svg>
                    Pesan WA
                </a>
                <button class="hamburger" id="hamburgerBtn" aria-label="Buka Menu Navigasi" aria-expanded="false">
                    <span></span>
                    <span></span>
                    <span></span>
                </button>
            </div>
        </div>
    </header>

    <!-- ======================================================================
         2. HERO SECTION
         ====================================================================== -->
    <section class="hero" id="beranda">
        <div class="container hero-grid">
            <div class="hero-content">
                <div class="hero-badge">
                    <span>✨</span> Camilan Favorit Keluarga & Anak Muda Indonesia
                </div>
                <h1 class="hero-title">
                    Kriuk Sempurna di Setiap Gigitan, <span>100% Tanpa Pengawet!</span>
                </h1>
                <p class="hero-desc">
                    Nikmati kelezatan keripik singkong pilihan yang diiris tipis presisi, digoreng higienis hingga renyah keemasan, dan dibalut bumbu melimpah yang bikin susah berhenti ngemil.
                </p>
                <div class="hero-buttons">
                    <a href="#" class="btn btn-gold wa-order-trigger" data-message="Halo KRIPIK CRUNCH! Saya mau pesan keripik singkongnya sekarang. Boleh info stok varian yang tersedia?">
                        <svg width="20" height="20" viewBox="0 0 24 24" fill="currentColor">
                            <path d="M20.52 3.48A11.86 11.86 0 0 0 12.06 0C5.5 0 .16 5.34.16 11.9c0 2.1.55 4.15 1.6 5.95L0 24l6.33-1.66a11.86 11.86 0 0 0 5.73 1.46h.01c6.55 0 11.9-5.34 11.9-11.9 0-3.18-1.24-6.17-3.45-8.42z"/>
                        </svg>
                        Pesan Sekarang
                    </a>
                    <a href="#produk" class="btn btn-outline-cream">
                        Lihat 3 Varian Rasa
                    </a>
                </div>

                <div class="hero-trust">
                    <div class="trust-item">
                        <div class="trust-icon">✓</div>
                        <div class="trust-text">
                            <strong>Tanpa Pengawet</strong>
                            <span>Aman dikonsumsi setiap hari</span>
                        </div>
                    </div>
                    <div class="trust-item">
                        <div class="trust-icon">★</div>
                        <div class="trust-text">
                            <strong>4.9 / 5.0 Rating</strong>
                            <span>Dari 2.500+ pelanggan puas</span>
                        </div>
                    </div>
                </div>
            </div>

            <!-- Visual Produk Hero -->
            <div class="hero-visual">
                <div class="floating-card top-left">
                    <span class="floating-emoji">🌿</span>
                    <div class="floating-info">
                        <strong>100% Bahan Alami</strong>
                        <span>Singkong Segar Pilihan</span>
                    </div>
                </div>

                <div class="hero-image-frame">
                    <div class="hero-image-inner">
                        <img 
                            src="https://images.unsplash.com/photo-1566478989037-eec170784d0b?auto=format&fit=crop&w=900&q=85" 
                            alt="Keripik Singkong Renyah KRIPIK CRUNCH"
                            onerror="this.src='https://placehold.co/600x630/6B0F11/F6EDE0?text=KRIPIK+CRUNCH'"
                        >
                    </div>
                </div>

                <div class="floating-card bottom-right">
                    <span class="floating-emoji">🔥</span>
                    <div class="floating-info">
                        <strong>Ekstra Renyah</strong>
                        <span>Tipis, Gurih & Tidak Keras</span>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ======================================================================
         3. KEUNGGULAN PRODUK
         ====================================================================== -->
    <section class="features" id="keunggulan">
        <div class="container">
            <div class="section-header reveal">
                <span class="section-badge">Kenapa KRIPIK CRUNCH?</span>
                <h2 class="section-title">Kualitas Premium untuk <span>Momen Ngemil Terbaik</span></h2>
                <p class="section-subtitle">
                    Kami menjaga setiap tahap produksi agar menghadirkan keripik singkong yang aman untuk anak-anak, mahasiswa, hingga seluruh anggota keluarga.
                </p>
            </div>

            <div class="features-grid">
                <!-- Keunggulan 1 -->
                <div class="feature-card reveal">
                    <div class="feature-icon-wrap">
                        <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                            <polygon points="13 2 3 14 12 14 11 22 21 10 12 10 13 2"></polygon>
                        </svg>
                    </div>
                    <h3>Ekstra Renyah</h3>
                    <p>Diiris tipis seragam dengan teknik penggorengan suhu terkontrol sehingga kriuknya ringan, renyah, dan tidak keras di gigi.</p>
                </div>

                <!-- Keunggulan 2 -->
                <div class="feature-card reveal">
                    <div class="feature-icon-wrap">
                        <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"></path>
                            <path d="m9 12 2 2 4-4"></path>
                        </svg>
                    </div>
                    <h3>Tanpa Bahan Pengawet</h3>
                    <p>Bebas pengawet buatan dan pewarna tekstil. Keripik tetap awet renyah berkat proses penirisan minyak dan kemasan kedap udara.</p>
                </div>

                <!-- Keunggulan 3 -->
                <div class="feature-card reveal">
                    <div class="feature-icon-wrap">
                        <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 4.18 2 8 0 5.5-4.78 10-10 10Z"></path>
                            <path d="M2 21c0-3 1.85-5.36 5.08-6C9.5 14.52 12 13 13 12"></path>
                        </svg>
                    </div>
                    <h3>Bahan Pilihan Terbaik</h3>
                    <p>Menggunakan singkong mentega segar hasil panen petani lokal terbaik yang menghasilkan tekstur empuk dan gurih alami.</p>
                </div>

                <!-- Keunggulan 4 -->
                <div class="feature-card reveal">
                    <div class="feature-icon-wrap">
                        <svg width="32" height="32" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.2" stroke-linecap="round" stroke-linejoin="round">
                            <path d="M12 3v18"></path>
                            <path d="m19 9-7 7-7-7"></path>
                            <circle cx="12" cy="12" r="9"></circle>
                        </svg>
                    </div>
                    <h3>Dibuat Secara Higienis</h3>
                    <p>Diproduksi di dapur berstandar kebersihan tinggi menggunakan minyak nabati berkualitas yang selalu jernih dan baru.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- ======================================================================
         4. PILIHAN PRODUK (3 VARIAN RASA)
         ====================================================================== -->
    <section class="products" id="produk">
        <div class="container">
            <div class="section-header reveal">
                <span class="section-badge">Varian Favorit</span>
                <h2 class="section-title">Pilih <span>3 Varian Rasa</span> Menggugah Selera</h2>
                <p class="section-subtitle">
                    Setiap kemasan 150 gram dikemas dalam standing pouch zipper praktis agar kerenyahan terjaga kapan pun Anda ingin ngemil.
                </p>
            </div>

            <div class="products-grid">
                <!-- Varian 1: Original -->
                <article class="product-card reveal">
                    <div class="product-img-box">
                        <span class="flavor-tag tag-original">Klasik Favorit</span>
                        <span class="weight-badge">Netto 150g</span>
                        <img 
                            src="https://images.unsplash.com/photo-1621447504864-d8686e12698c?auto=format&fit=crop&w=800&q=85" 
                            alt="KRIPIK CRUNCH Varian Original"
                            onerror="this.src='https://placehold.co/600x400/8C1619/FDF9F3?text=Varian+Original'"
                        >
                    </div>
                    <div class="product-body">
                        <h3 class="product-title">Kripik Crunch Original</h3>
                        <p class="product-desc">
                            Cita rasa autentik gurih alami singkong pilihan dengan taburan garam laut halus dan bawang putih aromatik. Cocok untuk semua usia!
                        </p>
                        <div class="product-meta">
                            <div>
                                <span class="price-label">Harga Satuan</span>
                                <span class="price-value">Rp 15.000</span>
                            </div>
                            <span class="spice-meter">🌿 Gurih Alami</span>
                        </div>
                        <a href="#" class="btn btn-maroon product-btn wa-order-trigger" data-message="Halo KRIPIK CRUNCH! Saya ingin pesan varian *Kripik Crunch Original (Rp 15.000)* sebanyak ... pcs.">
                            Pesan Varian Original
                        </a>
                    </div>
                </article>

                <!-- Varian 2: Balado Pedas -->
                <article class="product-card reveal">
                    <div class="product-img-box">
                        <span class="flavor-tag tag-balado">Best Seller 🔥</span>
                        <span class="weight-badge">Netto 150g</span>
                        <img 
                            src="https://images.unsplash.com/photo-1599490659213-e2b9527bd087?auto=format&fit=crop&w=800&q=85" 
                            alt="KRIPIK CRUNCH Varian Balado Pedas"
                            onerror="this.src='https://placehold.co/600x400/6B0F11/FDF9F3?text=Balado+Pedas'"
                        >
                    </div>
                    <div class="product-body">
                        <h3 class="product-title">Kripik Crunch Balado Pedas</h3>
                        <p class="product-desc">
                            Perpaduan bumbu balado cabai merah pilihan dengan sentuhan manis-gurih yang nendang di lidah. Teman setia nugas, nonton, dan nongkrong!
                        </p>
                        <div class="product-meta">
                            <div>
                                <span class="price-label">Harga Satuan</span>
                                <span class="price-value">Rp 16.000</span>
                            </div>
                            <span class="spice-meter">🌶️ Pedas Nampol</span>
                        </div>
                        <a href="#" class="btn btn-gold product-btn wa-order-trigger" data-message="Halo KRIPIK CRUNCH! Saya ingin pesan varian *Kripik Crunch Balado Pedas (Rp 16.000)* sebanyak ... pcs.">
                            Pesan Varian Balado
                        </a>
                    </div>
                </article>

                <!-- Varian 3: Keju Gurih -->
                <article class="product-card reveal">
                    <div class="product-img-box">
                        <span class="flavor-tag tag-keju">Favorit Keluarga</span>
                        <span class="weight-badge">Netto 150g</span>
                        <img 
                            src="https://images.unsplash.com/photo-1613919113640-25732ec5e61f?auto=format&fit=crop&w=800&q=85" 
                            alt="KRIPIK CRUNCH Varian Keju Gurih"
                            onerror="this.src='https://placehold.co/600x400/D4AF37/4A0A0B?text=Keju+Gurih'"
                        >
                    </div>
                    <div class="product-body">
                        <h3 class="product-title">Kripik Crunch Keju Gurih</h3>
                        <p class="product-desc">
                            Taburan bumbu keju premium yang melimpah, creamy, dan gurih asinnya pas. Sangat disukai remaja, mahasiswa, hingga buah hati di rumah.
                        </p>
                        <div class="product-meta">
                            <div>
                                <span class="price-label">Harga Satuan</span>
                                <span class="price-value">Rp 16.000</span>
                            </div>
                            <span class="spice-meter">🧀 Creamy Cheesy</span>
                        </div>
                        <a href="#" class="btn btn-maroon product-btn wa-order-trigger" data-message="Halo KRIPIK CRUNCH! Saya ingin pesan varian *Kripik Crunch Keju Gurih (Rp 16.000)* sebanyak ... pcs.">
                            Pesan Varian Keju
                        </a>
                    </div>
                </article>
            </div>
        </div>
    </section>

    <!-- ======================================================================
         5. TENTANG KAMI / CERITA BRAND
         ====================================================================== -->
    <section class="about" id="tentang-kami">
        <div class="container about-grid">
            <div class="about-visual reveal">
                <div class="about-main-img">
                    <img 
                        src="https://images.unsplash.com/photo-1604908176997-125f25cc6f3d?auto=format&fit=crop&w=850&q=85" 
                        alt="Proses Pembuatan Higienis KRIPIK CRUNCH"
                        onerror="this.src='https://placehold.co/600x640/4A0A0B/E8C75A?text=Cerita+KRIPIK+CRUNCH'"
                    >
                </div>
                <div class="about-badge-box">
                    <strong>100%</strong>
                    <span>Singkong Lokal Segar</span>
                </div>
            </div>

            <div class="about-content reveal">
                <span class="section-badge">Cerita Brand Kami</span>
                <h2 class="section-title">Dari Singkong Lokal Terbaik Menjadi <span>Camilan Kebanggaan</span></h2>
                <p class="about-text">
                    <strong>KRIPIK CRUNCH</strong> lahir dari kecintaan kami terhadap kekayaan hasil bumi Nusantara. Kami percaya bahwa camilan tradisional seperti keripik singkong layak naik kelas dengan standar kualitas modern, rasa yang konsisten, dan kemasan yang higienis.
                </p>
                <p class="about-text">
                    Bekerja sama langsung dengan petani singkong lokal, kami hanya memilih umbi singkong berkualitas tinggi yang dipanen tepat waktu. Setiap keping diolah tanpa bahan pengawet sehingga aman dinikmati remaja saat belajar, mahasiswa di kos, maupun ibu rumah tangga bersama keluarga tercinta.
                </p>

                <div class="about-highlights">
                    <div class="highlight-item">
                        <div class="highlight-check">✓</div>
                        <span>Kemasan Zipper Lock Kedap Udara</span>
                    </div>
                    <div class="highlight-item">
                        <div class="highlight-check">✓</div>
                        <span>Tidak Berminyak & Tidak Tengik</span>
                    </div>
                    <div class="highlight-item">
                        <div class="highlight-check">✓</div>
                        <span>Bumbu Rempah Alami Melimpah</span>
                    </div>
                    <div class="highlight-item">
                        <div class="highlight-check">✓</div>
                        <span>Halal & Terdaftar Resmi P-IRT</span>
                    </div>
                </div>

                <a href="#paket-hemat" class="btn btn-maroon">
                    Lihat Promo Paket Hemat
                </a>
            </div>
        </div>
    </section>

    <!-- ======================================================================
         6. TESTIMONI PELANGGAN
         ====================================================================== -->
    <section class="testimonials" id="testimoni">
        <div class="container">
            <div class="section-header reveal">
                <span class="section-badge">Kata Mereka</span>
                <h2 class="section-title">Dipercaya Ribuan <span>Pecinta Ngemil</span></h2>
                <p class="section-subtitle">
                    Ulasan jujur dari pelanggan setia KRIPIK CRUNCH dari berbagai kalangan.
                </p>
            </div>

            <div class="testimonials-grid">
                <!-- Testimoni 1 -->
                <div class="testimonial-card reveal">
                    <div>
                        <div class="stars">★★★★★</div>
                        <p class="quote-text">
                            "Varian Balado Pedasnya juara banget! Tipis, renyah parah, dan bumbunya nempel rata di setiap keping. Selalu nyetok Paket Kos buat nemenin ngerjain skripsi tengah malam."
                        </p>
                    </div>
                    <div class="reviewer">
                        <div class="avatar">AN</div>
                        <div class="reviewer-info">
                            <strong>Alya Nabila</strong>
                            <span>Mahasiswi, Surabaya</span>
                        </div>
                    </div>
                </div>

                <!-- Testimoni 2 -->
                <div class="testimonial-card reveal">
                    <div>
                        <div class="stars">★★★★★</div>
                        <p class="quote-text">
                            "Sebagai ibu rumah tangga, saya pilih camilan yang tanpa pengawet buat anak-anak. Kripik Crunch Keju Gurih & Original jadi favorit sekeluarga di rumah. Nggak bikin serik di tenggorokan."
                        </p>
                    </div>
                    <div class="reviewer">
                        <div class="avatar">RW</div>
                        <div class="reviewer-info">
                            <strong>Ibu Ratna Wijaya</strong>
                            <span>Ibu Rumah Tangga, Malang</span>
                        </div>
                    </div>
                </div>

                <!-- Testimoni 3 -->
                <div class="testimonial-card reveal">
                    <div>
                        <div class="stars">★★★★★</div>
                        <p class="quote-text">
                            "Kemasannya estetik dan ada ziplock-nya, jadi kalau belum habis ditutup lagi tetap kriuk sampai besoknya. Paling suka mix rasa Balado sama Keju pas lagi mabar bareng teman!"
                        </p>
                    </div>
                    <div class="reviewer">
                        <div class="avatar">DP</div>
                        <div class="reviewer-info">
                            <strong>Dimas Pratama</strong>
                            <span>Pelajar SMA, Bandung</span>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- ======================================================================
         7. HARGA & PROMO PAKET HEMAT
         ====================================================================== -->
    <section class="bundles" id="paket-hemat">
        <div class="container">
            <div class="section-header reveal">
                <span class="section-badge">Promo Spesial</span>
                <h2 class="section-title">Lebih Puas dengan <span>Paket Hemat Bundling</span></h2>
                <p class="section-subtitle">
                    Bebas pilih kombinasi rasa (Original, Balado Pedas, atau Keju Gurih) dengan harga jauh lebih hemat!
                </p>
            </div>

            <div class="bundles-grid">
                <!-- Paket 1 -->
                <div class="bundle-card reveal">
                    <h3 class="bundle-name">Paket Santai Berdua</h3>
                    <p class="bundle-target">Pas untuk teman nonton atau ngopi sore</p>
                    <div class="bundle-pricing">
                        <span class="old-price">Rp 48.000</span>
                        <div class="new-price">Rp 42.000</div>
                        <span class="save-pill">Hemat Rp 6.000</span>
                    </div>
                    <ul class="bundle-list">
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"></polyline></svg>
                            <span><strong>3 Pouch</strong> Kripik Crunch (150g)</span>
                        </li>
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"></polyline></svg>
                            <span>Bebas pilih 3 varian rasa</span>
                        </li>
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"></polyline></svg>
                            <span>Packing kardus + bubble wrap aman</span>
                        </li>
                    </ul>
                    <a href="#" class="btn btn-maroon wa-order-trigger" data-message="Halo KRIPIK CRUNCH! Saya mau pesan *Paket Santai Berdua (3 Pouch - Rp 42.000)*. Varian yang saya pilih: ...">
                        Pesan Paket Santai
                    </a>
                </div>

                <!-- Paket 2 (Popular / Best Seller) -->
                <div class="bundle-card popular reveal">
                    <div class="popular-ribbon">★ Paling Laris • Best Value</div>
                    <h3 class="bundle-name">Paket Keluarga & Stok Kos</h3>
                    <p class="bundle-target">Favorit mahasiswa & stok camilan rumah</p>
                    <div class="bundle-pricing">
                        <span class="old-price">Rp 96.000</span>
                        <div class="new-price">Rp 80.000</div>
                        <span class="save-pill">Hemat Rp 16.000 + Bonus</span>
                    </div>
                    <ul class="bundle-list">
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"></polyline></svg>
                            <span><strong>6 Pouch</strong> Kripik Crunch (150g)</span>
                        </li>
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"></polyline></svg>
                            <span>Bebas mix semua varian rasa</span>
                        </li>
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"></polyline></svg>
                            <span><strong>GRATIS</strong> 1 Mini Pack (50g)</span>
                        </li>
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"></polyline></svg>
                            <span>Prioritas pengiriman hari yang sama</span>
                        </li>
                    </ul>
                    <a href="#" class="btn btn-gold wa-order-trigger" data-message="Halo KRIPIK CRUNCH! Saya mau pesan *Paket Keluarga & Stok Kos (6 Pouch + Bonus Mini Pack - Rp 80.000)*. Pilihan varian saya: ...">
                        Pesan Paket Terlaris
                    </a>
                </div>

                <!-- Paket 3 -->
                <div class="bundle-card reveal">
                    <h3 class="bundle-name">Paket Rame-Rame</h3>
                    <p class="bundle-target">Cocok untuk acara kumpul, arisan, atau reseller</p>
                    <div class="bundle-pricing">
                        <span class="old-price">Rp 160.000</span>
                        <div class="new-price">Rp 130.000</div>
                        <span class="save-pill">Hemat Rp 30.000</span>
                    </div>
                    <ul class="bundle-list">
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"></polyline></svg>
                            <span><strong>10 Pouch</strong> Kripik Crunch (150g)</span>
                        </li>
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"></polyline></svg>
                            <span>Bebas pilih komposisi rasa</span>
                        </li>
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5"><polyline points="20 6 9 17 4 12"></polyline></svg>
                            <span><strong>GRATIS</strong> 2 Mini Pack (50g)</span>
                        </li>
                    </ul>
                    <a href="#" class="btn btn-maroon wa-order-trigger" data-message="Halo KRIPIK CRUNCH! Saya mau pesan *Paket Rame-Rame (10 Pouch - Rp 130.000)*. Pilihan varian saya: ...">
                        Pesan Paket Rame-Rame
                    </a>
                </div>
            </div>
        </div>
    </section>

    <!-- ======================================================================
         8. FAQ (PERTANYAAN UMUM)
         ====================================================================== -->
    <section class="faq" id="faq">
        <div class="container">
            <div class="section-header reveal">
                <span class="section-badge">Tanya Jawab</span>
                <h2 class="section-title">Pertanyaan yang <span>Sering Diajukan</span></h2>
                <p class="section-subtitle">
                    Informasi lengkap seputar ketahanan produk, pengiriman, hingga peluang kemitraan KRIPIK CRUNCH.
                </p>
            </div>

            <div class="faq-container reveal">
                <!-- FAQ 1 -->
                <div class="faq-item active">
                    <button class="faq-question" aria-expanded="true">
                        <span>Berapa lama ketahanan KRIPIK CRUNCH karena tanpa bahan pengawet?</span>
                        <span class="faq-icon">+</span>
                    </button>
                    <div class="faq-answer">
                        Meskipun 100% tanpa bahan pengawet, KRIPIK CRUNCH mampu bertahan renyah hingga <strong>3 bulan</strong> dalam keadaan segel tertutup rapat. Hal ini berkat proses penirisan minyak berteknologi spinner dan kemasan standing pouch aluminium foil kedap udara.
                    </div>
                </div>

                <!-- FAQ 2 -->
                <div class="faq-item">
                    <button class="faq-question" aria-expanded="false">
                        <span>Apakah varian Balado Pedas terlalu pedas untuk remaja atau anak-anak?</span>
                        <span class="faq-icon">+</span>
                    </button>
                    <div class="faq-answer">
                        Tingkat kepedasan varian Balado Pedas berada di level sedang-pedas gurih yang nikmat (bukan pedas menyiksa), sehingga masih sangat ramah dinikmati oleh pelajar, mahasiswa, maupun orang dewasa. Untuk anak-anak, kami merekomendasikan varian Original dan Keju Gurih.
                    </div>
                </div>

                <!-- FAQ 3 -->
                <div class="faq-item">
                    <button class="faq-question" aria-expanded="false">
                        <span>Apakah bisa kirim ke luar kota tanpa hancur?</span>
                        <span class="faq-icon">+</span>
                    </button>
                    <div class="faq-answer">
                        Tentu saja! Setiap pengiriman luar kota menggunakan kardus tebal standar pengiriman makanan dan lapisan bubble wrap pelindung agar keripik tetap utuh dan renyah saat tiba di alamat Anda.
                    </div>
                </div>

                <!-- FAQ 4 -->
                <div class="faq-item">
                    <button class="faq-question" aria-expanded="false">
                        <span>Apakah tersedia harga khusus untuk reseller atau pembelian grosir?</span>
                        <span class="faq-icon">+</span>
                    </button>
                    <div class="faq-answer">
                        Ya, kami membuka kesempatan bagi mahasiswa, ibu rumah tangga, maupun pemilik toko yang ingin menjadi reseller KRIPIK CRUNCH dengan minimal order hanya 20 pouch. Hubungi WhatsApp kami untuk katalog harga mitra!
                    </div>
                </div>
            </div>

            <!-- Banner CTA Menuju Footer -->
            <div class="cta-banner reveal" style="margin-top: 4.5rem;">
                <h2>Siap Rasakan Kriuknya KRIPIK CRUNCH Hari Ini?</h2>
                <p>Klik tombol di bawah untuk langsung terhubung dengan admin WhatsApp kami. Pesanan diproses cepat dan dikirim setiap hari!</p>
                <a href="#" class="btn btn-wa wa-order-trigger" data-message="Halo Admin KRIPIK CRUNCH! Saya ingin memesan keripik singkong sekarang.">
                    <svg width="22" height="22" viewBox="0 0 24 24" fill="currentColor">
                        <path d="M20.52 3.48A11.86 11.86 0 0 0 12.06 0C5.5 0 .16 5.34.16 11.9c0 2.1.55 4.15 1.6 5.95L0 24l6.33-1.66a11.86 11.86 0 0 0 5.73 1.46h.01c6.55 0 11.9-5.34 11.9-11.9 0-3.18-1.24-6.17-3.45-8.42z"/>
                    </svg>
                    Chat & Pesan via WhatsApp
                </a>
            </div>
        </div>
    </section>

    <!-- ======================================================================
         10. FOOTER
         ====================================================================== -->
    <footer class="footer" id="kontak">
        <div class="container">
            <div class="footer-grid">
                <!-- Kolom Brand -->
                <div>
                    <a href="#beranda" class="brand-logo">
                        <div class="brand-icon">
                            <svg width="22" height="22" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.3">
                                <path d="M12 2C7 2 3 6.5 3 12c0 5.5 4 10 9 10s9-4.5 9-10c0-2.5-1-4.8-2.6-6.5"/>
                                <path d="M8 10c1.5-1.5 4.5-1.5 6 0"/>
                                <path d="M7 14c2.5-1.5 6.5-1.5 9 0"/>
                            </svg>
                        </div>
                        <div class="brand-text">
                            <span class="brand-name">KRIPIK CRUNCH</span>
                            <span class="brand-tagline">Renyah Alami Nusantara</span>
                        </div>
                    </a>
                    <p class="footer-desc">
                        Camilan keripik singkong renyah pilihan tanpa bahan pengawet. Teman setia santai, belajar, dan kumpul hangat bersama keluarga Indonesia.
                    </p>
                    <div class="social-links">
                        <a href="#" class="social-link" aria-label="Instagram KRIPIK CRUNCH">
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><rect x="2" y="2" width="20" height="20" rx="5" ry="5"></rect><path d="M16 11.37A4 4 0 1 1 12.63 8 4 4 0 0 1 16 11.37z"></path><line x1="17.5" y1="6.5" x2="17.51" y2="6.5"></line></svg>
                        </a>
                        <a href="#" class="social-link" aria-label="TikTok KRIPIK CRUNCH">
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M9 12a4 4 0 1 0 4 4V4a5 5 0 0 0 5 5"></path></svg>
                        </a>
                        <a href="#" class="social-link wa-order-trigger" data-message="Halo KRIPIK CRUNCH!" aria-label="WhatsApp KRIPIK CRUNCH">
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 11.5a8.38 8.38 0 0 1-.9 3.8 8.5 8.5 0 0 1-7.6 4.7 8.38 8.38 0 0 1-3.8-.9L3 21l1.9-5.7a8.38 8.38 0 0 1-.9-3.8 8.5 8.5 0 0 1 4.7-7.6 8.38 8.38 0 0 1 3.8-.9h.5a8.48 8.48 0 0 1 8 8v.5z"></path></svg>
                        </a>
                    </div>
                </div>

                <!-- Navigasi Cepat -->
                <div>
                    <h4 class="footer-title">Navigasi</h4>
                    <ul class="footer-links">
                        <li><a href="#beranda">Beranda</a></li>
                        <li><a href="#keunggulan">Keunggulan Produk</a></li>
                        <li><a href="#produk">Varian Rasa</a></li>
                        <li><a href="#tentang-kami">Tentang Kami</a></li>
                        <li><a href="#paket-hemat">Promo Paket Hemat</a></li>
                        <li><a href="#faq">FAQ</a></li>
                    </ul>
                </div>

                <!-- Varian Produk -->
                <div>
                    <h4 class="footer-title">Varian Unggulan</h4>
                    <ul class="footer-links">
                        <li><a href="#produk">Original Gurih (150g)</a></li>
                        <li><a href="#produk">Balado Pedas (150g)</a></li>
                        <li><a href="#produk">Keju Gurih (150g)</a></li>
                        <li><a href="#paket-hemat">Paket Keluarga (6 Pouch)</a></li>
                        <li><a href="#" class="wa-order-trigger" data-message="Halo KRIPIK CRUNCH, saya tertarik info Reseller.">Program Reseller</a></li>
                    </ul>
                </div>

                <!-- Informasi Kontak -->
                <div>
                    <h4 class="footer-title">Hubungi Kami</h4>
                    <ul class="footer-contact">
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 7-9 13-9 13s-9-6-9-13a9 9 0 0 1 18 0z"></path><circle cx="12" cy="10" r="3"></circle></svg>
                            <span>Jl. Raya Nusantara No. 88, Kec. Lowokwaru, Kota Malang, Jawa Timur</span>
                        </li>
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.92v3a2 2 0 0 1-2.18 2 19.79 19.79 0 0 1-8.63-3.07 19.5 19.5 0 0 1-6-6 19.79 19.79 0 0 1-3.07-8.67A2 2 0 0 1 4.11 2h3a2 2 0 0 1 2 1.72 12.84 12.84 0 0 0 .7 2.81 2 2 0 0 1-.45 2.11L8.09 9.91a16 16 0 0 0 6 6l1.27-1.27a2 2 0 0 1 2.11-.45 12.84 12.84 0 0 0 2.81.7A2 2 0 0 1 22 16.92z"></path></svg>
                            <span>+62 881-6906-690 (WhatsApp Order)</span>
                        </li>
                        <li>
                            <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><circle cx="12" cy="12" r="10"></circle><polyline points="12 6 12 12 16 14"></polyline></svg>
                            <span>Senin - Minggu: 08.00 - 21.00 WIB</span>
                        </li>
                    </ul>
                </div>
            </div>

            <div class="footer-bottom">
                <p>&copy; 2026 <strong>KRIPIK CRUNCH</strong>. Seluruh Hak Cipta Dilindungi.</p>
                <p>Dibuat dengan penuh cinta untuk pecinta camilan renyah Nusantara.</p>
            </div>
        </div>
    </footer>

    <!-- ======================================================================
         9. FLOATING WHATSAPP BUTTON
         ====================================================================== -->
    <div class="floating-wa">
        <span class="wa-tooltip">Pesan via WhatsApp sekarang!</span>
        <a href="#" class="wa-float-btn wa-order-trigger" data-message="Halo KRIPIK CRUNCH! Saya ingin bertanya & memesan keripik singkong." aria-label="Chat WhatsApp KRIPIK CRUNCH">
            <svg width="30" height="30" viewBox="0 0 24 24" fill="currentColor">
                <path d="M20.52 3.48A11.86 11.86 0 0 0 12.06 0C5.5 0 .16 5.34.16 11.9c0 2.1.55 4.15 1.6 5.95L0 24l6.33-1.66a11.86 11.86 0 0 0 5.73 1.46h.01c6.55 0 11.9-5.34 11.9-11.9 0-3.18-1.24-6.17-3.45-8.42zM12.07 21.8h-.01a9.87 9.87 0 0 1-5.03-1.38l-.36-.21-3.76.98 1-3.66-.24-.38a9.86 9.86 0 0 1-1.51-5.25c0-5.45 4.44-9.89 9.9-9.89 2.64 0 5.13 1.03 7 2.9a9.83 9.83 0 0 1 2.9 7c0 5.46-4.44 9.89-9.89 9.89zm5.43-7.41c-.3-.15-1.76-.87-2.03-.97-.27-.1-.47-.15-.67.15-.2.3-.77.97-.94 1.17-.17.2-.35.22-.65.07-.3-.15-1.26-.46-2.4-1.48-.89-.79-1.49-1.77-1.66-2.07-.17-.3-.02-.46.13-.61.13-.13.3-.35.45-.52.15-.17.2-.3.3-.5.1-.2.05-.37-.02-.52-.08-.15-.67-1.61-.92-2.21-.24-.58-.49-.5-.67-.51h-.57c-.2 0-.52.07-.79.37-.27.3-1.04 1.02-1.04 2.48 0 1.46 1.07 2.88 1.21 3.07.15.2 2.1 3.2 5.08 4.49.71.31 1.26.49 1.69.63.71.23 1.36.2 1.87.12.57-.09 1.76-.72 2.01-1.41.25-.7.25-1.29.17-1.41-.07-.13-.27-.2-.57-.35z"/>
            </svg>
        </a>
    </div>

    <!-- ======================================================================
         JAVASCRIPT INTERAKTIVITAS & INTEGRASI WHATSAPP
         ====================================================================== -->
    <script>
        document.addEventListener('DOMContentLoaded', () => {
            // Nomor WhatsApp resmi bisnis (format internasional tanpa tanda +)
            const WHATSAPP_NUMBER = '628816906696';

            // 1. Integrasi Semua Tombol Pemesanan WhatsApp
            const waTriggers = document.querySelectorAll('.wa-order-trigger');
            waTriggers.forEach(button => {
                button.addEventListener('click', (e) => {
                    e.preventDefault();
                    const customMessage = button.getAttribute('data-message') || 
                        'Halo KRIPIK CRUNCH! Saya ingin memesan keripik singkong.';
                    const encodedText = encodeURIComponent(customMessage);
                    const waUrl = `https://wa.me/${8816906696}?text=${encodedText}`;
                    window.open(waUrl, '_blank', 'noopener,noreferrer');
                });
            });

            // 2. Toggle Menu Mobile (Hamburger)
            const hamburgerBtn = document.getElementById('hamburgerBtn');
            const navMenu = document.getElementById('navMenu');
            const navLinks = document.querySelectorAll('.nav-link');

            hamburgerBtn.addEventListener('click', () => {
                const isOpen = navMenu.classList.toggle('open');
                hamburgerBtn.setAttribute('aria-expanded', isOpen);
            });

            // Tutup menu mobile saat link diklik
            navLinks.forEach(link => {
                link.addEventListener('click', () => {
                    navMenu.classList.remove('open');
                    hamburgerBtn.setAttribute('aria-expanded', 'false');
                });
            });

            // 3. Efek Navbar & Highlight Link Aktif Saat Scroll
            const navbar = document.getElementById('navbar');
            const sections = document.querySelectorAll('section[id], footer[id]');

            window.addEventListener('scroll', () => {
                // Efek bayangan navbar
                if (window.scrollY > 40) {
                    navbar.classList.add('scrolled');
                } else {
                    navbar.classList.remove('scrolled');
                }

                // Sorot menu navigasi sesuai posisi scroll
                let currentSectionId = '';
                sections.forEach(sec => {
                    const sectionTop = sec.offsetTop - 130;
                    if (window.scrollY >= sectionTop) {
                        currentSectionId = sec.getAttribute('id');
                    }
                });

                navLinks.forEach(link => {
                    link.classList.remove('active');
                    if (link.getAttribute('href') === `#${currentSectionId}`) {
                        link.classList.add('active');
                    }
                });
            });

            // 4. Interaksi Accordion FAQ
            const faqItems = document.querySelectorAll('.faq-item');
            faqItems.forEach(item => {
                const questionBtn = item.querySelector('.faq-question');
                questionBtn.addEventListener('click', () => {
                    const isCurrentlyActive = item.classList.contains('active');

                    // Tutup semua item FAQ terlebih dahulu
                    faqItems.forEach(otherItem => {
                        otherItem.classList.remove('active');
                        otherItem.querySelector('.faq-question').setAttribute('aria-expanded', 'false');
                    });

                    // Buka item yang diklik jika sebelumnya tertutup
                    if (!isCurrentlyActive) {
                        item.classList.add('active');
                        questionBtn.setAttribute('aria-expanded', 'true');
                    }
                });
            });

            // 5. Animasi Scroll Reveal dengan IntersectionObserver
            const revealElements = document.querySelectorAll('.reveal');
            const revealObserver = new IntersectionObserver((entries, observer) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.classList.add('visible');
                        observer.unobserve(entry.target);
                    }
                });
            }, {
                threshold: 0.12,
                rootMargin: '0px 0px -40px 0px'
            });

            revealElements.forEach(el => revealObserver.observe(el));
        });
    </script>
</body>
</html>
