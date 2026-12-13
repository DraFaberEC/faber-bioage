# Faber BioAge

Prototipo educativo de código abierto en español para calcular la edad fenotípica clínica (PhenoAge) con nueve biomarcadores de laboratorio y edad cronológica. Orientado a educación médica en Latinoamérica.

## Uso
Abrir `index.html` en un navegador o publicarlo con GitHub Pages. No requiere instalación, servidor, API ni dependencias externas. Los datos se procesan localmente y el código no guarda ni envía los resultados. No introducir identificadores de pacientes.

## Modelo
Se emplea la formulación clínica de Levine et al. (2018), con los coeficientes de precisión completa de la implementación de referencia BioAge, denominador 0.090165. Se convierten albúmina de g/dL a g/L, creatinina de mg/dL a µmol/L (×88.4), glucosa de mg/dL a mmol/L (÷18.0182), PCR de mg/L a mg/dL si corresponde. La PCR debe ser estrictamente positiva. El cálculo se simplifica algebraicamente en el dominio logarítmico para evitar pérdida de precisión. La diferencia mostrada es PhenoAge menos edad cronológica, no el residuo de una regresión poblacional.

## Limitaciones
Versión 0.1 de carácter educativo, pendiente de validación clínica y revisión externa. No mide directamente la edad celular ni sustituye una evaluación médica. El modelo se desarrolló con datos de Estados Unidos; no se ha validado este prototipo en Ecuador. Limitado a adultos de 20–84 años por decisión conservadora de diseño. No interpretar durante enfermedades agudas sin valoración clínica.

## Referencias
- Levine et al. (2018). https://doi.org/10.18632/aging.101414
- Liu et al. (2018). https://doi.org/10.1371/journal.pmed.1002718
- BioAge, implementación de referencia: https://github.com/dayoonkwon/BioAge/blob/master/R/phenoage_calc.R

## Contribuciones
Se agradecen informes de errores, pruebas con datos sintéticos, mejoras de accesibilidad, traducciones y revisión científica mediante Issues y Pull Requests. No publicar datos clínicos reales.

## Próximos pasos
- Revisión independiente de fórmula y unidades.
- Pruebas automatizadas y comparación con implementaciones de referencia.
- Mejoras de accesibilidad y documentación bilingüe.
