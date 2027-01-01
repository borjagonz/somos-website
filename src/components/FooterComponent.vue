
<template>
    <footer class="footer">
        <div class="copyright">
            <p class="copy">
                © 2027 Somos. <br> Todos los derechos reservados.
            </p>
        </div>
        <div class="iconfooter">
            <img class="icon" src="../assets/Somos-Icono.svg" alt="">
        </div>
        <div class="legal">
            <a class="legalink" href="">AVISO LEGAL Y POLITICA DE PRIVACIDAD</a>
            <a class="legalink" href="">POLITICA DE COOKIES</a>
        </div>
    </footer>
</template>

<style scoped>

.footer {
    position: relative;
    width: 100%;
    min-height: 180px;
    background-color: #324a36;

    display: flex;
    align-items: end;
    justify-content: space-between;

    box-sizing: border-box;
    padding: 40px;
    z-index: 3;
}

.copy {
    color: #e8d9a7;
    font-family: 'Clarity City';
    font-size: 12px;
    margin: 0;
    align-content: end;
}

.legal {
    display: flex;
    flex-direction: column;
    text-align: right;
}

.legalink {
    text-decoration: none;
    color: #e8d9a7;
    font-size: 12px;
    transition: 0.3s ease-in-out;
}

.legalink:hover {
  color: #b27939;
}

.icon {
    height: 90px;
    position: absolute;
    top: 50%;
    left: 50%;
    transform: translateX(-50%) translateY(-50%);
}


@media (max-width:768px) {

.footer {
    min-height: 240px;
    gap: 30px;
}

.icon {
    top: 50%;
    left: 50%;
    transform: translateX(-50%) translateY(-90%);
}

}
</style>
