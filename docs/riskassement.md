Risk Assessment & Mitigation Plan
Riesgo: Precisión baja en porciones sin referencia.
Mitigación: presets + slider, objetos de referencia opcionales, aprendizaje de densidades por clase.
Riesgo: Costes por tráfico pico.
Mitigación: escalado a cero, límites de tamaño imagen, compresión WebP, caching.
Riesgo: Privacidad de imágenes.
Mitigación: buckets privados, expiración 48 h, eliminación a petición, minimización de PII.
Riesgo: Cold start/latencia.
Mitigación: imágenes 1024px, contenedores slim, mantener dependencias mínimas.
Riesgo: Matching incorrecto a FDC.
Mitigación: alias curados y confirmación de usuario top-3.
Riesgo: Dependencia de tiers gratuitos.
Mitigación: presupuestación y alertas; plan de migración a planes de bajo costo.