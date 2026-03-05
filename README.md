<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Senor de Zafry - Explorasi Ilmu</title>
    <style>
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }

        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            line-height: 1.6;
            color: #333;
            background: linear-gradient(135deg, #f5f7fa 0%, #c3cfe2 100%);
        }

        .container {
            max-width: 1200px;
            margin: 0 auto;
            padding: 0 20px;
        }

        /* Navbar */
        .navbar {
            background: linear-gradient(to right, #2c3e50, #3498db);
            color: white;
            padding: 1rem 0;
            box-shadow: 0 2px 10px rgba(0,0,0,0.1);
            position: sticky;
            top: 0;
            z-index: 100;
            transition: all 0.3s ease;
        }

        .navbar .container {
            display: flex;
            justify-content: space-between;
            align-items: center;
        }

        .logo h2 {
            font-size: 1.5rem;
            margin-bottom: 0.2rem;
        }

        .sub-logo {
            font-size: 0.8rem;
            opacity: 0.9;
        }

        .nav-menu {
            display: flex;
            list-style: none;
            gap: 1.5rem;
        }

        .nav-menu a {
            color: white;
            text-decoration: none;
            font-weight: 500;
            padding: 0.5rem 1rem;
            border-radius: 20px;
            transition: all 0.3s ease;
        }

        .nav-menu a:hover,
        .nav-menu a.active {
            background: rgba(255,255,255,0.2);
            transform: translateY(-2px);
        }

        /* Hero Section */
        .hero {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
            padding: 3rem 0;
            text-align: center;
            border-radius: 0 0 50% 50% / 20px;
            margin-bottom: 2rem;
        }

        .hero-content h1 {
            font-size: 2.5rem;
            margin-bottom: 1rem;
            animation: fadeInUp 1s ease;
        }

        .highlight {
            background: rgba(255,255,255,0.2);
            padding: 0.2rem 0.8rem;
            border-radius: 30px;
            display: inline-block;
        }

        .hero-text {
            font-size: 1.2rem;
            margin-bottom: 0.5rem;
            opacity: 0.9;
        }

        .hero-desc {
            font-size: 1rem;
            opacity: 0.8;
            font-style: italic;
        }

        /* Section Title */
        .section-title {
            text-align: center;
            margin-bottom: 2rem;
            color: #2c3e50;
            font-size: 2rem;
        }

        .title-light {
            font-size: 1.2rem;
            color: #666;
            display: block;
            font-weight: normal;
        }

        /* Filter Buttons */
        .filter-container {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 1rem;
            margin-bottom: 2.5rem;
        }

        .filter-btn {
            padding: 0.6rem 1.5rem;
            border: none;
            border-radius: 25px;
            background: white;
            color: #333;
            font-weight: 600;
            cursor: pointer;
            box-shadow: 0 2px 5px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
        }

        .filter-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 4px 10px rgba(0,0,0,0.15);
        }

        .active-filter {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: white;
        }

        /* Artikel Grid */
        .artikel-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
            gap: 2rem;
            margin-bottom: 3rem;
        }

        /* Kartu Artikel */
        .artikel-card {
            background: white;
            border-radius: 15px;
            overflow: hidden;
            box-shadow: 0 5px 15px rgba(0,0,0,0.1);
            transition: all 0.3s ease;
            animation: fadeIn 0.5s ease;
        }

        .artikel-card:hover {
            transform: translateY(-10px);
            box-shadow: 0 15px 30px rgba(0,0,0,0.2);
        }

        .card-header {
            padding: 1.5rem;
            text-align: center;
        }

        .ekonomi .card-header { background: linear-gradient(135deg, #f6d365 0%, #fda085 100%); }
        .matematika .card-header { background: linear-gradient(135deg, #a8edea 0%, #fed6e3 100%); }
        .ipa .card-header { background: linear-gradient(135deg, #89f7fe 0%, #66a6ff 100%); }
        .pkn .card-header { background: linear-gradient(135deg, #fbc2eb 0%, #a6c1ee 100%); }

        .emoji-icon {
            font-size: 3rem;
            margin-bottom: 0.5rem;
        }

        .card-header h3 {
            color: #333;
            font-size: 1.3rem;
        }

        .card-body {
            padding: 1.5rem;
        }

        .artikel-item {
            margin-bottom: 1rem;
            padding: 0.8rem;
            background: #f8f9fa;
            border-radius: 10px;
            transition: all 0.3s ease;
        }

        .artikel-item:hover {
            background: #e9ecef;
            transform: scale(1.02);
        }

        .artikel-item h4 {
            color: #2c3e50;
            margin-bottom: 0.3rem;
            font-size: 1rem;
        }

        .artikel-item p {
            color: #666;
            font-size: 0.85rem;
            margin-bottom: 0.5rem;
        }

        .read-more {
            color: #667eea;
            text-decoration: none;
            font-size: 0.8rem;
            font-weight: 600;
            display: inline-block;
            transition: all 0.3s ease;
        }

        .read-more:hover {
            color: #764ba2;
            transform: translateX(5px);
        }

        /* Footer */
        footer {
            background: #2c3e50;
            color: white;
            padding: 2rem 0;
            text-align: center;
            margin-top: 3rem;
        }

        .footer-quote {
            margin-top: 0.5rem;
            font-style: italic;
            opacity: 0.8;
        }

        /* Animations */
        @keyframes fadeIn {
            from {
                opacity: 0;
                transform: translateY(20px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        @keyframes fadeInUp {
            from {
                opacity: 0;
                transform: translateY(30px);
            }
            to {
                opacity: 1;
                transform: translateY(0);
            }
        }

        /* Responsive */
        @media (max-width: 768px) {
            .navbar .container {
                flex-direction: column;
                text-align: center;
            }
            
            .nav-menu {
                margin-top: 1rem;
                flex-wrap: wrap;
                justify-content: center;
            }
            
            .hero-content h1 {
                font-size: 2rem;
            }
            
            .section-title {
                font-size: 1.5rem;
            }
            
            .filter-container {
                flex-direction: column;
                align-items: center;
            }
            
            .filter-btn {
                width: 200px;
            }
        }

        @media (max-width: 480px) {
            .artikel-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
    <!-- Navbar -->
    <nav class="navbar">
        <div class="container">
            <div class="logo">
                <h2>Senor de Zafry</h2>
                <p class="sub-logo">17 thn • Faqih Ahsayim</p>
            </div>
            <ul class="nav-menu">
                <li><a href="#home" class="active">Home</a></li>
                <li><a href="#ekonomi">Ekonomi</a></li>
                <li><a href="#matematika">Matematika</a></li>
                <li><a href="#ipa">IPA</a></li>
                <li><a href="#pkn">PKN</a></li>
            </ul>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="hero">
        <div class="container">
            <div class="hero-content">
                <h1>Halo! Saya <span class="highlight">Senor de Zafry</span></h1>
                <p class="hero-text">Umur 17 tahun, sekolah di Faqih Ahsayim</p>
                <p class="hero-desc">Baru belajar membuat website, selamat datang di halaman pertama saya! ✨</p>
            </div>
        </div>
    </section>

    <!-- Artikel Section -->
    <section class="artikel-section">
        <div class="container">
            <h2 class="section-title">Artikel Pengetahuan <span class="title-light">(Yang Ringan-ringan Saja)</span></h2>
            
            <!-- Filter Buttons -->
            <div class="filter-container">
                <button class="filter-btn active-filter" data-category="all">Semua</button>
                <button class="filter-btn" data-category="ekonomi">💰 Ekonomi</button>
                <button class="filter-btn" data-category="matematika">📐 Matematika</button>
                <button class="filter-btn" data-category="ipa">🔬 IPA</button>
                <button class="filter-btn" data-category="pkn">🇮🇩 PKN</button>
            </div>

            <!-- Artikel Grid -->
            <div class="artikel-grid" id="artikel-container">
                <!-- Artikel akan diisi oleh JavaScript -->
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer>
        <div class="container">
            <div class="footer-content">
                <p>© 2024 Senor de Zafry - Website pertama hasil belajar</p>
                <p class="footer-quote">"Masih pemula, tapi semangat terus! 🚀"</p>
            </div>
        </div>
    </footer>

    <script>
        // Data Artikel
        const artikelData = [
            // Ekonomi
            {
                category: 'ekonomi',
                title: 'Uang Saku dan Prioritas',
                icon: '💰',
                articles: [
                    {
                        title: 'Tips Mengatur Uang Jajan',
                        description: 'Cara simple atur uang jajan 10rb sehari',
                        link: '#'
                    },
                    {
                        title: 'Apa itu Inflasi?',
                        description: 'Kenapa harga bakso naik terus?',
                        link: '#'
                    },
                    {
                        title: 'Menabung di Celengan',
                        description: 'Mulai nabung dari koin receh',
                        link: '#'
                    }
                ]
            },
            
            // Matematika
            {
                category: 'matematika',
                title: 'Matematika Asyik',
                icon: '📐',
                articles: [
                    {
                        title: 'Perkalian Cepat 9',
                        description: 'Trik jari ajaib buat hafal perkalian 9',
                        link: '#'
                    },
                    {
                        title: 'Menghitung Diskon',
                        description: 'Cara hitung diskon pas belanja',
                        link: '#'
                    },
                    {
                        title: 'Luas dan Keliling',
                        description: 'Rumus sederhana buat ngerjain PR',
                        link: '#'
                    }
                ]
            },
            
            // IPA
            {
                category: 'ipa',
                title: 'Sains Seru',
                icon: '🔬',
                articles: [
                    {
                        title: 'Kenapa Langit Biru?',
                        description: 'Penjelasan simpel fenomena alam',
                        link: '#'
                    },
                    {
                        title: 'Fotosintesis Sederhana',
                        description: 'Cara tanaman bikin makanan sendiri',
                        link: '#'
                    },
                    {
                        title: 'Siklus Air',
                        description: 'Petualangan si tetes air',
                        link: '#'
                    }
                ]
            },
            
            // PKN
            {
                category: 'pkn',
                title: 'Pancasila Kita',
                icon: '🇮🇩',
                articles: [
                    {
                        title: '5 Sila Pancasila',
                        description: 'Hafal dan pahami dengan cerita',
                        link: '#'
                    },
                    {
                        title: 'Hak dan Kewajiban',
                        description: 'Di rumah dan di sekolah',
                        link: '#'
                    },
                    {
                        title: 'Gotong Royong',
                        description: 'Kerja bareng itu asyik!',
                        link: '#'
                    }
                ]
            },
            
            // Tambahan untuk Ekonomi (kedua)
            {
                category: 'ekonomi',
                title: 'Belajar Ekonomi',
                icon: '💳',
                articles: [
                    {
                        title: 'Kebutuhan vs Keinginan',
                        description: 'Bedain mana yang penting',
                        link: '#'
                    },
                    {
                        title: 'Jualan Online Modal HP',
                        description: 'Ide jualan buat anak sekolah',
                        link: '#'
                    },
                    {
                        title: 'Investasi buat Remaja',
                        description: 'Mulai investasi dari sekarang',
                        link: '#'
                    }
                ]
            }
        ];

        // Fungsi untuk membuat kartu artikel
        function createArtikelCard(item) {
            const articlesHTML = item.articles.map(article => `
                <div class="artikel-item">
                    <h4>${article.title}</h4>
                    <p>${article.description}</p>
                    <a href="${article.link}" class="read-more">Baca selengkapnya →</a>
                </div>
            `).join('');

            return `
                <div class="artikel-card ${item.category}" data-category="${item.category}">
                    <div class="card-header">
                        <div class="emoji-icon">${item.icon}</div>
                        <h3>${item.title}</h3>
                    </div>
                    <div class="card-body">
                        ${articlesHTML}
                    </div>
                </div>
            `;
        }

        // Fungsi untuk menampilkan semua artikel
        function displayAllArticles() {
            const container = document.getElementById('artikel-container');
            container.innerHTML = artikelData.map(item => createArtikelCard(item)).join('');
        }

        // Fungsi untuk filter artikel berdasarkan kategori
        function filterArticles(category) {
            const container = document.getElementById('artikel-container');
            
            if (category === 'all') {
                container.innerHTML = artikelData.map(item => createArtikelCard(item)).join('');
            } else {
                const filteredData = artikelData.filter(item => item.category === category);
                container.innerHTML = filteredData.map(item => createArtikelCard(item)).join('');
            }
        }

        // Fungsi untuk mengupdate active filter button
        function updateActiveFilter(activeBtn) {
            document.querySelectorAll('.filter-btn').forEach(btn => {
                btn.classList.remove('active-filter');
            });
            activeBtn.classList.add('active-filter');
        }

        // Fungsi untuk smooth scroll saat klik nav
        function setupSmoothScroll() {
            document.querySelectorAll('.nav-menu a').forEach(anchor => {
                anchor.addEventListener('click', function(e) {
                    e.preventDefault();
                    const targetId = this.getAttribute('href');
                    
                    // Update active class di nav
                    document.querySelectorAll('.nav-menu a').forEach(link => {
                        link.classList.remove('active');
                    });
                    this.classList.add('active');
                    
                    // Scroll ke section
                    if (targetId === '#home') {
                        window.scrollTo({
                            top: 0,
                            behavior: 'smooth'
                        });
                    } else {
                        const section = document.querySelector(targetId);
                        if (section) {
                            section.scrollIntoView({ behavior: 'smooth' });
                            
                            // Trigger filter sesuai kategori
                            const category = targetId.substring(1); // hapus #
                            if (category !== 'home') {
                                const filterBtn = document.querySelector(`[data-category="${category}"]`);
                                if (filterBtn) {
                                    filterBtn.click();
                                }
                            }
                        }
                    }
                });
            });
        }

        // Inisialisasi saat halaman dimuat
        document.addEventListener('DOMContentLoaded', function() {
            // Tampilkan semua artikel
            displayAllArticles();
            
            // Setup filter buttons
            const filterButtons = document.querySelectorAll('.filter-btn');
            filterButtons.forEach(btn => {
                btn.addEventListener('click', function() {
                    const category = this.getAttribute('data-category');
                    filterArticles(category);
                    updateActiveFilter(this);
                    
                    // Update active class di nav sesuai kategori
                    document.querySelectorAll('.nav-menu a').forEach(link => {
                        link.classList.remove('active');
                        if (link.getAttribute('href') === `#${category}`) {
                            link.classList.add('active');
                        } else if (category === 'all' && link.getAttribute('href') === '#home') {
                            link.classList.add('active');
                        }
                    });
                });
            });
            
            // Setup smooth scroll
            setupSmoothScroll();
            
            // Tambahkan efek scroll untuk navbar
            window.addEventListener('scroll', function() {
                const navbar = document.querySelector('.navbar');
                if (window.scrollY > 100) {
                    navbar.style.padding = '0.5rem 0';
                } else {
                    navbar.style.padding = '1rem 0';
                }
            });
            
            // Animasi sederhana untuk kartu
            const observer = new IntersectionObserver((entries) => {
                entries.forEach(entry => {
                    if (entry.isIntersecting) {
                        entry.target.style.opacity = '1';
                        entry.target.style.transform = 'translateY(0)';
                    }
                });
            }, { threshold: 0.1 });
            
            document.querySelectorAll('.artikel-card').forEach(card => {
                card.style.opacity = '0';
                card.style.transform = 'translateY(20px)';
                card.style.transition = 'all 0.5s ease';
                observer.observe(card);
            });
        });

        // Tambahkan fungsi untuk menampilkan pesan selamat datang di console
        console.log('🎉 Selamat datang di website pertama Senor de Zafry!');
        console.log('Umur 17 tahun, sekolah di Faqih Ahsayim');
        console.log('Semangat terus belajar membuat website! 🚀');
    </script>
</body>
</html>
