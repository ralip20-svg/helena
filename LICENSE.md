<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Brilla y Vive Papantla</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            background: #fafafa;
        }
        header {
            background: #0b3d91;
            padding: 20px;
            color: white;
            text-align: center;
        }
        nav {
            background: #133b67;
            padding: 10px;
            display: flex;
            justify-content: center;
            gap: 20px;
        }
        nav a {
            color: white;
            text-decoration: none;
            font-weight: bold;
        }
        .container {
            padding: 20px;
        }
        .search-filter {
            display: flex;
            gap: 10px;
            margin-bottom: 20px;
        }
        input, select {
            padding: 10px;
            width: 100%;
            max-width: 250px;
        }
        section {
            margin-bottom: 40px;
        }
        .grid {
            display: grid;
            grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
            gap: 20px;
        }
        .card {
            background: white;
            padding: 15px;
            border-radius: 10px;
            box-shadow: 0 2px 5px rgba(0,0,0,0.2);
        }
        footer {
            background: #0b3d91;
            padding: 20px;
            color: white;
            text-align: center;
            margin-top: 40px;
        }
        iframe {
            width: 100%;
            height: 350px;
            border: none;
            border-radius: 10px;
        }
    </style>
</head>
<body>
    <header>
        <h1>Brilla y Vive Papantla</h1>
        <p>Bienvenido a la experiencia turística más completa de Papantla, tierra de los Voladores y la vainilla.</p>
    </header>

    <nav>
        <a href="#eventos">Eventos</a>
        <a href="#categorias">Categorías</a>
        <a href="#recomendados">Recomendados</a>
        <a href="#registro">Registro</a>
        <a href="#reservacion">Reservación</a>
        <a href="#mapa">Mapa</a>
    </nav>

    <div class="container">

        <div class="search-filter">
            <input type="text" placeholder="Buscar lugares, eventos, comida..." />
            <select>
                <option value="">Filtrar por categoría</option>
                <option>Historia</option>
                <option>Naturaleza</option>
                <option>Gastronomía</option>
                <option>Festividades</option>
            </select>
        </div>

        <section id="eventos">
            <h2>Eventos Cercanos</h2>
            <div class="grid">
                <div class="card">
                    <h3>Danza de los Voladores</h3>
                    <p>Una presentación cultural tradicional en el parque principal.</p>
                </div>
                <div class="card">
                    <h3>Festival de la Vainilla</h3>
                    <p>Exposición gastronómica y cultural dedicada al oro aromático de Papantla.</p>
                </div>
                <div class="card">
                    <h3>Recorrido Nocturno</h3>
                    <p>Tour guiado por el centro histórico iluminado.</p>
                </div>
            </div>
        </section>

        <section id="categorias">
            <h2>Categorías</h2>
            <div class="grid">
                <div class="card"><h3>Lugares Históricos</h3></div>
                <div class="card"><h3>Naturaleza</h3></div>
                <div class="card"><h3>Gastronomía</h3></div>
                <div class="card"><h3>Eventos Tradicionales</h3></div>
            </div>
        </section>

        <section id="recomendados">
            <h2>Lugares Recomendados</h2>
            <div class="grid">
                <div class="card">
                    <h3>El Tajín</h3>
                    <p>Zona arqueológica patrimonio de la humanidad.</p>
                </div>
                <div class="card">
                    <h3>Parque Temático Takilhsukut</h3>
                    <p>Sede de Cumbre Tajín y eventos culturales.</p>
                </div>
                <div class="card">
                    <h3>Centro Histórico</h3>
                    <p>Conoce el mural a los Voladores y la parroquia.</p>
                </div>
            </div>
        </section>

        <section id="registro">
            <h2>Registro</h2>
            <form>
                <input type="text" placeholder="Nombre completo" required><br><br>
                <input type="email" placeholder="Correo electrónico" required><br><br>
                <input type="password" placeholder="Crear contraseña" required><br><br>
                <button type="submit">Registrarse</button>
            </form>
        </section>

        <section id="reservacion">
            <h2>Reservación de Lugares</h2>
            <form>
                <input type="text" placeholder="Nombre del lugar a reservar" required><br><br>
                <input type="date" required><br><br>
                <input type="number" placeholder="Número de personas" required><br><br>
                <button type="submit">Reservar</button>
            </form>
        </section>

        <section id="mapa">
            <h2>Mapa de Papantla</h2>
            <iframe src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d3769.5184234780595!2d-97.3249!3d20.446!2m3!1f0!2f0!3f0!3m2!1i1024!2i768!4f13.1!3m3!1m2!1s0x85d1ef2abddb471f%3A0x6d0f94d53295d85e!2sPapantla%20de%20Olarte%2C%20Veracruz!5e0!3m2!1ses!2smx!4v123456789"></iframe>
        </section>

    </div>

    <footer>
        <p>© 2025 Brilla y Vive Papantla - Turismo y Cultura</p>
    </footer>
</body>
</html>
