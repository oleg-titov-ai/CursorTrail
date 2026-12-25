# Descripción del proyecto — CursorTrail

## Resumen

**CursorTrail** es una pequeña aplicación nativa para macOS que añade una estela suave detrás del cursor del ratón.

La aplicación vive en la barra de menús, funciona de forma local y no necesita cuentas, servidores, tokens ni bibliotecas externas.

## Funciones

- estela azul fija de puntos que se desvanecen;
- indicador de estado y opción de salir en la barra de menús;
- ventanas transparentes que no interceptan los clics, para las pantallas presentes al iniciar;
- compilación mediante un script shell.

Funciones previstas, aún no implementadas: selección de estilo, longitud y opacidad, control para activar o desactivar la estela y preferencias persistentes. Si cambia la disposición de pantallas, hay que cerrar y volver a abrir la aplicación.

## Tecnologías

- Swift
- AppKit / Cocoa
- QuartzCore
- NSStatusItem
- ventana transparente superpuesta
- dibujo personalizado

## Privacidad

CursorTrail no utiliza analítica, APIs externas, cuentas ni servicios en la nube. Las muestras del puntero se mantienen temporalmente en memoria; la versión actual no guarda preferencias personalizadas. Consulta la [guía de uso](usage-guide.md) para comprobar el comportamiento actual.

## Valor del proyecto

Este repositorio demuestra desarrollo nativo para macOS, renderizado personalizado, manejo de eventos, aplicaciones de barra de menús y empaquetado local.
