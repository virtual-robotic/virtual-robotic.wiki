_Última modificación: 2026-09-27 19:25_

# Construir el proyecto desde cero con Claude Code

Una forma **experimental** de montar el proyecto: en vez de descargarlo con
`git clone`, le das a **Claude Code** un solo fichero y él vuelve a escribir
todo el proyecto, fase a fase, en una carpeta vacía. Para usar el proyecto sin
más, lo rápido y seguro sigue siendo la instalación normal
([Linux](https://github.com/virtual-robotic/virtual-robotic/blob/main/LANZAR_PROYECTO.md),
[Windows](https://github.com/virtual-robotic/virtual-robotic/blob/main/INSTALAR_WINDOWS.md)).

**El fichero:** [Promt Genera Proyecto Virtual Robotic.md](https://github.com/virtual-robotic/virtual-robotic/blob/main/Documentacion/Promt%20Genera%20Proyecto%20Virtual%20Robotic.md)
— en esa página, botón **«Download raw file»** (la flecha hacia abajo) para descargarlo. Su primera parte explica
todo con calma; aquí va el resumen.

## Lo que salió en la prueba (27-09-2026)

| | |
|---|---|
| Dónde | Máquina virtual Linux Mint, 10 GB de RAM y 6 procesadores |
| Cuánto tardó | Unas **6 horas** de trabajo de Claude, en varias sesiones (se paró dos veces por el límite de uso y siguió al volver) |
| Resultado | Las **13 fases** hechas: web con sus tests en verde, celda con los dos robots, panel, scripts, y un lote de **40 piezas en 16 minutos** sin romper ninguna pinza. Luego, dos cadenas a la vez |
| Sin probar | **Windows** y las **Pico de verdad** (solo simuladas) |

## Qué necesitas

- Linux Mint / Ubuntu con escritorio (o un PC con Windows, sin probar), con
  **8 GB de RAM o más** y unos **15 GB libres**.
- **Docker**, **Git** y **Claude Code** instalados, e internet la primera vez.

## Cómo se usa

1. Crea una **carpeta vacía** y copia dentro el fichero, con el mismo nombre.
2. Abre una terminal en esa carpeta y arranca Claude Code: `claude`.
3. Abre el fichero con un editor de texto, copia la orden de su **Parte 2**
   (el recuadro) y pégala en Claude. Él lee el resto del fichero solo.
4. Al empezar te preguntará **qué nombre poner como autor** de la licencia.
   Después, al acabar cada fase, te enseña lo que ha medido y espera a que
   le digas **«sigue»** (o «sigue y no preguntes»).
5. Cuando te lo pida, mira la ventana de Webots y dile lo que ves.

> **Aviso:** para que no pida permiso a cada comando se puede arrancar con
> `claude --dangerously-skip-permissions`, pero **solo en un ordenador o una
> máquina virtual de pruebas**, nunca en uno con tus cosas.

Es una **foto del proyecto a 27-09-2026**: lo que cambie después no estará.
Solo en castellano.
