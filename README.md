# Chaos Cat

> Un juego de plataformas y sigilo donde un gato convierte la casa en un desastre sin que lo descubran.

**Chaos Cat** es un videojuego 2D en pixel art desarrollado en **C++17** con **SFML**. Controlás a un gato que explora distintas habitaciones, salta entre muebles y tira objetos mientras evita las miradas y reacciones de quienes están en casa.

## Descargar y jugar

**Última versión: v0.0.1 · Windows x64**

[**Descargar Chaos Cat v0.0.1 (ZIP)**](https://github.com/LisandroCyber/Chaos-Cat/releases/download/v0.0.1/ChaosCat.-.v0.0.1.zip) · [Ver la release y sus notas](https://github.com/LisandroCyber/Chaos-Cat/releases/tag/v0.0.1)

1. Descargá el ZIP de la release.
2. Extraé todo su contenido en una carpeta, conservando la estructura de archivos.
3. Abrí el ejecutable incluido para iniciar el juego.

El paquete pesa aproximadamente **274 MB**. Mantené junto al ejecutable las carpetas y archivos extraídos: el juego los necesita para cargar gráficos, música y sonidos.

## Características

- **Seis niveles** ambientados en la cocina, el living, el patio y sus versiones nocturnas.
- **Modo infinito** con objetos que vuelven a aparecer y nuevos vigilantes que se incorporan a medida que avanzás.
- **Sigilo y escondites:** aprovechá los muebles y las zonas ocultas para evitar que te detecten.
- **Física y plataformas:** corré, saltá, agachate y movete por los muebles de cada escenario.
- **Objetos interactivos:** golpealos para tirarlos y prestá atención al ruido que hacen al caer.
- **Enemigos con distintos comportamientos:** dueños, una cámara de vigilancia y un perro reaccionan a lo que ocurre en el nivel.
- **Progreso guardado:** completá niveles para desbloquear los siguientes.
- **Tutorial, pausa y configuración:** ajustá el volumen, elegí el esquema de movimiento y activá las herramientas de depuración.
- **Arte y audio originales** para personajes, escenarios, objetos, música y efectos.

## Cómo se juega

Movete por la habitación y buscá objetos que puedas tirar. Antes de hacer ruido, fijate dónde están los vigilantes y cómo podés esconderte. Si te ven moverte o reaccionan a un objeto que cae, la partida puede terminar.

En los niveles principales, tirá todos los objetos para completar la habitación y desbloquear la siguiente. En el modo infinito, intentá sumar puntos mientras aumenta la vigilancia.

## Controles

| Tecla | Acción |
| --- | --- |
| **A / D** | Caminar a izquierda / derecha |
| **Shift izquierdo + A / D** | Correr |
| **Ctrl izquierdo** | Agacharse; combinado con A / D, moverse lentamente |
| **Espacio** | Saltar |
| **E** | Golpear un objeto |
| **Escape** | Pausar o reanudar |

El movimiento puede cambiarse a las **flechas** desde Configuración. En los menús, usá las flechas para elegir, **Enter** para confirmar y el mouse para seleccionar opciones.

### Depuración

Activá **Modo debug** en Configuración para habilitar estas teclas durante la partida:

| Tecla | Acción |
| --- | --- |
| **H** | Mostrar u ocultar hitboxes |
| **R** | Reiniciar los objetos del nivel |
| **P** | Congelar o reanudar los ciclos de los enemigos |
| **M** | Imprimir la posición del gato en la consola |

## Niveles

| # | Escenario | Descripción |
| --- | --- | --- |
| 1 | Cocina | Aprendé a moverte y a tirar los primeros objetos. |
| 2 | Living | Explorá una habitación más amplia con cámara horizontal. |
| 3 | Patio | Evitá al perro y a la cámara de vigilancia. |
| 4 | Habitación | Un nuevo escenario con una dueña que puede asomarse por la puerta. |
| 5 | Cocina de noche | Volvé a la cocina en una ambientación nocturna. |
| 6 | Living de noche | El living vuelve con cambios de escenario y vigilancia. |
| ∞ | Modo infinito | Seguí jugando, acumulá puntos y enfrentate a más vigilantes. |

Los niveles principales se desbloquean al completar el anterior. El avance y las opciones se guardan localmente en `progreso.dat` y `cfg.dat`.

## Compilar desde el código fuente

Para jugar, descargá la versión publicada arriba. Si querés compilar o modificar el proyecto:

1. Cloná o descargá este repositorio.
2. Abrí `GameProyect/GameProyect.vcxproj` con Visual Studio y asegurate de tener instalado el desarrollo de escritorio con C++.
3. Seleccioná **Release** y **x64**.
4. Compilá el proyecto y ejecutalo desde la carpeta `GameProyect` para que encuentre las carpetas `images`, `fonts`, `music` y `sound effects`.

El proyecto está configurado con **C++17** y utiliza **SFML**. La carpeta `GameProyect/SFML` contiene los archivos de desarrollo referenciados por el proyecto.

## Tecnologías

- **C++17**
- **SFML**
- **Visual Studio**
- Sprites y escenarios en pixel art

## Equipo

- Gunter Bonwit
- Mauricio Gutierres
- Lisandro Romero

---

Proyecto académico y personal en desarrollo.
