<!DOCTYPE html>
<html lang="so">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Somali Innovators ,Ku soo dhawoow, Wararka, Taariikhda & Ciyaaraha</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@400;600;700&family=Inter:wght@400;500;600&family=Cairo:wght@400;600;700&display=swap" rel="stylesheet">
    <style>
        body {
            font-family: 'Inter', 'Cairo', sans-serif;
        }
        h1, h2, h3, h4, h5, h6 {
            font-family: 'Poppins', 'Cairo', sans-serif;
        }
        .primary-text {
            color: #E50914;
        }
        .secondary-text {
            color: #0066FF;
        }
        .gradient-bg {
            background: linear-gradient(135deg, #E50914 0%, #0066FF 100%);
        }
        .card-hover {
            transition: all 0.3s ease;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 10px 20px rgba(0,0,0,0.1);
        }
        .search-container {
            position: relative;
        }
        .search-container input {
            padding-right: 40px;
        }
        .search-container button {
            position: absolute;
            right: 5px;
            top: 50%;
            transform: translateY(-50%);
        }
        .article-image {
            height: 200px;
            object-fit: cover;
        }
        @media (max-width: 768px) {
            .article-grid {
                grid-template-columns: 1fr !important;
            }
        }
        .fade-in {
            animation: fadeIn 0.5s ease-in;
        }
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
    </style>
</head>
<body class="bg-white text-black">
    <!-- Header -->
    <header class="bg-white shadow-md sticky top-0 z-50">
        <div class="container mx-auto px-4 py-3">
            <div class="flex justify-between items-center">
                <div class="flex items-center space-x-2">
                    <div class="w-10 h-10 rounded-full gradient-bg flex items-center justify-center">
                        <span class="text-white font-bold text-xl">SI</span>
                    </div>
                    <h1 class="text-xl font-bold">Somali Innovators</h1>
                </div>
                
                <!-- Desktop Navigation -->
                <nav class="hidden md:flex space-x-6">
                    <a href="#home" class="hover:text-primary-text transition">Home</a>
                    <a href="#news" class="hover:text-primary-text transition">Wararka</a>
                    <a href="#sports" class="hover:text-primary-text transition">Ciyaaraha</a>
                    <a href="#history" class="hover:text-primary-text transition">Taariikhda</a>
                    <a href="#information" class="hover:text-primary-text transition">Aqoon</a>
                    <a href="#about" class="hover:text-primary-text transition">Nagu Saabsan</a>
                    <a href="#contact" class="hover:text-primary-text transition">La Xiriir</a>
                </nav>
                
                <!-- Mobile Menu Button -->
                <button id="mobile-menu-btn" class="md:hidden">
                    <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                        <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M4 6h16M4 12h16M4 18h16"></path>
                    </svg>
                </button>
            </div>
            
            <!-- Mobile Navigation -->
            <nav id="mobile-menu" class="hidden md:hidden mt-4 pb-4">
                <a href="#home" class="block py-2 hover:text-primary-text transition">Home</a>
                <a href="#news" class="block py-2 hover:text-primary-text transition">Wararka</a>
                <a href="#sports" class="block py-2 hover:text-primary-text transition">Ciyaaraha</a>
                <a href="#history" class="block py-2 hover:text-primary-text transition">Taariikhda</a>
                <a href="#information" class="block py-2 hover:text-primary-text transition">Aqoon</a>
                <a href="#about" class="block py-2 hover:text-primary-text transition">Nagu Saabsan</a>
                <a href="#contact" class="block py-2 hover:text-primary-text transition">La Xiriir</a>
            </nav>
        </div>
    </header>

    <!-- Hero Section -->
    <section id="home" class="gradient-bg text-white py-16">
        <div class="container mx-auto px-4">
            <div class="flex flex-col md:flex-row items-center">
                <div class="md:w-1/2 mb-8 md:mb-0">
                    <h2 class="text-3xl md:text-4xl font-bold mb-4 fade-in">Maqalo Aqoonta, Wararka, Taariikhda & Ciyaaraha</h2>
                    <p class="text-lg mb-6 fade-in">Heli maqalo cusub, warar caalami, taariikhda Soomaaliya & adduunka, iyo ciyaaraha aduunka</p>
                    <div class="search-container w-full max-w-md">
                        <input type="text" id="search-input" placeholder="Maqalo ka bilaab..." class="w-full px-4 py-3 rounded-full text-black">
                        <button id="search-btn" class="absolute right-2 top-1/2 transform -translate-y-1/2 bg-primary-text text-white p-2 rounded-full">
                            <svg class="w-5 h-5" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M21 21l-6-6m2-5a7 7 0 11-14 0 7 7 0 0114 0z"></path>
                            </svg>
                        </button>
                    </div>
                </div>
                <div class="md:w-1/2">
                    <img src="https://picsum.photos/seed/somali-hero/600/400.jpg" alt="Featured Article" class="rounded-lg shadow-lg w-full fade-in">
                </div>
            </div>
        </div>
    </section>

    <!-- Main Content -->
    <main class="container mx-auto px-4 py-8">
        <div class="flex flex-col lg:flex-row gap-8">
            <!-- Articles Section -->
            <section class="lg:w-2/3">
                <div class="flex justify-between items-center mb-6">
                    <h2 class="text-2xl font-bold">Maqaalaha Cusub</h2>
                    <div class="flex space-x-2">
                        <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-primary-text hover:text-white transition" data-category="all">Dhammaan</button>
                        <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-primary-text hover:text-white transition" data-category="news">Wararka</button>
                        <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-primary-text hover:text-white transition" data-category="sports">Ciyaaraha</button>
                        <button class="category-btn px-4 py-2 rounded-full bg-gray-200 hover:bg-primary-text hover:text-white transition" data-category="history">Taariikhda</button>
                    </div>
                </div>

                <div id="articles-container" class="article-grid grid grid-cols-1 md:grid-cols-2 gap-6">
                    <!-- Article 1 -->
                    <article class="bg-white rounded-lg shadow-md overflow-hidden card-hover" data-category="news">
                        <img src="https://picsum.photos/seed/ai-conference/400/200.jpg" alt="AI Conference" class="article-image w-full">
                        <div class="p-4">
                            <span class="inline-block px-3 py-1 bg-blue-100 text-blue-800 rounded-full text-xs mb-2">Wararka</span>
                            <h3 class="text-xl font-bold mb-2">AI Conference Held in Mogadishu 2026</h3>
                            <p class="text-gray-600 mb-4">Dhowr xildhibaan iyo aqoon yahan ayaa ku kulmay caasimada dalka si ay ugu qanciyaan adeegyada AI ee Soomaaliya...</p>
                            <div class="flex justify-between items-center">
                                <span class="text-sm text-gray-500">Maalinkii 15, Feb 2026</span>
                                <a href="#" class="text-primary-text hover:underline font-medium">Akhrisa ➔</a>
                            </div>
                        </div>
                    </article>

                    <!-- Article 2 -->
                    <article class="bg-white rounded-lg shadow-md overflow-hidden card-hover" data-category="sports">
                        <img src="https://picsum.photos/seed/somali-sports/400/200.jpg" alt="Somali Sports" class="article-image w-full">
                        <div class="p-4">
                            <span class="inline-block px-3 py-1 bg-green-100 text-green-800 rounded-full text-xs mb-2">Ciyaaraha</span>
                            <h3 class="text-xl font-bold mb-2">Somali Athletes Win Regional Cup</h3>
                            <p class="text-gray-600 mb-4">Xulashada kubadda cagta Soomaaliya waxay ku guulaysteen tartanka caalamiga ah ee ku saabsan kubadda cagta...</p>
                            <div class="flex justify-between items-center">
                                <span class="text-sm text-gray-500">Maalinkii 14, Feb 2026</span>
                                <a href="#" class="text-primary-text hover:underline font-medium">Akhrisa ➔</a>
                            </div>
                        </div>
                    </article>

                    <!-- Article 3 -->
                    <article class="bg-white rounded-lg shadow-md overflow-hidden card-hover" data-category="history">
                        <img src="https://picsum.photos/seed/somali-flag/400/200.jpg" alt="Somali Flag" class="article-image w-full">
                        <div class="p-4">
                            <span class="inline-block px-3 py-1 bg-yellow-100 text-yellow-800 rounded-full text-xs mb-2">Taariikhda</span>
                            <h3 class="text-xl font-bold mb-2">The Story of the Somali Flag</h3>
                            <p class="text-gray-600 mb-4">Calan Soomaaliya waxaa la sameeyay sanadkii 1959, waxaana uu ka kooban yahay labo midab oo isku dhufan...</p>
                            <div class="flex justify-between items-center">
                                <span class="text-sm text-gray-500">Maalinkii 13, Feb 2026</span>
                                <a href="#" class="text-primary-text hover:underline font-medium">Akhrisa ➔</a>
                            </div>
                        </div>
                    </article>

                    <!-- Article 4 -->
                    <article class="bg-white rounded-lg shadow-md overflow-hidden card-hover" data-category="news">
                        <img src="https://picsum.photos/seed/online-learning/400/200.jpg" alt="Online Learning" class="article-image w-full">
                        <div class="p-4">
                            <span class="inline-block px-3 py-1 bg-blue-100 text-blue-800 rounded-full text-xs mb-2">Wararka</span>
                            <h3 class="text-xl font-bold mb-2">Top 10 Free Online Learning Platforms</h3>
                            <p class="text-gray-600 mb-4">Macluumaad ku saabsan barashada online bilaashka ah oo loo baahan yahay inaad barato...</p>
                            <div class="flex justify-between items-center">
                                <span class="text-sm text-gray-500">Maalinkii 12, Feb 2026</span>
                                <a href="#" class="text-primary-text hover:underline font-medium">Akhrisa ➔</a>
                            </div>
                        </div>
                    </article>

                    <!-- Article 5 -->
                    <article class="bg-white rounded-lg shadow-md overflow-hidden card-hover" data-category="news">
                        <img src="https://picsum.photos/seed/ai-africa/400/200.jpg" alt="AI in Africa" class="article-image w-full">
                        <div class="p-4">
                            <span class="inline-block px-3 py-1 bg-blue-100 text-blue-800 rounded-full text-xs mb-2">Wararka</span>
                            <h3 class="text-xl font-bold mb-2">How Artificial Intelligence is Changing Africa</h3>
                            <p class="text-gray-600 mb-4">Teknolojiyada AI waxay kor u kordhinaysaa horumarka dhaqaalaha iyo waxbarashada ee qaaradda Afrika...</p>
                            <div class="flex justify-between items-center">
                                <span class="text-sm text-gray-500">Maalinkii 11, Feb 2026</span>
                                <a href="#" class="text-primary-text hover:underline font-medium">Akhrisa ➔</a>
                            </div>
                        </div>
                    </article>

                    <!-- Article 6 -->
                    <article class="bg-white rounded-lg shadow-md overflow-hidden card-hover" data-category="news">
                        <img src="https://picsum.photos/seed/somali-innovators/400/200.jpg" alt="Somali Innovators" class="article-image w-full">
                        <div class="p-4">
                            <span class="inline-block px-3 py-1 bg-blue-100 text-blue-800 rounded-full text-xs mb-2">Wararka</span>
                            <h3 class="text-xl font-bold mb-2">Meet Somali Innovators Changing the World</h3>
                            <p class="text-gray-600 mb-4">Dhowr qof oo Soomaaliyeed waxay ka shaqeeyaan si ay u gargaaraan caafimaadka iyo waxbarashada adduunka...</p>
                            <div class="flex justify-between items-center">
                                <span class="text-sm text-gray-500">Maalinkii 10, Feb 2026</span>
                                <a href="#" class="text-primary-text hover:underline font-medium">Akhrisa ➔</a>
                            </div>
                        </div>
                    </article>
                </div>

                <!-- Load More Button -->
                <div class="text-center mt-8">
                    <button id="load-more-btn" class="px-6 py-3 gradient-bg text-white rounded-full hover:opacity-90 transition">
                        Ka Akhris Maqaalo Kale
                    </button>
                </div>
            </section>

            <!-- Sidebar -->
            <aside class="lg:w-1/3">
                <!-- Categories -->
                <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                    <h3 class="text-xl font-bold mb-4">Qaybaha</h3>
                    <ul class="space-y-2">
                        <li><a href="#" class="flex justify-between items-center hover:text-primary-text transition"><span>Wararka</span><span class="text-gray-500">(24)</span></a></li>
                        <li><a href="#" class="flex justify-between items-center hover:text-primary-text transition"><span>Ciyaaraha</span><span class="text-gray-500">(18)</span></a></li>
                        <li><a href="#" class="flex justify-between items-center hover:text-primary-text transition"><span>Taariikhda</span><span class="text-gray-500">(15)</span></a></li>
                        <li><a href="#" class="flex justify-between items-center hover:text-primary-text transition"><span>Aqoon & Talooyin</span><span class="text-gray-500">(32)</span></a></li>
                        <li><a href="#" class="flex justify-between items-center hover:text-primary-text transition"><span>Teknoloji</span><span class="text-gray-500">(21)</span></a></li>
                    </ul>
                </div>

                <!-- Quote of the Day -->
                <div class="bg-gradient-to-r from-primary-text to-secondary-text text-white rounded-lg shadow-md p-6 mb-6">
                    <h3 class="text-xl font-bold mb-4">Haddii Maalka</h3>
                    <blockquote class="italic">"Aqoontu waa sida alaabta, waxay ku xiran tahay sida loo isticmaalo."</blockquote>
                    <cite class="mt-4 block text-right">— Maxamed Cabdullaahi Omaan</cite>
                </div>

                <!-- Trending Posts -->
                <div class="bg-white rounded-lg shadow-md p-6 mb-6">
                    <h3 class="text-xl font-bold mb-4">Maqaalo Loo Akhrinayo</h3>
                    <ol class="space-y-3">
                        <li class="flex items-start">
                            <span class="text-2xl font-bold text-primary-text mr-3">1</span>
                            <div>
                                <h4 class="font-medium hover:text-primary-text cursor-pointer">AI Conference Held in Mogadishu 2026</h4>
                                <p class="text-sm text-gray-500">1,234 akhris</p>
                            </div>
                        </li>
                        <li class="flex items-start">
                            <span class="text-2xl font-bold text-primary-text mr-3">2</span>
                            <div>
                                <h4 class="font-medium hover:text-primary-text cursor-pointer">Somali Athletes Win Regional Cup</h4>
                                <p class="text-sm text-gray-500">987 akhris</p>
                            </div>
                        </li>
                        <li class="flex items-start">
                            <span class="text-2xl font-bold text-primary-text mr-3">3</span>
                            <div>
                                <h4 class="font-medium hover:text-primary-text cursor-pointer">How Artificial Intelligence is Changing Africa</h4>
                                <p class="text-sm text-gray-500">856 akhris</p>
                            </div>
                        </li>
                        <li class="flex items-start">
                            <span class="text-2xl font-bold text-primary-text mr-3">4</span>
                            <div>
                                <h4 class="font-medium hover:text-primary-text cursor-pointer">Top 10 Free Online Learning Platforms</h4>
                                <p class="text-sm text-gray-500">723 akhris</p>
                            </div>
                        </li>
                        <li class="flex items-start">
                            <span class="text-2xl font-bold text-primary-text mr-3">5</span>
                            <div>
                                <h4 class="font-medium hover:text-primary-text cursor-pointer">The Story of the Somali Flag</h4>
                                <p class="text-sm text-gray-500">642 akhris</p>
                            </div>
                        </li>
                    </ol>
                </div>

                <!-- Submit Article Button -->
                <div class="bg-gradient-to-r from-primary-text to-secondary-text text-white rounded-lg shadow-md p-6 text-center">
                    <h3 class="text-xl font-bold mb-2">Maqalo Soo Gudbi</h3>
                    <p class="mb-4">Waxaad ku soo gudbi kartaa maqalo aad rabo in la daabaco</p>
                    <a href="#submit-article" class="inline-block px-6 py-3 bg-white text-primary-text rounded-full hover:bg-gray-100 transition">
                        Sii Maqalka
                    </a>
                </div>
            </aside>
        </div>

        <!-- Submit Article Section -->
        <section id="submit-article" class="mt-16 bg-gray-50 rounded-lg shadow-md p-8">
            <h2 class="text-2xl font-bold mb-6 text-center">Maqalo Soo Gudbi</h2>
            <form id="article-form" class="max-w-3xl mx-auto">
                <div class="mb-6">
                    <label for="title" class="block text-sm font-medium text-gray-700 mb-1">Magaca Maqalka</label>
                    <input type="text" id="title" name="title" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary-text focus:border-transparent" required>
                </div>
                
                <div class="mb-6">
                    <label for="category" class="block text-sm font-medium text-gray-700 mb-1">Qaybta</label>
                    <select id="category" name="category" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary-text focus:border-transparent" required>
                        <option value="">Dooran qaybta</option>
                        <option value="news">Wararka</option>
                        <option value="sports">Ciyaaraha</option>
                        <option value="history">Taariikhda</option>
                        <option value="information">Aqoon & Talooyin</option>
                    </select>
                </div>
                
                <div class="mb-6">
                    <label for="author" class="block text-sm font-medium text-gray-700 mb-1">Magaca Qoraha</label>
                    <input type="text" id="author" name="author" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary-text focus:border-transparent" required>
                </div>
                
                <div class="mb-6">
                    <label for="email" class="block text-sm font-medium text-gray-700 mb-1">Email</label>
                    <input type="email" id="email" name="email" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary-text focus:border-transparent" required>
                </div>
                
                <div class="mb-6">
                    <label for="image" class="block text-sm font-medium text-gray-700 mb-1">Sawirka Maqalka</label>
                    <input type="file" id="image" name="image" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary-text focus:border-transparent" accept="image/*">
                </div>
                
                <div class="mb-6">
                    <label for="content" class="block text-sm font-medium text-gray-700 mb-1">Maqalka</label>
                    <textarea id="content" name="content" rows="8" class="w-full px-4 py-2 border border-gray-300 rounded-lg focus:ring-2 focus:ring-primary-text focus:border-transparent" required></textarea>
                </div>
                
                <div class="text-center">
                    <button type="submit" class="px-8 py-3 gradient-bg text-white rounded-full hover:opacity-90 transition">
                        Maqalka Sii
                    </button>
                </div>
            </form>
        </section>
    </main>

    <!-- Footer -->
    <footer class="bg-gray-900 text-white mt-16">
        <div class="container mx-auto px-4 py-8">
            <div class="flex flex-col md:flex-row justify-between items-center">
                <div class="mb-6 md:mb-0">
                    <div class="flex items-center space-x-2 mb-4">
                        <div class="w-10 h-10 rounded-full gradient-bg flex items-center justify-center">
                            <span class="text-white font-bold text-xl">SI</span>
                        </div>
                        <h3 class="text-xl font-bold">Somali Innovators</h3>
                    </div>
                    <p class="text-gray-400">Maqalo aqoonta, wararka, taariikhda & ciyaaraha</p>
                </div>
                
                <div class="flex space-x-6 mb-6 md:mb-0">
                    <a href="#" class="text-gray-400 hover:text-white transition">
                        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M24 4.557c-.883.392-1.832.656-2.828.775 1.017-.609 1.798-1.574 2.165-2.724-.951.564-2.005.974-3.127 1.195-.897-.957-2.178-1.555-3.594-1.555-3.179 0-5.515 2.966-4.797 6.045-4.091-.205-7.719-2.165-10.148-5.144-1.29 2.213-.669 5.108 1.523 6.574-.806-.026-1.566-.247-2.229-.616-.054 2.281 1.581 4.415 3.949 4.89-.693.188-1.452.232-2.224.084.626 1.956 2.444 3.379 4.6 3.419-2.07 1.623-4.678 2.348-7.29 2.04 2.179 1.397 4.768 2.212 7.548 2.212 9.142 0 14.307-7.721 13.995-14.646.962-.695 1.797-1.562 2.457-2.549z"/>
                        </svg>
                    </a>
                    <a href="#" class="text-gray-400 hover:text-white transition">
                        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M12 2.163c3.204 0 3.584.012 4.85.07 3.252.148 4.771 1.691 4.919 4.919.058 1.265.069 1.645.069 4.849 0 3.205-.012 3.584-.069 4.849-.149 3.225-1.664 4.771-4.919 4.919-1.266.058-1.644.07-4.85.07-3.204 0-3.584-.012-4.849-.07-3.26-.149-4.771-1.699-4.919-4.92-.058-1.265-.07-1.644-.07-4.849 0-3.204.013-3.583.07-4.849.149-3.227 1.664-4.771 4.919-4.919 1.266-.057 1.645-.069 4.849-.069zm0-2.163c-3.259 0-3.667.014-4.947.072-4.358.2-6.78 2.618-6.98 6.98-.059 1.281-.073 1.689-.073 4.948 0 3.259.014 3.668.072 4.948.2 4.358 2.618 6.78 6.98 6.98 1.281.058 1.689.072 4.948.072 3.259 0 3.668-.014 4.948-.072 4.354-.2 6.782-2.618 6.979-6.98.059-1.28.073-1.689.073-4.948 0-3.259-.014-3.667-.072-4.947-.196-4.354-2.617-6.78-6.979-6.98-1.281-.059-1.69-.073-4.949-.073zM5.838 12a6.162 6.162 0 1112.324 0 6.162 6.162 0 01-12.324 0zM12 16a4 4 0 110-8 4 4 0 010 8zm4.965-10.405a1.44 1.44 0 112.881.001 1.44 1.44 0 01-2.881-.001z"/>
                        </svg>
                    </a>
                    <a href="#" class="text-gray-400 hover:text-white transition">
                        <svg class="w-6 h-6" fill="currentColor" viewBox="0 0 24 24">
                            <path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/>
                        </svg>
                    </a>
                </div>
            </div>
            
            <div class="border-t border-gray-800 mt-8 pt-8 text-center text-gray-400">
                <p>&copy; 2026 Somali Innovators. Dhammaan xuquuqda lagu qaldan yahay.</p>
            </div>
        </div>
    </footer>

    <script>
        // Mobile menu toggle
        const mobileMenuBtn = document.getElementById('mobile-menu-btn');
        const mobileMenu = document.getElementById('mobile-menu');
        
        mobileMenuBtn.addEventListener('click', () => {
            mobileMenu.classList.toggle('hidden');
        });

        // Category filter
        const categoryBtns = document.querySelectorAll('.category-btn');
        const articles = document.querySelectorAll('#articles-container article');
        
        categoryBtns.forEach(btn => {
            btn.addEventListener('click', () => {
                const category = btn.getAttribute('data-category');
                
                // Update active button
                categoryBtns.forEach(b => b.classList.remove('bg-primary-text', 'text-white'));
                btn.classList.add('bg-primary-text', 'text-white');
                
                // Filter articles
                articles.forEach(article => {
                    if (category === 'all' || article.getAttribute('data-category') === category) {
                        article.style.display = 'block';
                    } else {
                        article.style.display = 'none';
                    }
                });
            });
        });

        // Load more articles
        const loadMoreBtn = document.getElementById('load-more-btn');
        let articleCount = 6;
        
        loadMoreBtn.addEventListener('click', () => {
            // Simulate loading more articles
            const articlesContainer = document.getElementById('articles-container');
            
            // New articles data
            const newArticles = [
                {
                    category: 'information',
                    title: 'How to Learn Programming in 2026',
                    summary: 'A comprehensive guide to learning programming languages and frameworks that are in demand in 2026...',
                    date: 'Maalinkii 9, Feb 2026',
                    image: 'https://picsum.photos/seed/programming/400/200.jpg'
                },
                {
                    category: 'history',
                    title: 'Ancient Somali Trade Routes',
                    summary: 'Explore the historical trade networks that connected Somalia with the rest of the ancient world...',
                    date: 'Maalinkii 8, Feb 2026',
                    image: 'https://picsum.photos/seed/trade-routes/400/200.jpg'
                },
                {
                    category: 'sports',
                    title: 'Olympic Dreams: Somali Athletes Prepare for 2028',
                    summary: 'Meet the Somali athletes who are training to represent Somalia at the 2028 Olympics in Paris...',
                    date: 'Maalinkii 7, Feb 2026',
                    image: 'https://picsum.photos/seed/olympics/400/200.jpg'
                }
            ];
            
            // Add new articles
            newArticles.forEach(article => {
                const articleElement = document.createElement('article');
                articleElement.className = 'bg-white rounded-lg shadow-md overflow-hidden card-hover fade-in';
                articleElement.setAttribute('data-category', article.category);
                
                const categoryColors = {
                    'news': 'bg-blue-100 text-blue-800',
                    'sports': 'bg-green-100 text-green-800',
                    'history': 'bg-yellow-100 text-yellow-800',
                    'information': 'bg-purple-100 text-purple-800'
                };
                
                const categoryNames = {
                    'news': 'Wararka',
                    'sports': 'Ciyaaraha',
                    'history': 'Taariikhda',
                    'information': 'Aqoon'
                };
                
                articleElement.innerHTML = `
                    <img src="${article.image}" alt="${article.title}" class="article-image w-full">
                    <div class="p-4">
                        <span class="inline-block px-3 py-1 ${categoryColors[article.category]} rounded-full text-xs mb-2">${categoryNames[article.category]}</span>
                        <h3 class="text-xl font-bold mb-2">${article.title}</h3>
                        <p class="text-gray-600 mb-4">${article.summary}</p>
                        <div class="flex justify-between items-center">
                            <span class="text-sm text-gray-500">${article.date}</span>
                            <a href="#" class="text-primary-text hover:underline font-medium">Akhrisa ➔</a>
                        </div>
                    </div>
                `;
                
                articlesContainer.appendChild(articleElement);
            });
            
            articleCount += 3;
            
            // Hide load more button if we've loaded enough articles
            if (articleCount >= 15) {
                loadMoreBtn.style.display = 'none';
            }
        });

        // Search functionality
        const searchInput = document.getElementById('search-input');
        const searchBtn = document.getElementById('search-btn');
        
        searchBtn.addEventListener('click', () => {
            performSearch();
        });
        
        searchInput.addEventListener('keypress', (e) => {
            if (e.key === 'Enter') {
                performSearch();
            }
        });
        
        function performSearch() {
            const searchTerm = searchInput.value.toLowerCase();
            
            if (searchTerm) {
                // Simulate search by highlighting matching articles
                articles.forEach(article => {
                    const title = article.querySelector('h3').textContent.toLowerCase();
                    const summary = article.querySelector('p').textContent.toLowerCase();
                    
                    if (title.includes(searchTerm) || summary.includes(searchTerm)) {
                        article.style.display = 'block';
                        article.classList.add('ring-2', 'ring-primary-text');
                    } else {
                        article.style.display = 'none';
                        article.classList.remove('ring-2', 'ring-primary-text');
                    }
                });
                
                // Reset category filter
                categoryBtns.forEach(b => b.classList.remove('bg-primary-text', 'text-white'));
                categoryBtns[0].classList.add('bg-primary-text', 'text-white');
            }
        }

        // Article form submission
        const articleForm = document.getElementById('article-form');
        
        articleForm.addEventListener('submit', (e) => {
            e.preventDefault();
            
            // Get form data
            const formData = new FormData(articleForm);
            const title = formData.get('title');
            const category = formData.get('category');
            const author = formData.get('author');
            const email = formData.get('email');
            const content = formData.get('content');
            
            // Simulate form submission
            alert(`Maqalka "${title}" waxaa la siinayaa tartiib. Waxaad ku soo gudbi kartaa maqalka marka loo eego email-ka ${email}.`);
            
            // Reset form
            articleForm.reset();
        });

        // Smooth scrolling for anchor links
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth',
                        block: 'start'
                    });
                    
                    // Close mobile menu if open
                    if (!mobileMenu.classList.contains('hidden')) {
                        mobileMenu.classList.add('hidden');
                    }
                }
            });
        });
    </script>
</body>
</html>
