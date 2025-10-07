Testing Strategy
Niveles:
Unit tests: servicios (linking, cálculos, generación presign).
Integration: endpoints API con DB temporal.
E2E ligeros: flujo PWA con Playwright (subida simulada + confirmación).
ML validation: conjunto de 200 imágenes etiquetadas para medir mAP y MAE de porciones.
Cobertura objetivo: 70% MVP (en lógica no-ML).
Datos sintéticos: generar imágenes simples y mocks de detecciones para pruebas.
Performance: pruebas de latencia P95 de /analyze con imágenes 1024px.
Seguridad/privacidad: tests de acceso a buckets (no públicos), tokens válidos, borrado de imagen.
¿Quieres que te entregue cualquiera de estos en versión documento editable (Markdown) para el “Editor/Playground” y así ir iterando? Puedo empezar por TRD y API Spec en MD para que el equipo los revise hoy.