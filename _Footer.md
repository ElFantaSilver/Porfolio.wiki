<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <link rel="stylesheet" href="estilo.css">
    <link href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/css/bootstrap.min.css" rel="stylesheet">
    <link href='https://unpkg.com/boxicons@2.1.4/css/boxicons.min.css' rel='stylesheet'>
    <link rel="preconnect" href="https://fonts.googleapis.com">
    <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
    <link href="https://fonts.googleapis.com/css2?family=Montserrat:ital,wght@0,100..900;1,100..900&family=Neonderthaw&family=Noto+Sans:wght@100&family=Pacifico&family=Poppins:wght@100&family=Roboto:ital,wght@0,100;0,300;0,400;0,500;0,700;0,900;1,100;1,300;1,400;1,500;1,700;1,900&family=Titan+One&display=swap" rel="stylesheet">
    <title>Porfolio</title>
</head>
<body>
    <div id="con1" class="containerh ">
        <div class="circular-menu">
            <div class="menu-option"><a href="#con1" class="menu-option">Menu</a></div>
            <div class="menu-option"><a href="#con2" class="menu-option">Experiencia</a></div>
            <div class="menu-option"><a href="#con3" class="menu-option">Proyectos</a></div>
            <div class="menu-option"><a href="#con4" class="menu-option">Contacto</a></div>
          </div>
        <h1 class="neon degradado">Hola Soy Joan</h1>
    </div>
    <div id="con2" class="containerh">  
        <div class="divisor">
            <h1>Tecnologias</h1>
            <div class="hola">
                <div class="gallery ">
                    <div class="gallery-item">
                        <div class="image-container uno">
                            <img src="img/C++.png" alt="Image 1"  >
                            <div class="gallery-item-text">C++</div>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <div class="image-container dos">
                            <img src="img/CibJava.png" alt="Image 2" >
                            <div class="gallery-item-text">Java</div>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <div class="image-container tres">
                            <img src="img/BxlPython.png"alt="Image 3" >
                            <div class="gallery-item-text">python</div>
                        </div>
            
                    </div>
                    <div class="gallery-item">
                        <div class="image-container uno">
                            <img src="img/JavaScrip.png" alt="Image 4">
                            <div class="gallery-item-text2">JavaScript</div>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <div class="image-container dos">
                            <img src="img/PHP.png" alt="Image 5">
                            <div class="gallery-item-text">  PHP</div>
                        </div>
                    </div>
                    <div class="gallery-item">
                        <div class="image-container SQL tres">
                            <img src="img/TablerSql.png" alt="Image 6">
                            <div class="gallery-item-text">  SQL</div>
                        </div>
                    </div>
                </div> 
            </div>
        </div>
        <div class="barra">
        </div>
        <div class="divisor">
            <h1>Estudios</h1>
            <div class="hola">
                <div class="texto">
                    <h2 id="mostrar-contenido">Centro de estudio Jaume Viladoms</h2>
                    <p>CFGS Desarrollo de aplicaciones web| Septiembre 2022- Actualmente</p>
                </div>
                <div class="texto">
                    <h2>Centro de estudio Jaume Viladoms </h2>
                    <p>CFGM Sistemas Microinformáticos i Redes | Septiembre 2020 - Junio 2022</p>
                </div>
                <div class="texto">
                    <h2>Instituto Jonqueres</h2>
                    <p>Educación Secundaria Obligatoria| Septiembre 2015 - Julio 2020</p>
                </div>  
            </div>
        </div>
    </div>
    <section id="con3">
        <h2>PROYECTOS</h2>
        <div id="carouselExampleControlsNoTouching" class="carousel slide" data-bs-touch="false" data-bs-interval="false">
            <div class="carousel-inner">
              <div class="carousel-item active">
                <img src="img/Caja_4_generacion_pokemon_ss.png" class="d-block w-80" alt="...">
                <div class="carousel-caption d-none d-md-block">
                    <h5>Dessarollado con:</h5>
                    <p><i class='bx bxl-github bx-lg'></i><i class='bx bxl-java bx-lg'></i><i class='bx bxl-javascript bx-lg'></i></p>
                </div>
              </div>
              <div class="carousel-item">
                <img src="img/AlmacenamientoPkm.png" class="d-block w-80" alt="...">
                <div class="carousel-caption d-none d-md-block">
                    <h5>Dessarollado con:</h5>
                    <p><i class='bx bxl-github bx-lg'></i><i class='bx bxl-java bx-lg'></i><i class='bx bxl-javascript bx-lg'></i></p>
                </div>
              </div>
              <div class="carousel-item">
                <img src="img/PC3.jpg" class="d-block w-80" alt="...">
                <div class="carousel-caption d-none d-md-block">
                    <h5>Dessarollado con:</h5>
                    <p><i class='bx bxl-github bx-lg'></i><i class='bx bxl-java bx-lg'></i><i class='bx bxl-javascript bx-lg'></i></p>
                </div>
              </div>
            </div>
            <button class="carousel-control-prev" type="button" data-bs-target="#carouselExampleControlsNoTouching" data-bs-slide="prev">
              <span class="carousel-control-prev-icon" aria-hidden="true"></span>
              <span class="visually-hidden">Previous</span>
            </button>
            <button class="carousel-control-next" type="button" data-bs-target="#carouselExampleControlsNoTouching" data-bs-slide="next">
              <span class="carousel-control-next-icon" aria-hidden="true"></span>
              <span class="visually-hidden">Next</span>
            </button>
          </div>
    </section>
    <section  id="con4" class="containerh">
      <div class="container">
        <div class="formulario">
        <div class="titulo">
            <h2>CONTACTO</h2>
            <h3>Quieres contactar conmigo</h3>
        </div>
            <div>
                <div class="mb-3 row d-flex justify-content-center"> 
                    <div class="col-sm-10">
                        <label for="nombre" class="col-sm-2 col-form-label">Nombre</label>
                        <input type="text" class="form-control" id="nombre" placeholder="Nombre">
                    </div>
                </div>
                <div class="mb-3 row d-flex justify-content-center">
                    <div class="col-sm-10">
                        <label for="email" class="col-sm-2 col-form-label">Email address</label>
                        <input type="email" class="form-control" id="email" placeholder="name@example.com">
                    </div>
                </div>
                <div class="mb-3 row d-flex justify-content-center">
                    <div class="col-sm-10">
                        <label for="mensaje" class="col-sm-2 col-form-label">Message</label>
                        <textarea class="form-control" id="mensaje" rows="3"></textarea>
                    </div>
                </div> 
                <div class="mb-3 row d-flex justify-content-center">
                    <div class="col-sm-10 offset-sm-2">
                        <button type="submit" class="btn btn-send">Send Message Now</button>
                    </div>
                </div>
            </div>
        </div>
        </div>
    </section>
    <footer>
        <div class="container">
            <div class="social-icons">
              <a href="https://github.com/ElFantaSilver"><i class='bx bxl-github'></i></a>
              <a href="https://www.linkedin.com/in/joan-del-pino-molina-8069a7273/"><i class='bx bxl-linkedin'></i></a>
              <a href="https://www.youtube.com/channel/UCgrUO4qLhnUpScSMmOPjqhg"><i class='bx bxl-youtube'></i></a>
              <a href="#"><i class='bx bxl-tiktok'></i></a>
              <a href="#"><i class='bx bxl-instagram'></i></a>
            </div>
            <p>Derechos de autor &copy; 2024 - Todos los derechos reservados Joan Del Pino</p>
          </div>
    </footer>
    
</body>
<script src="https://cdn.jsdelivr.net/npm/@popperjs/core@2.11.6/dist/umd/popper.min.js"></script>
<script src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.2/dist/js/bootstrap.min.js"></script>
</html>