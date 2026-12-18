# 🤖 ZioTiki Bot

> Bot multifuncional para Discord con **Inteligencia Artificial conversacional**, **moderación con jerarquía de roles**, **juego de Trivia** y **dashboard web en tiempo real**.

[![Live Website](https://img.shields.io/badge/Website-Live-2ea44f?style=for-the-badge&logo=render&logoColor=white)](https://ziotiki-bot.onrender.com/)
[![Python](https://img.shields.io/badge/Python-3.13+-3776AB?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![discord.py](https://img.shields.io/badge/discord.py-Slash%20Commands-5865F2?style=for-the-badge&logo=discord&logoColor=white)](https://discordpy.readthedocs.io/)
[![Flask](https://img.shields.io/badge/Flask-Dashboard-000000?style=for-the-badge&logo=flask&logoColor=white)](https://flask.palletsprojects.com/)
[![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)](https://www.postgresql.org/)

🌐 **Sitio web y manual en vivo:** [ziotiki-bot.onrender.com](https://ziotiki-bot.onrender.com/)

---

## ✨ Características principales

- 🧠 **IA con memoria:** Conversaciones contextuales por usuario y servidor mediante `/ask` o mencionando al bot (`@ZioTiki Bot <mensaje>`).
- 🔧 **Prompts por servidor:** Cada administrador puede definir la personalidad del bot con `/setprompt`.
- 🛡️ **Moderación segura:** Comandos `/mute`, `/unmute`, `/kick` y `/ban` con validación automática de jerarquía de roles.
- 🎯 **Sistema de Trivia:** Preguntas configurables por servidor, niveles de dificultad, puntajes y tabla de posiciones.
- 🎉 **Entretenimiento y utilidades:** Chistes, dado virtual, latencia y centro de ayuda interactivo.
- 📊 **Dashboard web:** Monitor de estado en tiempo real, página informativa y manual de comandos.

---

## 🎮 Comandos disponibles

Todos los comandos utilizan **Slash Commands (`/`)** de Discord.

| Categoría | Comando | Descripción | Permiso |
| :--- | :--- | :--- | :--- |
| 📡 General | `/ping` | Muestra la latencia actual del bot | Todos |
| 📡 General | `/status` | Muestra estado, ping y enlace al dashboard | Todos |
| 📡 General | `/help` | Abre el centro de ayuda por categorías | Todos |
| 🧠 IA | `/ask <question>` | Conversa con la IA (máx. 300 caracteres, cooldown 10s) | Todos |
| 🧠 IA | `/reset` | Borra tu historial de conversación en el servidor | Todos |
| 🎉 Diversión | `/joke` | Cuenta un chiste aleatorio | Todos |
| 🎉 Diversión | `/roll` | Lanza un dado de 6 caras | Todos |
| 🎯 Trivia | `/trivia` | Inicia una pregunta de trivia (30s para responder) | Todos |
| 🎯 Trivia | `/trivia_top` | Muestra el ranking de trivia del servidor | Todos |
| 🎯 Trivia | `/trivia_points [member]` | Consulta tus puntos o los de otro miembro | Todos |
| 🎯 Trivia | `/trivia_difficulties` | Lista dificultades y puntos que otorga cada una | Todos |
| 🎯 Trivia | `/trivia_add <difficulty> <question> <answer>` | Registra una nueva pregunta (`easy`/`medium`/`hard`) | Administrador |
| 🎯 Trivia | `/trivia_list` | Lista las últimas 10 preguntas registradas | Administrador |
| 🎯 Trivia | `/trivia_del <question_id>` | Elimina una pregunta por su ID | Administrador |
| 🛡️ Admin | `/mute <member>` | Silencia a un miembro (crea el rol `MemMuted` si no existe) | Manage Roles |
| 🛡️ Admin | `/unmute <member>` | Quita el silencio a un miembro | Manage Roles |
| 🛡️ Admin | `/kick <member> [reason]` | Expulsa a un miembro del servidor | Kick Members |
| 🛡️ Admin | `/ban <member> [reason]` | Banea permanentemente a un miembro | Ban Members |
| 🛡️ Admin | `/setprompt <new_prompt>` | Configura el prompt del sistema para la IA en el servidor | Administrador |

---

## 📁 Estructura del proyecto

```text
ZioTiki.Bot/
├── bot.py              # Inicialización del bot, eventos y carga de cogs
├── wsgi.py             # Punto de entrada en producción (bot en hilo + app Flask)
├── config.py           # Configuración centralizada desde variables de entorno
├── cogs/               # Módulos de comandos (Slash Commands)
│   ├── admin.py        # Moderación, /setprompt y anuncios
│   ├── fun.py          # /joke y /roll
│   ├── general.py      # /ping y /status
│   ├── help.py         # /help dinámico
│   ├── ia.py           # /ask y /reset
│   ├── trivia.py       # Juego de Trivia y gestión de preguntas
│   └── command_error.py# Manejo centralizado de errores
├── web/                # Dashboard web (Flask)
│   ├── __init__.py     # Factory create_app()
│   ├── routes.py       # Rutas HTML y endpoints /api/*
│   ├── services.py     # Consultas auxiliares
│   ├── static/         # Estilos CSS y recursos estáticos
│   └── templates/      # Plantillas Jinja2 (home, status, about, manual)
└── utils/              # Conexión a BD, esquema, IA y estado del bot
```

---

## 🚀 Instalación y desarrollo local

### Requisitos previos
- **Python 3.13+**
- **PostgreSQL**
- Un bot creado en el [Discord Developer Portal](https://discord.com/developers/applications) (con `Message Content Intent` y `Server Members Intent` habilitados)
- Una clave de API de **OpenAI**

### 1. Clonar e instalar dependencias

```bash
git clone https://github.com/IsmelGabriel/discord-bot.git
cd discord-bot

python -m venv venv
# Linux / macOS:
source venv/bin/activate
# Windows (PowerShell):
.\venv\Scripts\Activate.ps1

pip install -r requirements.txt
```

### 2. Configurar variables de entorno

Crea un archivo `.env` en la raíz del proyecto:

```env
# Discord
DISCORD_TOKEN=tu_token_de_discord
TESTING_MODE=False

# OpenAI
OPENAI_API_KEY=tu_api_key_de_openai
OPENAI_MODEL=gpt-4.1-2025-04-14

# Base de datos (PostgreSQL)
db_name=tu_nombre_de_base_de_datos
db_user=tu_usuario
db_password=tu_contraseña
db_host=localhost
db_port=5432

# Dashboard web (Flask)
SECRET_KEY=una_clave_secreta_larga
FLASK_ENV=development
FLASK_PORT=5000
# Opcional: proteger dashboard con contraseña
# DASHBOARD_PASSWORD=
```

### 3. Ejecutar en local

- **Solo el bot de Discord:**
  ```bash
  python bot.py
  ```
- **Solo el sitio web (vista previa local en `http://127.0.0.1:5000`):**
  ```bash
  python -m flask --app web:create_app run --debug
  ```
- **Producción (bot + web juntos con 1 solo worker):**
  ```bash
  gunicorn wsgi:app --bind 0.0.0.0:$PORT --workers 1
  ```

---

## 🤝 Cómo contribuir

¡Las contribuciones son bienvenidas!

1. Haz un **Fork** del repositorio.
2. Crea una rama descriptiva para tu cambio:
   ```bash
   git checkout -b feature/mi-nueva-funcion
   ```
3. Mantén tus cambios organizados:
   - Nuevos comandos van como un módulo en `cogs/`.
   - Si agregas o modificas comandos, actualiza también `web/templates/manual.html`.
   - Nunca subas archivos `.env` ni credenciales.
4. Haz commit de tus cambios y abre un **Pull Request** explicando qué agrega o corrige.
