<!DOCTYPE html>
<html lang="id" class="scroll-smooth">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>PT Tujuh Bersaudara | Solusi Finansial Premium</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css" rel="stylesheet">
    <link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,700;1,700&family=Inter:wght@300;400;600;900&display=swap" rel="stylesheet">
    <style>
        :root { --gold: #D4AF37; --dark: #080808; }
        body { font-family: 'Inter', sans-serif; background-color: var(--dark); color: white; overflow-x: hidden; }
        .serif { font-family: 'Playfair Display', serif; }
        
        /* Efek Kaca Navigasi */
        .nav-glass {
            background: rgba(8, 8, 8, 0.85);
            backdrop-filter: blur(15px);
            border-bottom: 1px solid rgba(212, 175, 55, 0.2);
            transition: all 0.3s ease;
        }

        .gold-gradient-text {
            background: linear-gradient(135deg, #BF953F, #FCF6BA, #B38728);
            -webkit-background-clip: text;
            -webkit-text-fill-color: transparent;
        }

        .premium-card {
            background: linear-gradient(145deg, rgba(255,255,255,0.03) 0%, rgba(255,255,255,0.01) 100%);
            border: 1px solid rgba(212, 175, 55, 0.1);
            transition: all 0.4s cubic-bezier(0.175, 0.885, 0.32, 1.275);
        }

        .premium-card:hover {
            border-color: var(--gold);
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0,0,0,0.4);
        }

        /* Animasi Background */
        .bg-glow {
            position: absolute;
            width: 400px;
            height: 400px;
            background: radial-gradient(circle, rgba(212, 175, 55, 0.07) 0%, rgba(0,0,0,0) 70%);
            border-radius: 50%;
            z-index: -1;
        }
    </style>
</head>
<body>

    <nav class="fixed top-0 w-full z-[100] nav-glass">
        <div class="container mx-auto px-6 py-4 flex justify-between items-center">
            <div class="flex items-center space-x-3">
                <div class="w-10 h-10 border-2 border-[#D4AF37] rounded-lg flex items-center justify-center font-bold text-[#D4AF37] italic shadow-inner">TB</div>
                <div class="leading-tight">
                    <h1 class="text-lg font-black tracking-tighter serif uppercase italic">PT Tujuh Bersaudara</h1>
                    <p class="text-[9px] text-[#D4AF37] tracking-[0.4em] font-bold uppercase">Premier Solutions</p>
                </div>
            </div>
            
            <div class="hidden lg:flex space-x-10 text-[10px] font-bold uppercase tracking-[0.2em] items-center">
                <a href="#home" class="hover:text-[#D4AF37] transition duration-300">Beranda</a>
                <a href="#layanan" class="hover:text-[#D4AF37] transition duration-300">Layanan</a>
                <a href="#kontak" class="hover:text-[#D4AF37] transition duration-300">Hubungi Kami</a>
                <a href="https://wa.me/6283111597115" target="_blank" class="bg-[#D4AF37] text-black px-6 py-2 rounded-full hover:bg-white transition duration-500 shadow-lg shadow-yellow-900/20">Chat Admin</a>
            </div>

            <div class="lg:hidden text-[#D4AF37]">
                <i class="fas fa-bars text-2xl"></i>
            </div>
        </div>
    </nav>

    <section id="home" class="relative min-h-screen flex items-center px-6 pt-20">
        <div class="bg-glow top-20 right-20"></div>
        <div class="bg-glow bottom-20 left-10"></div>
        
        <div class="container mx-auto grid lg:grid-cols-2 gap-12 items-center">
            <div class="space-y-8">
                <div class="inline-block px-4 py-1 border border-[#D4AF37]/30 rounded-full bg-[#D4AF37]/5">
                    <span class="text-[10px] font-bold tracking-[0.3em] uppercase text-[#D4AF37]">Pusat Gadai Terpercaya Jambi</span>
                </div>
                <h2 class="text-5xl lg:text-7xl font-black leading-none serif">
                    Aset Anda, <br><span class="gold-gradient-text italic">Modal Masa Depan.</span>
                </h2>
                <p class="text-gray-400 text-lg font-light leading-relaxed max-w-lg">
                    Layanan gadai eksklusif dengan taksiran tertinggi untuk Kendaraan, Elektronik, dan Barang Mewah. Keamanan terjamin dengan proses yang sangat cepat.
                </p>
                <div class="flex flex-wrap gap-5">
                    <a href="https://wa.me/6283111597115" class="px-10 py-4 bg-white text-black font-black rounded-xl hover:bg-[#D4AF37] transition duration-500 transform hover:-translate-y-1 shadow-2xl">AJUKAN SEKARANG</a>
                    <div class="flex items-center space-x-3 text-[#D4AF37]">
                        <div class="w-10 h-[1px] bg-[#D4AF37]"></div>
                        <span class="text-xs font-bold tracking-widest uppercase italic">Sukses Bersama</span>
                    </div>
                </div>
            </div>
            <div class="relative">
                <img src="https://images.unsplash.com/photo-1560520653-9e0e4c89eb11?auto=format&fit=crop&q=80&w=1000" class="rounded-[3rem] border border-white/10 shadow-2xl grayscale hover:grayscale-0 transition duration-1000" alt="Finance">
            </div>
        </div>
    </section>

    <section id="layanan" class="py-32 px-6">
        <div class="container mx-auto">
            <div class="text-center max-w-2xl mx-auto mb-20 space-y-4">
                <h2 class="text-4xl font-bold serif italic">Layanan Jaminan Kami</h2>
                <p class="text-gray-500 text-sm tracking-widest uppercase">Kami Memberikan Nilai Lebih Untuk Barang Berharga Anda</p>
            </div>
            
            <div class="grid md:grid-cols-3 gap-8">
                <div class="premium-card p-12 rounded-[3rem] text-center space-y-6">
                    <i class="fas fa-car-side text-4xl text-[#D4AF37]"></i>
                    <h4 class="text-2xl font-bold serif">Kendaraan</h4>
                    <p class="text-gray-500 text-sm leading-relaxed">Menerima unit Motor & Mobil atau hanya BPKB dengan penyimpanan gudang yang aman dan berasuransi.</p>
                </div>
                <div class="premium-card p-12 rounded-[3rem] text-center space-y-6 border-[#D4AF37]/40 bg-[#D4AF37]/5">
                    <i class="fas fa-laptop text-4xl text-[#D4AF37]"></i>
                    <h4 class="text-2xl font-bold serif">Elektronik Premium</h4>
                    <p class="text-gray-400 text-sm leading-relaxed">Gadai iPhone, MacBook, Laptop Gaming, hingga Kamera DSLR. Cair dalam 15 menit setelah cek unit.</p>
                </div>
                <div class="premium-card p-12 rounded-[3rem] text-center space-y-6">
                    <i class="fas fa-tv text-4xl text-[#D4AF37]"></i>
                    <h4 class="text-2xl font-bold serif">Alat Rumah Tangga</h4>
                    <p class="text-gray-500 text-sm leading-relaxed">Punya TV LED atau barang elektronik lain? Kami siap memberikan dana segar dengan proses tanpa ribet.</p>
                </div>
            </div>
        </div>
    </section>

    <section id="kontak" class="py-32 px-6 border-t border-white/5 bg-[#050505]">
        <div class="container mx-auto max-w-5xl">
            <div class="grid lg:grid-cols-2 gap-16 items-center">
                <div class="space-y-8">
                    <h2 class="text-4xl font-bold serif italic leading-tight">Siap Membantu Keuangan Anda Sekarang.</h2>
                    <p class="text-gray-400">Hubungi tim konsultan kami di Jambi untuk mendapatkan penawaran bunga terbaik dan nilai taksiran tertinggi.</p>
                    <div class="space-y-4">
                        <div class="flex items-center space-x-4 group">
                            <div class="w-12 h-12 rounded-full border border-[#D4AF37]/30 flex items-center justify-center group-hover:bg-[#D4AF37] transition">
                                <i class="fab fa-whatsapp text-[#D4AF37] group-hover:text-black"></i>
                            </div>
                            <span class="text-xl font-bold tracking-tight">0831-1159-7115</span>
                        </div>
                        <div class="flex items-center space-x-4 group">
                            <div class="w-12 h-12 rounded-full border border-[#D4AF37]/30 flex items-center justify-center group-hover:bg-[#D4AF37] transition">
                                <i class="fas fa-location-dot text-[#D4AF37] group-hover:text-black"></i>
                            </div>
                            <span class="text-lg">Kota Jambi, Provinsi Jambi</span>
                        </div>
                    </div>
                </div>
                <div class="premium-card p-10 rounded-[3rem] bg-white/5">
                    <h4 class="text-xl font-bold mb-6 italic">Kirim Pesan Cepat</h4>
                    <form class="space-y-4">
                        <input type="text" placeholder="Nama Anda" class="w-full bg-black/40 border border-white/10 p-4 rounded-xl focus:border-[#D4AF37] outline-none">
                        <textarea placeholder="Barang yang ingin digadai (Contoh: Motor NMAX 2022)" class="w-full bg-black/40 border border-white/10 p-4 rounded-xl focus:border-[#D4AF37] outline-none h-32"></textarea>
                        <a href="https://wa.me/6283111597115" class="block w-full py-4 bg-[#D4AF37] text-black text-center font-bold rounded-xl hover:bg-white transition">KIRIM VIA WHATSAPP</a>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <footer class="py-12 px-6 border-t border-white/5 text-center">
        <p class="text-[10px] font-bold tracking-[0.5em] text-[#D4AF37] uppercase mb-4">PT Tujuh Bersaudara - Sukses Bersama</p>
        <p class="text-gray-600 text-[10px] uppercase tracking-widest italic">&copy; 2026 Hak Cipta Dilindungi. Jambi, Indonesia.</p>
    </footer>

    <a href="https://wa.me/6283111597115" class="fixed bottom-8 right-8 w-14 h-14 bg-[#25D366] rounded-full flex items-center justify-center text-white text-2xl shadow-2xl hover:scale-110 transition z-[150]">
        <i class="fab fa-whatsapp"></i>
    </a>

</body>
</html>
