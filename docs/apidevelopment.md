API Specification (OpenAPI resumen)
Seguridad: Bearer JWT (Supabase).
POST /images/presign
200: {url, key, contentType}
POST /analyze
body: {key}
202: {analysis_id, status: “pending”}
GET /analyses/{id}
200: {status, detections: [{id, class, bbox, confidence, grams_estimated?}]}
POST /analyses/{id}/confirm
body: {items: [{detection_id, food_id, grams}]}
200: {items: [{food_id, grams, nutrients}], totals}
GET /foods/search?q=
200: [{food_id, name_std, score}]
GET /foods/{id}
200: {per_100g: {kcal, protein, carbs, fat, fiber, sugar, sodium}, aliases: [...]}
Notas:

Todas las respuestas incluyen request_id y timestamps.
Errores: 400/401/404/500 con códigos internos.