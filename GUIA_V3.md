# FlexoCurve Industrial 3.0 — candidato de ingeniería

Abrir index.html sin conexión. Las secciones 1–4 conservan el flujo de la v2. Las secciones 5–7 son nuevas. No liberar producción con este software sin aprobación de calidad.

## Referencias y biblioteca
En la instalación autorizada de Curve Pilot, consultar con el administrador la carpeta central `bg_data_dgc_v010/refdgc` (referencias) y `bg_data_dgc_v010` (compensaciones). Manual Curve Pilot 23.11, pp. 136, 104–105, 146–154. Exportar mediante herramientas autorizadas los pares nominal/objetivo y nominal/salida, indicando métrica y condición. No confundir una referencia con una DGC. No se incluyen tablas propietarias ni se presupone que FOGRA offset sea referencia adecuada de flexografía. LinearColor es identidad únicamente en métrica colorimétrica normalizada correspondiente. Para LinearDensity y G7 importar objetivos reales; no existe calibración G7 completa aquí. Una referencia de planta debe venir de un producto aprobado, con la misma métrica y condiciones de observación.

## Ajuste
La DGC base usa Cprev(F^-1(T(x))) cuando F se mide respecto al nominal con Cprev activa. Standard Fit minimiza suma de cuadrados; Robust Fit minimiza suma de absolutos, siguiendo criterios descritos por Esko (pp. 144–145). La biblioteca JSON debe contener curvas completas autorizadas y comparables, en la misma posición de la cadena. El algoritmo elige entre curvas suministradas, no reconstruye las 400 curvas de Esko. Las restricciones de luces/sombras son propias (recorte, límite, corrección parabólica local); no son fórmulas Esko. Validar el punto mínimo y máximo experimentalmente. Para cadenas con curvas separadas consultar pp. 61–65; no duplicar correcciones. La predicción avanzada utiliza inversión de DGC previa y respuesta del fingerprint. El muestreo de 0,1 pp y nodos de transición no certifica coincidencia del RIP entre nodos. 

## Importación
CGATS de texto con BEGIN_DATA_FORMAT y BEGIN_DATA, CMYK_C/M/Y/K, LAB_L/A/B o columna de densidad seleccionada. Una sola medición por parche y un solo blanco y sólido en cada archivo. Importar cada réplica por separado. Conversión Lab a % de distancia CIE76 respecto a blanco y sólido; no asumir equivalencia con SCTV ni con otra fórmula DeltaE. Densidad relativa a blanco, Murray–Davies normalizada al sólido; si hay inversión o máximo fuera del sólido, investigar y caracterizar por separado. No convierte espectros crudos ni controla hardware. Conservar originales y registrar iluminante, observador, modo M, geometría y respaldo. Copiar pares a objetivo o combinar manualmente réplicas y DGC previa para fingerprint.

## Validación comparativa y RIP (pendiente de planta)
1. Obtener tablas de referencia y DGC Esko, versión, métrica y configuración. Guardar originales y trazabilidad.
2. Medir tirada estable con tres muestras pareadas antes/después; registrar sustrato, tinta, blanco, anilox, plancha, trama, velocidad y parámetros de extrusión. No extrapolar ni ocultar inversiones.
3. Calcular DGC base y avanzada. Comparar con Esko sobre mismos datos y objetivos; definir tolerancia de diferencias antes de ensayo. RMSE de nodos no equivale a error físico. 
4. Exportar TED candidato (estructura ejemplificada en manual pp. 145–146); revisar separación CMYK seleccionada, identificar archivo con lote y versión; importar en entorno de prueba de Imaging Engine u otro RIP compatible; verificar esquema, orden de curvas y salida raster en parches 0, 1, 2, 5, 25, 50, 75, 95, 99 y 100. No aplicar encima de curva previa si ya está compuesta. 
5. Imprimir comparativa pareada Esko vs candidata, misma prensa/condición, tiradas independientes, laminar ambas. Medir tono, color de sólidos y blanco, grises, sobreimpresiones, punto mínimo, sombras y repetibilidad. La sección 4 valida solo la DGC base; para la avanzada usar protocolo y registro externo; no reutilizar medidas de calibración. 
6. Calidad debe aprobar tolerancias y resultados, registrar versión de RIP, instrumento, fecha, operador y firma. No hay conexión ni validación real del RIP o hardware en esta entrega. 

## Pruebas de software
Con Node.js ejecutar `node test.js` y `node test-advanced.js`. Se comprobaron 8 casos base y 10 aserciones avanzadas. No son pruebas de equivalencia industrial ni de navegador. 
