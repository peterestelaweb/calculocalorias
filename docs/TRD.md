Technical Requirements Document (TRD)
Resumen
Proyecto: FoodLens – Analizador nutricional por imagen
Objetivo: Extraer alimentos y porciones desde una foto y calcular nutrientes por 100 g escalados.
Alcance MVP: 1–3 alimentos por imagen, confirmación de porciones y mapeo a FDC.
Arquitectura
Frontend: PWA React + Vite, Tailwind, React Query.
Backend API: FastAPI (Railway/Cloud Run), Python 3.11.
Inferencia CV: Servicio en Cloud Run con YOLOv8n (CPU).
DB: Postgres serverless (Neon).
Almacenamiento imágenes: Cloudflare R2 (S3 compatible).
Auth: Supabase Auth.
CDN/Hosting: Vercel/Netlify.
Requisitos funcionales
Captura/subida de imagen (Web/Mobile), compresión a WebP 1024 px.
Presigned URL para subir a R2.
Lanzar análisis y consultar estado.
UI de confirmación: seleccionar alimento sugerido y ajustar gramos.
Cálculo nutricional por alimento y total.
Correcciones/feedback persistentes.
Historial básico de análisis.
Requisitos no funcionales
Latencia fin a fin: < 8 s P95 (imagen 1024 px, 1–3 objetos).
Disponibilidad: 99% (MVP).
Coste: 0–5 USD/mes en tiers gratuitos.
Privacidad: imágenes privadas, borrado opcional y expiración 48 h.
Seguridad: HTTPS, tokens JWT (Supabase), políticas bucket privadas.
Observabilidad: logs básicos + telemetría mínima.
APIs principales
POST /images/presign
POST /analyze {key}
GET /analyses/{id}
POST /analyses/{id}/confirm
GET /foods/search?q=
Modelos de datos (resumen)
users, analyses, detections, foods, food_aliases, food_nutrients, analysis_foods, corrections, telemetry.
Dependencias
ultralytics, opencv-python-headless, pillow, boto3, fastapi, sqlalchemy/sqlmodel, alembic, rapidfuzz, httpx.
Supuestos y limitaciones
Precisión de porciones depende de confirmación del usuario (±15%).
Clases de alimentos limitadas (30–40) en MVP.
Riesgos técnicos
Cold starts en Cloud Run; mitigación: reducir tamaño imagen, mantener build slim, opcional pings.