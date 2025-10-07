### Product Requirements Document (PRD) — FoodLens (MVP coste mínimo)

#### 1. Resumen ejecutivo
- Producto: FoodLens — Analizador nutricional por imagen.
- Objetivo MVP: Tomar/subir una foto, detectar 1–3 alimentos, estimar porciones con confirmación rápida y devolver desglose nutricional por alimento y total.
- Éxito MVP: P95 < 8 s de latencia, 2–3 toques para confirmar, error de porción ≤ ±15% tras confirmación, coste operativo 0–5 USD/mes (tiers gratuitos).

#### 2. Problema y oportunidad
- Problema: Registrar comidas es tedioso (buscar, pesar, anotar).
- Oportunidad: Registrar con una sola foto, aumentando adherencia a hábitos saludables y generando datos útiles.

#### 3. Objetivos del producto (SMART)
- O1: Lanzar beta en 6 semanas con 100 usuarios activos y ≥1 análisis/día/usuario.
- O2: ≥60% de fotos con resultado útil sin correcciones extensas.
- O3: P95 de latencia < 8 s y coste ≤ $0.01 por análisis (CPU).
- O4: ≥500 eventos de feedback/correcciones para mejorar alias y densidades.

#### 4. Alcance del MVP
- Incluye:
  - PWA móvil-first: captura/subida, compresión WebP 1024 px.
  - Subida con URL presignada a almacenamiento privado.
  - Análisis serverless: detección de alimentos + estimación de porciones heurística.
  - Sugerencias top-3 para mapeo a alimento estándar; confirmación de usuario.
  - Cálculo nutricional por 100 g escalado a gramos confirmados.
  - Vista de resultados por alimento y totales; historial básico.
  - Correcciones/feedback persistentes.
- Excluye (futuro): objetivos diarios, planes, social, pagos, apps nativas, recetas complejas multi-etapas, micronutrientes completos.

#### 5. Personas y casos de uso
- Persona A (Sara, 29): quiere registrar comidas sin esfuerzo.
  - Caso: Foto del almuerzo → confirma “Pechuga 150 g + Arroz 120 g” → ve macros → guarda.
- Persona B (Luis, 45, DT2): prioriza carbohidratos.
  - Caso: Foto plato casero → ajusta gramos con slider ±15% → revisa carbohidratos netos → guarda.

#### 6. Historias de usuario (prioridad P1–P7)
- P1: Como usuario, quiero tomar o subir una foto para iniciar un análisis en un toque.
- P2: Quiero ver alimentos detectados y elegir entre 3 opciones sugeridas por cada uno.
- P3: Quiero ajustar la porción con presets (“1/2 taza”, “1 taza”, “palma”) y slider.
- P4: Quiero ver kcal, proteína, carbohidratos, grasas y fibra por alimento y totales.
- P5: Quiero guardar el resultado y verlo en mi historial.
- P6: Quiero corregir si el alimento está mal y que el sistema “aprenda”.
- P7: Quiero que mis imágenes sean privadas y se eliminen automáticamente en 48 h.

#### 7. Requisitos funcionales
- RF1: Subida a bucket privado mediante URL presignada.
- RF2: Endpoint /analyze devuelve analysis_id y status (“pending”, “processed”, “needs_review”).
- RF3: Inferencia detecta 1–3 objetos con clase, bbox, confianza.
- RF4: Estimación de gramos por detección (heurística + plato como referencia si está).
- RF5: UI de confirmación por item con top-3 alimentos estándar y slider de gramos.
- RF6: Cálculo nutricional con tabla per_100g; retorno de desglose y total.
- RF7: Guardado de análisis y listado en historial por fecha.
- RF8: Registro de correcciones para mejorar alias y densidades.

#### 8. Requisitos no funcionales
- Rendimiento: P95 < 8 s (click “Analizar” → resultados).
- Disponibilidad: 99% (MVP).
- Privacidad/Seguridad: HTTPS, JWT, bucket privado, expiración de imágenes ≤ 48 h, borrado a demanda.
- Coste: servicios en tiers gratuitos y serverless escalado a cero.
- Accesibilidad: WCAG AA básico, controles táctiles ≥ 44 px.

