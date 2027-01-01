
<template>
    <section
        id="header"
        class="header"
        :class="{ scrolled: isScrolled, 'menu-open': menuOpen }"
    >
        <nav class="navbar">

            <img
                src="../assets/Somos-Logo-Reduced.svg"
                alt="Somos Logo"
                class="headerlogo"
            >

            <!-- MENÚ DESKTOP / MÓVIL -->
            <div class="navlinks" :class="{ active: menuOpen }">
                <a class="navlink" href="#portfolio" @click="closeMenu">PORTFOLIO</a>
                <a class="navlink" href="#somos" @click="closeMenu">QUIENES SOMOS</a>
                <a class="navlink" href="#filosofia" @click="closeMenu">FILOSOFÍA</a>
                <a class="navlink" href="#contacto" @click="closeMenu">CONTACTO</a>
            </div>

            <!-- BOTÓN HAMBURGUESA -->
            <button
                class="hamburger"
                :class="{ active: menuOpen }"
                @click="toggleMenu"
                :aria-expanded="menuOpen"
                aria-label="Abrir o cerrar menú"
                type="button"
            >
                <span></span>
                <span></span>
                <span></span>
            </button>

        </nav>
    </section>
</template>

<script setup>
import { ref, onMounted, onUnmounted } from 'vue'

const isScrolled = ref(false)
const menuOpen = ref(false)

const handleScroll = () => {
    isScrolled.value = window.scrollY > 50
}

const toggleMenu = () => {
    menuOpen.value = !menuOpen.value
}

const closeMenu = () => {
    menuOpen.value = false
}

onMounted(() => {
    window.addEventListener('scroll', handleScroll)
    handleScroll()
})

onUnmounted(() => {
    window.removeEventListener('scroll', handleScroll)
})
</script>

<style scoped>

.header {
    height: 120px;
    width: 100%;
    padding: 0 40px;
    box-sizing: border-box;

    position: fixed;
    top: 0;
    left: 0;
    z-index: 1000;

    display: flex;
    align-items: center;

    background-color: transparent;
    backdrop-filter: blur(0px);
    -webkit-backdrop-filter: blur(0px);

    transition:
        height 0.4s ease,
        background-color 0.4s ease,
        backdrop-filter 0.4s ease,
        box-shadow 0.4s ease;
}

/* ESTADO AL HACER SCROLL */

.header.scrolled {
    height: 90px;
    background-color: rgba(50, 74, 54, 0.8);

    backdrop-filter: blur(15px);
    -webkit-backdrop-filter: blur(15px);

    box-shadow: 0 4px 20px rgba(0, 0, 0, 0.08);
}

.navbar {
    display: flex;
    align-items: center;
    justify-content: space-between;

    width: 100%;
    margin: 0 auto;
}

.headerlogo {
    height: 52px;
    width: auto;
    transition: height 0.4s ease;
}

.scrolled .headerlogo {
    height: 42px;
}

/* MENÚ DESKTOP */

.navlinks {
    display: flex;
    align-items: center;
    gap: 25px;
}

.navlink {
    text-decoration: none;
    color: #e8d9a7;

    font-family: 'Clarity City';
    font-weight: 600;
    font-size: 12px;
    white-space: nowrap;
    letter-spacing: 1.5px;

    transition: 0.3s ease;
}

.navlink:hover {
    color: #b27939;
}

/* BOTÓN HAMBURGUESA */

.hamburger {
    display: none;
    width: 42px;
    height: 42px;
    padding: 9px 5px;

    border: none;
    background: transparent;
    cursor: pointer;

    flex-direction: column;
    justify-content: center;
    gap: 6px;
}

.hamburger span {
    display: block;
    width: 30px;
    height: 2px;

    background-color: #e8d9a7;
    border-radius: 2px;

    transition: 0.3s ease;
}

/* ANIMACIÓN A CRUZ */

.hamburger.active span:nth-child(1) {
    transform: translateY(8px) rotate(45deg);
}

.hamburger.active span:nth-child(2) {
    opacity: 0;
}

.hamburger.active span:nth-child(3) {
    transform: translateY(-8px) rotate(-45deg);
}

/* RESPONSIVE */

@media (max-width: 768px) {

    .header {
        padding: 0 40px;
    }

    .hamburger {
        display: flex;
    }

    .navlinks {
        position: absolute;
        top: 100%;
        left: 0;
        width: 100%;

        box-sizing: border-box;
        padding: 0 8%;

        display: flex;
        flex-direction: column;
        align-items: flex-start;
        gap: 30px;

        background-color: rgba(50, 74, 54, 1);
        backdrop-filter: blur(15px);
        -webkit-backdrop-filter: blur(15px);

        overflow: hidden;
        max-height: 0;
        opacity: 0;
        visibility: hidden;

        transition:
            max-height 0.4s ease,
            opacity 0.3s ease,
            padding 0.4s ease,
            visibility 0.4s ease;
    }

    .navlinks.active {
        max-height: 500px;
        padding: 40px 40px 40px;
        opacity: 1;
        visibility: visible;
    }

    .navlink {
        font-size: 13px;
    }

    .headerlogo {
        height: 45px;
    }

    .scrolled .headerlogo {
        height: 40px;
    }
}

@media (max-width: 500px) {
      .header {
        padding: 0 25px;
    }

    .navlinks.active {
        padding: 40px 25px 40px;

    }

}

</style>
