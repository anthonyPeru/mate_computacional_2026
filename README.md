# 🧭 Problema del Agente Viajero (TSP)

**Ensayo final del proyecto académico** · Matemática Computacional · Facultad de Ingeniería · Universidad Peruana de Ciencias Aplicadas (UPC) · Lima, 2026

📄 **[Leer el ensayo (PDF)](Ensayo_final_TSP.pdf)** · 📝 [Descargar en Word](Ensayo_final_TSP.docx) · 💻 **[Descargar el código del programa (.zip)](AgenteViajero.zip)**

---

## 📌 Resumen

El Problema del Agente Viajero busca el recorrido más económico que pase una sola vez por cada lugar y vuelva al punto de partida. En este proyecto se desarrolló una **aplicación de escritorio en C++/CLI con Windows Forms** que resuelve el TSP en grafos completos, ponderados y simétricos de **5 a 15 vértices** usando el **método de fuerza bruta**.

El programa:
- genera la matriz de costos al azar o la recibe de forma manual (simétrica y con diagonal en cero),
- dibuja el grafo y la ruta óptima,
- enumera los ciclos hamiltonianos que parten del vértice A y muestra el costo acumulado de cada tramo.

## 📊 Resultados principales

- El programa coincidió con la resolución manual del ejemplo de 5 vértices (costo mínimo **56**).
- **Caso de estudio – técnico de instalación de WIN (Lima):** la ruta óptima toma **87 minutos** frente a **140 minutos** siguiendo el orden de llegada de las órdenes, es decir, **53 minutos menos (37,9 %)** en una sola jornada.
- La fuerza bruta es práctica para jornadas de hasta 7–8 visitas, el tamaño habitual de un día de trabajo.

## 🛠️ Tecnologías

![C++](https://img.shields.io/badge/C++%2FCLI-00599C?style=flat&logo=cplusplus&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Windows%20Forms-5C2D91?style=flat&logo=visualstudio&logoColor=white)

## 📚 Contenido del ensayo

1. Introducción · 2. Objetivos · 3. Aportes · 4. Marco teórico · 5. Aplicaciones · 6. Metodología · 7. Resultados · 8. Conclusiones · 9. Bibliografía

## 👤 Autor

**Anthony Jordan Caycho Ramos** – coordinación, programación y redacción
