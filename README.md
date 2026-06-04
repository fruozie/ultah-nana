<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy 27th Birthday, Nana! 💖</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <!-- SweetAlert2 untuk Pop-up lucu -->
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
    <!-- Canvas Confetti -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <style>
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #fce4ec 0%, #f8bbd0 100%);
            min-height: 100vh;
            overflow-x: hidden;
        }
        .pacifico-font {
            font-family: 'Pacifico', cursive;
        }
        /* Polaroid Effect */
        .polaroid {
            background: white;
            padding: 10px 10px 20px 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
            transition: transform 0.3s ease;
        }
        .polaroid:hover {
            transform: scale(1.05) rotate(0deg) !important;
            z-index: 10;
        }
        .polaroid img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            border: 1px solid #ddd;
        }
        .polaroid-caption {
            font-family: 'Pacifico', cursive;
            text-align: center;
            margin-top: 10px;
            color: #333;
            font-size: 1.1rem;
        }
        /* Floating Music Button */
        #music-btn {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: #ff4081;
            color: white;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
            cursor: pointer;
            z-index: 50;
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body class="text-gray-800 pb-20">

    <!-- Audio Player (Hidden) -->
    <!-- Pastikan file raindance.mp3 ada di folder yang sama -->
    <audio id="bg-music" loop>
        <source src="raindance.mp3" type="audio/mpeg">
    </audio>

    <!-- Music Toggle Button -->
    <button id="music-btn" onclick="toggleMusic()" title="Putar/Jeda Musik">
        🎵
    </button>

    <div class="max-w-4xl mx-auto px-4 py-12">
        <!-- Header Section -->
        <header class="text-center mb-16 relative">
            <div class="absolute inset-0 flex justify-center items-center opacity-10">
                <span class="text-9xl">🎂</span>
            </div>
            <h1 class="pacifico-font text-5xl md:text-7xl text-pink-600 mb-4 relative z-10 animate-bounce">
                Happy Birthday, Nana!
            </h1>
            <p class="text-xl md:text-2xl font-semibold text-pink-800">
                Cieee yang udah umur 27 tahun... 😝🎉
            </p>
        </header>

        <!-- Story Section -->
        <section class="bg-white/80 backdrop-blur-sm rounded-3xl p-8 shadow-xl mb-16 text-center">
            <h2 class="text-3xl font-bold text-pink-500 mb-6 pacifico-font">Our Roblox Love Story 🎮💖</h2>
            <div class="space-y-4 text-lg">
                <p>
                    Hahaha, masih nggak nyangka ya kita ketemu di dalem game Roblox. Dari yang cuma main bareng, eh keterusan jadi saling ngabarin tiap hari.
                </p>
                <p>
                    Sejak <span class="font-bold text-pink-600">3 Oktober 2025</span>, hari-hari brondongmu yang masih 23 tahun ini jadi jauh lebih seru semenjak ada kamu, Mutmainah sayang. 🥰
                </p>
                <p>
                    Walaupun kita LDR-an, cuma bisa virtualan dan belum pernah ketemu tatap muka sama sekali, tapi rasanya dekeeet banget. Beda 4 tahun nggak masalah dong ya, kan aku tetep bisa jagain kamu (lewat chat hahaha).
                </p>
                <p class="font-bold text-xl mt-6 text-pink-600">
                    Semoga di umur 27 ini, kamu makin cantik, makin sukses, panjang umur, dan semoga kita bisa cepet-cepet ketemu di dunia nyata ya, nggak di Roblox terus! 😜
                </p>
            </div>
            <button onclick="showLoveMessage()" class="mt-8 bg-pink-500 hover:bg-pink-600 text-white font-bold py-3 px-8 rounded-full shadow-lg transition transform hover:-translate-y-1">
                Pencet Ini Coba! 💌
            </button>
        </section>

        <!-- Gallery Section -->
        <section>
            <h2 class="text-3xl font-bold text-center text-pink-600 mb-10 pacifico-font">Galeri Ayang Nana ✨</h2>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-8">
                
                <!-- Foto 1 -->
                <div class="polaroid transform -rotate-3">
                    <img src="IMG-20260519-WA0009.jpg" alt="Nana 1">
                    <div class="polaroid-caption">Pake kacamata + filter = Gemes maksimal! 😍</div>
                </div>

                <!-- Foto 2 -->
                <div class="polaroid transform rotate-2">
                    <img src="IMG-20260420-WA0000.jpg" alt="Nana 2">
                    <div class="polaroid-caption">Senyumnya itu lho, bikin meleleh 🫠</div>
                </div>

                <!-- Foto 3 -->
                <div class="polaroid transform -rotate-1">
                    <img src="IMG-20260329-WA0011.jpg" alt="Nana 3">
                    <div class="polaroid-caption">Muka melet isengnya keluar 😋</div>
                </div>

                <!-- Foto 4 -->
                <div class="polaroid transform rotate-3">
                    <img src="IMG-20260327-WA0033.jpg" alt="Nana 4">
                    <div class="polaroid-caption">Kerja keras bagai quda semangat ya sayang 👷‍♀️</div>
                </div>

                <!-- Foto 5 -->
                <div class="polaroid transform -rotate-2">
                    <img src="IMG-20260329-WA0001.jpg" alt="Nana 5">
                    <div class="polaroid-caption">Hoodie mode on, tetep cantik! 🥺</div>
                </div>

                <!-- Foto 6 -->
                <div class="polaroid transform rotate-1">
                    <img src="IMG-20260223-WA0004.jpg" alt="Nana 6">
                    <div class="polaroid-caption">MasyaAllah... cantiknya pacarku 💜</div>
                </div>

                <!-- Foto 7 -->
                <div class="polaroid transform -rotate-3">
                    <img src="IMG-20260118-WA0049.jpg" alt="Nana 7">
                    <div class="polaroid-caption">Halo dari kaca! 👋</div>
                </div>

                <!-- Foto 8 -->
                <div class="polaroid transform rotate-2">
                    <img src="IMG-20260107-WA0140.jpg" alt="Nana 8">
                    <div class="polaroid-caption">Jalan-jalan pagi nih ceritanya? 🌳</div>
                </div>

                <!-- Foto 9 -->
                <div class="polaroid transform -rotate-1">
                    <img src="IMG-20260527-WA0003.jpg" alt="Nana 9">
                    <div class="polaroid-caption">Tatapan maut yang bikin aku jatuh cinta di Roblox 😆❤️</div>
                </div>

            </div>
        </section>
        
        <footer class="mt-16 text-center text-pink-700 font-semibold">
            <p>Dibuat dengan penuh ❤️ oleh Aditya Fahrur Rozi (Si Brondong 23 Tahun)</p>
        </footer>
    </div>

    <!-- Scripts -->
    <script>
        // Confetti saat halaman dimuat
        window.onload = function() {
            var duration = 3000;
            var end = Date.now() + duration;

            (function frame() {
                confetti({
                    particleCount: 5,
                    angle: 60,
                    spread: 55,
                    origin: { x: 0 },
                    colors: ['#ff0000', '#ffc0cb', '#ff69b4']
                });
                confetti({
                    particleCount: 5,
                    angle: 120,
                    spread: 55,
                    origin: { x: 1 },
                    colors: ['#ff0000', '#ffc0cb', '#ff69b4']
                });

                if (Date.now() < end) {
                    requestAnimationFrame(frame);
                }
            }());
            
            // Pop up instruksi musik
            setTimeout(() => {
                Swal.fire({
                    title: 'Hai Sayang!',
                    text: 'Jangan lupa klik ikon musik (🎵) di pojok kanan bawah ya biar lagunya (Dave - Rain Dance) muter! Biar makin syahdu bacanya hehe.',
                    icon: 'info',
                    confirmButtonText: 'Oke Sayang!',
                    confirmButtonColor: '#ec4899'
                });
            }, 1000);
        };

        // Pesan Cinta dengan SweetAlert
        function showLoveMessage() {
            Swal.fire({
                title: 'I Love You, Nana! ❤️',
                text: 'Selamat ulang tahun yang ke-27! Maaf ya cuma bisa ngasih kejutan virtual kayak gini dulu. Doain semoga rezekiku lancar biar kita bisa cepet ketemu ya sayang!',
                imageUrl: 'IMG-20260223-WA0004.jpg',
                imageWidth: 200,
                imageHeight: 250,
                imageAlt: 'Foto Nana',
                confirmButtonText: 'I Love You Too, Aditya! 😘',
                confirmButtonColor: '#ff4081'
            }).then((result) => {
                if (result.isConfirmed) {
                    confetti({
                        particleCount: 100,
                        spread: 70,
                        origin: { y: 0.6 },
                        colors: ['#ff4081', '#ffffff']
                    });
                }
            });
        }

        // Kontrol Musik
        let isPlaying = false;
        const music = document.getElementById('bg-music');
        const btn = document.getElementById('music-btn');

        function toggleMusic() {
            if (isPlaying) {
                music.pause();
                btn.innerHTML = '🎵';
                btn.style.animation = 'none';
            } else {
                music.play();
                btn.innerHTML = '⏸️';
                btn.style.animation = 'pulse 2s infinite';
            }
            isPlaying = !isPlaying;
        }
    </script>
