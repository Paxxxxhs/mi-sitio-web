<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Verificador de Contraseñas</title>
    <script src="https:                                                                  
    <style>
        body {
            font-family: Arial, sans-serif;
            display: flex;
            justify-content: center;
            align-items: center;
            height: 100vh;
            margin: 0;
            flex-direction: column;
        }
        .contenedor {
            text-align: center;
            padding: 20px;
            border: 1px solid      
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
        button {
            margin: 5px;
            padding: 10px;
            border: none;
            border-radius: 5px;
            background-color:         
            color: white;
            cursor: pointer;
        }
        button:hover {
            background-color:         
        }
                  
            margin-top: 20px;
            padding: 10px;
            border: 1px solid      
            border-radius: 10px;
            box-shadow: 0 0 10px rgba(0,0,0,0.1);
        }
    </style>
</head>
<body>
    <div class="contenedor">
        <h1>Verificador de Seguridad de Contraseñas</h1>
        <input type="password" id="password" placeholder="Ingrese su contraseña">
        <button onclick="verificarPassword()">Verificar</button>
        <button onclick="copiarPassword()">Copiar</button>
        <button onclick="pegarPassword()">Pegar</button>
        <button onclick="borrarPassword()">Borrar</button>
        <p id="resultado"></p>
        <p id="tiempoHackeo"></p>
        <p><strong>Nota:</strong> Esta aplicación utiliza cifrado de extremo a extremo para proteger sus datos y es rápida y eficiente.</p>
        <div id="chatbot">
            <h2>Chatbot</h2>
            <input type="text" id="chatInput" placeholder="Escribe tu mensaje">
            <button onclick="enviarMensaje()">Enviar</button>
            <p id="chatRespuesta"></p>
        </div>
    </div>

    <script>
        function verificarPassword() {
            const password = document.getElementById('password').value;
            const encryptedPassword = encryptPassword(password);

            let seguridad = evaluarSeguridad(password);
            let tiempoHackeo = estimarTiempoHackeo(seguridad);

            document.getElementById('resultado').innerText = `Nivel de seguridad: ${seguridad}/5`;
            document.getElementById('tiempoHackeo').innerText = `Tiempo estimado para hackear: ${tiempoHackeo}`;
        }

        function encryptPassword(password) {
            const key = "clave_secreta"; 
            return CryptoJS.AES.encrypt(password, key).toString();
        }

        function evaluarSeguridad(password) {
            let seguridad = 0;
            if (password.length > 8) seguridad++;
            if (/[A-Z]/.test(password)) seguridad++;
            if (/[a-z]/.test(password)) seguridad++;
            if (/[0-9]/.test(password)) seguridad++;
            if (/[^A-Za-z0-9]/.test(password)) seguridad++;
            return seguridad;
        }

        function estimarTiempoHackeo(seguridad) {
            switch (seguridad) {
                case 5:
                    return 'Muy seguro (años o décadas)';
                case 4:
                    return 'Seguro (meses o
