# izan


INDEX----

<!DOCTYPE html>
<html lang="es">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Gran Festival</title>
  <link rel="stylesheet" href="style.css">
</head>
<body>

  <!-- CABECERA (Si tu repo clonado ya trae una, deja la suya) -->
  <header>
    <h1>Festival de Música</h1>
  </header>

  <!-- ==================== APARTADO 1: Justo debajo del header ==================== -->
  <section class="seccion-festival">
    <h2 class="titulo-centrado">Gran Festival</h2>

    <div class="ap1-grid">
      <!-- Columna izquierda (Beige) -->
      <article class="caja beige">
        <h3>Actuaciones de bandas</h3>
        <ul>
          <li>Banda Aurora</li>
          <li>Los Ecos</li>
          <li>Ritmo Urbano</li>
          <li>Sonora Pop</li>
        </ul>
      </article>

      <!-- Columna central (3 cajas azules) -->
      <div class="ap1-centro">
        <article class="caja azul">
          <h3>Horarios del evento</h3>
          <ol>
            <li>16:00 - Apertura</li>
            <li>18:00 - Conciertos</li>
            <li>20:00 - Cierre</li>
          </ol>
        </article>

        <article class="caja azul">
          <h3>Invitados especiales</h3>
          <ul>
            <li>DJ Nova</li>
            <li>La Voz del Sur</li>
            <li>Invitado Sorpresa</li>
          </ul>
        </article>

        <article class="caja azul">
          <h3>Comida y bebida</h3>
          <ul>
            <li>Variedad de food trucks</li>
          </ul>
        </article>
      </div>

      <!-- Columna derecha (Morada) -->
      <article class="caja morada">
        <h3>Servicios</h3>
        <ul>
          <li>Zona comida</li>
          <li>Baños públicos</li>
          <li>Punto información</li>
          <li>Parking gratis</li>
        </ul>
      </article>
    </div>
  </section>

  <!-- PIE DE PÁGINA (Si tu repo clonado ya trae uno, deja el suyo) -->
  <footer>
    <p>&copy; 2026 Gran Festival</p>
  </footer>

  <!-- ==================== APARTADO 2: Justo debajo del footer ==================== -->
  <section class="seccion-festival">
    <h2 class="titulo-centrado">Galería de festival</h2>

    <div class="ap2-grid">
      <!-- Caja superior verde (ocupa todo el ancho) -->
      <article class="caja verde ap2-superior">
        <h3>Bienvenido al festival</h3>
        <p>Disfruta de días de música y diversión increíble</p>
      </article>

      <!-- Columna izquierda (Rosa) -->
      <article class="caja rosa">
        <h3>Programación destacada</h3>
        <ul>
          <li>17:00 - Banda Aurora</li>
          <li>18:30 - Los Ecos</li>
          <li>20:00 - Ritmo Urbano</li>
          <li>21:30 - Sonora Pop</li>
          <li>23:00 - DJ Estrella</li>
        </ul>
      </article>

      <!-- Columna derecha (Imagen + 2 cajas moradas) -->
      <div class="ap2-derecha">
        <!-- Pon aquí el nombre exacto de la foto que viene en la carpeta de tu proyecto -->
        <img src="img/dj.jpg" alt="DJ en el festival" class="ap2-imagen">

        <div class="ap2-moradas">
          <article class="caja morada">
            <h3>Zona de descanso</h3>
            <p>Espacio cómodo para relajarse entre conciertos.</p>
          </article>

          <article class="caja morada">
            <h3>Food trucks y bares</h3>
            <p>Comida deliciosa y bebidas para todos.</p>
          </article>
        </div>
      </div>
    </div>
  </section>

</body>
</html>


CSS----


/* ===== RESET BÁSICO ===== */
* {
  box-sizing: border-box;
}

body {
  margin: 0;
  font-family: Arial, Helvetica, sans-serif;
}

header,
footer {
  background-color: #222;
  color: #fff;
  text-align: center;
  padding: 1rem;
}

/* ===== ESTILOS GENERALES DE LAS SECCIONES ===== */
.seccion-festival {
  margin: 2rem; /* Margen exterior a ambos lados de 2rem */
}

.titulo-centrado {
  text-align: center;
  margin-bottom: 1.5rem;
}

.caja {
  padding: 1.2rem;
}

.caja h3 {
  margin-top: 0;
  margin-bottom: 0.8rem;
}

.caja p {
  margin: 0;
}

.caja ul,
.caja ol {
  margin: 0;
  padding-left: 1.3rem;
}

/* Colores de fondo */
.beige  { background-color: #e5cb8e; }
.azul   { background-color: #9ed3e3; }
.morada { background-color: #c9c2e8; }
.verde  { background-color: #a3d9a5; }
.rosa   { background-color: #eab8c4; }

/* ===== APARTADO 1: ESCRITORIO ===== */
.ap1-grid {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 20px;
}

.ap1-centro {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

/* ===== APARTADO 2: ESCRITORIO ===== */
.ap2-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

.ap2-superior {
  grid-column: 1 / -1;
}

.ap2-derecha {
  display: flex;
  flex-direction: column;
  gap: 20px;
}

.ap2-imagen {
  width: 100%;
  height: auto;
  display: block;
}

.ap2-moradas {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 20px;
}

/* ===== DISEÑO TABLET (hasta 992px) ===== */
@media (max-width: 992px) {
  /* Apartado 1: Beige arriba, las 3 azules en fila en el centro, morada abajo */
  .ap1-grid {
    grid-template-columns: 1fr;
  }

  .ap1-centro {
    flex-direction: row;
  }

  .ap1-centro .caja {
    flex: 1;
  }

  /* Apartado 2: Las 2 cajas moradas se ponen una encima de otra */
  .ap2-moradas {
    grid-template-columns: 1fr;
  }
}

/* ===== DISEÑO MÓVIL (hasta 600px) ===== */
@media (max-width: 600px) {
  /* Apartado 1: Todo apilado en 1 columna */
  .ap1-centro {
    flex-direction: column;
  }

  /* Apartado 2: Todo apilado en 1 columna */
  .ap2-grid {
    grid-template-columns: 1fr;
  }

}
