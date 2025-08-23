<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Health Finance - Manage Your Medical Expenses</title>
    <script src="https://cdn.tailwindcss.com"></script>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        .hero-gradient {
            background: linear-gradient(135deg, #667eea 0%, #764ba2 100%);
        }
        .card-hover {
            transition: transform 0.3s ease, box-shadow 0.3s ease;
        }
        .card-hover:hover {
            transform: translateY(-5px);
            box-shadow: 0 20px 25px -5px rgba(0, 0, 0, 0.1);
        }
        .feature-icon {
            width: 60px;
            height: 60px;
            display: flex;
            align-items: center;
            justify-content: center;
            border-radius: 12px;
            margin-bottom: 1rem;
        }
    </style>
</head>
<body class="bg-gray-50 font-sans">
    <!-- Navigation -->
    <nav class="bg-white shadow-md">
        <div class="max-w-7xl mx-auto px-4">
            <div class="flex justify-between items-center py-4">
                <div class="flex items-center space-x-2">
                    <i class="fas fa-heartbeat text-blue-600 text-2xl"></i>
                    <span class="text-xl font-bold text-gray-800">Health Finance</span>
                </div>
                <div class="hidden md:flex items-center space-x-8">
                    <a href="#features" class="text-gray-600 hover:text-blue-600">Features</a>
                    <a href="#how-it-works" class="text-gray-600 hover:text-blue-600">How It Works</a>
                    <a href="#pricing" class="text-gray-600 hover:text-blue-600">Pricing</a>
                    <a href="#contact" class="text-gray-600 hover:text-blue-600">Contact</a>
                </div>
                <button class="bg-blue-600 text-white px-4 py-2 rounded-lg hover:bg-blue-700 transition-colors">
                    Get Started
                </button>
            </div>
        </div>
    </nav>

    <!-- Hero Section -->
    <section class="hero-gradient text-white py-16">
        <div class="max-w-7xl mx-auto px-4 text-center">
            <h1 class="text-4xl md:text-5xl font-bold mb-6">Take Control of Your Healthcare Expenses</h1>
            <p class="text-xl mb-8 max-w-3xl mx-auto">Track medical bills, manage insurance claims, and plan your healthcare budget all in one place.</p>
            <div class="flex flex-col sm:flex-row gap-4 justify-center">
                <button class="bg-white text-blue-600 px-8 py-3 rounded-lg font-semibold hover:bg-gray-100 transition-colors">
                    Start Free Trial
                </button>
                <button class="border-2 border-white text-white px-8 py-3 rounded-lg font-semibold hover:bg-white hover:text-blue-600 transition-colors">
                    Watch Demo
                </button>
            </div>
        </div>
    </section>

    <!-- Features Section -->
    <section id="features" class="py-16 bg-white">
        <div class="max-w-7xl mx-auto px-4">
            <h2 class="text-3xl font-bold text-center text-gray-800 mb-12">Powerful Features for Healthcare Finance</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <!-- Feature 1 -->
                <div class="card-hover bg-gray-50 p-6 rounded-xl text-center">
                    <div class="feature-icon bg-blue-100 text-blue-600 mx-auto">
                        <i class="fas fa-receipt text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-3">Expense Tracking</h3>
                    <p class="text-gray-600">Easily track all your medical expenses, bills, and payments in one organized dashboard.</p>
                </div>

                <!-- Feature 2 -->
                <div class="card-hover bg-gray-50 p-6 rounded-xl text-center">
                    <div class="feature-icon bg-green-100 text-green-600 mx-auto">
                        <i class="fas fa-shield-alt text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-3">Insurance Management</h3>
                    <p class="text-gray-600">Manage insurance claims, track coverage, and understand your benefits easily.</p>
                </div>

                <!-- Feature 3 -->
                <div class="card-hover bg-gray-50 p-6 rounded-xl text-center">
                    <div class="feature-icon bg-purple-100 text-purple-600 mx-auto">
                        <i class="fas fa-chart-pie text-2xl"></i>
                    </div>
                    <h3 class="text-xl font-semibold mb-3">Budget Planning</h3>
                    <p class="text-gray-600">Plan your healthcare budget and get alerts when you're approaching spending limits.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- How It Works -->
    <section id="how-it-works" class="py-16 bg-gray-50">
        <div class="max-w-7xl mx-auto px-4">
            <h2 class="text-3xl font-bold text-center text-gray-800 mb-12">How Health Finance Works</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-4 gap-8">
                <div class="text-center">
                    <div class="w-16 h-16 bg-blue-600 text-white rounded-full flex items-center justify-center text-2xl font-bold mx-auto mb-4">
                        1
                    </div>
                    <h3 class="text-lg font-semibold mb-2">Sign Up</h3>
                    <p class="text-gray-600">Create your free account in less than a minute.</p>
                </div>

                <div class="text-center">
                    <div class="w-16 h-16 bg-green-600 text-white rounded-full flex items-center justify-center text-2xl font-bold mx-auto mb-4">
                        2
                    </div>
                    <h3 class="text-lg font-semibold mb-2">Add Expenses</h3>
                    <p class="text-gray-600">Input your medical bills and insurance information.</p>
                </div>

                <div class="text-center">
                    <div class="w-16 h-16 bg-purple-600 text-white rounded-full flex items-center justify-center text-2xl font-bold mx-auto mb-4">
                        3
                    </div>
                    <h3 class="text-lg font-semibold mb-2">Track & Analyze</h3>
                    <p class="text-gray-600">Monitor your spending and insurance coverage.</p>
                </div>

                <div class="text-center">
                    <div class="w-16 h-16 bg-orange-600 text-white rounded-full flex items-center justify-center text-2xl font-bold mx-auto mb-4">
                        4
                    </div>
                    <h3 class="text-lg font-semibold mb-2">Save Money</h3>
                    <p class="text-gray-600">Make informed decisions to reduce healthcare costs.</p>
                </div>
            </div>
        </div>
    </section>

    <!-- Testimonials -->
    <section class="py-16 bg-white">
        <div class="max-w-7xl mx-auto px-4">
            <h2 class="text-3xl font-bold text-center text-gray-800 mb-12">What Our Users Say</h2>
            
            <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
                <div class="card-hover bg-gray-50 p-6 rounded-xl">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-blue-600 rounded-full flex items-center justify-center text-white font-semibold">
                            JD
                        </div>
                        <div class="ml-4">
                            <h4 class="font-semibold">John Doe</h4>
                            <p class="text-sm text-gray-600">Medical Student</p>
                        </div>
                    </div>
                    <p class="text-gray-600">"This platform helped me track my medical school expenses and plan my budget effectively."</p>
                </div>

                <div class="card-hover bg-gray-50 p-6 rounded-xl">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-green-600 rounded-full flex items-center justify-center text-white font-semibold">
                            SM
                        </div>
                        <div class="ml-4">
                            <h4 class="font-semibold">Sarah Miller</h4>
                            <p class="text-sm text-gray-600">Nurse</p>
                        </div>
                    </div>
                    <p class="text-gray-600">"Finally, a tool that understands healthcare finances! The insurance tracking feature is amazing."</p>
                </div>

                <div class="card-hover bg-gray-50 p-6 rounded-xl">
                    <div class="flex items-center mb-4">
                        <div class="w-12 h-12 bg-purple-600 rounded-full flex items-center justify-center text-white font-semibold">
                            RJ
                        </div>
                        <div class="ml-4">
                            <h4 class="font-semibold">Robert Johnson</h4>
                            <p class="text-sm text-gray-600">Patient</p>
                        </div>
                    </div>
                    <p class="text-gray-600">"Saved me over $2,000 in healthcare costs last year by helping me understand my insurance better."</p>
                </div>
            </div>
        </div>
    </section>

    <!-- CTA Section -->
    <section class="py-16 bg-blue-600 text-white">
        <div class="max-w-7xl mx-auto px-4 text-center">
            <h2 class="text-3xl font-bold mb-6">Ready to Take Control of Your Health Finances?</h2>
            <p class="text-xl mb-8">Join thousands of users who are already saving money and reducing stress.</p>
            <button class="bg-white text-blue-600 px-8 py-3 rounded-lg font-semibold hover:bg-gray-100 transition-colors">
                Get Started for Free
            </button>
        </div>
    </section>

    <!-- Footer -->
    <footer id="contact" class="bg-gray-800 text-white py-12">
        <div class="max-w-7xl mx-auto px-4">
            <div class="grid grid-cols-1 md:grid-cols-4 gap-8">
                <div>
                    <h3 class="text-xl font-bold mb-4">Health Finance</h3>
                    <p class="text-gray-400">Making healthcare expenses manageable and understandable for everyone.</p>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">Quick Links</h4>
                    <ul class="space-y-2">
                        <li><a href="#features" class="text-gray-400 hover:text-white">Features</a></li>
                        <li><a href="#how-it-works" class="text-gray-400 hover:text-white">How It Works</a></li>
                        <li><a href="#pricing" class="text-gray-400 hover:text-white">Pricing</a></li>
                        <li><a href="#contact" class="text-gray-400 hover:text-white">Contact</a></li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">Contact Us</h4>
                    <ul class="space-y-2">
                        <li class="text-gray-400"><i class="fas fa-envelope mr-2"></i> support@healthfinance.com</li>
                        <li class="text-gray-400"><i class="fas fa-phone mr-2"></i>(555) 123-4567</li>
                        <li class="text-gray-400"><i class="fas fa-map-marker-alt mr-2"></i> 123 Healthcare St, Medical City</li>
                    </ul>
                </div>
                
                <div>
                    <h4 class="font-semibold mb-4">Follow Us</h4>
                    <div class="flex space-x-4">
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-facebook text-xl"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-twitter text-xl"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-linkedin text-xl"></i></a>
                        <a href="#" class="text-gray-400 hover:text-white"><i class="fab fa-instagram text-xl"></i></a>
                    </div>
                </div>
            </div>
            
            <div class="border-t border-gray-700 mt-8 pt-8 text-center text-gray-400">
                <p>&copy; 2025 Health Finance. All rights reserved.</p>
            </div>
        </div>
    </footer>

    <!-- Simple JavaScript for smooth scrolling -->
    <script>
        document.querySelectorAll('a[href^="#"]').forEach(anchor => {
            anchor.addEventListener('click', function (e) {
                e.preventDefault();
                const target = document.querySelector(this.getAttribute('href'));
                if (target) {
                    target.scrollIntoView({
                        behavior: 'smooth'
                    });
                }
            });
        });
    </script>
</body>
</html>

