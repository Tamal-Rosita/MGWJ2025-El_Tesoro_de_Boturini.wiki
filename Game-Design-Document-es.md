# Documento de Diseño de Videojuego

**"El Tesoro de Boturini"**  
*Un juego de aventura para Game Boy sobre conservación del patrimonio documental*

<img src="https://github.com/Aestial/MGWJ-2025/blob/main/gameplay.gif" width="320" height="288">

---

## 📌 Metadatos del Proyecto

- **📜 Licencia:** [CC0 1.0 Universal (Dominio Público)](https://creativecommons.org/publicdomain/zero/1.0/)  
- **📧 Contacto:** [aestial@me.com](mailto:aestial@me.com)  
- **🌐 Página:** [Juega ahora en itch.io](https://aestial.itch.io/mgwj-2025)  
- **💾 Repositorio:** [MGWJ-2025 GitHub](https://github.com/Aestial/MGWJ-2025)  
- **⚙️ Motor:** GB Studio 4.1+  
- **🎮 Plataforma:** Nintendo Game Boy Classic (compatible con emuladores)  
- **⏱️ Tiempo de desarrollo:** 2 meses.

---

## 🎯 Objetivos

### 📄 **De este documento**

Este **Documento de Diseño (GDD)** define los elementos esenciales del videojuego *"El Tesoro de Boturini"*, desarrollado con **GB Studio** y herramientas de código abierto. Su propósito es:  
✔ **Documentar** el objetivo, diseño, métodos y  narrativa.  
✔ **Facilitar** la colaboración abierta y transparente.  
✔ **Preservar** el proceso creativo como patrimonio histórico.

*Este documento es dinámico y se actualizará durante el desarrollo. ¡Contribuciones son bienvenidas\!*

### 🌍 Objetivos de Difusión

#### 🏛 **Conservación del Patrimonio Documental**

El juego busca **sensibilizar** sobre la importancia de preservar el patrimonio cultural, enfocándose en los archivos de la [**Biblioteca Nacional de Antropología e Historia (BNAH)**](https://www.bnah.inah.gob.mx/).

#### 🎮 **Experiencia auténtica de Game Boy**

- Diseñado para **Game Boy original** (1989) y emuladores modernos.  
- **Estética retro** con gráficos monocromáticos y sonido *chiptune*.  
- **Duración:** \~30 minutos (exploración \+ diálogos).

#### 💻 **Código abierto y colaboración**

Todo el código, arte y documentación serán públicos, utilizando herramientas de código abierto donde sea posible.

- Desarrollado con [**GB Studio**](https://www.gbstudio.dev/) (motor *open-source*).  
- Arte *pixel* creado en [**Aseprite**](https://www.aseprite.org/) (código abierto).  
- **Repositorio público** en [**GitHub**](https://github.com/) para transparencia y contribuciones.

### 🎮 Objetivos Lúdicos

**Género:** Aventura gráfica con puzzles

**Público:** jugadores que disfrutan de:

- Exploración en **entornos abstractos pero detallados**.  
- Mini-juegos basados en **técnicas de restauración**.  
- Narrativa breve con personajes **reales y ficticios**.  
- Retro-juegos portátiles y monocromáticos.


**Características clave:**

- Exploración no lineal en la **BNAH**.  
- Mini-juegos abstractos de restauración.  
- Sistema de diálogos con NPCs históricos.  
- Colección de "artefactos documentales".


**Duración estimada**: ≈30 minutos (incluyendo exploración y diálogos).

---

## 💡 Concepto y Diseño

### 🧠 Lluvia de Ideas

* **Estilo visual**: Pixel art abstracto, limitado a las características del dispositivo *Game Boy*.  
* **Inspiración:** Juegos clásicos de GB como *"The Legend of Zelda: Link’s Awakening"*.  
* **Restricciones creativas**  
  * Gráficos limitados:  4 tonos de verde/negro, baja resolución de pantalla y elementos.  
  * Mecánicas simples: diálogos, exploración. colección de objetos, rompecabezas..  
* **Gameplay**: Mini-juegos que simulan **procesos de restauración** (por ejemplo: puzzles de "limpieza" de documentos).

### 🏛 **Tema secreto (revelado)**

[**Biblioteca Nacional de Antropología e Historia**](https://www.bnah.inah.gob.mx/)

### 🎨 Idea Principal

- **Escenario**: Museo Nacional de Antropología (adaptado a sprites 8-bits).  
- **Personajes**:  
  - **Reales**: Restauradores, bibliotecarios.  
  - **Imaginarios**: Guardianes de documentos, espíritus históricos.  
- **Mensaje**: *"La conservación del patrimonio documental como legado cultural"*.

### 🕹️ Prototipos

*\[Incluir enlaces o descripciones de prototipos iniciales\]*

---

## 📖 Historia

**Tema central**: Un relato ficticio basado en hechos reales que entrelaza la creación de videojuegos con la restauración de documentos históricos y elementos fantásticos, ambientado en la BNAH.

### 📜 Sinopsis

**Protagonista:** Jammer novata(o) que descubre un misterio en los archivos de la BNAH.

**Arco narrativo:**

1. 🏛️ **Introducción:** Presentación del Tema de la Game Jam (MGWJ 2025).  
2. 🔍 **Nudo:** Búsqueda del Tesoro de Boturini perdido en la BNAH.  
3. 🧩 **Clímax:** Encuentra el Tesoro mediante los mini-juegos de restauración.  
4. 📜 **Desenlace:** Revelación histórica.

*Personajes notables:*

- **Jammer** (Jugador)  
- **Lorenzo Boturini** (NPC guía)  
- **Restauradores** (aliados)  
- **Amenazas del Archivo** (antagonistas)

### 🖋️ Guion
* [Guion preliminar (PDF)](https://github.com/Aestial/MGWJ-2025_El-Tesoro-de-Boturini/wiki/Guion-Preliminar).
* [Guion detallado por escenas y actores](https://github.com/Aestial/MGWJ-2025_El-Tesoro-de-Boturini/wiki/Guion).

---

## 🎮 *Gameplay*

### ⚙️ Mecánicas Principales

1. **Exploración**: Navegación por las salas de la biblioteca y diversos escenarios (mapas estilo *top-down*).  
2. **Diálogos**: Interacción con NPCs para avanzar la trama.  
3. **Puzzles**:  
   - Ordenar fragmentos de documentos.  
   - "Reparar" sprites dañados (mecánica de *click-and-drag*).  
   - Limpiar manuscritos.  
4. **Colección**:  
   - Reúne objetos clave para concluir el juego.

### 🏃 Dinámicas

- **Progresión**: Colección de "artefactos" que desbloquean nuevas áreas.  
- **Dificultad**: Aumenta con puzzles más complejos hacia el final.

### 📊 Diagrama de Flujo

```mermaid  
graph TD  
    A[Inicio] --> B[Tutorial]  
    B --> C{Explorar Museo}  
    C -->|Encontrar pista| D[Mini-juego]  
    D --> E[Avance narrativo]  
```

---

## 💻 Tecnologías

### 🤝 Colaboración

| Herramienta | Uso |
| :---- | :---- |
| **Google Drive** | Documentos y assets compartidos |
| **GitHub** | Control de versiones ([repositorio público](https://github.com/Aestial/MGWJ-2025)) |

### 🎮 Motor de Juego

- **GB Studio** ([GitHub](https://github.com/chrismaltby/gb-studio)):  
  - Exporta ROMs compatibles con el hardware original.  
  - Lenguaje visual basado en eventos.

### 🎨 Pixel Art

- **Aseprite** ([Código abierto](https://github.com/aseprite/aseprite)):  
  - Paleta limitada a 4 colores (verdes de Game Boy).  
  - Sprites de 16x16 píxeles.

### 🎵 Audio

- **Herramientas**: OpenMPT (mod tracker) o DefleMask (chiptune).  
- **Estilo**: Melodías simples en formato .mod o .gb (canales de Game Boy).

---

## 📅 Cronograma

| Fase | Duración |
| :---- | :---- |
| Diseño de Gameplay | 2 semanas |
| Arte | 2 semanas |
| Programación | 4 semanas |
| Testing | 1 semana |

### 📅 Próximos pasos

1. Publicar **versión alpha** en [**itch.io**](https://aestial.itch.io/mgwj-2025).  
2. Finalizar **prototipos de minijuegos**.  
3. Integrar **arte y música** en GB Studio.

---

## ✨ Conclusión

"*El Tesoro de Boturini*" busca ser un puente entre la conservación histórica y la cultura gamer, mediante la cultura del código abierto, demostrando que las limitaciones técnicas pueden impulsar la creatividad. ¡Únete al proyecto\!"

**Juega Ahora\!:** [https://aestial.itch.io/mgwj-2025](https://aestial.itch.io/mgwj-2025)  
🔗 **Repositorio**: [https://github.com/Aestial/MGWJ-2025](https://github.com/Aestial/MGWJ-2025)  
📧 **Contacto**: [aestial@me.com](mailto:aestial@me.com)

---

## Referencias

1. Fundamentos de desarrollo de juegos, *Mermelada de juegos*; [https://www.canva.com/design/DAGjmqXAA00/DzE0LKS9zXda00afdytusA/edit](https://www.canva.com/design/DAGjmqXAA00/DzE0LKS9zXda00afdytusA/edit)  
2. Video: [Tema secreto: Biblioteca Nacional de Antropología e Historia](https://www.youtube.com/watch?v=leKtgNsXpC8)