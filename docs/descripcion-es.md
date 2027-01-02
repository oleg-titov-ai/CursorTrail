# Descripción del proyecto — CursorTrail

## Resumen

**CursorTrail** es una pequeña aplicación nativa para macOS que añade una estela suave detrás del cursor del ratón.

La aplicación vive en la barra de menús, funciona de forma local y no necesita cuentas, servidores, tokens ni paquetes de terceros. La compilación requiere el compilador Swift y los frameworks del sistema macOS; consulta el [script de compilación](../build.sh).

## Funciones

- estela azul fija de puntos que se desvanecen;
- indicador de estado y opción de salir en la barra de menús;
- ventanas transparentes que no interceptan los clics, para las pantallas presentes al iniciar;
- compilación local mediante un script shell, con firma ad hoc del paquete.

Funciones previstas, aún no implementadas: selección de estilo, longitud y opacidad, control para activar o desactivar la estela y preferencias persistentes. Si cambia la disposición de pantallas, hay que cerrar y volver a abrir la aplicación.

## Tecnologías

- Swift
- AppKit / Cocoa
- QuartzCore (enlazado por el script de compilación)
- NSStatusItem
- ventana transparente superpuesta
- muestreo periódico de la posición del puntero mediante `Timer` y `NSEvent.mouseLocation`
- dibujo de los puntos con `NSView` y `NSBezierPath`

## Privacidad

CursorTrail no utiliza analítica, APIs externas, cuentas ni servicios en la nube. Las muestras del puntero se mantienen temporalmente en memoria; la versión actual no guarda preferencias personalizadas. Consulta la [guía de uso](usage-guide.md) para comprobar el comportamiento actual.

El temporizador tiene una frecuencia nominal de 60 Hz y elimina las muestras de más de 0,5 segundos en cada actualización. Como sigue tomando muestras aunque el puntero esté quieto, la estela anterior se desvanece pero puede permanecer un punto azul junto al cursor. Estos valores describen el código, no una medición de rendimiento. Consulta la [descripción técnica](product-overview.md) para conocer los límites actuales.

## Empaquetado

La compilación local no implica notarización ni disponibilidad de una versión descargable. El script no genera un binario universal explícitamente; antes de publicar un paquete, comprueba la arquitectura del ejecutable y realiza una prueba de arranque en la versión de macOS que documentes. Consulta la [lista de publicación](release-checklist.md).

## Valor del proyecto

Este repositorio demuestra desarrollo nativo para macOS, renderizado personalizado, manejo de eventos, aplicaciones de barra de menús y empaquetado local.
