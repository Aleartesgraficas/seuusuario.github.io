<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Arte em Moldura | Quadros Feitos à Mão</title>
  <link rel="stylesheet" href="css/style.css" />
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&family=Lora:wght@400;600&display=swap" rel="stylesheet">
</head>
<body>

  <!-- Cabeçalho -->
  <header class="header">
    <div class="container">
      <h1>Arte em Moldura</h1>
      <p>Quadros únicos feitos a partir das minhas fotos e pinturas</p>
    </div>
  </header>

  <!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Como Comprar | Arte em Moldura</title>
  <link rel="stylesheet" href="css/style.css" />
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&family=Lora:wght@400;600&display=swap" rel="stylesheet">
</head>
<body>

  <header class="header">
    <div class="container">
      <h1>Arte em Moldura</h1>
      <p>Como funciona a compra</p>
    </div>
  </header>

  <nav class="nav">
    <div class="container">
      <a href="index.html">Início</a>
      <a href="galeria.html">Galeria</a>
      <a href="contato.html" class="active">Como Comprar</a>
    </div>
  </nav>

  <main class="steps-container">
    <h2 class="section-title">Como Comprar</h2>
    <div class="steps">
      <div class="step">
        <div class="step-number">1</div>
        <h3>Escolha seu quadro</h3>
        <p>Navegue pela galeria e escolha a peça que mais combina com você.</p>
      </div>
      <div class="step">
        <div class="step-number">2</div>
        <h3>Fale comigo pelo WhatsApp</h3>
        <p>Clique no botão ou em "Comprar" para conversar diretamente comigo.</p>
      </div>
      <div class="step">
        <div class="step-number">3</div>
        <h3>Combine pagamento e entrega</h3>
        <p>Podemos combinar via PIX, depósito ou outro meio. Envio seguro para todo o Brasil.</p>
      </div>
      <div class="step">
        <div class="step-number">4</div>
        <h3>Receba em casa</h3>
        <p>Seu quadro chega protegido e pronto para decorar seu espaço.</p>
      </div>
    </div>

    <div class="contact-box">
      <h3>Tem dúvida ou quer encomendar algo personalizado?</h3>
      <a href="https://wa.me/5511999998888" target="_blank" class="btn">Falar no WhatsApp</a>
    </div>
  </main>

  <footer class="footer">
    <div class="container">
      <p>&copy; 2025 Arte em Moldura. Todos os direitos reservados.</p>
    </div>
  </footer>

  <a href="https://wa.me/5511999998888" target="_blank" class="whatsapp-btn">
    <img src="assets/whatsapp-icon.svg" alt="WhatsApp" />
  </a>

</body>
</html>

  <!-- Navegação -->
  <nav class="nav">
    <div class="container">
      <a href="index.html">Início</a>
      <a href="galeria.html">Galeria</a>
      <a href="contato.html">Como Comprar</a>
    </div>
  </nav>

  <!-- Destaque -->
  <section class="hero">
    <div class="container">
      <h2>Transforme sua parede em arte</h2>
      <p>Peças exclusivas, pintadas ou transformadas a partir de minhas fotos. Feitas com cuidado para você.</p>
      <a href="galeria.html" class="btn">Ver Quadros</a>
    </div>
  </section>

  <!-- Rodapé -->
  <footer class="footer">
    <div class="container">
      <p>&copy; 2025 Arte em Moldura. Todos os direitos reservados.</p>
    </div>
  </footer>

  <!-- Botão WhatsApp -->
  <a href="https://wa.me/5511999998888" target="_blank" class="whatsapp-btn" aria-label="Chat no WhatsApp">
    <img src="assets/whatsapp-icon.svg" alt="WhatsApp" />
  </a>

</body>
</html>

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Galeria de Quadros | Arte em Moldura</title>
  <link rel="stylesheet" href="css/style.css" />
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&family=Lora:wght@400;600&display=swap" rel="stylesheet">
</head>
<body>

  <header class="header">
    <div class="container">
      <h1>Arte em Moldura</h1>
      <p>Nossos quadros exclusivos</p>
    </div>
  </header>

  <nav class="nav">
    <div class="container">
      <a href="index.html">Início</a>
      <a href="galeria.html" class="active">Galeria</a>
      <a href="contato.html">Como Comprar</a>
    </div>
  </nav>

  <main class="gallery-container">
    <h2 class="section-title">Nossos Quadros</h2>
    <div class="filter-buttons">
      <button class="filter-btn active" data-filter="all">Todos</button>
      <button class="filter-btn" data-filter="fotos">Fotos Transformadas</button>
      <button class="filter-btn" data-filter="pinturas">Pinturas</button>
      <button class="filter-btn" data-filter="grafica">Artes Gráficas</button>
    </div>

    <div class="gallery" id="gallery">
      <!-- Os quadros serão carregados aqui pelo JS -->
    </div>
  </main>

  <footer class="footer">
    <div class="container">
      <p>&copy; 2025 Arte em Moldura. Todos os direitos reservados.</p>
    </div>
  </footer>

  <a href="https://wa.me/5511999998888" target="_blank" class="whatsapp-btn">
    <img src="assets/whatsapp-icon.svg" alt="WhatsApp" />
  </a>

  <script src="js/gallery.js"></script>
