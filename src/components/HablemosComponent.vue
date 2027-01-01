
<template>
    <section class="express-form" id="solicitud-rapida">

        <div class="form-container">

            <div class="form-intro">
                <span class="form-label">EMPECEMOS ALGO JUNTOS</span>

                <h2>
                    Cuéntanos qué tienes en mente.
                </h2>

                <p>
                    Una idea, un proyecto o simplemente algo que
                    te gustaría hacer realidad.
                </p>
            </div>

            <form
                class="contact-form"
                action="https://formspree.io/f/TU_ID"
                method="POST"
            >

                <div class="form-grid">

                    <div class="form-group">
                        <label for="name">¿Cómo te llamas?</label>
                        <input
                            id="name"
                            type="text"
                            name="name"
                            placeholder="Tu nombre"
                            required
                        >
                    </div>

                    <div class="form-group">
                        <label for="email">¿Dónde te escribimos?</label>
                        <input
                            id="email"
                            type="email"
                            name="email"
                            placeholder="Tu email"
                            required
                        >
                    </div>

                    <div class="form-group">
                        <label for="project">¿Qué necesitas?</label>
                        <select id="project" name="project" required>
                            <option value="" disabled selected>
                                Selecciona tu proyecto
                            </option>
                            <option value="Publicidad">
                                Publicidad
                            </option>
                            <option value="Cine y audiovisual">
                                Cine y audiovisual
                            </option>
                            <option value="Identidad sonora">
                                Identidad sonora
                            </option>
                            <option value="Eventos y espectáculos">
                                Eventos y espectáculos
                            </option>
                            <option value="Producción musical">
                                Producción musical
                            </option>
                            <option value="Otros proyectos">
                                Otros proyectos
                            </option>
                        </select>
                    </div>

                    <div class="form-group">
                        <label for="budget">¿Tienes un presupuesto?</label>
                        <select id="budget" name="budget">
                            <option value="" selected>
                                Todavía no lo sé
                            </option>
                            <option value="Menos de 500€">
                                Menos de 500€
                            </option>
                            <option value="500€ - 1500€">
                                500€ - 1.500€
                            </option>
                            <option value="1500€ - 3000€">
                                1.500€ - 3.000€
                            </option>
                            <option value="Más de 3000€">
                                Más de 3.000€
                            </option>
                            <option value="A definir">
                                A definir
                            </option>
                        </select>
                    </div>

                    <div class="form-group full-width">
                        <label for="message">
                            Cuéntanos un poco más
                        </label>
                        <textarea
                            id="message"
                            name="message"
                            rows="4"
                            placeholder="¿Qué tienes en mente?..."
                            required
                        ></textarea>
                    </div>

                </div>

                <div class="form-bottom">
                    <p>
                        Sin compromisos. Hablemos de ideas.
                    </p>

                    <button type="submit" class="form-button">
                        Enviar solicitud
                    </button>
                </div>

            </form>

        </div>

    </section>
</template>

<style scoped>

.express-form {
    background-color: #e8d9a7;
    padding: 140px 40px;
    box-sizing: border-box;
}

.form-container {
    margin: 0 auto;
    max-width: 1500px;
}

/* INTRODUCCIÓN */

.form-intro {
    margin-bottom: 70px;
    text-align: center;
}

.form-label {
    color: #b27939;
    font-size: 14px;
    font-weight: 400;
    letter-spacing: 2px;
}

.form-intro h2 {
    color: #324a36;
    font-family: 'Clarity City';
    font-size: clamp(34px, 4vw, 72px);
    font-weight: 500;
    line-height: 1.05;
    margin: 25px 0;
}

.form-intro p {
    color: #324a36;
    font-size: 22px;
    font-weight: 300;
    line-height: 1.6;
}

/* FORMULARIO */

.form-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 35px 40px;
}

.form-group {
    display: flex;
    flex-direction: column;
    gap: 12px;
}

.form-group label {
    color: #324a36;
    font-size: 14px;
    font-weight: 600;
    letter-spacing: 0.5px;
}

.form-group input,
.form-group textarea {
    width: 100%;
    box-sizing: border-box;

    background: transparent;
    border: none;
    border-bottom: 1px solid rgba(50, 74, 54, 1);
    border-radius: 0;

    padding: 15px 0;

    color: #b27939;
    font-family: 'Clarity City';
    font-size: 16px;

    outline: none;
    transition: border-color 0.3s ease;
}

.form-group select {
    width: 100%;
    box-sizing: border-box;

    background: transparent;
    background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='12' height='12' viewBox='0 0 24 24' fill='none' stroke='%23324a36' stroke-width='2' stroke-linecap='round' stroke-linejoin='round'%3E%3Cpath d='m6 9 6 6 6-6'/%3E%3C/svg%3E");
    background-repeat: no-repeat;
    background-position: right 12px center;
    background-size: 12px;
    border-bottom: 1px solid rgba(50, 74, 54, 1);
    border-radius: 100px;
    -webkit-appearance: none;
    padding: 15px 20px;

    color: #b27939;
    font-family: 'Clarity City';
    font-size: 16px;

    outline: none;
    transition: border-color 0.3s ease;
}

/* Opciones del desplegable */

.form-group select option {
    background-color: #e8d9a7;
    color: #324a36;
}

/* Opción seleccionada */

.form-group select option:checked {
    background-color: #b27939;
    color: #e8d9a7;
}


.form-group input::placeholder,
.form-group textarea::placeholder {
    color: rgba(50, 74, 54, 0.55);
}

.form-group select {
    cursor: pointer;
}

.form-group textarea {
    resize: vertical;
}

.full-width {
    grid-column: 1 / -1;
}

/* PARTE INFERIOR */

.form-bottom {
    display: flex;
    align-items: center;
    justify-content: space-between;
    gap: 25px;
    margin-top: 55px;
}

.form-bottom p {
    color: #324a36;
    font-size: 14px;
}

.form-button {
    display: flex;
    align-items: center;
    justify-content: center;
    gap: 25px;

    background-color: #b27939;
    color: #e8d9a7;

    border: 1px solid #b27939;
    border-radius: 100px;

    padding: 17px 28px;

    font-family: 'Clarity City';
    font-size: 16px;
    cursor: pointer;

    transition: all 0.3s ease;
}

.form-button:hover {
    background-color: #324a36;
    border-color: #324a36;
    color: #e8d9a7;
}

.form-button span {
    font-size: 20px;
}

/* RESPONSIVE */

@media (max-width: 768px) {

    .express-form {
        padding: 90px 40px;
    }

    .form-intro {
        margin-bottom: 45px;
    }

    .form-grid {
        grid-template-columns: 1fr;
        gap: 30px;
    }

    .full-width {
        grid-column: auto;
    }

    .form-bottom {
        flex-direction: column;
        align-items: flex-start;
    }

    .form-button {
        width: 100%;
    }
}

</style>
