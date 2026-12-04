# Arquitectura de Computadoras

Este repositorio contiene la resolución de las prácticas, ejercicios y trabajos correspondientes a la materia **Arquitectura de Computadoras**. El curso aborda el funcionamiento interno de una computadora, desde la representación de la información hasta la programación en lenguaje ensamblador y el estudio de arquitecturas de procesadores.

---

## ⚠️ Disclaimer
> [!IMPORTANT]
> Las resoluciones compartidas en este repositorio son de carácter personal. No representan las soluciones oficiales de las cátedras.

---

## 📚 Estructura del Repositorio

El contenido se organiza según los temas principales de la materia:

### 1. Lenguaje Ensamblador (MSX88)
Programación de bajo nivel para comprender cómo el procesador ejecuta las instrucciones.

* **Lenguaje:** Assembler MSX88
* **Conceptos clave:** Registros, modos de direccionamiento, instrucciones aritméticas y lógicas, saltos y estructuras de control, pila y subrutinas, interrupciones, E/S (puertos, PIO, timer, handshake).

### 2. Arquitectura de Procesadores (WinMIPS64)
Estudio de la ejecución de instrucciones en un procesador segmentado.

* **Lenguaje:** Assembler MIPS64
* **Conceptos clave:** Pipeline, riesgos (de datos, de control y estructurales), forwarding, predicción de saltos, optimización de código y análisis de rendimiento.

### 3. Representación de la Información
* **Conceptos clave:** Sistemas de numeración, aritmética binaria, representación de números con signo y en punto flotante, y organización de la memoria.

---

## 🛠️ Tecnologías y Herramientas

* **MSX88:** Simulador del procesador Intel 8088.
* **WinMIPS64:** Simulador del procesador MIPS64 con pipeline.

---

## 🚀 Cómo ejecutar los proyectos

Cada carpeta puede tener sus propias instrucciones, pero a nivel general:

* **Para MSX88:** Abrir el archivo `.asm` en el simulador, ensamblarlo y ejecutarlo paso a paso o completo.
* **Para WinMIPS64:** Cargar el archivo `.s` en el simulador, configurar las opciones de pipeline si hace falta y ejecutar el programa observando los ciclos.
