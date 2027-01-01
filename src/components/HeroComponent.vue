
<template>
    <section class="hero" id="hero">

        <div class="hero-slider">
            <img
                v-for="(image, index) in heroImages"
                :key="image"
                :src="image"
                :class="{ active: currentImage === index }"
                class="herobackground"
                alt=""
            >
        </div>

        <div class="herocontainer hero-entrance">
            <div class="herocontent">

                <img
                    class="s"
                    src="../assets/Somos-Sonido.svg"
                    alt="S de Somos"
                >

            </div>

            <div class="herotxt">
                <span class="h1">SOMOS SOUND STUDIO</span>
                <p>
                    Sonido hecho por personas.
                    Diseñado para emocionar.
                </p>
                <a class="ctahero" href="#solicitud-rapida">Hablemos</a>
            </div>

        </div>

    </section>
</template>




<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

import Hero1 from '../assets/Hero-1.png'
import Hero2 from '../assets/Hero-2.png'
import Hero3 from '../assets/Hero-3.png'
import Hero4 from '../assets/Hero-4.png'
import Hero5 from '../assets/Hero-5.png'
import Hero6 from '../assets/Hero-6.png'

const heroImages = [
    Hero1,
    Hero2,
    Hero3,
    Hero4,
    Hero5,
    Hero6
]

const currentImage = ref(0)

let sliderInterval

onMounted(() => {
    sliderInterval = setInterval(() => {
        currentImage.value = (currentImage.value + 1) % heroImages.length
    }, 6000)
})

onUnmounted(() => {
    clearInterval(sliderInterval)
})
</script>



<style scoped>

.hero {
    position: relative;
    width: 100%;
    height: 100vh;
    min-height: 650px;
    overflow: hidden;
    background-color: #324a36;
}

/* IMÁGENES POR ENCIMA DE LA S */

.hero-slider {
    position: absolute;
    inset: 0;
    z-index: 2;
    pointer-events: none;
}

.herobackground {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: center;

    opacity: 0;
    transition: opacity 2s ease-in-out;
}

.herobackground.active {
    opacity: 1;
}

/* CONTENIDO POR DEBAJO DE LAS IMÁGENES */

.herocontainer {
    position: relative;
    z-index: 1;

    width: 100%;
    height: 100%;

    display: flex;
    align-items: center;
    justify-content: space-between;

    padding: 100px 40px 60px;
    box-sizing: border-box;
    gap: 60px;
}

.herocontent {
    flex: 1;
    display: flex;
    flex-direction: column;
    align-items: flex-start;
    margin: 0 auto;
}

.s {
    height: 65vh;
    max-height: 650px;
    max-width: 100%;
    object-fit: contain;
    z-index: 1;
    margin: 0 auto;
}

.h1 {
    color: #b27939;
    font-weight: 900;
    font-size: 14px;
    letter-spacing: 3px;
    margin: 0px 5px 30px;
    z-index: 3;
    text-align: left;
}

.ctahero {
    text-decoration: none;
    color: #e8d9a7;
    margin: 30px 5px 0px;;    
    background-color: #b27939;
    padding: 20px 10px;
    width: 140px;
    font-size: 20px;
    border-radius: 100px;
    text-align: center;
    font-weight: 400;
    transition: 0.3s esa;
}

.ctahero:hover{
    background-color: #e8d9a7;
    color: #b27939;

}

/* TEXTO DERECHO */

.herotxt {
    flex: 1;
    display: flex;
    justify-content: left;
    flex-direction: column;
    text-align: left;
}

.herotxt p {
    color: #e8d9a7;
    font-family: 'Clarity City';
    font-weight: 300;
    font-size: clamp(42px, 5vw, 92px);
    line-height: 1.08;
    max-width: 650px;
    margin: 0;
}

/* ANIMACIÓN GENERAL DEL HERO */

.hero-entrance .s {
    opacity: 0;
    transform: scale(0.88);
    animation: revealS 3s cubic-bezier(0.22, 1, 0.8, 1) forwards;
    animation-delay: 0.2s;
}

.hero-entrance .h1 {
    opacity: 0;
    transform: translateY(25px);
    animation: revealText 1s ease forwards;
    animation-delay: 0.9s;
}

.hero-entrance .herotxt {
    opacity: 0;
    transform: translateY(35px);
    animation: revealText 1.2s ease forwards;
    animation-delay: 1.8s;
}

/* KEYFRAMES */

@keyframes revealS {
    from {
        opacity: 0;
        transform: scale(0.88);
    }

    to {
        opacity: 1;
        transform: scale(1);
    }
}

@keyframes revealText {
    from {
        opacity: 0;
        transform: translateY(35px);
    }

    to {
        opacity: 1;
        transform: translateY(0);
    }
}

/* ACCESIBILIDAD */

@media (prefers-reduced-motion: reduce) {
    .hero-entrance .s,
    .hero-entrance .h1,
    .hero-entrance .herotxt {
        animation: none;
        opacity: 1;
        transform: none;
    }
}

/* RESPONSIVE */

@media (max-width: 768px) {

    .herocontainer {
        flex-direction: column;
        justify-content: center;
        align-items: flex-start;
        padding: 140px 40px 50px;
        gap: 35px;
    }

    .herocontent {
        flex: none;
        width: 100%;
        align-items: flex-start;
        margin: 0;
    }

    .s {
        height: 40vh;
        max-height: 400px;
        margin: 0;
        align-self: flex-start;
    }

    .herotxt {
        flex: none;
    }

    .herotxt p {
        font-size: clamp(34px, 8vw, 48px);
        max-width: 500px;
    }

    .h1 {
        font-size: 14px;
        margin-top: 12px;
    }
}

@media (max-width: 500px) {

    .herocontainer {
        flex-direction: column;
        justify-content: center;
        align-items: flex-start;
        padding: 140px 25px 50px;
        gap: 35px;
    }
    .s {
        height: 35vh;
        max-height: 400px;
    }

    .ctahero {
        font-size: 16px;
        width: 100px;
        margin: 25px 0px 0px;
        padding: 16px;
    }

    .h1{
        font-size: 12px;
        margin: 0px 0px 20px;
    }

}


</style>


