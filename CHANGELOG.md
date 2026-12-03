# Changelog

Registro de cambios de A320 Overhead. La app muestra lo mismo en *Opciones (⋯) → Novedades*.

El formato sigue [Keep a Changelog](https://keepachangelog.com/es-ES/1.1.0/) y las versiones, [SemVer](https://semver.org/lang/es/).

## [0.10.0] · 2026-11-26 · ToLiss A340-600

### Nuevo
- Elige el avión que vuelas: ToLiss A320 o ToLiss A340-600, tocando el nombre del avión en la barra lateral o en Ajustes. Paneles, procedimientos, guía, ejercicios, turnaround y modo demo se adaptan; el A320 sigue exactamente igual.
- Overhead del A340 con cuatro motores: FIRE de los motores 1 a 4 y del APU, HYD con las bombas de los motores exteriores, FUEL con bomba principal y de reserva por tanque de alimentación y crossfeed por motor, ELEC con GEN e IDG 1-4, EXT A/B y APU BAT, sangrado y antihielo de los cuatro motores y MAN START 1-4. En el pedestal, ENG MASTER 1 a 4.
- Procedimientos del A340: arranque en orden 4-3-2-1, bombas de combustible, sangrados y masters de los cuatro motores en la preparación, el parking y la checklist.
- Al conectar, si X-Plane tiene cargado un avión distinto del elegido, la barra lateral ofrece cambiar con un toque.
- Cifras propias del A340-600 en la hoja de carga (pesos máximos y operativo), el turnaround (380 plazas, 90 min de salida y de tránsito, combustible hasta 155 t), el golpe de cola del informe de vuelo, el rodaje con motores reducidos, la fraseología de pushback y la inspección exterior.

- Pedestal completo, igual que el overhead entero: MCDU junto al panel del ECAM y debajo radios, ENG, WX RADAR, ATC/TCAS y el resto del pedestal. En *Cabina → Pedestal*, para los dos aviones.

### Mejorado
- El modo demo simula 2 o 4 motores: generadores, sangrado por lados del colector y bombas hidráulicas según el avión.

### Corregido
- Con el A340 la conexión fallaba con «HTTP 404»: un dataref que ese avión no tiene ya no tumba la conexión; se lista como no disponible y su mando se atenúa.
- Ruedas (GAIN y TILT del radar, temperaturas, brillo, LDG ELEV): siguen al dedo sin saltar atrás, un toque a la izquierda o a la derecha las mueve un paso y las escrituras llegan en orden. GAIN del radar ya se puede girar; los mandos del WX RADAR son más grandes.

### Pendiente de verificar
- Los mandos nuevos del A340 (motores 3 y 4, índices de los arrays de FUEL/HYD/ELEC) siguen la nomenclatura de la familia ToLiss pero no se han comprobado contra un volcado del A340. Con el A340 cargado: `python3 tools/xp.py dump --grep "AirbusFBW|toliss"` y Diagnóstico de datarefs; detalles en docs/MAPPING.md.

## [0.9.2] · 2026-11-15 · Copiloto, informe de vuelo y mapa

### Nuevo
- Comunicaciones ATC simuladas a partir del OFP: autorización, remolque, rodaje, torre, salidas, centros, descenso con la STAR, aproximación, aterrizaje y rodaje al puesto, con fraseología OACI. Lees lo tuyo y tocas «Transmitir»; el controlador responde por voz, te llama solo en los cambios de frecuencia y autorizaciones cuando toca, y con un toque pones el código, la altitud o el QNH que te ha dado.
- Copiloto por voz: toca el micrófono y di la orden («gear up», «flaps one», «landing lights on», «after takeoff flow»…, también en español). El copiloto la ejecuta y la repite como un PM. Se activa en Ajustes.
- Informe post-vuelo estilo FOQA: cada vuelo con X-Plane queda grabado con su perfil, la aproximación final y los eventos que marcaría una aerolínea (aproximación no estabilizada, alabeo, régimen, golpe de cola, toma dura, 250 kt bajo FL100, flotada larga, rodaje rápido), con nota sobre 100. En Vuelo → Informes de vuelo y en el diario.
- Mapa en movimiento: ruta del OFP, trayectoria volada, avión, TOC/TOD y aeropuertos de la ruta, en la columna o a pantalla completa.
- Perfil vertical bajo el mapa, como el VD del A350: el perfil del OFP, lo volado, la proyección con tu régimen actual hasta nivelar en la altitud del FCU, la senda 3:1 al destino, TOC/TOD y la desviación respecto al plan. Sigue al avión o muestra toda la ruta.
- El perfil vertical usa también el FMS de ToLiss: VDEV respecto a la senda de descenso gestionada (y la senda dibujada según avanzas), la altitud a la que va el piloto automático cuando una restricción lo detiene antes de la del FCU, y la distancia a destino por la ruta del FMS.
- Anuncios de cabina: bienvenida, CABIN SECURE antes del despegue y del aterrizaje, «seats for take-off», cinturones, anuncio del comandante en crucero, descenso, llegada y desembarque.
- Callouts del piloto que monitoriza: ONE HUNDRED KNOTS, V1 y ROTATE con las velocidades de PERF TAKE OFF, POSITIVE CLIMB, y en la carrera de aterrizaje SPOILERS, REVERSE GREEN y SEVENTY KNOTS. Se activan en la columna Vuelo; las alturas de radioaltímetro y RETARD las sigue cantando ToLiss.
- Automatizar flujos: «Ejecutar flujo» en el checklist pone en orden cada mando que la app detecta y te deja lo que no puede leer. Opcional en Ajustes: el after landing se hace solo al girar fuera de la pista, con o sin arrancar el APU.
- Más automatización (en Ajustes): flujo de ascenso al cruzar FL100 subiendo y de descenso al cruzarlo bajando, y flujo de parking cuando cortas los motores con el freno de parking puesto.
- Desviaciones en final: SPEED, SINK RATE, BANK, PITCH, LOCALIZER y GLIDESLOPE con los límites del FCOM por debajo de 1000 ft. Y altitudes: ONE THOUSAND TO GO antes de la altitud del FCU, TEN THOUSAND, TRANSITION ALTITUDE y TRANSITION LEVEL (del MCDU o del OFP). Con su propio interruptor.
- Panel central del overhead: FIRE, HYD, FUEL, ELEC, AIR COND, ANTI ICE, EXT LT, APU, INT LT y SIGNS en su disposición real y más grandes. Al desplegar Overhead en la barra lateral.

### Mejorado
- Rendimiento: cada mando se redibuja solo cuando cambia su dato, no con cada dato del vuelo; el iPad va más fluido y se calienta menos en vuelos largos.
- Conexión y reconexión más rápidas con X-Plane.

### Corregido
- El MCDU podía quedarse con líneas de la página anterior a mitad de vuelo. Sin conexión, la última página se atenúa con un aviso.
- Un gesto interrumpido (desplazar con dos dedos, abrir una hoja) ya no deja la repetición del FCU enviando comandos, la cámara girando ni un pomo saltando varios clics.

## [0.9.1] · 2026-11-02 · Pausa del simulador

### Nuevo
- Al pausar X-Plane se detienen los tiempos: cuenta atrás y hitos del turnaround, embarque y repostaje, slot y TSAT, deshielo y cronómetro de los ejercicios. Al reanudar siguen donde estaban.
- Indicador «EN PAUSA» en las barras y en los cronómetros minimizados, y un aviso pasivo al pausar y al reanudar.
- Enlace para Windows sin instalar nada (XPRelay.exe) y guía de instalación en PDF.
- Plan de combustible sin X-Plane: en la columna Vuelo, el combustible previsto en cada punto del OFP, el destino con el extra del despacho y un «¿y si gasto un X % más?», y el margen antes de perder el alterno o llegar a MAYDAY FUEL.

### Mejorado
- Ruedas: solo el RMP tiene aro de MHz y centro de kHz. El BARO es una rueda única que muestra el QNH mientras gira, y el trim de timón muestra NOSE L o NOSE R.

## [0.9.0] · 2026-11-02 · Tutorial y novedades

### Nuevo
- Tutorial guiado: resalta cada parte de la pantalla, la señala con una flecha y explica cómo funciona. Se abre solo la primera vez y desde Opciones (⋯) → Tutorial.
- Novedades: este registro de cambios, que aparece al actualizar la app y en Opciones (⋯) → Novedades.

## [0.8.0] · 2026-11-01 · SimBrief, despacho, monitor de vuelo y tierra

### Nuevo
- Guía del MCDU con el OFP de SimBrief: cada dato a teclear, dónde está en el OFP, por qué se introduce y comprobación con el ToLiss.
- Despacho: resumen y pesos frente a los máximos, combustible extra con motivo, METAR/TAF, NOTAM con marcas de leído, MEL simulada, tiempo de actividad EASA con la rotación del día, plan ATC y navlog.
- Briefing de salida: ATIS con QNH a los BARO, autorización con código al transpondedor y altitud al FCU, briefing TEM, fallo de motor y restricciones de la SID.
- Tierra y salida: pushback y arranque, rodaje con un motor, deshielo con tiempo de protección y entrada en pista con «parar y revisar» si cambia la pista.
- A-CDM en el turnaround: TOBT, TSAT, ventana de arranque y actualización de la TOBT.
- Monitor de vuelo: combustible frente al plan con estados de OACI, desviación lateral, escalones, actividad, TOD con viento, briefing de aproximación, aproximación estabilizada, llamadas de mínimos, distancia de aterrizaje y análisis de la toma.
- Avisos en vuelo pasivos: sin botones, desaparecen solos y no bloquean los mandos. Incluyen restricciones de la SID, salirse de la altitud, 250 kt bajo FL100, deshielo y segundo motor.
- Diario: rodaje real, combustible, toma, averías que pasan a la MEL del siguiente vuelo y exportación a PDF además de CSV.

### Mejorado
- Cronómetros minimizables en una esquina del panel.
- La hoja de carga usa los pesos del OFP cuando es el mismo vuelo.

## [0.7.0] · 2026-10-30 · Turnaround y barra lateral nueva

### Nuevo
- Turnaround: hitos planificados hacia atrás desde la salida, embarque y repostaje en tiempo real, hoja de carga, tiempos de bloque, slot ATFM, códigos de retraso IATA y puntualidad A15.
- Escala corta de tránsito con desembarque, limpieza y seguridad; repostaje con pasaje a bordo con las precauciones de EASA.

### Mejorado
- Barra lateral en tres pestañas: Vuelo, Cabina y Práctica.
- Conexión y ajustes agrupados en un menú de estado; botón Anterior en la checklist.

### Corregido
- Ejercicios: las posiciones intermedias de un mando ya no cuentan como error, y cada ejercicio prepara su situación inicial.

## [0.6.0] · 2026-10-27 · Sistemas en el modo demo

### Nuevo
- Modo demo con sistemas: energía, APU, ADIRS y motores con sus tiempos reales, o instantáneos si lo prefieres.
- Reiniciar procedimientos, fases y ejercicios, y devolver el avión de la demo a Cold & Dark.

### Corregido
- Error de compilación en los ajustes de conexión (DemoTiming).

## [0.5.0] · 2026-10-26 · Modo aprender y ejercicios

### Nuevo
- Modo aprender: tocar un mando explica qué hace, cuándo y por qué.
- Preparación del MCDU paso a paso, con el porqué de cada paso.
- Ejercicios cronometrados con nota, estrellas y modo examen.

## [0.4.0] · 2026-10-24 · Procedimientos, demo y más paneles

### Nuevo
- Procedimientos y checklists del A320 por fases, con detección de mandos.
- Modo demo: probar los paneles sin X-Plane.
- Sintonizador de radio con teclado, EFIS con BARO, radar meteorológico y panel de cámaras.

### Mejorado
- Logo de la app y barra lateral por secciones.

## [0.3.0] · 2026-10-23 · MCDU, pedestal y paneles propios

### Nuevo
- MCDU con la pantalla del ToLiss, teclado completo y disposición oficial.
- Pedestal: RMP, flaps, speedbrake, ENG, RUD TRIM, freno de aparcamiento, ATC/TCAS y puerta.
- Paneles personalizados, vista vertical y controles del ECAM.

### Mejorado
- Zoom nativo nítido, desplazamiento con dos dedos y retroiluminación integral en todos los paneles.

## [0.2.0] · 2026-10-22 · Overhead completo y FCU

### Nuevo
- Overhead con la geometría real del A320: 21 subpaneles y 124 controles con comandos del ToLiss.
- FCU con ventanas, ruedas con pulsar y tirar, entrada directa y pulsadores.
- Barra lateral por fases y grupos.

## [0.1.0] · 2026-10-22 · Primera versión

### Nuevo
- Conexión con X-Plane 12 por la Web API, reconexión automática y pantalla de diagnóstico.
- Primeros paneles del overhead: luces exteriores y señales.
