# Faber PhenoAge v0.5
Dra. Faber · Health Tech — anteriormente Faber BioAge.

## Publicación
Subir `faber-phenoage-v05.html` a la raíz de la rama `main` del repositorio existente `DraFaberEC/faber-bioage`. Conservar versiones anteriores y configuración de GitHub Pages.
URL: https://drafaberec.github.io/faber-bioage/faber-phenoage-v05.html

## Cambios
- Nuevo nombre visible: Faber PhenoAge. El nombre científico del modelo permanece PhenoAge.
- Logo champán transparente de Faber Lab v0.9 en la interfaz oscura, incrustado en el HTML.
- Logo original a color y datos profesionales en los informes individual y comparativo.
- Botones de impresión individual y comparativa separados. Gráficos comparativos por indicador con escala propia, sin atribuir beneficio clínico automáticamente a una disminución.
- No se altera la función matemática PhenoAge ni se añade una conexión a la base clínica.

## Pruebas
En la versión base v0.5, antes de la corrección del nombre, se probó en Chromium con datos ficticios: cálculo inicial 44,2 años (edad cronológica 50); comparación 44,2 a 40,6 años; interfaz móvil 390 px; impresión individual de una página y comparativa de dos páginas. Sin errores JavaScript durante estas pruebas. No se probó la extracción de archivos reales vía CDN ni la impresión desde Android ni el despliegue público de esta versión.

La corrección del nombre modifica únicamente textos visibles y nombres de archivo; se verificó la sintaxis JavaScript.

## Alcance y privacidad
Prototipo educativo para adultos de 20 a 84 años. El modelo utiliza nueve biomarcadores y edad cronológica; no mide edad celular o epigenética directamente. Verificar resultados y unidades y considerar enfermedades agudas. No se ha validado clínicamente en Ecuador. Usar documentos anonimizados; los datos se mantienen en la sesión, sin almacenamiento clínico persistente. Las bibliotecas de lectura y OCR se descargan de proveedores externos. No publicar información de pacientes en GitHub. La integración futura con Faber Clinical no forma parte de esta versión.

Referencias: Levine et al. (2018), https://doi.org/10.18632/aging.101414 ; Liu et al. (2018), https://doi.org/10.1371/journal.pmed.1002718 ; https://github.com/dayoonkwon/BioAge/blob/master/R/phenoage_calc.R
