<script setup>
import logo from '@/assets/EMU.png'
</script>

<template>
  <main
    class="relative flex flex-col items-center justify-center min-h-screen overflow-x-hidden bg-gradient-to-b from-[#0a0a0f] via-[#0f0015] to-[#000000] text-white font-sans"
  >
    <!-- Fondo animado -->
    <div
      class="absolute inset-0 bg-[radial-gradient(circle_at_top_left,_#ff3dbf33,_transparent_60%),radial-gradient(circle_at_bottom_right,_#7c4dff33,_transparent_60%)] blur-3xl animate-gradient"
    ></div>

    <!-- Hero principal -->
    <section
      class="relative z-10 w-full max-w-6xl text-center flex flex-col items-center justify-center min-h-screen px-4"
    >
      <!-- Imagen flotante -->
      <img
        :src="logo"
        alt="EmuChull Logo"
        class="w-40 sm:w-56 md:w-72 lg:w-80 xl:w-96 mb-6 drop-shadow-[0_0_30px_#ff3dbf80] animate-fade-float"
      />

      <!-- Título -->
      <h1
        class="text-5xl sm:text-6xl lg:text-7xl font-extrabold bg-gradient-to-r from-[#ff3dbf] via-[#ff77ff] to-[#7c4dff] bg-clip-text text-transparent drop-shadow-[0_0_15px_#ff3dbf] animate-slide-up"
      >
        Bienvenido a <span class="text-[#ff3dbf]">EmuChull</span>
      </h1>

      <!-- Subtítulo -->
      <p
        class="mt-5 text-base sm:text-lg md:text-xl lg:text-2xl text-gray-300 max-w-3xl leading-relaxed opacity-0 animate-fade-delay"
      >
        Un launcher diseñado para los verdaderos gamers. Con EmuChull podrás gestionar todos tus
        emuladores y juegos desde un solo lugar, con una interfaz visualmente impresionante y fácil
        de usar.
      </p>

      <!-- Botones -->
      <div class="mt-8 flex flex-wrap justify-center gap-6 opacity-0 animate-fade-delay2">
        <!-- Descargar -->
        <a
          href="https://github.com/Esteban1720/Mis-App/releases/download/Emuchull/EMUCHULLSetup_x64.exe"
          download
          class="mt-8 bg-gradient-to-r from-[#ff3dbf] to-[#7c4dff] text-black font-semibold text-lg px-10 py-4 rounded-full shadow-[0_0_25px_#ff3dbf80] hover:scale-110 hover:shadow-[0_0_45px_#ff77ff] transition-transform duration-300"
        >
          Descargar EmuChull
        </a>

        <!-- Más información -->
        <a
          href="#info"
          class="mt-8 border-2 border-[#ff3dbf] text-[#ff77ff] font-semibold text-lg px-10 py-4 rounded-full bg-[#ff3dbf10] hover:bg-[#ff3dbf30] hover:text-white hover:scale-110 transition-all duration-300 shadow-md"
        >
          Más información
        </a>
      </div>
    </section>

    <!-- Sección "Qué es" -->
    <section
      id="info"
      class="relative z-10 mt-32 bg-[#111111cc] border border-[#ff3dbf44] rounded-2xl shadow-[0_0_30px_#ff3dbf40] p-10 max-w-5xl backdrop-blur-md text-center"
    >
      <h2
        class="text-4xl md:text-5xl font-semibold text-[#ff77ff] mb-6 drop-shadow-[0_0_10px_#ff3dbf]"
      >
        ¿Qué es EmuChull?
      </h2>
      <p class="text-gray-300 leading-relaxed text-base md:text-lg">
        EmuChull es un <span class="text-[#ff77ff] font-semibold">lanzador de emuladores</span> de
        escritorio creado para centralizar tu experiencia gamer. Compatible con los principales
        emuladores, te permite gestionar tus consolas, juegos y configuraciones desde una interfaz
        moderna, dinámica y personalizable.
      </p>
      <p class="text-gray-400 mt-4 text-sm italic">
        Inspirado en el futuro digital, impulsado por tu pasión por los videojuegos 🎮
      </p>
    </section>

    <!-- Características -->
    <section
      class="relative z-10 grid grid-cols-1 md:grid-cols-3 gap-8 mt-20 w-full max-w-6xl px-4"
    >
      <div class="feature-card">
        <h3 class="text-2xl font-bold text-[#ff77ff] mb-3">1️⃣ Instala</h3>
        <p class="text-gray-300">Descarga el launcher e instálalo fácilmente en tu PC.</p>
      </div>
      <div class="feature-card">
        <h3 class="text-2xl font-bold text-[#ff77ff] mb-3">2️⃣ Configura</h3>
        <p class="text-gray-300">
          Agrega tus emuladores, personaliza rutas y diseña tu espacio gamer.
        </p>
      </div>
      <div class="feature-card">
        <h3 class="text-2xl font-bold text-[#ff77ff] mb-3">3️⃣ Juega</h3>
        <p class="text-gray-300">
          Disfruta tus títulos favoritos con un acceso rápido, fluido y con estilo neón.
        </p>
      </div>
    </section>

    <!-- Sección final -->
    <section
      id="descarga"
      class="relative z-10 mt-32 text-center max-w-4xl px-6 py-16 bg-gradient-to-r from-[#0a0a0fdd] via-[#15001bdd] to-[#000000dd] rounded-3xl border border-[#ff3dbf44] shadow-[0_0_40px_#ff3dbf33]"
    >
      <h2
        class="text-3xl md:text-4xl font-bold mb-4 bg-gradient-to-r from-[#ff3dbf] via-[#ff77ff] to-[#7c4dff] bg-clip-text text-transparent"
      >
        ¡Comienza tu experiencia EmuChull hoy!
      </h2>
      <p class="text-gray-300 mb-8">
        Únete a la nueva generación de gamers que controlan todo su universo desde un solo lugar.
      </p>
      <a
        href="#"
        class="bg-gradient-to-r from-[#ff3dbf] to-[#7c4dff] text-black font-semibold text-lg px-10 py-4 rounded-full shadow-[0_0_30px_#ff3dbf80] hover:scale-110 hover:shadow-[0_0_45px_#ff77ff] transition-all duration-300"
      >
        Descargar ahora 🚀
      </a>
    </section>

    <!-- Footer -->
    <footer class="relative z-10 mt-24 py-8 text-sm text-gray-500 text-center">
      © 2025 <span class="text-[#ff3dbf] font-semibold">EmuChull</span> — Creado con 💻 por
      <span class="text-[#ff77ff]">DavidSax</span>
    </footer>
  </main>
