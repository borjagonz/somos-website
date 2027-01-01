<template>
    <section class="highlight">
        <div class="hlcontainer">
            <span class="hlspan">SOMOS SOUND STUDIO</span>
            <h2 class="hltext">Somos nace de la idea de entender el
sonido como una forma de conectar,
emocionar y dar vida a las imágenes.
Un estudio creativo que une tecnología,
sensibilidad y talento humano para
construir universos sonoros únicos,
acompañando todo tipo de proyectos
audiovisuales: desde publicidad y cine
hasta espectáculos y experiencias
visuales. Un espacio donde las ideas
cobran vida a través del sonido,
explorando nuevas formas de expresión
sin perder de vista lo esencial: la
creatividad, la conexión y el valor de lo
hecho por humanos.</h2>
<a class="hlbtn" href="">Descubre más</a>
        </div>
    </section>
</template>

<script setup>

</script>

<style scoped>

.highlight {
    background-color: #e8d9a7;
    margin: 0 auto;    
    padding: 180px 60px 180px;
    text-align: center;
}

.hlspan {
    font-size: 14px;
    text-align: center;
    margin: 0 auto;
  color: #b27939;
  letter-spacing: 1.5px;

}

.hltext {
    margin: 0 auto;
    margin-top: 60px;
    margin-bottom: 120px;
    text-align: center;
    padding: 0px;
    max-width: 1200px;
    color: #324a36;
    font-size: clamp(20px, 3vw, 32px);
    font-weight: 300;
}

.hlbtn {
    text-decoration: none;
    color: #b27939;
    padding: 16px 28px;
    border-radius: 100px;
    font-size: 20px;
    border: 1px solid #b27939;
    transition: 0.3s ease-in-out;
}

.hlbtn:hover {
    text-decoration: none;
    color: #e8d9a7;
    padding: 16px 28px;
    border-radius: 100px;
    font-size: 20px;
    border: 1px solid #b27939;
    background-color: #b27939;
}

@media (max-width: 768px) {

.highlight {
    background-color: #e8d9a7;
    margin: 0 auto;    
    padding: 120px 60px 120px;
    text-align: center;
}

}

</style>