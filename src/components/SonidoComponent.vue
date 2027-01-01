
<template>
    <section class="sound-section" id="sound-experience">

        <div class="sound-container">

            <!-- TEXTO IZQUIERDO -->

            <div class="sound-content">


                <h2>
                    Una imagen se ve, el sonido se siente.
                </h2>

                <p>
                    El sonido transforma la manera en que
                    percibimos una imagen. Crea atmósferas,
                    despierta emociones y convierte cada
                    escena en una experiencia.
                </p>

                <div class="sound-status">
                    <span
                        class="status-dot"
                        :class="{ active: soundOn }"
                    ></span>

                    <span>
                        {{ soundOn
                            ? 'EXPERIENCIA CON SONIDO'
                            : 'EXPERIENCIA EN SILENCIO'
                        }}
                    </span>
                </div>

<button
    class="sound-button"
    @click="toggleSound"
    :aria-pressed="soundOn"
>
    <img
        class="sound-icon"
        :src="soundOn
            ? SoundOnIcon
            : SoundOffIcon"
        :alt="soundOn ? 'Silenciar' : 'Activar sonido'"
    >

    {{ soundOn ? 'Quitar sonido' : 'Activar sonido' }}

</button>

            </div>

            <!-- VÍDEO DERECHO -->

            <div class="sound-video">

                <video
                    ref="videoRef"
                    class="video"
                    :src="videoSource"
                    autoplay
                    muted
                    loop
                    playsinline
                    preload="auto"
                ></video>

                <div class="video-overlay">

                    <span class="video-caption">
                        {{ soundOn
                            ? 'AHORA, ESCUCHA.'
                            : 'AHORA, OBSERVA.'
                        }}
                    </span>

                    <span class="video-number">
                        01 / 01
                    </span>

                </div>

            </div>

        </div>
    </section>
</template>

<script setup>
import { ref, onUnmounted } from 'vue'

import videoSource from '../assets/Video-Somos.mp4'
import SoundOnIcon from '../assets/Somos-On.svg'
import SoundOffIcon from '../assets/Somos-Off.svg'


const videoRef = ref(null)
const soundOn = ref(false)

const toggleSound = async () => {
    const video = videoRef.value

    if (!video) return

    if (soundOn.value) {
        video.muted = true
        soundOn.value = false
    } else {
        try {
            await video.play()
            video.muted = false
            soundOn.value = true
        } catch (error) {
            console.error('No se pudo activar el sonido:', error)
        }
    }
}

onUnmounted(() => {
    if (videoRef.value) {
        videoRef.value.muted = true
        videoRef.value.pause()
    }
})
</script>

<style scoped>

.sound-section {
    background-color: #b27939;
    color: #e8d9a7;

    padding: 140px 40px;
    box-sizing: border-box;
}

/* CONTENEDOR */

.sound-container {
    max-width: 1500px;
    margin: 0 auto;

    display: grid;
    grid-template-columns: 0.85fr 1.15fr;
    align-items: center;
    gap: 80px;
    padding: 80px;
    border-radius: 60px;
    box-shadow: 0px 0px 40px 0px rgba(53, 35, 18, 0.25);
}

/* TEXTO */

.sound-content {
    display: flex;
    flex-direction: column;
    align-items: flex-start;
}

.sound-label {
    font-size: 12px;
    font-weight: 600;
    letter-spacing: 2px;
}

.sound-content h2 {
    font-family: 'Clarity City';
    font-size: clamp(34px, 4vw, 72px);
    font-weight: 400;
    line-height: 1.05;

    margin: 30px 0;
}

.sound-content h2 span {
    display: block;
    color: #324a36;
}

.sound-content p {
    font-size: 18px;
    font-weight: 300;
    line-height: 1.7;

    max-width: 480px;
    margin: 0;
}

/* ESTADO */

.sound-status {
    display: flex;
    align-items: center;
    gap: 12px;

    margin-top: 40px;

    font-size: 11px;
    font-weight: 600;
    letter-spacing: 1.5px;
}

.status-dot {
    width: 9px;
    height: 9px;
    border-radius: 50%;
    background-color: #e8d9a7;
    transition: background-color 0.3s ease;
}

.status-dot.active {
    background-color: #324a36;
}

/* BOTÓN */

.sound-button {
    display: flex;
    align-items: center;
    gap: 20px;

    margin-top: 25px;
    padding: 17px 25px;

    background-color: transparent;
    color: #e8d9a7;

    border: 1px solid #324a36;
    border-radius: 100px;

    font-family: 'Clarity City';
    font-size: 15px;

    cursor: pointer;
    transition: all 0.3s ease;
}

.sound-button:hover {
    background-color: #324a36;
}

.sound-icon {
    width: 22px;
    height: 22px;
    object-fit: contain;
    flex-shrink: 0;
    justify-content: center;
    margin: 0 auto;
}


/* VÍDEO */

.sound-video {
    position: relative;
    width: 100%;
    aspect-ratio: 16 / 10;
    overflow: hidden;

    background-color: #324a36;    
    border-radius: 30px;

}

.video {
    width: 100%;
    height: 100%;
    display: block;
    object-fit: cover;

}

/* INFORMACIÓN SOBRE EL VÍDEO */

.video-overlay {
    position: absolute;
    inset: auto 0 0 0;

    padding: 25px;

    display: flex;
    align-items: center;
    justify-content: space-between;

    background: linear-gradient(
        transparent,
        rgba(0, 0, 0, 0.55)
    );

    pointer-events: none;
}

.video-caption,
.video-number {
    color: #e8d9a7;
    font-size: 11px;
    letter-spacing: 2px;
    font-weight: 600;
}

/* PIE */

.sound-footer {
    max-width: 1500px;
    margin: 100px auto 0;
    padding-top: 25px;

    border-top: 1px solid rgba(232, 217, 167, 0.4);

    display: flex;
    justify-content: space-between;

    font-size: 10px;
    letter-spacing: 1.5px;
}

/* RESPONSIVE */

@media (max-width: 1300px) {

    .sound-container {
        grid-template-columns: 1fr;
        gap: 55px;
    }


    .sound-content p {
        max-width: 100%;
    }

    .sound-footer {
        margin-top: 60px;
    }
}

@media (max-width: 768px) {

.sound-section {
  
    padding: 100px 40px;
}

    .sound-container {
        padding: 60px;
    }
}

@media (max-width: 550px) {


    .sound-container {
        padding: 40px;
    }

    .sound-content p {
        font-size: 16px;
    }

    .sound-video {
        aspect-ratio: 4 / 3;
    }

    .sound-footer {
        flex-direction: column;
        gap: 15px;
    }

    .video-caption,
.video-number {
    color: #e8d9a7;
    font-size: 8px;
    letter-spacing: 1px;
    font-weight: 600;
}
}

</style>