#### 9. Métricas y KPIs
- Activación: % que completan primer análisis.
- Éxito de análisis: % imágenes con resultado útil.
- P95 latencia /analyze.
- Precisión porciones: MAE ≤ 15% tras confirmación.
- Engagement: análisis/día/usuario; retención D7.
- Coste: $/1000 análisis.
- Feedback: # correcciones aceptadas.

#### 10. Políticas del producto
- Límite gratuito: hasta 10 análisis/día/usuario (MVP).
- Imágenes: privadas; uso para mejora del modelo de forma agregada y anonimizada.
- Transparencia: mostrar fuente (USDA FDC) y fecha de actualización de datos.

#### 11. Requisitos de datos
- foods y food_nutrients: ≥500 ítems locales comunes con valores por 100 g.
- food_aliases: múltiples alias por idioma; pesos de ranking.
- Densidades promedio por clase para conversión volumen→gramos.
- Telemetría mínima: latencia, tamaño imagen, # objetos, acciones de usuario (aceptar/editar).

#### 12. Flujo del usuario (E2E)
1) Home: “Tomar/Subir foto”.
2) Subida: compresión a WebP 1024 px → presign → upload → /analyze.
3) Proceso: “Analizando tu foto… (3–6 s)”.
4) Revisión: por cada detección, selector de alimento (top-3) + slider de gramos con presets.
5) Resultado: tarjetas por alimento (nombre estándar, gramos, kcal/macros) + totales; CTA Guardar.
6) Historial: lista por fecha con miniatura y totales; ver detalle.

#### 13. Requisitos de plataforma/tecnología
- PWA React + Vite, Tailwind, React Query; compresión cliente a WebP 1024 px.
- Backend FastAPI; endpoints: /images/presign, /analyze, /analyses/{id}, /analyses/{id}/confirm, /foods/search.
- Inferencia en Cloud Run (YOLOv8n CPU).
- Postgres Neon; Supabase Auth; Cloudflare R2 para imágenes.

#### 14. Microcopys
- Vacío: “No pudimos detectar alimentos. Mejora la luz y enfoca el plato.”
- Porciones: “Ajusta el tamaño aproximado; afinaremos con tu feedback.”
- Transparencia: “Nutrientes basados en FDC (valores por 100 g).”

#### 15. Criterios de aceptación (por historia)
- P1: Seleccionar foto sube a bucket y devuelve analysis_id en < 3 s.
- P2: Para imagen válida, se muestra ≥1 detección con confianza > 0.4.
- P3: Slider 50–500 g con presets aplica y persiste grams_confirmed.
- P4: Tras confirmar, se muestran kcal, proteína, carbos, grasas, fibra por item y total (2 decimales).
- P5: Aparece en Historial con fecha y totales; accesible en detalle.
- P6: Cambiar alimento actualiza cálculo y registra corrección.
- P7: Imagen no es accesible públicamente y expira/borrado ≤ 48 h.

#### 16. Dependencias
- Dataset inicial (≥500 alimentos/alias).
- Servicio de inferencia en Cloud Run.
- Buckets y claves R2; DB Neon; proyecto Supabase.
- UI PWA con cámara y compresión WebP.

#### 17. Plan de lanzamiento
- Alpha (semana 4): 20–30 testers internos; checklist QA.
- Beta (semana 6): 100 usuarios; tracking de KPIs; formulario de feedback.
- Post-beta: ampliar clases y densidades; preparar tier premium.

#### 18. Riesgos y mitigaciones
- Precisión baja en clases/porciones: confirmación de usuario; mejoras de alias/densidades con feedback.
- Latencia/cold start: contenedor slim, imágenes pequeñas, dependencias mínimas.
- Costes: límites de tamaño, escala a cero, alertas de uso.
- Privacidad: políticas estrictas de acceso, expiración y borrado.

