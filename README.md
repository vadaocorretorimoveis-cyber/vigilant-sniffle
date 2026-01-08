<!doctype html>
<html lang="pt-BR" class="h-full">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Quero Vender Meu Imóvel | RE/MAX Full</title>

  <!-- SEO -->
  <meta name="description" content="Venda seu imóvel mais rápido e pelo melhor valor com a RE/MAX Full. Precificação correta, marketing profissional e suporte completo.">
  <meta name="robots" content="index, follow">

  <!-- Tailwind -->
  <script src="https://cdn.tailwindcss.com"></script>

  <!-- Font -->
  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
  <link href="https://fonts.googleapis.com/css2?family=Montserrat:wght@400;600;700;800&display=swap" rel="stylesheet">

  <!-- Meta Pixel (INSIRA SEU ID) -->
  <script>
  !function(f,b,e,v,n,t,s){
    if(f.fbq)return;n=f.fbq=function(){n.callMethod?
    n.callMethod.apply(n,arguments):n.queue.push(arguments)};
    if(!f._fbq)f._fbq=n;n.push=n;n.loaded=!0;n.version='2.0';
    n.queue=[];t=b.createElement(e);t.async=!0;
    t.src=v;s=b.getElementsByTagName(e)[0];
    s.parentNode.insertBefore(t,s)
  }(window, document,'script','https://connect.facebook.net/en_US/fbevents.js');
  fbq('init', 'SEU_PIXEL_ID_AQUI');
  fbq('track', 'PageView');
  </script>

  <style>
    body, * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
      font-family: 'Montserrat', sans-serif;
    }
    .hero-gradient {
      background: linear-gradient(135deg, #003366, #005baa, #0073e6);
    }
    .card-hover {
      transition: all .3s ease;
    }
    .card-hover:hover {
      transform: translateY(-8px);
      box-shadow: 0 20px 40px rgba(0,91,170,.2);
    }
    .btn-pulse {
      animation: pulse 2s infinite;
    }
    @keyframes pulse {
      0%,100% { box-shadow: 0 0 0 0 rgba(255,74,87,.6); }
      50% { box-shadow: 0 0 0 18px rgba(255,74,87,0); }
    }
  </style>
</head>

<body class="bg-slate-100">

<!-- HERO -->
<header class="hero-gradient text-white py-20 px-6 text-center">
  <h1 class="text-4xl md:text-6xl font-extrabold mb-6">
    Venda seu imóvel mais rápido e pelo melhor valor<br>
    com a maior rede imobiliária do mundo
  </h1>

  <p class="text-lg md:text-2xl max-w-3xl mx-auto mb-10 opacity-90">
    Precificação correta, Parceria com imobiliárias e corretores, marketing profissional, fotos de alto impacto
    e acompanhamento completo até a venda com a RE/MAX Full.
  </p>

  <a href="https://wa.me/5516999999999?text=Olá,%20quero%20vender%20meu%20imóvel%20com%20a%20RE/MAX%20Full"
     onclick="fbq('track','Lead');"
     class="btn-pulse inline-flex items-center gap-3 bg-red-500 hover:scale-105 transition px-10 py-5 rounded-full font-bold text-lg shadow-xl">
    Quero vender meu imóvel
    →
  </a>

  <p class="text-sm opacity-80 mt-4">
    🔒 Atendimento profissional, sem compromisso. Seus dados estão seguros.
  </p>
</header>

<!-- BENEFÍCIOS -->
<section class="py-20 px-6">
  <div class="max-w-6xl mx-auto text-center">
    <h2 class="text-3xl md:text-4xl font-bold mb-4 text-blue-900">
      Por que vender seu imóvel com a RE/MAX?
    </h2>
    <p class="text-gray-600 mb-12">
      A imobiliária que mais vende imóveis no mundo.
    </p>

    <div class="grid grid-cols-1 md:grid-cols-3 gap-8">
      <div class="card-hover bg-white p-8 rounded-2xl shadow">
        <h3 class="font-bold text-xl mb-3">Presença Global</h3>
        <p class="text-gray-600">
          Presente em mais de 124 países com a maior rede de corretores do mundo.
        </p>
      </div>

      <div class="card-hover bg-white p-8 rounded-2xl shadow">
        <h3 class="font-bold text-xl mb-3">
          A cada 20 segundos um imóvel é vendido
        </h3>
        <p class="text-gray-600">
          Representação exclusiva acelera e valoriza a venda do seu imóvel.
        </p>
      </div>

      <div class="card-hover bg-white p-8 rounded-2xl shadow">
        <h3 class="font-bold text-xl mb-3">Marca Premium</h3>
        <p class="text-gray-600">
          Credibilidade, marketing profissional e compradores qualificados.
        </p>
      </div>
    </div>
  </div>
</section>

<!-- CTA FINAL -->
<section class="bg-blue-900 text-white py-20 px-6 text-center">
  <h2 class="text-3xl md:text-4xl font-bold mb-6">
    Pronto para vender seu imóvel com segurança?
  </h2>
  <p class="text-lg max-w-3xl mx-auto mb-10 opacity-90">
    Cuidamos de toda a venda: precificação, divulgação, negociação
    e acompanhamento jurídico até a conclusão.
  </p>

  <a href="https://wa.me/5516999999999?text=Olá,%20quero%20vender%20meu%20imóvel%20com%20a%20RE/MAX%20Full"
     onclick="fbq('track','Lead');"
     class="bg-white text-blue-900 font-bold px-10 py-5 rounded-full text-lg hover:scale-105 transition shadow-xl">
    Cadastrar meu imóvel agora
  </a>

  <p class="text-sm opacity-80 mt-4">
    Atendimento especializado em Ribeirão Preto e região.
  </p>
</section>

<!-- FOOTER -->
<footer class="bg-slate-900 text-slate-400 py-6 text-center text-sm">
  © 2026 Quero Vender Meu Imóvel • RE/MAX Full • Todos os direitos reservados
</footer>

</body>
</html>