</body>
</html>

<!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <title>Como Comprar | Arte em Moldura</title>
  <link rel="stylesheet" href="css/style.css" />
  <link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;600&family=Lora:wght@400;600&display=swap" rel="stylesheet">
</head>
<body>

  <header class="header">
    <div class="container">
      <h1>Arte em Moldura</h1>
      <p>Como funciona a compra</p>
    </div>
  </header>

  <nav class="nav">
    <div class="container">
      <a href="index.html">Início</a>
      <a href="galeria.html">Galeria</a>
      <a href="contato.html" class="active">Como Comprar</a>
    </div>
  </nav>

  <main class="steps-container">
    <h2 class="section-title">Como Comprar</h2>
    <div class="steps">
      <div class="step">
        <div class="step-number">1</div>
        <h3>Escolha seu quadro</h3>
        <p>Navegue pela galeria e escolha a peça que mais combina com você.</p>
      </div>
      <div class="step">
        <div class="step-number">2</div>
        <h3>Fale comigo pelo WhatsApp</h3>
        <p>Clique no botão ou em "Comprar" para conversar diretamente comigo.</p>
      </div>
      <div class="step">
        <div class="step-number">3</div>
        <h3>Combine pagamento e entrega</h3>
        <p>Podemos combinar via PIX, depósito ou outro meio. Envio seguro para todo o Brasil.</p>
      </div>
      <div class="step">
        <div class="step-number">4</div>
        <h3>Receba em casa</h3>
        <p>Seu quadro chega protegido e pronto para decorar seu espaço.</p>
      </div>
    </div>

    <div class="contact-box">
      <h3>Tem dúvida ou quer encomendar algo personalizado?</h3>
      <a href="https://wa.me/5511999998888" target="_blank" class="btn">Falar no WhatsApp</a>
    </div>
  </main>

  <footer class="footer">
    <div class="container">
      <p>&copy; 2025 Arte em Moldura. Todos os direitos reservados.</p>
    </div>
  </footer>

  <a href="https://wa.me/5511999998888" target="_blank" class="whatsapp-btn">
    <img src="assets/whatsapp-icon.svg" alt="WhatsApp" />
  </a>

</body>
</html>

/* Reset básico */
* {
  margin: 0;
  padding: 0;
  box-sizing: border-box;
}

body {
  font-family: 'Poppins', sans-serif;
  background-color: #f9f7f5;
  color: #2d2d2d;
  line-height: 1.6;
}

.container {
  max-width: 1200px;
  margin: 0 auto;
  padding: 0 20px;
}

/* Cabeçalho */
.header {
  background-color: #fff;
  padding: 30px 0;
  text-align: center;
  box-shadow: 0 2px 10px rgba(0,0,0,0.05);
}

.header h1 {
  font-family: 'Lora', serif;
  color: #4A6B5F;
  font-size: 2.2em;
}

.header p {
  color: #666;
  font-weight: 300;
}

/* Navegação */
.nav {
  background-color: #4A6B5F;
  padding: 10px 0;
}

.nav .container {
  display: flex;
  justify-content: center;
}

.nav a {
  color: white;
  text-decoration: none;
  padding: 10px 20px;
  margin: 0 5px;
  border-radius: 30px;
  transition: 0.3s;
}

.nav a:hover, .nav a.active {
  background-color: #C76A5C;
}