</body>
</html><!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Happy 27th Birthday, Nana! 💖</title>
    <!-- Tailwind CSS -->
    <script src="https://cdn.tailwindcss.com"></script>
    <!-- Google Fonts -->
    <link href="https://fonts.googleapis.com/css2?family=Pacifico&family=Poppins:wght@300;400;600&display=swap" rel="stylesheet">
    <!-- SweetAlert2 untuk Pop-up lucu -->
    <script src="https://cdn.jsdelivr.net/npm/sweetalert2@11"></script>
    <!-- Canvas Confetti -->
    <script src="https://cdn.jsdelivr.net/npm/canvas-confetti@1.6.0/dist/confetti.browser.min.js"></script>

    <style>
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #fce4ec 0%, #f8bbd0 100%);
            min-height: 100vh;
            overflow-x: hidden;
        }
        .pacifico-font {
            font-family: 'Pacifico', cursive;
        }
        /* Polaroid Effect */
        .polaroid {
            background: white;
            padding: 10px 10px 20px 10px;
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
            transition: transform 0.3s ease;
        }
        .polaroid:hover {
            transform: scale(1.05) rotate(0deg) !important;
            z-index: 10;
        }
        .polaroid img {
            width: 100%;
            height: 250px;
            object-fit: cover;
            border: 1px solid #ddd;
        }
        .polaroid-caption {
            font-family: 'Pacifico', cursive;
            text-align: center;
            margin-top: 10px;
            color: #333;
            font-size: 1.1rem;
        }
        /* Floating Music Button */
        #music-btn {
            position: fixed;
            bottom: 20px;
            right: 20px;
            background: #ff4081;
            color: white;
            border-radius: 50%;
            width: 60px;
            height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 24px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.3);
            cursor: pointer;
            z-index: 50;
            animation: pulse 2s infinite;
        }
        @keyframes pulse {
            0% { transform: scale(1); }
            50% { transform: scale(1.1); }
            100% { transform: scale(1); }
        }
    </style>
