# 🚢 Multiplayer Battleship (Local Network)

![Godot](https://img.shields.io/badge/Godot-478CBF?logo=godotengine&logoColor=white)
![GDScript](https://img.shields.io/badge/GDScript-478CBF?logo=godotengine&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?logo=django&logoColor=white)
![Estado](https://img.shields.io/badge/Estado-Parcialmente%20Completado-orange)

# 📖 Índice

1. [Descripción del Proyecto](#descripción-del-proyecto)  
2. [Estado del Proyecto y Limitaciones](#estado-del-proyecto-y-limitaciones)  
3. [Demostración de funciones](#-demostración-de-funciones)  
4. [Acceso y Ejecución](#-acceso-y-ejecución)
5. [Tecnologías utilizadas](#%EF%B8%8F-tecnologías-utilizadas)
6. [Autores](#autores)

## Descripción del Proyecto

Versión digital del clásico juego "Hundir la Flota" desarrollado como proyecto final de asignatura por un equipo de 4 personas. La arquitectura del juego distribuye la lógica entre un cliente gráfico desarrollado en Godot y un servidor backend programado en Django, apoyado por una base de datos para gestionar las sesiones de los jugadores y el emparejamiento.

## 📌 Estado del Proyecto y Limitaciones

El proyecto se enfocó en la funcionalidad multijugador asíncrona. Debido a los tiempos de entrega académicos, presenta las siguientes características de estado:
- **Multijugador:** Totalmente funcional en entorno local (ejecutando varios clientes sobre la misma máquina y conectando al servidor localhost).
- **Modo Un Jugador (vs IA):** El desarrollo de este modo quedó incompleto por limitaciones de tiempo y actualmente se encuentra deshabilitado.

## 🎯 Demostración de funciones

- 🔐 **Sistema de Cuentas y Base de Datos:** Registro e inicio de sesión de usuarios gestionado de forma centralizada por la base de datos integrada en el servidor Django.
- ⚙️ **Dificultad Dinámica y Emparejamiento:** Antes de buscar partida, los jugadores deben seleccionar un nivel de dificultad. Este ajuste determina la cantidad de "rocas" que aparecen en el tablero (facilitando o dificultando los aciertos). **Nota:** Para que el emparejamiento funcione, ambos jugadores deben haber seleccionado exactamente la misma dificultad.
- 🌐 **Arquitectura Distribuida:** Peticiones constantes entre el cliente (Godot) y el servidor (Django) para sincronizar el estado del tablero y los turnos.

## 🚀 Acceso y Ejecución

Para simular una partida multijugador completa en una única máquina, sigue estos pasos:

### 🔧 Requisitos previos
- **Godot Engine** (versión compatible con el proyecto).
- **Python 3.x** y **Django** instalados en el entorno local.

### 📦 Pasos de Ejecución
1. Clona este repositorio: `git clone https://github.com/KevinCancelo/battleship-godot-django`
2. Abre una terminal y levanta el servidor apuntando a la ruta exacta del archivo de gestión: `python code/django/FlotaAPI/manage.py runserver`
3. Abre el proyecto del cliente gráfico utilizando Godot Engine.
4. **Para el Jugador 1:** Ejecuta una instancia del juego, inicia sesión con una cuenta y selecciona una dificultad.
5. **Para el Jugador 2:** Sin cerrar la primera, ejecuta una segunda instancia del juego, inicia sesión con una cuenta *diferente* y selecciona *la misma dificultad* que el Jugador 1.
6. Inicia el emparejamiento en ambos clientes para comenzar la partida.

## 🛠️ Tecnologías utilizadas

- **Godot Engine & GDScript:** Motor gráfico para la interfaz de usuario, tableros interactivos y peticiones HTTP.
- **Python & Django:** Creación de la API, gestión de usuarios (Login), base de datos y servidor central para el control del estado del juego.

## Autores

Proyecto desarrollado colaborativamente por:
- Iago Hermida
- Iago Blanco
- Arturo Suarez
- Kevin Cancelo
