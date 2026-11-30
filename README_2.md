# StyleMatch — Plataforma de segmentación de clientes (Grupo 4, IA Aplicada, U. de Lima)

## Contenido
- `index.html`: la plataforma completa en un solo archivo (HTML + CSS + JavaScript). Incluye embebida la base `base_datos_mype_sensibilidad_binaria_1.xlsx` (1,500 clientes, 17 columnas) como base inicial.

## Cómo ejecutarla
1. **Opción directa:** doble clic en `index.html` (Chrome, Edge o Firefox). Requiere internet para cargar Chart.js 4.4.1, SheetJS 0.18.5 y las fuentes de Google.
2. **Servidor local (recomendado para presentar):** en la carpeta del archivo ejecutar
   `python -m http.server 8000` y abrir `http://localhost:8000`.
3. **Publicarla con enlace (para el Anexo 01):** subir `index.html` a un repositorio de GitHub y activar *Settings → Pages*, o arrastrarlo a Netlify Drop. No necesita backend.

## Uso
1. Al abrir, se carga automáticamente la base del proyecto. Para analizar otra, haz clic o arrastra un `.xlsx`, `.xls` o `.csv` (máx. 10 MB).
2. **Paso 1:** vista previa (10 filas), resumen, limpieza, estadísticas descriptivas, histogramas, distribución de categóricas y correlaciones.
3. **Paso 2:** elige las variables (ID y fecha siempre excluidas), revisa el PCA previo, el método del codo y la silueta de k = 2 a 7; mueve el deslizador o pulsa **Ejecutar K-Means**.
4. **Resultados:** silueta, contraste con el informe, distribución, participación en ventas, PCA por grupo, perfiles, indicadores de gasto/frecuencia, tabla comparativa y mapa de calor. Exporta las clientas con su segmento (CSV).
5. **Paso 3:** interpretación en lenguaje simple y campañas por segmento (canal, mensaje, oferta, fidelización, recuperación, ventas, frecuencia, KPI).

## Método (implementado en JavaScript, sin servidor)
- Validación: exige las 17 columnas por nombre (sin importar orden, mayúsculas ni tildes); ignora columnas extra; acepta CSV con `,` o `;`, decimales con coma y codificación UTF-8 o Windows-1252; fechas DD/MM/AAAA, AAAA-MM-DD o serial de Excel. Excluye filas vacías, con valores no numéricos o IDs duplicados e informa cuántas.
- Estandarización z-score (media 0, desviación 1, poblacional).
- K-Means: inicialización k-means++, 10 reinicios, máx. 300 iteraciones, semilla fija (resultados reproducibles), distancia euclidiana.
- Coeficiente de silueta exacto (muestra de 3,000 si hay más registros).
- PCA por descomposición de la matriz de covarianza (Jacobi).
- Los nombres de segmento (VIP, Premium, Nuevas, Dormidas, Cazadoras de ofertas, Normales) se asignan por reglas sobre los promedios estandarizados de cada grupo; las recomendaciones insertan cifras reales del grupo (ticket, canal más efectivo, carritos abandonados, clientas inactivas > 90 días, etc.).

## Resultado con la base del proyecto (6 variables del flujo Orange, k = 2)
Silueta 0.487 (informe: 0.482). Segmentos: 66.9 % (S/ 143.69 anuales, 1.8 compras) y 33.1 % (S/ 4,260.42 anuales, 13.7 compras, 93.6 % de las ventas).
