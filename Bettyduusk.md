
Welcome to the Bettyduusk wiki!
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Unlockt.me - Pago con Tarjeta de Crédito</title>
    <script src="https://js.stripe.com/v3/"></script>
    <style>
        /* Estilos generales */
        body {
            font-family: Arial, sans-serif;
            margin: 0;
            padding: 0;
            background-color: #f5f5f5;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
        }

        .container {
            max-width: 400px;
            width: 100%;
            padding: 20px;
            background-color: #fff;
            border-radius: 8px;
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.1);
        }

        header {
            text-align: center;
            margin-bottom: 30px;
        }

        header h1 {
            color: #007bff;
            font-size: 24px;
            margin: 0;
        }

        /* Estilos para la imagen bloqueada */
        .locked-image {
            position: relative; /* Permite posicionar la capa de superposición */
            border-radius: 8px; /* Bordes redondeados */
            overflow: hidden; /* Evita que la superposición sobresalga */
            margin-bottom: 20px;
        }

        .locked-image img {
            max-width: 100%; /* Ajusta la imagen al contenedor */
            border-radius: 8px; /* Bordes redondeados */
            box-shadow: 0 0 20px rgba(0, 0, 0, 0.1); /* Sombra suave */
        }

        /* Capa de superposición */
        .overlay {
            position: absolute; /* Posicionamiento absoluto */
            top: 0; /* Alinear en la parte superior */
            left: 0; /* Alinear en la parte izquierda */
            width: 100%; /* Ancho completo */
            height: 100%; /* Altura completa */
            background-color: rgba(0, 0, 0, 0.5); /* Color de fondo semi-transparente */
            display: flex; /* Flexbox para centrar el texto verticalmente */
            justify-content: center; /* Centrar horizontalmente */
            align-items: center; /* Centrar verticalmente */
            opacity: 0; /* Inicialmente oculta */
            transition: opacity 0.3s; /* Animación de transición */
        }

        .locked-image:hover .overlay {
            opacity: 1; /* Mostrar la superposición al pasar el ratón sobre la imagen */
        }

        .overlay p {
            color: white; /* Color del texto */
            font-size: 20px; /* Tamaño del texto */
            text-align: center; /* Alineación centrada */
            margin: 0; /* Elimina el margen predeterminado */
        }

        /* Estilos para el formulario */
        form {
            display: flex;
            flex-direction: column;
        }

        label {
            margin-bottom: 10px;
            color: #555;
        }

        input[type="text"],
        input[type="number"],
        input[type="date"],
        input[type="email"],
        select,
        button {
            padding: 12px;
            margin-bottom: 20px;
            border: 1px solid #ccc;
            border-radius: 6px;
            font-size: 16px;
            transition: border-color 0.3s;
        }

        input[type="text"]:focus,
        input[type="number"]:focus,
        input[type="date"]:focus,
        input[type="email"]:focus,
        select:focus {
            outline: none;
            border-color: #007bff;
        }

        button {
            background-color: #007bff;
            color: #fff;
            border: none;
            cursor: pointer;
            transition: background-color 0.3s;
        }

        button:hover {
            background-color: #0056b3;
        }

        /* Estilos para la imagen desbloqueada */
        .unlocked-image {
            display: none; /* Ocultar inicialmente */
        }

        footer {
            text-align: center;
            margin-top: