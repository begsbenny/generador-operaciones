# Generador de Operaciones

**Herramienta de escritorio que genera, al instante y con la dificultad que elijas, sumas, restas, multiplicaciones y divisiones exactas, en formato vertical, para practicar el cálculo con personas adultas.** Números grandes, colores por posición, sin conexión y sin guardar datos de nadie.

## El contexto, la idea y la solución

**El contexto.** Lo desarrollé durante mis prácticas para usarlo en un taller de cálculo con personas adultas que tuvieron una escolaridad deficiente o que nunca fueron a la escuela. El taller tenía muchas actividades; esta herramienta cubre solo una de ellas, la de practicar operaciones y lograr que todas las personas participaran. No sustituye a las demás actividades ni pretende ser la única forma de trabajar.

**El problema.** Con la pizarra, cada operación había que pensarla, escribirla, esperar la participación y borrarla, y todo eso se llevaba parte del poco tiempo de cada sesión. Además, el nivel no era el mismo para todas las personas, y en las operaciones más largas, como una multiplicación de dos cifras por dos cifras, quien facilitaba tenía que detenerse a calcular el resultado para poder orientar a quien participaba.

**La idea.** Poder pedir, con una sola tecla, una operación nueva ya ajustada a la persona que participa en ese momento, y que quien facilita tenga el resultado a mano sin detenerse a calcular.

**La solución.** Una aplicación de escritorio con una pantalla muy simple: la operación en formato vertical, como se escribe en la pizarra, y unos pocos controles para cambiar la dificultad. Elegir cuántas cifras tiene cada número, la operación y el valor máximo permite subir o bajar el nivel en segundos. Junto al botón hay un código en letras que permite conocer el resultado de antemano.

> **Estado: versión 1.1.1.** Desarrollada y probada en Windows. Lo que cuento sobre su uso en el taller son observaciones de la práctica, no resultados de un estudio.

## Cómo se usó en el taller

La operación se generaba en dos tiempos. Con el primer Enter aparecían los dos números y el operador, y la persona que participaba trabajaba con ellos. El siguiente Enter mostraba la respuesta. La dificultad se ajustaba según quién fuera a participar, cambiando las cifras y el valor máximo, y se podían generar operaciones nuevas de forma rápida.

La cuadrícula y el código de letras servían para quien facilitaba: como ya conocía el resultado, podía orientar a las personas sin detener el ritmo para calcular.

La participación fue buena: todas las personas intervenían. Creo que parte de ese interés se debió a la novedad de usar una herramienta tecnológica, algo distinto de la pizarra de siempre. Es una observación de la práctica, no la medición de un estudio.

## Referencias visuales

![Generador de Operaciones con una operación en formato vertical, colores por posición de cada cifra y el resultado oculto.](docs/captura.png)

<details>
<summary>Ver otra captura</summary>

![Generador de Operaciones mostrando el resultado de la operación.](docs/captura-resultado.png)

</details>

## Descarga (Windows)

Si solo quieres usar el programa, sin instalar Python:

1. Descarga el archivo `.zip` de la [última versión en Releases](https://github.com/begsbenny/generador-operaciones/releases/latest).
2. Descomprime la carpeta `GeneradorOperaciones` y abre `GeneradorOperaciones.exe`. Mantén todos los archivos juntos dentro de la misma carpeta.

> **Nota:** Windows SmartScreen puede mostrar un aviso porque el ejecutable no tiene firma digital. Pulsa **Más información** y luego **Ejecutar de todas formas**. Si prefieres no hacerlo, puedes ejecutar el programa desde el código.

## Cómo se usa

- **Cifras (arriba / abajo):** cuántas cifras tiene cada número (por defecto, 2 y 2). Un número de una cifra puede ser 0.
- **Operación:** suma, resta, multiplicación o división. La resta nunca da resultado negativo y la división siempre es exacta, sin residuo.
- **Valor máximo:** tope de los números (por defecto, 99). Se ajusta a las cifras elegidas: con 2 cifras va de 10 a 99, y un valor menor dentro de ese rango, como 80, se respeta.
- **Generar / Enter:** el primer Enter muestra la operación con el resultado oculto; el segundo muestra el resultado.
- **Colores por posición:** unidades azul, decenas rojo, centenas verde; el ciclo se repite.
- **Letras:** junto al botón aparece el resultado escrito en letras (1 = a … 9 = i; el 0 se marca con `?`), y a los lados hay una cuadrícula de 3×3 con las letras de la a a la i. Con ellas, quien facilita conoce el resultado de antemano y puede orientar a la persona que participa.
- **Zoom:** rueda del ratón para agrandar o reducir el texto (tamaño inicial 72).

**Privacidad:** el programa funciona sin conexión y no guarda ni envía datos de quienes participan.

## Detalles de diseño

- **Lógica separada de la interfaz.** Generar operaciones e interpretar lo que se escribe en los campos es Python puro (`logic.py`), sin ninguna dependencia visual, así que se prueba con tests automáticos sin abrir ventanas. La ventana (`gui.py`) solo recoge los controles, pide la operación y la dibuja.
- **Campos tolerantes.** Si un campo está vacío o es inválido, el programa lo completa; si solo se indica el valor máximo, deduce las cifras. En la división, el divisor no puede tener más cifras que el dividendo, y el valor máximo siempre se mantiene dentro del rango que permiten las cifras.
- **División construida, no adivinada.** En lugar de probar números al azar hasta que alguno divida exacto, se elige el divisor y luego un cociente que deje el dividendo dentro del rango de cifras y de valor máximo. Así la división es siempre exacta y la generación es eficiente. Si los parámetros no permiten ninguna división, falla con un error claro en lugar de bloquearse.
- **Posición estable.** Las filas reservan el ancho del resultado más largo posible con los parámetros elegidos, y la raya mide solo la fila más ancha de la operación actual. Por eso la operación no se desplaza ni parpadea al generar la siguiente mientras no cambies las cifras, el valor máximo o la operación.
- **Fuente monoespaciada.** Los números usan una fuente monoespaciada para que las cifras queden alineadas en columnas, con colores por posición para distinguir unidades, decenas y centenas a simple vista.
- **Sin variables globales.** Todo el estado (operación actual, si se espera el resultado, tamaño del texto) vive en la clase `OperacionesApp`.
- **Datos del paquete.** El icono está dentro del paquete, así que viaja también en el ejecutable.

## Instalación desde el código

Pensado para Windows. Requiere Python 3.10 o superior.

```bash
git clone https://github.com/begsbenny/generador-operaciones.git
cd generador-operaciones
python -m venv .venv
.venv\Scripts\activate
pip install -e ".[dev]"
python run.py                   # o: python -m operaciones
```

## Pruebas

```bash
pytest
```

Las pruebas no abren ventanas: cubren la generación de cada operación, la interpretación de los campos, el cálculo del ancho máximo de las filas, los metadatos y los recursos incluidos (icono y empaquetado).

## Generar el ejecutable (Windows)

PyInstaller crea el ejecutable del sistema operativo donde se ejecuta, por eso debe hacerse en Windows:

```bash
python scripts/build_exe.py             # un solo archivo: dist/GeneradorOperaciones.exe
python scripts/build_exe.py --carpeta   # carpeta dist/GeneradorOperaciones/ (abre más rápido)
```

El script incluye el icono y los recursos, y copia `LICENSE` y `THIRD_PARTY_NOTICES.md` junto al ejecutable. Si compartes el ejecutable, entrégalo con esos dos archivos. Las versiones de Releases se publican con la opción `--carpeta`. Los ejecutables sin firma digital pueden provocar el aviso de Windows SmartScreen o de algunos antivirus; es habitual en programas hechos con PyInstaller.

## Estructura

```
src/operaciones/
├── __init__.py   Versión, autor y fecha
├── config.py     Constantes, colores, tema y valores por defecto
├── logic.py      Generación de operaciones e interpretación de los campos (Python puro)
├── gui.py        Clase OperacionesApp (CustomTkinter)
├── recursos.py   Carga del icono
├── __main__.py   Arranque
└── assets/       Icono
docs/             Capturas de pantalla
tests/            Pruebas
scripts/          build_exe.py
run.py            Lanzador (desarrollo y PyInstaller)
CHANGELOG.md · LICENSE · THIRD_PARTY_NOTICES.md · AGENTS.md
```

## Proyecto hermano

Del mismo taller nació el [Generador de Sílabas](https://github.com/begsbenny/generador-silabas), para la parte de lectoescritura.

## Licencia

Copyright © 2025–2026 Benny Ronaldo Rojas Villadeza.

Código publicado bajo licencia [MIT](LICENSE). Los iconos son obra de este proyecto y llevan la misma licencia. Las bibliotecas de terceros que usa están en [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).

Se ofrece «tal cual» y sin garantías (ver `LICENSE`). Es una herramienta de apoyo didáctico; no es un servicio ni un dispositivo de salud.

## Autor

Creado por **Benny Ronaldo Rojas Villadeza** ([@begsbenny](https://github.com/begsbenny)). El repositorio del proyecto es [begsbenny/generador-operaciones](https://github.com/begsbenny/generador-operaciones).