</head>
<body class="text-gray-800 pb-20">

    <!-- Audio Player (Hidden) -->
    <!-- Pastikan file raindance.mp3 ada di folder yang sama -->
    <audio id="bg-music" loop>
        <source src="raindance.mp3" type="audio/mpeg">
    </audio>

    <!-- Music Toggle Button -->
    <button id="music-btn" onclick="toggleMusic()" title="Putar/Jeda Musik">
        🎵
    </button>

    <div class="max-w-4xl mx-auto px-4 py-12">
        <!-- Header Section -->
        <header class="text-center mb-16 relative">
            <div class="absolute inset-0 flex justify-center items-center opacity-10">
                <span class="text-9xl">🎂</span>
            </div>
            <h1 class="pacifico-font text-5xl md:text-7xl text-pink-600 mb-4 relative z-10 animate-bounce">
                Happy Birthday, Nana!
            </h1>
            <p class="text-xl md:text-2xl font-semibold text-pink-800">
                Cieee yang udah umur 27 tahun... 😝🎉
            </p>
        </header>

        <!-- Story Section -->
        <section class="bg-white/80 backdrop-blur-sm rounded-3xl p-8 shadow-xl mb-16 text-center">
            <h2 class="text-3xl font-bold text-pink-500 mb-6 pacifico-font">Our Roblox Love Story 🎮💖</h2>
            <div class="space-y-4 text-lg">
                <p>
                    Hahaha, masih nggak nyangka ya kita ketemu di dalem game Roblox. Dari yang cuma main bareng, eh keterusan jadi saling ngabarin tiap hari.
                </p>
                <p>
                    Sejak <span class="font-bold text-pink-600">3 Oktober 2025</span>, hari-hari brondongmu yang masih 23 tahun ini jadi jauh lebih seru semenjak ada kamu, Mutmainah sayang. 🥰
                </p>
                <p>
                    Walaupun kita LDR-an, cuma bisa virtualan dan belum pernah ketemu tatap muka sama sekali, tapi rasanya dekeeet banget. Beda 4 tahun nggak masalah dong ya, kan aku tetep bisa jagain kamu (lewat chat hahaha).
                </p>
                <p class="font-bold text-xl mt-6 text-pink-600">
                    Semoga di umur 27 ini, kamu makin cantik, makin sukses, panjang umur, dan semoga kita bisa cepet-cepet ketemu di dunia nyata ya, nggak di Roblox terus! 😜
                </p>
            </div>
            <button onclick="showLoveMessage()" class="mt-8 bg-pink-500 hover:bg-pink-600 text-white font-bold py-3 px-8 rounded-full shadow-lg transition transform hover:-translate-y-1">
                Pencet Ini Coba! 💌
            </button>
        </section>

        <!-- Gallery Section -->
        <section>
            <h2 class="text-3xl font-bold text-center text-pink-600 mb-10 pacifico-font">Galeri Ayang Nana ✨</h2>
            
            <div class="grid grid-cols-1 sm:grid-cols-2 md:grid-cols-3 gap-8">
                
                <!-- Foto 1 -->
                <div class="polaroid transform -rotate-3">
                    <img src="IMG-20260519-WA0009.jpg" alt="Nana 1">
                    <div class="polaroid-caption">Pake kacamata + filter = Gemes maksimal! 😍</div>
                </div>

                <!-- Foto 2 -->
                <div class="polaroid transform rotate-2">
                    <img src="IMG-20260420-WA0000.jpg" alt="Nana 2">
                    <div class="polaroid-caption">Senyumnya itu lho, bikin meleleh 🫠</div>
                </div>

                <!-- Foto 3 -->
                <div class="polaroid transform -rotate-1">
                    <img src="IMG-20260329-WA0011.jpg" alt="Nana 3">
                    <div class="polaroid-caption">Muka melet isengnya keluar 😋</div>
                </div>

                <!-- Foto 4 -->
                <div class="polaroid transform rotate-3">
                    <img src="IMG-20260327-WA0033.jpg" alt="Nana 4">
                    <div class="polaroid-caption">Kerja keras bagai quda semangat ya sayang 👷‍♀️</div>
                </div>

                <!-- Foto 5 -->
                <div class="polaroid transform -rotate-2">
                    <img src="IMG-20260329-WA0001.jpg" alt="Nana 5">
                    <div class="polaroid-caption">Hoodie mode on, tetep cantik! 🥺</div>
                </div>

                <!-- Foto 6 -->
                <div class="polaroid transform rotate-1">
                    <img src="IMG-20260223-WA0004.jpg" alt="Nana 6">
                    <div class="polaroid-caption">MasyaAllah... cantiknya pacarku 💜</div>
                </div>

                <!-- Foto 7 -->
                <div class="polaroid transform -rotate-3">
                    <img src="IMG-20260118-WA0049.jpg" alt="Nana 7">
                    <div class="polaroid-caption">Halo dari kaca! 👋</div>
                </div>

                <!-- Foto 8 -->
                <div class="polaroid transform rotate-2">
                    <img src="IMG-20260107-WA0140.jpg" alt="Nana 8">
                    <div class="polaroid-caption">Jalan-jalan pagi nih ceritanya? 🌳</div>
                </div>

                <!-- Foto 9 -->
                <div class="polaroid transform -rotate-1">
                    <img src="IMG-20260527-WA0003.jpg" alt="Nana 9">
                    <div class="polaroid-caption">Tatapan maut yang bikin aku jatuh cinta di Roblox 😆❤️</div>
                </div>

            </div>
        </section>
        
        <footer class="mt-16 text-center text-pink-700 font-semibold">
            <p>Dibuat dengan penuh ❤️ oleh Aditya Fahrur Rozi (Si Brondong 23 Tahun)</p>
        </footer>
    </div>

    <!-- Scripts -->
    <script>
        // Confetti saat halaman dimuat
        window.onload = function() {
            var duration = 3000;
            var end = Date.now() + duration;

            (function frame() {
                confetti({
                    particleCount: 5,
                    angle: 60,
                    spread: 55,
                    origin: { x: 0 },
                    colors: ['#ff0000', '#ffc0cb', '#ff69b4']
                });
                confetti({
                    particleCount: 5,
                    angle: 120,
                    spread: 55,
                    origin: { x: 1 },
                    colors: ['#ff0000', '#ffc0cb', '#ff69b4']
                });

                if (Date.now() < end) {
                    requestAnimationFrame(frame);
                }
            }());
            
            // Pop up instruksi musik
            setTimeout(() => {
                Swal.fire({
                    title: 'Hai Sayang!',
                    text: 'Jangan lupa klik ikon musik (🎵) di pojok kanan bawah ya biar lagunya (Dave - Rain Dance) muter! Biar makin syahdu bacanya hehe.',
                    icon: 'info',
                    confirmButtonText: 'Oke Sayang!',
                    confirmButtonColor: '#ec4899'
                });
            }, 1000);
        };

        // Pesan Cinta dengan SweetAlert
        function showLoveMessage() {
            Swal.fire({
                title: 'I Love You, Nana! ❤️',
                text: 'Selamat ulang tahun yang ke-27! Maaf ya cuma bisa ngasih kejutan virtual kayak gini dulu. Doain semoga rezekiku lancar biar kita bisa cepet ketemu ya sayang!',
                imageUrl: 'IMG-20260223-WA0004.jpg',
                imageWidth: 200,
                imageHeight: 250,
                imageAlt: 'Foto Nana',
                confirmButtonText: 'I Love You Too, Aditya! 😘',
                confirmButtonColor: '#ff4081'
            }).then((result) => {
                if (result.isConfirmed) {
                    confetti({
                        particleCount: 100,
                        spread: 70,
                        origin: { y: 0.6 },
                        colors: ['#ff4081', '#ffffff']
                    });
                }
            });
        }

        // Kontrol Musik
        let isPlaying = false;
        const music = document.getElementById('bg-music');
        const btn = document.getElementById('music-btn');

        function toggleMusic() {
            if (isPlaying) {
                music.pause();
                btn.innerHTML = '🎵';
                btn.style.animation = 'none';
            } else {
                music.play();
                btn.innerHTML = '⏸️';
                btn.style.animation = 'pulse 2s infinite';
            }
            isPlaying = !isPlaying;
        }
    </script>
</body>
</html>
