<!DOCTYPE html>
<html lang="es">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Portal de Matemáticas Básicas</title>
    <style>
        body {
            font-family: Arial, sans-serif;
            margin: 20px;
            border: 10px solid blue;
            padding: 20px;
            background-color: #f4f4f4;
        }
        header {
            background: #2c3e50;
            color: #fff;
            padding: 10px 20px;
            text-align: center;
        }
        nav {
            background: #34495e;
            padding: 10px 20px;
            text-align: center;
        }
        nav a {
            color: #fff;
            text-decoration: none;
            margin: 0 10px;
        }
        nav a:hover {
            text-decoration: underline;
        }
        main {
            padding: 20px;
        }
        section {
            margin-bottom: 20px;
        }
        footer {
            background: #2c3e50;
            color: #fff;
            text-align: center;
            padding: 10px 20px;
            position: fixed;
            bottom: 0;
            width: 100%;
        }
        #chat-container {
            margin-top: 20px;
            border: 1px solid #ccc;
            padding: 10px;
            background-color: #fff;
        }
        #messages {
            height: 200px;
            overflow-y: scroll;
            border: 1px solid #ccc;
            padding: 5px;
            margin-bottom: 10px;
            background-color: #f9f9f9;
        }
        #messages div {
            margin-bottom: 10px;
        }
        #chat-input {
            display: flex;
        }
        #chat-input input {
            flex: 1;
            padding: 10px;
            border: 1px solid #ccc;
        }
        #chat-input button {
            padding: 10px;
            background-color: #2c3e50;
            color: white;
            border: none;
        }
        #auth-container {
            text-align: center;
            margin: 20px;
        }
    </style>
</head>
<body>
    <header>
        <h1>Portal de Matemáticas Básicas</h1>
    </header>
    <nav>
        <a href="#material-del-curso">Material del Curso</a>
        <a href="#apoyo">Página de Apoyo</a>
        <a href="#videos">Videos Tutoriales</a>
        <a href="#herramientas">Herramientas</a>
        <a href="#evaluaciones">Evaluaciones</a>
        <a href="#tareas">Tareas</a>
        <a href="#juegos">Juegos</a>
        <a href="#chat">Chat</a>
    </nav>

    <p style="text-align: center; font-weight: bold;">Esta página es privada. Por favor, envía un correo con tus datos a <a href='mailto:jlf@azc.uam.mx' style='color: blue;'>jlf@azc.uam.mx</a> para solicitar acceso.</p>

    <main>
        <section id="chat">
            <h2>Chat</h2>
            <p>Habla con otros participantes:</p>
            <div id="auth-container">
                <button id="login-btn" onclick="login()">Iniciar Sesión</button>
                <button id="logout-btn" onclick="logout()" style="display:none;">Cerrar Sesión</button>
            </div>
            <div id="chat-container" style="display:none;">
                <div id="messages"></div>
                <div id="chat-input">
                    <input type="text" id="chat-text" placeholder="Escribe tu mensaje...">
                    <button onclick="enviarMensaje()">Enviar</button>
                </div>
            </div>
        </section>
    </main>

    <footer>
        <p>&copy; 2024 Curso Interactivo. Todos los derechos reservados.</p>
        <p>¿Necesitas ayuda? <a href="mailto:jlf@azc.uam.mx">Contáctanos</a></p>
    </footer>

    <!-- Firebase SDK -->
    <script src="https://www.gstatic.com/firebasejs/9.6.1/firebase-app.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.6.1/firebase-auth.js"></script>
    <script src="https://www.gstatic.com/firebasejs/9.6.1/firebase-database.js"></script>

    <script>
        // Configuración de Firebase (reemplaza con tu configuración)
        const firebaseConfig = {
            apiKey: "tu-api-key",
            authDomain: "tu-auth-domain",
            databaseURL: "https://tu-database-url.firebaseio.com",
            projectId: "tu-project-id",
            storageBucket: "tu-storage-bucket",
            messagingSenderId: "tu-sender-id",
            appId: "tu-app-id"
        };

        // Inicializa Firebase
        const app = firebase.initializeApp(firebaseConfig);
        const auth = firebase.auth();
        const database = firebase.database();

        // Referencia a la base de datos
        const messagesRef = database.ref("messages");

        // Función para cargar mensajes desde Firebase
        function cargarMensajes() {
            messagesRef.on("child_added", function(snapshot) {
                const message = snapshot.val();
                const messageDiv = document.createElement("div");
                messageDiv.textContent = message.text;
                document.getElementById("messages").appendChild(messageDiv);
            });
        }

        // Función para enviar mensaje
        function enviarMensaje() {
            const messageInput = document.getElementById("chat-text");
            const message = messageInput.value.trim();

            if (message) {
                // Enviar el mensaje a Firebase
                messagesRef.push().set({
                    text: message
                });

                // Limpiar el campo de entrada
                messageInput.value = '';
            }
        }

        // Iniciar sesión
        function login() {
            const email = prompt("Ingresa tu correo electrónico:");
            const password = prompt("Ingresa tu contraseña:");

            auth.signInWithEmailAndPassword(email, password)
                .then((userCredential) => {
                    const user = userCredential.user;
                    document.getElementById("login-btn").style.display = "none";
                    document.getElementById("logout-btn").style.display = "block";
                    document.getElementById("chat-container").style.display = "block";
                    cargarMensajes();
                })
                .catch((error) => {
                    alert(error.message);
                });
        }

        // Cerrar sesión
        function logout() {
            auth.signOut()
                .then(() => {
                    document.getElementById("login-btn").style.display = "block";
                    document.getElementById("logout-btn").style.display = "none";
                    document.getElementById("chat-container").style.display = "none";
                })
                .catch((error) => {
                    alert(error.message);
                });
        }
    </script>
</body>
</html>
