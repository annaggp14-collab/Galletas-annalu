<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Galletas Annalu | Artesanales y Deliciosas</title>
    <link rel="stylesheet" href="https://cdnjs.cloudflare.com/ajax/libs/font-awesome/6.4.0/css/all.min.css">
    <style>
        :root {
            --primary: #8B4513;
            --secondary: #D2691E;
            --accent: #FF6B6B;
            --light: #FFF8F0;
            --dark: #3E2723;
            --success: #4CAF50;
            --shadow: 0 4px 12px rgba(0,0,0,0.15);
            --radius: 12px;
        }
        
        * {
            margin: 0;
            padding: 0;
            box-sizing: border-box;
        }
        
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background: var(--light);
            color: var(--dark);
            line-height: 1.6;
        }
        
        /* Header Styles */
        header {
            background: linear-gradient(135deg, var(--primary), var(--secondary));
            color: white;
            padding: 1rem 2rem;
            position: sticky;
            top: 0;
            z-index: 1000;
            box-shadow: var(--shadow);
            display: flex;
            justify-content: space-between;
            align-items: center;
        }
        
        .logo {
            display: flex;
            align-items: center;
            gap: 12px;
            font-size: 1.8rem;
            font-weight: 700;
        }
        
        .logo i {
            font-size: 2.2rem;
            color: #FFD700;
        }
        
        .logo span {
            color: #FFD700;
        }
        
        .header-actions {
            display: flex;
            gap: 15px;
            align-items: center;
        }
        
        .btn-edit {
            background: white;
            color: var(--primary);
            border: none;
            padding: 8px 16px;
            border-radius: 20px;
            font-weight: 600;
            cursor: pointer;
            display: flex;
            align-items: center;
            gap: 6px;
            transition: all 0.3s;
        }
        
        .btn-edit:hover {
            transform: translateY(-2px);
            box-shadow: 0 4px 8px rgba(0,0,0,0.2);
        }
        
        .btn-edit.active {
            background: var(--accent);
            color: white;
        }
        
        .btn-whatsapp {
            background: #25D366;
            color: white;
            border: none;
            padding: 10px 20px;
            border-radius: 25px;
            font-weight: 600;
            text-decoration: none;
            display: flex;
            align-items: center;
            gap: 8px;
            transition: all 0.3s;
            box-shadow: 0 4px 10px rgba(37, 211, 102, 0.4);
        }
        
        .btn-whatsapp:hover {
            transform: translateY(-2px);
            box-shadow: 0 6px 15px rgba(37, 211, 102, 0.6);
        }
        
        /* Hero Section */
        .hero {
            background: linear-gradient(rgba(62, 39, 35, 0.85), rgba(139, 69, 19, 0.9)), url('https://images.unsplash.com/photo-1606312619070-29f84f8c5e7e?ixlib=rb-4.0.3&auto=format&fit=crop&w=1200&q=80');
            background-size: cover;
            background-position: center;
            color: white;
            text-align: center;
            padding: 4rem 2rem;
            margin-bottom: 3rem;
        }
        
        .hero h1 {
            font-size: 3.5rem;
            margin-bottom: 1rem;
            text-shadow: 2px 2px 4px rgba(0,0,0,0.3);
        }
        
        .hero p {
            font-size: 1.4rem;
            max-width: 700px;
            margin: 0 auto 2rem;
            opacity: 0.95;
        }
        
        .price-badge {
            background: var(--accent);
            color: white;
            padding: 8px 20px;
            border-radius: 30px;
            font-weight: 700;
            font-size: 1.3rem;
            display: inline-block;
            margin: 10px 5px;
            box-shadow: 0 4px 10px rgba(0,0,0,0.2);
        }
        
        /* Products Section */
        .section-title {
            text-align: center;
            font-size: 2.2rem;
            margin: 2.5rem 0 1.5rem;
            color: var(--primary);
            position: relative;
            padding-bottom: 10px;
        }
        
        .section-title::after {
            content: '';
            position: absolute;
            bottom: 0;
            left: 50%;
            transform: translateX(-50%);
            width: 80px;
            height: 4px;
            background: var(--secondary);
            border-radius: 2px;
        }
        
        .products-grid {
            display: grid;
            grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
            gap: 25px;
            padding: 0 2rem 3rem;
            max-width: 1400px;
            margin: 0 auto;
        }
        
        .product-card {
            background: white;
            border-radius: var(--radius);
            overflow: hidden;
            box-shadow: var(--shadow);
            transition: transform 0.3s;
            position: relative;
        }
        
        .product-card:hover {
            transform: translateY(-8px);
        }
        
        .product-img {
            height: 200px;
            background: linear-gradient(45deg, #f9d7b5, #f5c9a3);
            display: flex;
            align-items: center;
            justify-content: center;
            font-size: 4rem;
            color: var(--secondary);
        }
        
        .product-info {
            padding: 1.5rem;
        }
        
        .product-name {
            font-size: 1.4rem;
            font-weight: 700;
            margin-bottom: 0.5rem;
            color: var(--dark);
        }
        
        .product-desc {
            color: #666;
            margin-bottom: 1rem;
            min-height: 45px;
        }
        
        .product-price {
            font-size: 1.5rem;
            font-weight: 700;
            color: var(--primary);
            margin: 10px 0;
        }
        
        .product-price small {
            font-size: 0.9rem;
            font-weight: 400;
            color: #777;
            display: block;
        }
        
        .btn-order {
            display: block;
            width: 100%;
            background: var(--secondary);
            color: white;
            border: none;
            padding: 12px;
            border-radius: 8px;
            font-weight: 600;
            font-size: 1.05rem;
            cursor: pointer;
            margin-top: 10px;
            transition: background 0.3s;
            text-align: center;
            text-decoration: none;
        }
        
        .btn-order:hover {
            background: var(--primary);
        }
        
        /* Calculator Section */
        .calculator-section {
            background: white;
            border-radius: var(--radius);
            padding: 2rem;
            margin: 2rem auto;
            max-width: 800px;
            box-shadow: var(--shadow);
        }
        
        .calculator-grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
            gap: 20px;
            margin: 1.5rem 0;
        }
        
        .calc-option {
            text-align: center;
            padding: 15px;
            border: 2px solid #eee;
            border-radius: 10px;
            cursor: pointer;
            transition: all 0.3s;
        }
        
        .calc-option:hover, .calc-option.selected {
            border-color: var(--secondary);
            background: #fff9f5;
            transform: translateY(-3px);
        }
        
        .calc-option h4 {
            font-size: 1.3rem;
            margin: 8px 0;
            color: var(--primary);
        }
        
        .calc-option .price {
            font-size: 1.4rem;
            font-weight: 700;
            color: var(--accent);
        }
        
        .calc-result {
            background: var(--light);
            padding: 1.5rem;
            border-radius: 10px;
            margin-top: 1.5rem;
            text-align: center;
            border-left: 4px solid var(--secondary);
        }
        
        .calc-result h3 {
            color: var(--primary);
            margin-bottom: 10px;
        }
        
        .total-price {
            font-size: 2rem;
            font-weight: 800;
            color: var(--accent);
            margin: 10px 0;
        }
        
        /* Payment Methods */
        .payment-section {
            background: linear-gradient(135deg, #f8f4f0, #fff);
            padding: 3rem 2rem;
            text-align: center;
        }
        
        .payment-methods {
            display: flex;
            justify-content: center;
            flex-wrap: wrap;
            gap: 25px;
            margin-top: 2rem;
        }
        
        .payment-card {
            background: white;
            padding: 20px 30px;
            border-radius: 12px;
            box-shadow: var(--shadow);
            min-width: 180px;
            transition: transform 0.3s;
        }
        
        .payment-card:hover {
            transform: translateY(-5px);
        }
        
        .payment-card i {
            font-size: 2.5rem;
            color: var(--secondary);
            margin-bottom: 10px;
        }
        
        .payment-card h4 {
            font-weight: 600;
            color: var(--dark);
        }
        
        /* Instagram Section */
        .instagram-section {
            text-align: center;
            padding: 3rem 2rem;
            background: white;
        }
        
        .instagram-btn {
            display: inline-flex;
            align-items: center;
            gap: 10px;
            background: linear-gradient(45deg, #f09433, #e6683c, #dc2743, #cc2366, #bc1888);
            color: white;
            padding: 14px 32px;
            border-radius: 30px;
            text-decoration: none;
            font-weight: 600;
            font-size: 1.1rem;
            margin-top: 1.5rem;
            transition: all 0.3s;
            box-shadow: 0 4px 15px rgba(188, 24, 136, 0.4);
        }
        
        .instagram-btn:hover {
            transform: translateY(-3px);
            box-shadow: 0 6px 20px rgba(188, 24, 136, 0.6);
        }
        
        .instagram-btn i {
            font-size: 1.5rem;
        }
        
        /* Footer */
        footer {
            background: var(--dark);
            color: white;
            text-align: center;
            padding: 2rem;
            margin-top: 2rem;
        }
        
        footer p {
            opacity: 0.9;
            margin: 5px 0;
        }
        
        .social-links {
            margin: 15px 0;
        }
        
        .social-links a {
            color: white;
            font-size: 1.8rem;
            margin: 0 10px;
            transition: transform 0.3s;
            display: inline-block;
        }
        
        .social-links a:hover {
            transform: scale(1.2);
            color: var(--accent);
        }
        
        /* Edit Mode Styles */
        .editable:hover {
            outline: 2px dashed var(--accent);
            cursor: text;
        }
        
        .edit-instructions {
            background: #e3f2fd;
            border-left: 4px solid #2196F3;
            padding: 12px 15px;
            margin: 15px 0;
            border-radius: 0 8px 8px 0;
            font-size: 0.95rem;
            display: none;
        }
        
        .edit-instructions.active {
            display: block;
        }
        
        /* Responsive */
        @media (max-width: 768px) {
            .hero h1 {
                font-size: 2.5rem;
            }
            
            .hero p {
                font-size: 1.2rem;
            }
            
            header {
                flex-direction: column;
                gap: 15px;
                padding: 1rem;
            }
            
            .header-actions {
                width: 100%;
                justify-content: center;
            }
            
            .products-grid {
                grid-template-columns: 1fr;
                padding: 0 1rem 2rem;
            }
        }
        
        /* Animation for new items */
        @keyframes fadeIn {
            from { opacity: 0; transform: translateY(20px); }
            to { opacity: 1; transform: translateY(0); }
        }
        
        .product-card {
            animation: fadeIn 0.5s ease forwards;
        }
        
        .product-card:nth-child(1) { animation-delay: 0.1s; }
        .product-card:nth-child(2) { animation-delay: 0.2s; }
        .product-card:nth-child(3) { animation-delay: 0.3s; }
        .product-card:nth-child(4) { animation-delay: 0.4s; }
        .product-card:nth-child(5) { animation-delay: 0.5s; }
        .product-card:nth-child(6) { animation-delay: 0.6s; }
    </style>
</head>
<body>
    <!-- Header -->
    <header>
        <div class="logo">
            <i class="fas fa-cookie-bite"></i>
            Galletas <span>Annalu</span>
        </div>
        <div class="header-actions">
            <button class="btn-edit" id="editToggle" onclick="toggleEditMode()">
                <i class="fas fa-edit"></i> <span>Editar Página</span>
            </button>
            <a href="https://api.whatsapp.com/send/?phone=584147505353&text=Hola,%20quiero%20hacer%20un%20pedido%20de%20Galletas%20Annalu&type=phone_number&app_absent=0&utm_source=ig" 
               class="btn-whatsapp" target="_blank">
                <i class="fab fa-whatsapp"></i> Pedir Ahora
            </a>
        </div>
    </header>
    
    <!-- Hero Section -->
    <section class="hero">
        <h1 class="editable">🍪 Galletas Artesanales Annalu</h1>
        <p class="editable">Elaboradas con amor, ingredientes naturales y el toque perfecto de dulzura para endulzar tus momentos especiales</p>
        <div>
            <span class="price-badge">1 unidad: $2.000 COP</span>
            <span class="price-badge">3 unidades: $5.000 COP</span>
        </div>
    </section>
    
    <!-- Products Section -->
    <h2 class="section-title editable">Nuestros Sabores</h2>
    <div class="products-grid">
        <!-- Product 1 -->
        <div class="product-card">
            <div class="product-img">🍫</div>
            <div class="product-info">
                <h3 class="product-name editable">Chocolate Belga</h3>
                <p class="product-desc editable">Galleta suave con trozos de chocolate belga premium</p>
                <div class="product-price">
                    $2.000 <small>unidad</small>
                    <small style="color: var(--success); font-weight:600">3x $5.000</small>
                </div>
                <a href="https://api.whatsapp.com/send/?phone=584147505353&text=Hola,%20quiero%20pedir%20Galletas%20de%20Chocolate%20Belga&type=phone_number&app_absent=0&utm_source=ig" 
                   class="btn-order" target="_blank">
                    <i class="fab fa-whatsapp"></i> Pedir por WhatsApp
                </a>
            </div>
        </div>
        
        <!-- Product 2 -->
        <div class="product-card">
            <div class="product-img">🍪</div>
            <div class="product-info">
                <h3 class="product-name editable">Avena y Miel</h3>
                <p class="product-desc editable">Combinación saludable de avena integral y miel pura</p>
                <div class="product-price">
                    $2.000 <small>unidad</small>
                    <small style="color: var(--success); font-weight:600">3x $5.000</small>
                </div>
                <a href="https://api.whatsapp.com/send/?phone=584147505353&text=Hola,%20quiero%20pedir%20Galletas%20de%20Avena%20y%20Miel&type=phone_number&app_absent=0&utm_source=ig" 
                   class="btn-order" target="_blank">
                    <i class="fab fa-whatsapp"></i> Pedir por WhatsApp
                </a>
            </div>
        </div>
        
        <!-- Product 3 -->
        <div class="product-card">
            <div class="product-img">🍓</div>
            <div class="product-info">
                <h3 class="product-name editable">Frutos Rojos</h3>
                <p class="product-desc editable">Deliciosa mezcla de fresa, mora y arándanos deshidratados</p>
                <div class="product-price">
                    $2.000 <small>unidad</small>
                    <small style="color: var(--success); font-weight:600">3x $5.000</small>
                </div>
                <a href="https://api.whatsapp.com/send/?phone=584147505353&text=Hola,%20quiero%20pedir%20Galletas%20de%20Frutos%20Rojos&type=phone_number&app_absent=0&utm_source=ig" 
                   class="btn-order" target="_blank">
                    <i class="fab fa-whatsapp"></i> Pedir por WhatsApp
                </a>
            </div>
        </div>
        
        <!-- Product 4 -->
        <div class="product-card">
            <div class="product-img">🥜</div>
            <div class="product-info">
                <h3 class="product-name editable">Maní Caramelizado</h3>
                <p class="product-desc editable">Crujientes galletas con maní tostado y toque de caramelo</p>
                <div class="product-price">
                    $2.000 <small>unidad</small>
                    <small style="color: var(--success); font-weight:600">3x $5.000</small>
                </div>
                <a href="https://api.whatsapp.com/send/?phone=584147505353&text=Hola,%20quiero%20pedir%20Galletas%20de%20Maní%20Caramelizado&type=phone_number&app_absent=0&utm_source=ig" 
                   class="btn-order" target="_blank">
                    <i class="fab fa-whatsapp"></i> Pedir por WhatsApp
                </a>
            </div>
        </div>
        
        <!-- Product 5 -->
        <div class="product-card">
            <div class="product-img">☕</div>
            <div class="product-info">
                <h3 class="product-name editable">Café Colombiano</h3>
                <p class="product-desc editable">Intenso sabor a café de origen 100% colombiano</p>
                <div class="product-price">
                    $2.000 <small>unidad</small>
                    <small style="color: var(--success); font-weight:600">3x $5.000</small>
                </div>
                <a href="https://api.whatsapp.com/send/?phone=584147505353&text=Hola,%20quiero%20pedir%20Galletas%20de%20Café%20Colombiano&type=phone_number&app_absent=0&utm_source=ig" 
                   class="btn-order" target="_blank">
                    <i class="fab fa-whatsapp"></i> Pedir por WhatsApp
                </a>
            </div>
        </div>
        
        <!-- Product 6 -->
        <div class="product-card">
            <div class="product-img">🍋</div>
            <div class="product-info">
                <h3 class="product-name editable">Limón y Coco</h3>
                <p class="product-desc editable">Refrescante combinación de limón natural y coco rallado</p>
                <div class="product-price">
                    $2.000 <small>unidad</small>
                    <small style="color: var(--success); font-weight:600">3x $5.000</small>
                </div>
                <a href="https://api.whatsapp.com/send/?phone=584147505353&text=Hola,%20quiero%20pedir%20Galletas%20de%20Limón%20y%20Coco&type=phone_number&app_absent=0&utm_source=ig" 
                   class="btn-order" target="_blank">
                    <i class="fab fa-whatsapp"></i> Pedir por WhatsApp
                </a>
            </div>
        </div>
    </div>
    
    <!-- Calculator Section -->
    <h2 class="section-title editable">Calcula tu Pedido</h2>
    <div class="calculator-section">
        <p class="editable" style="text-align: center; margin-bottom: 1.5rem;">Selecciona la cantidad de galletas que deseas y calcula el total de tu pedido:</p>
        
        <div class="calculator-grid">
            <div class="calc-option" onclick="calculatePrice(1, this)">
                <i class="fas fa-cookie fa-2x"></i>
                <h4>1 Unidad</h4>
                <div class="price">$2.000</div>
            </div>
            <div class="calc-option" onclick="calculatePrice(3, this)">
                <i class="fas fa-cookies fa-2x"></i>
                <h4>3 Unidades</h4>
                <div class="price">$5.000</div>
            </div>
            <div class="calc-option" onclick="calculatePrice(6, this)">
                <i class="fas fa-box-open fa-2x"></i>
                <h4>6 Unidades</h4>
                <div class="price">$10.000</div>
            </div>
            <div class="calc-option" onclick="calculatePrice(12, this)">
                <i class="fas fa-box fa-2x"></i>
                <h4>12 Unidades</h4>
                <div class="price">$19.000</div>
            </div>
        </div>
        
        <div class="calc-result">
            <h3>Total de tu Pedido</h3>
            <p id="quantityDisplay">Selecciona una opción arriba</p>
            <div class="total-price" id="totalPrice">$0</div>
            <p style="margin-top: 10px; font-size: 0.95rem; color: #666;">
                <i class="fas fa-info-circle"></i> Precios en Pesos Colombianos (COP)
            </p>
            <a href="https://api.whatsapp.com/send/?phone=584147505353&text=Hola,%20quiero%20hacer%20un%20pedido&type=phone_number&app_absent=0&utm_source=ig" 
               class="btn-order" target="_blank" id="whatsappCalcBtn" style="margin-top: 15px; max-width: 300px; margin-left: auto; margin-right: auto;">
                <i class="fab fa-whatsapp"></i> Confirmar Pedido
            </a>
        </div>
    </div>
    
    <!-- Payment Methods -->
    <section class="payment-section">
        <h2 class="section-title editable">Métodos de Pago</h2>
        <p class="editable" style="max-width: 600px; margin: 0 auto 1.5rem; color: #555;">
            Aceptamos los siguientes métodos de pago para tu comodidad. Una vez confirmado tu pedido por WhatsApp, te enviaremos los datos para realizar el pago.
        </p>
        
        <div class="payment-methods">
            <div class="payment-card">
                <i class="fas fa-mobile-alt"></i>
                <h4 class="editable">NEQUI</h4>
                <p style="font-size: 0.9rem; color: #666;">Pago rápido y seguro desde tu app</p>
            </div>
            <div class="payment-card">
                <i class="fas fa-landmark"></i>
                <h4 class="editable">Bancolombia</h4>
                <p style="font-size: 0.9rem; color: #666;">Transferencia o consignación</p>
            </div>
            <div class="payment-card">
                <i class="fas fa-wallet"></i>
                <h4 class="editable">Pago Móvil</h4>
                <p style="font-size: 0.9rem; color: #666;">Aceptamos pagos desde tu banco</p>
            </div>
        </div>
    </section>
    
    <!-- Instagram Section -->
    <section class="instagram-section">
        <h2 class="section-title editable">Síguenos en Instagram</h2>
        <p class="editable" style="max-width: 600px; margin: 0 auto 1rem; color: #555;">
            Descubre nuevas recetas, promociones exclusivas y el detrás de cámaras de nuestras galletas artesanales
        </p>
        <a href="https://www.instagram.com/gelatinasannalu/" target="_blank" class="instagram-btn">
            <i class="fab fa-instagram"></i> @gelatinasannalu
        </a>
    </section>
    
    <!-- Edit Instructions -->
    <div class="edit-instructions" id="editInstructions">
        <strong>✏️ Modo Edición Activado:</strong> Haz clic en cualquier texto con borde punteado para editarlo. Los cambios se guardarán automáticamente en tu navegador. Para desactivar, presiona el botón "Editar Página" nuevamente.
    </div>
    
    <!-- Footer -->
    <footer>
        <div class="logo" style="justify-content: center; margin-bottom: 15px; font-size: 1.5rem;">
            <i class="fas fa-cookie-bite"></i>
            Galletas <span>Annalu</span>
        </div>
        <p class="editable">Hechas con amor en Colombia ❤️</p>
        <p class="editable">Pedidos y consultas: +57 414 750 5353</p>
        <div class="social-links">
            <a href="https://www.instagram.com/gelatinasannalu/" target="_blank"><i class="fab fa-instagram"></i></a>
            <a href="https://api.whatsapp.com/send/?phone=584147505353&text=Hola,%20tengo%20una%20consulta&type=phone_number&app_absent=0&utm_source=ig" target="_blank"><i class="fab fa-whatsapp"></i></a>
        </div>
        <p style="margin-top: 15px; font-size: 0.9rem; opacity: 0.8;">
            © 2024 Galletas Annalu. Todos los derechos reservados.
        </p>
    </footer>

    <script>
        // Edit Mode Functionality
        let editMode = false;
        const editToggle = document.getElementById('editToggle');
        const editInstructions = document.getElementById('editInstructions');
        
        function toggleEditMode() {
            editMode = !editMode;
            
            // Toggle button state
            editToggle.classList.toggle('active', editMode);
            editToggle.querySelector('span').textContent = editMode ? 'Guardar Cambios' : 'Editar Página';
            editToggle.querySelector('i').className = editMode ? 'fas fa-save' : 'fas fa-edit';
            
            // Show/hide instructions
            editInstructions.classList.toggle('active', editMode);
            
            // Make elements editable
            document.querySelectorAll('.editable').forEach(el => {
                el.contentEditable = editMode;
                el.classList.toggle('editable', editMode);
            });
            
            // Save changes when exiting edit mode
            if (!editMode) {
                saveContent();
                alert('✅ Cambios guardados exitosamente. Los textos editados se mantendrán en este navegador.');
            }
        }
        
        // Save edited content to localStorage
        function saveContent() {
            document.querySelectorAll('.editable').forEach((el, index) => {
                const key = `galletasAnnalu_edit_${index}`;
                localStorage.setItem(key, el.innerHTML);
            });
        }
        
        // Load saved content on page load
        function loadSavedContent() {
            document.querySelectorAll('.editable').forEach((el, index) => {
                const key = `galletasAnnalu_edit_${index}`;
                const saved = localStorage.getItem(key);
                if (saved) {
                    el.innerHTML = saved;
                }
            });
        }
        
        // Price Calculator
        function calculatePrice(quantity, element) {
            // Update selected option
            document.querySelectorAll('.calc-option').forEach(opt => opt.classList.remove('selected'));
            element.classList.add('selected');
            
            // Calculate price with discount logic: 3 for $5000, otherwise $2000 each
            let price = 0;
            if (quantity >= 3) {
                // For multiples of 3, apply the 3x5000 deal
                const groupsOfThree = Math.floor(quantity / 3);
                const remainder = quantity % 3;
                price = (groupsOfThree * 5000) + (remainder * 2000);
            } else {
                price = quantity * 2000;
            }
            
            // Update display
            document.getElementById('quantityDisplay').textContent = `${quantity} galleta${quantity > 1 ? 's' : ''}`;
            document.getElementById('totalPrice').textContent = `$${price.toLocaleString('es-CO')}`;
            
            // Update WhatsApp button with quantity
            const whatsappBtn = document.getElementById('whatsappCalcBtn');
            const message = `Hola, quiero pedir ${quantity} galleta${quantity > 1 ? 's' : ''} de Galletas Annalu. Total: $${price.toLocaleString('es-CO')} COP`;
            whatsappBtn.href = `https://api.whatsapp.com/send/?phone=584147505353&text=${encodeURIComponent(message)}&type=phone_number&app_absent=0&utm_source=ig`;
        }
        
        // Initialize
        document.addEventListener('DOMContentLoaded', () => {
            loadSavedContent();
            
            // Add click handler for WhatsApp buttons to track clicks (optional analytics)
            document.querySelectorAll('.btn-order, .btn-whatsapp').forEach(btn => {
                btn.addEventListener('click', function(e) {
                    console.log('Pedido iniciado por WhatsApp:', this.href);
                });
            });
        });
        
        // Prevent default link behavior for edit mode on editable elements
        document.addEventListener('click', function(e) {
            if (editMode && e.target.classList.contains('editable')) {
                e.preventDefault();
            }
        });
    </script>
</body>
</html>
