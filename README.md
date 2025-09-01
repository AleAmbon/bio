ikhi
<!DOCTYPE html>
<html lang="id">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Riski Ollan - Portfolio</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        @import url('https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600;700&display=swap');
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Poppins', sans-serif;
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
            color: #333;
            line-height: 1.6;
            scroll-behavior: smooth;
        }
        
        .glass-card {
            background: rgba(255, 255, 255, 0.25);
            backdrop-filter: blur(10px);
            border: 1px solid rgba(255, 255, 255, 0.18);
            border-radius: 20px;
            box-shadow: 0 8px 32px 0 rgba(31, 38, 135, 0.37);
        }
        
        .skill-bar {
            transition: all 0.3s ease;
            transform-origin: left;
        }
        
        .skill-bar:hover {
            transform: scaleX(1.05);
        }
        
        .floating {
            animation: float 6s ease-in-out infinite;
        }
        
        @keyframes float {
            0% { transform: translateY(0px); }
            50% { transform: translateY(-20px); }
            100% { transform: translateY(0px); }
        }
        
        .typewriter {
            overflow: hidden;
            border-right: .15em solid orange;
            white-space: nowrap;
            animation: typing 3.5s steps(40, end), blink-caret .75s step-end infinite;
        }
        
        @keyframes typing {
            from { width: 0 }
            to { width: 100% }
        }
        
        @keyframes blink-caret {
            from, to { border-color: transparent }
            50% { border-color: orange; }
        }
        
        .card-hover {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        
        .card-hover:hover {
            transform: translateY(-10px);
            box-shadow: 0 20px 40px rgba(0, 0, 0, 0.2);
        }
        
        .timeline-item {
            position: relative;
            padding-left: 30px;
            margin-bottom: 30px;
        }
        
        .timeline-item::before {
            content: '';
            position: absolute;
            left: 0;
            top: 8px;
            width: 12px;
            height: 12px;
            border-radius: 50%;
            background: #f97316;
        }
        
        .timeline-connector {
            position: absolute;
            left: 5px;
            top: 20px;
            bottom: -10px;
            width: 2px;
            background: #f97316;
        }
        
        .ai-gradient {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 50%, #f093fb 100%);
        }
    </style>
</head>
<body class="min-h-screen">
    <!-- Navigation -->
    <nav class="fixed w-full z-50 bg-black bg-opacity-50 backdrop-blur-sm">
        <div class="container mx-auto px-6 py-4">
            <div class="flex justify-between items-center">
                <div class="text-white text-2xl font-bold">Riski Ollan</div>
                <div class="hidden md:flex space-x-8">
                    <a href="#home" class="text-white hover:text-orange-400 transition-colors">Home</a>
                    <a href="#about" class="text-white hover:text-orange-400 transition-colors">Tentang</a>
                    <a href="#education" class="text-white hover:text-orange-400 transition-colors">Pendidikan</a>
                    <a href="#organizations" class="text-white hover:text-orange-400 transition-colors">Organisasi</a>
                    <a href="#skills" class="text-white hover:text-orange-400 transition-colors">Keahlian</a>
                    <a href="#contact" class="text-white hover:text-orange-400 transition-colors">Kontak</a>
                </div>
                <div class="md:hidden text-white">
                    <i class="fas fa-bars text-2xl"></i>
                </div>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section id="home" class="min-h-screen flex items-center justify-center pt-20 pb-16 px-6">
        <div class="container mx-auto text-center">
            <div class="glass-card p-8 md:p-12 max-w-4xl mx-auto">
                <div class="flex flex-col md:flex-row items-center justify-center">
                    <div class="md:w-1/3 mb-8 md:mb-0">
                        <div class="w-48 h-48 mx-auto rounded-full overflow-hidden border-4 border-white shadow-2xl floating">
                            <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/5f26da60-edd6-4013-b245-289fddd412a2.png" alt="Portrait of Riski Ollan - professional young IT student from Ambon with confident smile, wearing formal attire against modern background" class="w-full h-full object-cover" onerror="this.src='data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNDAwIiBoZWlnaHQ9IjQwMCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cmVjdCB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIiBmaWxsPSIjNjc4OWVhIi8+PHRleHQgeD0iNTAlIiB5PSI1MCUiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIyNCIgZmlsbD0id2hpdGUiIHRleHQtYW5jaG9yPSJtaWRkbGUiIGR5PSIuM2VtIj5SaXNraSBPTExBTjwvdGV4dD48L3N2Zz4='">
                        </div>
                    </div>
                    <div class="md:w-2/3 md:pl-12">
                        <h1 class="text-4xl md:text-6xl font-bold text-white mb-4">Riski Ollan</h1>
                        <div class="typewriter text-xl md:text-2xl text-orange-300 mb-6">
                            AI Developer & Tech Enthusiast
                        </div>
                        <p class="text-white text-lg mb-8">
                            Mahasiswa Teknik Informatika yang passionate tentang pengembangan AI dan teknologi masa depan
                        </p>
                        <div class="flex justify-center space-x-4">
                            <a href="#contact" class="bg-orange-500 hover:bg-orange-600 text-white px-8 py-3 rounded-full font-semibold transition-colors">
                                Hubungi Saya
                            </a>
                            <a href="#projects" class="border-2 border-white text-white hover:bg-white hover:text-purple-700 px-8 py-3 rounded-full font-semibold transition-colors">
                                Lihat Projek
                            </a>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- About Section -->
    <section id="about" class="py-20 px-6 bg-white">
        <div class="container mx-auto">
            <h2 class="text-4xl font-bold text-center text-gray-800 mb-16">Tentang Saya</h2>
            <div class="grid md:grid-cols-2 gap-12 items-center">
                <div>
                    <div class="rounded-2xl overflow-hidden shadow-2xl">
                        <img src="https://storage.googleapis.com/workspace-0f70711f-8b4e-4d94-86f1-2a93ccde5887/image/adb2de20-fbe5-424b-8bc0-51ebd730ca0a.png" alt="Riski Ollan working on AI programming project with multiple screens showing code and machine learning models" class="w-full h-auto" onerror="this.src='data:image/svg+xml;base64,PHN2ZyB3aWR0aD0iNjAwIiBoZWlnaHQ9IjQwMCIgeG1sbnM9Imh0dHA6Ly93d3cudzMub3JnLzIwMDAvc3ZnIj48cmVjdCB3aWR0aD0iMTAwJSIgaGVpZ2h0PSIxMDAlIiBmaWxsPSIjZWVlIi8+PHRleHQgeD0iNTAlIiB5PSI1MCUiIGZvbnQtZmFtaWx5PSJBcmlhbCIgZm9udC1zaXplPSIyNCIgZmlsbD0iIzMzMyIgdGV4dC1hbmNob3I9Im1pZGRsZSIgZHk9Ii4zZW0iPlJpc2tpIE9sbGFuIC0gQUkgRGV2ZWxvcG1lbnQ8L3RleHQ+PC9zdmc+'">
                    </div>
                </div>
                <div>
                    <h3 class="text-2xl font-semibold text-gray-800 mb-6">Profil Singkat</h3>
                    <p class="text-gray-600 mb-6 leading-relaxed">
                        Saya Riski Ollan, mahasiswa Fakultas Teknik jurusan Informatika yang memiliki passion besar dalam dunia pemrograman berbasis Kecerdasan Buatan (AI). 
                        Berasal dari Ambon yang indah, saya membawa semangat dan dedikasi dalam setiap proyek yang saya kerjakan.
                    </p>
                    <p class="text-gray-600 mb-8 leading-relaxed">
                        Dengan latar belakang pendidikan teknik yang kuat dan pengalaman organisasi yang beragam, 
                        saya selalu bersemangat untuk mempelajari teknologi terbaru dan menerapkannya dalam menyelesaikan masalah nyata.
                    </p>
                    <div class="grid grid-cols-2 gap-4">
                        <div class="text-center p-4 bg-gradient-to-r from-blue-500 to-purple-600 rounded-lg text-white">
                            <div class="text-2xl font-bold">AI</div>
                            <div class="text-sm">Specialization</div>
                        </div>
                        <div class="text-center p-4 bg-gradient-to-r from-orange-500 to-red-600 rounded-lg text-white">
                            <div class="text-2xl font-bold">Web Dev</div>
                            <div class="text-sm">Expertise</div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Education Section -->
    <section id="education" class="py-20 px-6 bg-gray-100">
        <div class="container mx-auto">
            <h2 class="text-4xl font-bold text-center text-gray-800 mb-16">Pendidikan</h2>
            
            <div class="grid md:grid-cols-2 gap-12">
                <!-- Formal Education -->
                <div class="glass-card p-8">
                    <h3 class="text-2xl font-semibold text-white mb-8">Pendidikan Formal</h3>
                    <div class="space-y-8">
                        <div class="timeline-item">
                            <div class="timeline-connector"></div>
                            <h4 class="text-xl font-semibold text-white">Fakultas Teknik - Jurusan Informatika</h4>
                            <p class="text-orange-300 mb-2">Bidang: Pemrograman Berbasis AI</p>
                            <p class="text-gray-200">Mahasiswa aktif dengan fokus pada pengembangan Artificial Intelligence dan Machine Learning</p>
                        </div>
                        
                        <div class="timeline-item">
                            <div class="timeline-connector"></div>
                            <h4 class="text-xl font-semibold text-white">SMA 3 Ambon</h4>
                            <p class="text-orange-300 mb-2">Almamater</p>
                            <p class="text-gray-200">Lulus dengan nilai yang memuaskan dan aktif dalam kegiatan organisasi sekolah</p>
                        </div>
                    </div>
                </div>

                <!-- Personal Info -->
                <div class="glass-card p-8">
                    <h3 class="text-2xl font-semibold text-white mb-8">Informasi Pribadi</h3>
                    <div class="space-y-4">
                        <div class="flex items-center py-3 border-b border-white border-opacity-20">
                            <i class="fas fa-map-marker-alt text-orange-400 text-xl mr-4 w-8"></i>
                            <div>
                                <div class="text-white font-semibold">Tempat Lahir</div>
                                <div class="text-gray-200">Ambon</div>
                            </div>
                        </div>
                        
                        <div class="flex items-center py-3 border-b border-white border-opacity-20">
                            <i class="fas fa-home text-orange-400 text-xl mr-4 w-8"></i>
                            <div>
                                <div class="text-white font-semibold">Alamat Asal</div>
                                <div class="text-gray-200">Desa Batu Mera, Kab. Serimau, Teluk Ambon</div>
                            </div>
                        </div>
                        
                        <div class="flex items-center py-3 border-b border-white border-opacity-20">
                            <i class="fas fa-graduation-cap text-orange-400 text-xl mr-4 w-8"></i>
                            <div>
                                <div class="text-white font-semibold">Almamater</div>
                                <div class="text-gray-200">SMA 3 Ambon</div>
                            </div>
                        </div>
                        
                        <div class="flex items-center py-3">
                            <i class="fas fa-code text-orange-400 text-xl mr-4 w-8"></i>
                            <div>
                                <div class="text-white font-semibold">Bidang Keahlian</div>
                                <div class="text-gray-200">Pemrograman Berbasis AI</div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Organizations Section -->
    <section id="organizations" class="py-20 px-6 bg-white">
        <div class="container mx-auto">
            <h2 class="text-4xl font-bold text-center text-gray-800 mb-16">Pengalaman Organisasi</h2>
            
            <div class="grid md:grid-cols-2 lg:grid-cols-3 gap-8">
                <!-- BEM UPB -->
                <div class="glass-card p-6 card-hover">
                    <div class="text-center mb-6">
                        <div class="w-20 h-20 mx-auto bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center text-white text-2xl">
                            <i class="fas fa-users"></i>
                        </div>
                    </div>
                    <h3 class="text-xl font-semibold text-white text-center mb-4">BEM UPB</h3>
                    <p class="text-gray-200 text-center mb-4">Badan Eksekutif Mahasiswa Universitas</p>
                    <div class="bg-white bg-opacity-20 rounded-lg p-3 text-center">
                        <span class="text-orange-400 font-semibold">Staf Media dan Komunikasi</span>
                    </div>
                    <p class="text-gray-200 text-sm mt-4 text-center">
                        Bertanggung jawab dalam mengelola media sosial dan komunikasi organisasi
                    </p>
                </div>

                <!-- HMI Komisariat HUMTEK -->
                <div class="glass-card p-6 card-hover">
                    <div class="text-center mb-6">
                        <div class="w-20 h-20 mx-auto bg-gradient-to-r from-green-500 to-teal-600 rounded-full flex items-center justify-center text-white text-2xl">
                            <i class="fas fa-handshake"></i>
                        </div>
                    </div>
                    <h3 class="text-xl font-semibold text-white text-center mb-4">HMI Komisariat HUMTEK</h3>
                    <p class="text-gray-200 text-center mb-4">Himpunan Mahasiswa Islam</p>
                    <div class="bg-white bg-opacity-20 rounded-lg p-3 text-center">
                        <span class="text-orange-400 font-semibold">Anggota Aktif</span>
                    </div>
                    <p class="text-gray-200 text-sm mt-4 text-center">
                        Aktif dalam kegiatan keislaman dan pengembangan soft skill mahasiswa
                    </p>
                </div>

                <!-- Pelatihan Bangsa -->
                <div class="glass-card p-6 card-hover">
                    <div class="text-center mb-6">
                        <div class="w-20 h-20 mx-auto bg-gradient-to-r from-red-500 to-pink-600 rounded-full flex items-center justify-center text-white text-2xl">
                            <i class="fas fa-graduation-cap"></i>
                        </div>
                    </div>
                    <h3 class="text-xl font-semibold text-white text-center mb-4">Pelatihan Bangsa</h3>
                    <p class="text-gray-200 text-center mb-4">Program Pengembangan Diri</p>
                    <div class="bg-white bg-opacity-20 rounded-lg p-3 text-center">
                        <span class="text-orange-400 font-semibold">Peserta</span>
                    </div>
                    <p class="text-gray-200 text-sm mt-4 text-center">
                        Mengikuti pelatihan kepemimpinan dan pengembangan karakter di Bekasi
                    </p>
                </div>
            </div>
        </div>
    </section>

    <!-- Skills Section -->
    <section id="skills" class="py-20 px-6 bg-gray-100">
        <div class="container mx-auto">
            <h2 class="text-4xl font-bold text-center text-gray-800 mb-16">Keahlian Teknis</h2>
            
            <div class="glass-card p-8 mb-12">
                <h3 class="text-2xl font-semibold text-white mb-8 text-center">Pemrograman Berbasis AI</h3>
                <div class="grid md:grid-cols-2 gap-8">
                    <div class="space-y-6">
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-white">Python & AI Libraries</span>
                                <span class="text-orange-300">90%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-3">
                                <div class="skill-bar bg-gradient-to-r from-blue-500 to-purple-600 h-3 rounded-full" style="width: 90%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-white">Machine Learning</span>
                                <span class="text-orange-300">85%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-3">
                                <div class="skill-bar bg-gradient-to-r from-green-500 to-teal-600 h-3 rounded-full" style="width: 85%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-white">Neural Networks</span>
                                <span class="text-orange-300">80%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-3">
                                <div class="skill-bar bg-gradient-to-r from-purple-500 to-pink-600 h-3 rounded-full" style="width: 80%"></div>
                            </div>
                        </div>
                    </div>
                    
                    <div class="space-y-6">
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-white">Data Analysis</span>
                                <span class="text-orange-300">88%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-3">
                                <div class="skill-bar bg-gradient-to-r from-orange-500 to-red-600 h-3 rounded-full" style="width: 88%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-white">Web Development</span>
                                <span class="text-orange-300">82%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-3">
                                <div class="skill-bar bg-gradient-to-r from-yellow-500 to-orange-600 h-3 rounded-full" style="width: 82%"></div>
                            </div>
                        </div>
                        <div>
                            <div class="flex justify-between mb-2">
                                <span class="text-white">Database Management</span>
                                <span class="text-orange-300">78%</span>
                            </div>
                            <div class="w-full bg-gray-200 rounded-full h-3">
                                <div class="skill-bar bg-gradient-to-r from-teal-500 to-blue-600 h-3 rounded-full" style="width: 78%"></div>
                            </div>
                        </div>
                    </div>
                </div>
            </div>

            <!-- AI Technologies -->
            <div class="glass-card p-8">
                <h3 class="text-2xl font-semibold text-white mb-8 text-center">Teknologi AI yang Dikuasai</h3>
                <div class="grid grid-cols-2 md:grid-cols-4 lg:grid-cols-6 gap-6">
                    <div class="text-center">
                        <div class="w-16 h-16 mx-auto ai-gradient rounded-full flex items-center justify-center text-white text-2xl mb-2">
                            <i class="fab fa-python"></i>
                        </div>
                        <div class="text-white text-sm">Python</div>
                    </div>
                    <div class="text-center">
                        <div class="w-16 h-16 mx-auto ai-gradient rounded-full flex items-center justify-center text-white text-2xl mb-2">
                            <i class="fas fa-brain"></i>
                        </div>
                        <div class="text-white text-sm">TensorFlow</div>
                    </div>
                    <div class="text-center">
                        <div class="w-16 h-16 mx-auto ai-gradient rounded-full flex items-center justify-center text-white text-2xl mb-2">
                            <i class="fas fa-project-diagram"></i>
                        </div>
                        <div class="text-white text-sm">PyTorch</div>
                    </div>
                    <div class="text-center">
                        <div class="w-16 h-16 mx-auto ai-gradient rounded-full flex items-center justify-center text-white text-2xl mb-2">
                            <i class="fas fa-chart-line"></i>
                        </div>
                        <div class="text-white text-sm">Scikit-learn</div>
                    </div>
                    <div class="text-center">
                        <div class="w-16 h-16 mx-auto ai-gradient rounded-full flex items-center justify-center text-white text-2xl mb-2">
                            <i class="fas fa-database"></i>
                        </div>
                        <div class="text-white text-sm">Pandas</div>
                    </div>
                    <div class="text-center">
                        <div class="w-16 h-16 mx-auto ai-gradient rounded-full flex items-center justify-center text-white text-2xl mb-2">
                            <i class="fas fa-robot"></i>
                        </div>
                        <div class="text-white text-sm">OpenCV</div>
                    </div>
                </div>
            </div>
        </div>
    </section>

    <!-- Contact Section -->
    <section id="contact" class="py-20 px-6 bg-white">
        <div class="container mx-auto">
            <h2 class="text-4xl font-bold text-center text-gray-800 mb-16">Hubungi Saya</h2>
            
            <div class="grid md:grid-cols-2 gap-12">
                <div class="glass-card p-8">
                    <h3 class="text-2xl font-semibold text-white mb-6">Informasi Kontak</h3>
                    <div class="space-y-6">
                        <div class="flex items-center">
                            <i class="fas fa-envelope text-orange-400 text-xl mr-4"></i>
                            <span class="text-white">riski.ollan@email.com</span>
                        </div>
                        <div class="flex items-center">
                            <i class="fas fa-phone text-orange-400 text-xl mr-4"></i>
                            <span class="text-white">+62 812-3456-7890</span>
                        </div>
                        <div class="flex items-center">
                            <i class="fas fa-map-marker-alt text-orange-400 text-xl mr-4"></i>
                            <span class="text-white">Ambon, Indonesia</span>
                        </div>
                        <div class="flex items-center">
                            <i class="fas fa-university text-orange-400 text-xl mr-4"></i>
                            <span class="text-white">Fakultas Teknik - Informatika</span>
                        </div>
                    </div>
                    
                    <div class="mt-8">
                        <h4 class="text-xl font-semibold text-white mb-4">Media Sosial</h4>
                        <div class="flex space-x-4">
                            <a href="#" class="w-12 h-12 bg-gradient-to-r from-blue-600 to-blue-800 rounded-full flex items-center justify-center hover:scale-110 transition-transform">
                                <i class="fab fa-linkedin-in text-white"></i>
                            </a>
                            <a href="#" class="w-12 h-12 bg-gradient-to-r from-gray-800 to-black rounded-full flex items-center justify-center hover:scale-110 transition-transform">
                                <i class="fab fa-github text-white"></i>
                            </a>
                            <a href="#" class="w-12 h-12 bg-gradient-to-r from-blue-400 to-blue-600 rounded-full flex items-center justify-center hover:scale-110 transition-transform">
                                <i class="fab fa-twitter text-white"></i>
                            </a>
                            <a href="#" class="w-12 h-12 bg-gradient-to-r from-pink-500 to-red-600 rounded-full flex items-center justify-center hover:scale-110 transition-transform">
                                <i class="fab fa-instagram text-white"></i>
                            </a>
                        </div>
                    </div>
                </div>

                <div class="glass-card p-8">
                    <h3 class="text-2xl font-semibold text-white mb-6">Kirim Pesan</h3>
                    <form class="space-y-6">
                        <div>
                            <input type="text" placeholder="Nama Lengkap" class="w-full bg-white bg-opacity-20 border border-white border-opacity-30 rounded-lg px-4 py-3 text-white placeholder-white placeholder-opacity-70 focus:outline-none focus:ring-2 focus:ring-orange-400">
                        </div>
                        <div>
                            <input type="email" placeholder="Email Anda" class="w-full bg-white bg-opacity-20 border border-white border-opacity-30 rounded-lg px-4 py-3 text-white placeholder-white placeholder-opacity-70 focus:outline-none focus:ring-2 focus:ring-orange-400">
                        </div>
                        <div>
                            <textarea placeholder="Pesan Anda" rows="5" class="w-full bg-white bg-opacity-20 border border-white border-opacity-30 rounded-lg px-4 py-3 text-white placeholder-white placeholder-opacity-70 focus:outline-none focus:ring-2 focus:ring-orange-400"></textarea>
                        </div>
                        <button type="submit" class="w-full bg-gradient-to-r from-orange-500 to-red-600 text-white py-3 rounded-lg font-semibold hover:from-orange-600 hover:to-red-700 transition-colors">
                            Kirim Pesan
                        </button>
                    </form>
                </div>
            </div>
        </div>
    </section>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white py-12">
        <div class="container mx-auto px-6 text-center">
            <div class="flex justify-center mb-6">
                <div class="w-16 h-16 bg-gradient-to-r from-blue-500 to-purple-600 rounded-full flex items-center justify-center text-white text-2xl">
                    <span class="font-bold">RO</span>
                </div>
            </div>
            <h3 class="text-2xl font-bold mb-4">Riski Ollan</h3>
            <p class="text-gray-400 mb-6">AI Developer & Tech Enthusiast</p>
            <div class="flex justify-center space-x-6 mb-8">
                <a href="#" class="text-gray-400 hover:text-orange-400 transition-colors">LinkedIn</a>
                <a href="#" class="text-gray-400 hover:text-orange-400 transition-colors">GitHub</a>
                <a href="#" class="text-gray-400 hover:text-orange-400 transition-colors">Instagram</a>
                <a href="#" class="text-gray-400 hover:text-orange-400 transition-colors">Twitter</a>
            </div>
            <p class="text-gray-500 text-sm">© 2024 Riski Ollan. All rights reserved.</p>
        </div>
    </footer>

    <script>
        // Simple animation for page load
        document.addEventListener('DOMContentLoaded', function() {
            const elements = document.querySelectorAll('.glass-card');
            elements.forEach((el, index) => {
                setTimeout(() => {
                    el.style.opacity = '1';
                    el.style.transform = 'translateY(0)';
                }, index * 200);
            });
        });

        // Smooth scrolling for navigation
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                }
            });
        });

        // Add hover effects to skill bars
        const skillBars = document.querySelectorAll('.skill-bar');
        skillBars.forEach(bar => {
            bar.addEventListener('mouseenter', () => {
                bar.style.transform = 'scaleX(1.05)';
            });
            bar.addEventListener('mouseleave', () => {
                bar.style.transform = 'scaleX(1)';
            });
        });
    </script>
</body>
</html>