</template>

<style scoped>
/* --- Animaciones --- */
@keyframes gradientShift {
  0% {
    transform: translate(0, 0) scale(1);
    opacity: 0.6;
  }
  50% {
    transform: translate(8%, -8%) scale(1.1);
    opacity: 1;
  }
  100% {
    transform: translate(0, 0) scale(1);
    opacity: 0.6;
  }
}
.animate-gradient {
  animation: gradientShift 10s ease-in-out infinite alternate;
}

@keyframes fadeFloat {
  0% {
    opacity: 0;
    transform: translateY(30px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}
.animate-fade-float {
  animation: fadeFloat 1.2s ease-out forwards;
}

@keyframes slideUp {
  0% {
    opacity: 0;
    transform: translateY(50px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}
.animate-slide-up {
  animation: slideUp 1.4s ease-out 0.4s forwards;
}

@keyframes fadeInDelay {
  0% {
    opacity: 0;
    transform: translateY(15px);
  }
  100% {
    opacity: 1;
    transform: translateY(0);
  }
}
.animate-fade-delay {
  animation: fadeInDelay 1.2s ease-out 1s forwards;
}
.animate-fade-delay2 {
  animation: fadeInDelay 1.2s ease-out 1.5s forwards;
}

/* --- Estilo cards --- */
.feature-card {
  background-color: rgba(22, 22, 22, 0.8);
  border-radius: 0.75rem;
  padding: 1.5rem;
  text-align: center;
  border: 1px solid rgba(255, 61, 191, 0.2);
  box-shadow: 0 0 25px rgba(255, 61, 191, 0.2);
  transition: all 0.3s;
}
.feature-card:hover {
  box-shadow: 0 0 35px rgba(255, 61, 191, 0.47);
  transform: scale(1.05);
}
</style>
