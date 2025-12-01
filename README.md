<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Valkyrie Creative - Industri Kreatif</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f9f9f9; /* Diubah ke putih soft */
            color: #333; /* Disesuaikan agar teks lebih terlihat di background putih */
        }
        header {
            background-color: rgba(0,0,0,0.7);
            color: white;
            text-align: center;
            padding: 50px 20px;
        }
        header h1 {
            margin: 0;
            font-size: 2.5em;
            letter-spacing: 2px;
        }
        nav {
            background-color: #000;
            padding: 10px;
            text-align: center;
        }
        nav a {
            color: white;
            margin: 0 15px;
            text-decoration: none;
            font-weight: bold;
        }

        section {
            padding: 20px;
            max-width: 1200px;
            margin: 0 auto;
        }

        /* HERO DENGAN BACKGROUND LOGO */
        .hero {
            background-image: url('https://drive.google.com/uc?export=view&id=1nyAnmlND3_8L7ISNdJ6i2jnRKAyJB6aX');
            background-size: contain;
            background-repeat: no-repeat;
            background-position: center;
            background-color: #000; 
            height: 400px;
            display: flex;
            align-items: center;
            justify-content: center;
            color: white;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.7);
        }

        .hero div {
            background: rgba(0,0,0,0.6);
            padding: 20px 40px;
            border-radius: 10px;
        }

        .services {
            display: flex;
            flex-wrap: wrap;
            gap: 20px;
        }
        .service {
            background-color: #ffffff; /* Diubah ke putih untuk kontras dengan background soft */
            padding: 20px;
            border-radius: 8px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
            flex: 1 1 300px;
            color: #333; /* Disesuaikan agar teks terlihat */
        }
        footer {
            background-color: #000;
            color: white;
            text-align: center;
            padding: 20px;
        }
    </style>
</head>

<body>
    <header>
        <h1>Valkyrie Creative</h1>
        <p>Ahli di Industri Kreatif: Desain, Seni, dan Inovasi</p>
    </header>

    <nav>
        <a href="#home">Beranda</a>
        <a href="#services">Layanan</a>
        <a href="#about">Tentang Kami</a>
        <a href="#contact">Kontak</a>
    </nav>

    <section id="home" class="hero">
        <div>
            <h2>Selamat Datang di Valkyrie Creative</h2>
            <p>Kami menciptakan ide-ide kreatif yang menginspirasi dunia.</p>
        </div>
    </section>

    <section id="services">
        <h2>Layanan Kami</h2>
        <div class="services">
            <div class="service">
                <h3>Desain Grafis</h3>
                <p>Kami buat desain visual yang menarik untuk branding dan media sosial.</p>
            </div>
            <div class="service">
                <h3>Editing Photo/Video</h3>
                <p>Dari video hingga seni digital, kami wujudkan visi kreatif Anda.</p>
            </div>
            <div class="service">
                <h3>Konsultasi Kreatif</h3>
                <p>Bimbingan ahli untuk proyek-proyek inovatif di industri kreatif.</p>
            </div>
        </div>
    </section>

    <section id="about">
        <h2>Tentang Valkyrie Creative</h2>
        <p>Valkyrie Creative adalah agency yang berdedikasi di bidang industri kreatif. Kami membantu klien menciptakan karya visual yang premium, elegan, dan profesional.</p>
    </section>

    <section id="contact">
        <h2>Kontak Kami</h2>
        <p>Email: info@valkyriedesigner25.com</p>
        <p>Telepon: +62 867 8732 871</p>
        <p>Alamat: Tangerang, Indonesia</p>
    </section>

    <footer>
        <p>&copy; 2025 Valkyrie Creative. Semua hak dilindungi.</p>
    </footer>

    <script>
        document.querySelectorAll('.service').forEach(service => {
            service.addEventListener('click', () => {
                alert('Pelajari lebih lanjut tentang layanan ini!');
            });
        });
    </script>
</body>
</html>