/* Hero */
.hero {
  text-align: center;
  padding: 80px 20px;
  background: linear-gradient(135deg, #f5f3f1, #e8e4df);
  margin: 20px 0;
}

.hero h2 {
  font-size: 2.5em;
  color: #2F4E5E;
  margin-bottom: 20px;
}

.hero p {
  font-size: 1.2em;
  color: #555;
  max-width: 700px;
  margin: 0 auto 30px;
}

.btn {
  background-color: #C76A5C;
  color: white;
  padding: 12px 30px;
  text-decoration: none;
  border-radius: 30px;
  display: inline-block;
  font-weight: 500;
  transition: 0.3s;
}

.btn:hover {
  background-color: #b05a4c;
}

/* Galeria */
.gallery-container {
  padding: 60px 20px;
}

.section-title {
  text-align: center;
  font-family: 'Lora', serif;
  color: #2F4E5E;
  font-size: 2em;
  margin-bottom: 40px;
}

.filter-buttons {
  display: flex;
  justify-content: center;
  gap: 10px;
  margin-bottom: 40px;
  flex-wrap: wrap;
}

.filter-btn {
  background: #e8e4df;
  border: none;
  padding: 10px 20px;
  border-radius: 30px;
  cursor: pointer;
  transition: 0.3s;
}

.filter-btn.active, .filter-btn:hover {
  background: #C76A5C;
  color: white;
}

.gallery {
  display: grid;
  grid-template-columns: repeat(auto-fill, minmax(280px, 1fr));
  gap: 25px;
  margin-top: 20px;
}

.gallery-item {
  background: white;
  border-radius: 10px;
  overflow: hidden;
  box-shadow: 0 5px 15px rgba(0,0,0,0.08);
  transition: 0.3s;
}

.gallery-item:hover {
  transform: translateY(-5px);
}

.gallery-item img {
  width: 100%;
  height: 250px;
  object-fit: cover;
}

.gallery-content {
  padding: 15px;
}

.gallery-content h3 {
  font-size: 1.2em;
  margin-bottom: 5px;
  color: #2F4E5E;
}

.gallery-content p {
  color: #666;
  font-size: 0.9em;
  margin-bottom: 10px;
}

.gallery-content .price {
  font-weight: 600;
  color: #C76A5C;
}

/* Como Comprar */
.steps-container {
  padding: 60px 20px;
  max-width: 900px;
  margin: 0 auto;
}

.steps {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin: 40px 0;
}

.step {
  flex: 1 1 200px;
  text-align: center;
  padding: 20px;
  background: white;
  border-radius: 10px;
  box-shadow: 0 5px 15px rgba(0,0,0,0.05);
}

.step-number {
  width: 40px;
  height: 40px;
  background: #C76A5C;
  color: white;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 15px;
  font-weight: bold;
}

.contact-box {
  text-align: center;
  padding: 30px;
  background: #e8e4df;
  border-radius: 10px;
  margin-top: 40px;
}

/* Rodapé */
.footer {
  text-align: center;
  padding: 30px 0;
  background: #2F4E5E;
  color: white;
  margin-top: 60px;
}

/* Botão WhatsApp */
.whatsapp-btn {
  position: fixed;
  bottom: 30px;
  right: 30px;
  width: 60px;
  height: 60px;
  background: #25D366;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  box-shadow: 0 4px 15px rgba(37, 211, 102, 0.4);
  transition: 0.3s;
  z-index: 1000;
}

.whatsapp-btn:hover {
  transform: scale(1.1);
}

.whatsapp-btn img {
  width: 32px;
  height: 32px;
}

/* Responsivo */
@media (max-width: 768px) {
  .hero h2 {
    font-size: 2em;
  }
  .nav {
    overflow-x: auto;
    white-space: nowrap;
  }
  .nav a {
    padding: 10px 15px;
  }
}

// Cole aqui seus quadros
const artworks = [
  {
    id: 1,
    title: "Pôr do Sol em Búzios",
    type: "fotos",
    image: "images/quadro1.jpg",
    description: "Foto transformada em pintura digital | 40x50cm",
    price: "R$ 180"
  },
  {
    id: 2,
    title: "Floresta Interior",
    type: "pinturas",
    image: "images/quadro2.jpg",
    description: "Pintura acrílica à mão | 30x40cm",
    price: "R$ 220"
  },
  {
    id: 3,
    title: "Cidades Abstratas",
    type: "grafica",
    image: "images/quadro3.jpg",
    description: "Arte gráfica digital | 50x70cm",
    price: "R$ 150"
  }
];

function loadGallery() {
  const container = document.getElementById('gallery');
  let html = '';

  artworks.forEach(art => {
    html += `
      <div class="gallery-item" data-type="${art.type}">
        <img src="${art.image}" alt="${art.title}">
        <div class="gallery-content">
          <h3>${art.title}</h3>
          <p>${art.description}</p>
          <p class="price">${art.price}</p>
          <a href="https://wa.me/5511999998888?text=Olá! Gostei do quadro ${encodeURIComponent(art.title)} e quero comprar." target="_blank" class="btn">Comprar</a>
        </div>
      </div>
    `;
  });

  container.innerHTML = html;
}

// Filtros
document.addEventListener('DOMContentLoaded', () => {
  loadGallery();

  const buttons = document.querySelectorAll('.filter-btn');
  const items = document.querySelectorAll('.gallery-item');

  buttons.forEach(button => {
    button.addEventListener('click', () => {
      buttons.forEach(btn => btn.classList.remove('active'));
      button.classList.add('active');

      const filter = button.getAttribute('data-filter');

      items.forEach(item => {
        if (filter === 'all' || item.getAttribute('data-type') === filter) {
          item.style.display = 'block';
        } else {
          item.style.display = 'none';
        }
      });
    });
  });
});

