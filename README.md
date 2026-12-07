# Making the Global Interpreter Lock Optional in Python (PEP 703)

**🌐 Ver la presentación en línea: https://sergiserer.github.io/presentacion-gil/**

Presentación del trabajo final de teoría de **Programación Concurrente** (DLSI, Universidad de Alicante).
Autor: Sergi Garcia.

## Cómo usarla

- **En internet:** abrir el enlace de arriba.
- **Sin internet:** descargar `index.html` y abrirlo con cualquier navegador.
- **Controles:** flechas ← → para avanzar · `F` pantalla completa.

## Contenido

14 diapositivas: qué es el GIL, cómo funciona, por qué existe, qué problemas trae, su historia, las técnicas de la PEP 703 y los resultados medidos en un AMD Ryzen 5 5600X con CPython 3.14.10 con y sin GIL (velocidad con hilos, coste con un hilo, extensiones en C, latencia y condiciones de carrera).
