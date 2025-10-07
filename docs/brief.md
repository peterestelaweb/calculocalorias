# Project Brief: FoodLens - Analizador Nutricional por Imagen

<!-- Powered by BMAD™ Core -->
**Versión:** 1.0
**Fecha:** 2025-10-07
**Autor:** PM BMAD Team
**Project Name:** FoodLens

## Executive Summary

FoodLens es una aplicación móvil/web que utiliza visión por computadora y análisis nutricional para identificar alimentos en fotos y calcular su valor nutricional de forma instantánea. El proyecto resuelve el problema del seguimiento nutricional manual, proporcionando a usuarios conscientes de su salud una forma rápida y precisa de monitorear su ingesta calórica y nutricional mediante tecnología de IA avanzada.

**Concepto:** PWA que analiza fotos de alimentos usando YOLOv8, identifica alimentos y porciones, calcula nutrientes por 100g escalados, y permite confirmación interactiva del usuario.

## Problem Statement

### Estado Actual y Pain Points
- **Seguimiento nutricional manual:** Los usuarios actualmente deben registrar manualmente cada alimento, buscar en bases de datos y estimar porciones, proceso que toma 5-15 minutos por comida
- **Falta de precisión:** Las estimaciones visuales manuales tienen un error del 30-50% en porciones y contenido nutricional
- **Abandono de apps:** El 80% de los usuarios abandonan las apps de seguimiento nutricional en las primeras 2 semanas por la fricción del proceso
- **Bases de datos incompletas:** Muchas apps dependen de bases de datos estáticas que no incluyen alimentos locales o preparaciones específicas

### Impacto del Problema
- **Salud pública:** El 65% de la población adulta en países desarrollados tiene sobrepeso u obesidad
- **Costos médicos:** La mala nutrición contribuye a $1.4 trillones en costos médicos anuales en EE.UU.
- **Calidad de vida:** El seguimiento nutricional efectivo puede mejorar un 30% los resultados de salud

### Soluciones Existentes y Limitaciones
- **MyFitnessPal:** Requiere entrada manual, limitado a alimentos predefinidos
- **LoseIt!:** Similar fricción manual, base de datos centrada en productos empaquetados
- **Yazio:** Interfaz compleja, requiere conocimiento nutricional previo
- **Google Lens:** Identifica alimentos pero no proporciona análisis nutricional detallado

## Proposed Solution

### Concepto Principal
FoodLens combina visión por computadora con bases de datos nutricionales para eliminar la fricción del seguimiento nutricional. Los usuarios simplemente toman una foto de su comida, y la IA identifica automáticamente los alimentos, estima porciones y calcula el valor nutricional completo.

### Diferenciadores Clave
- **Análisis visual en tiempo real:** YOLOv8 optimizado para alimentos con 30-40 clases iniciales
- **Confirmación interactiva:** Interfaz intuitiva para que los usuarios validen y ajusten las detecciones
- **Base de datos dinámica:** Integración con FoodData Central (FDC) para datos nutricionales autoritativos
- **Arquitectura serverless:** Coste operativo mínimo ($0-5/mes en tiers gratuitos)
- **Privacidad por diseño:** Imágenes autoeliminadas, procesamiento local opcional

### Por qué esta solución tendrá éxito
- **Tecnología madura:** YOLOv8 ha demostrado alta precisión en detección de objetos
- **Experiencia de usuario fluida:** Proceso de 3 pasos: foto → confirmación → análisis
- **Coste accesible:** Arquitectura optimizada para uso en tiers gratuitos
- **Escalabilidad:** Modelo de ML que mejora con el feedback del usuario

## Target Users

### Primary User Segment: Personas conscientes de la nutrición (25-45 años)

**Perfil:**
- **Demografía:** Profesionales urbanos, 70% mujeres, educación universitaria
- **Comportamiento actual:** Usan apps de fitness, intentan seguir dietas, buscan opciones saludables
- **Pain points:** Falta de tiempo, frustración con el registro manual, preocupación por la precisión
- **Goals:** Perder peso, mantener estilo de vida saludable, entender su nutrición real

**Flujo de trabajo actual:**
1. Preparan comida saludable
2. Sacan foto para Instagram/stories
3. Pasan 10-15 minutos registrando en apps tradicionales
4. A menudo omiten registros por la fricción
5. Se sienten frustrados por la falta de precisión

### Secondary User Segment: Atletas y entusiastas del fitness (18-35 años)

**Perfil:**
- **Demografía:** Ambos géneros, nivel educativo medio-alto, activos en gimnasios
- **Comportamiento:** Monitorean macronutrientes, siguen dietas específicas, usan wearables
- **Pain points:** Necesidad de precisión para optimizar rendimiento, tiempo limitado
- **Goals:** Optimizar rendimiento, ganancia muscular, pérdida de grasa

## Goals & Success Metrics

### Business Objectives
- **Adquisición de usuarios:** 10,000 usuarios activos mensuales en 6 meses
- **Retención:** Tasa de retención del 40% a 30 días (vs 20% industry average)
- **Engagement:** 3.5 análisis por usuario por semana
- **Coste por usuario:** < $0.50 USD por mes en infraestructura

### User Success Metrics
- **Tiempo de análisis:** < 60 segundos desde foto hasta resultado nutricional
- **Precisión nutricional:** 85% de precisión en cálculos de calorías principales
- **Satisfacción:** 4.2/5 estrellas en app stores
- **Tasa de completión:** 80% de análisis completados exitosamente

### Key Performance Indicators (KPIs)
- **Daily Active Users (DAU):** 500+ en 3 meses
- **Conversion foto→análisis:** 75% de fotos resultan en análisis completos
- **Tasa de error ML:** < 15% en identificación de alimentos principales
- **Coste infraestructura:** Mantener bajo $100/mes hasta 50,000 usuarios
- **Tiempo respuesta API:** P95 < 3 segundos para análisis completo

## MVP Scope

### Core Features (Must Have)
- **Captura y subida de imagen:** Interfaz móvil optimizada, compresión WebP 1024px
- **Análisis visual ML:** Detección de 1-3 alimentos por imagen con YOLOv8n
- **Interfaz de confirmación:** Selección de alimentos sugeridos y ajuste de gramos
- **Cálculo nutricional:** Macronutrientes y micronutrientes principales por alimento
- **Base de datos nutricional:** Integración con FoodData Central (FDC)
- **Historial básico:** Últimos 10 análisis guardados
- **Almacenamiento efímero:** Imágenes con expiración 48h
- **Autenticación:** Registro/login con email o redes sociales

### Out of Scope for MVP
- **Reconocimiento de comidas complejas:** Platos con múltiples ingredientes mezclados
- **Planificación de comidas:** Sugerencias basadas en historial
- **Seguimiento de objetivos:** Metas calóricas personalizadas
- **Integración con wearables:** Apple Health, Google Fit
- **Social features:** Compartir resultados, competiciones
- **Gamificación:** Logros, recompensas
- **API pública:** Para integración con otras apps
- **Offline mode:** Procesamiento completamente local

### MVP Success Criteria
El MVP será exitoso cuando los usuarios puedan:
1. Tomar una foto de su comida y recibir análisis nutricional en < 60 segundos
2. Confirmar/ajustar automáticamente 3+ alimentos en una imagen
3. Obtener precisión nutricional del 85%+ para alimentos básicos
4. Realizar todo el proceso con < 3 taps/clicks adicionales

## Post-MVP Vision

### Phase 2 Features
- **Planificación inteligente:** Sugerencias basadas en historial y objetivos
- **Reconocimiento avanzado:** Identificación de platos complejos y recetas
- **Seguimiento de objetivos:** Metas personalizadas de calorías y macronutrientes
- **Integración wearables:** Sincronización con Apple Health y Google Fit
- **Modo offline:** Procesamiento local con modelo optimizado
- **Mejora de UX:** Interfaz más personalizada y aprendizaje de preferencias

### Long-term Vision
Convertir FoodLens en la plataforma líder de análisis nutricional visual, expandiendo a:
- **Restaurantes y food service:** Análisis de menús y porciones
- **Profesionales de la salud:** Herramienta para dietistas y nutricionistas
- **Food tech:** API para empresas de entrega y meal prep
- **Investigación:** Dataset anónimo para estudios nutricionales

### Expansion Opportunities
- **Geográfica:** Adaptación a alimentos locales de diferentes regiones
- **Vertical:** Especialización en dietas específicas (keto, vegana, mediterránea)
- **B2B:** Licenciamiento a empresas de seguros y wellness
- **Hardware:** Integración con dispositivos de cocina inteligentes

## Technical Considerations

### Platform Requirements
- **Target Platforms:** PWA (Progressive Web App) - Web Responsive y Mobile
- **Browser/OS Support:** Chrome 90+, Safari 14+, Firefox 88+, Edge 90+
- **Performance Requirements:** Tiempo de respuesta API < 8s P95 (imagen 1024px)
- **Offline Support:** Almacenamiento local de análisis completados

### Technology Preferences
- **Frontend:** React + Vite, Tailwind CSS, React Query para manejo de estado
- **Backend:** FastAPI (Railway/Cloud Run), Python 3.11, async/await
- **Database:** Postgres serverless (Neon) con SQLModel/Alembic
- **ML/Inference:** YOLOv8n en Cloud Run CPU, posible GPU si coste permite
- **Storage:** Cloudflare R2 (S3 compatible) para imágenes, CDN Vercel/Netlify
- **Auth:** Supabase Auth para gestión de usuarios
- **Monitoring:** Logs básicos + telemetría mínima

### Architecture Considerations
- **Repository Structure:** Monorepo con frontend, backend, y configuración ML
- **Service Architecture:** Monolith desplegable en serverless functions
- **Integration Requirements:** APIs externas: FoodData Central, Supabase
- **Security/Compliance:** HTTPS, tokens JWT, políticas bucket privadas, GDPR compliance

## Constraints & Assumptions

### Constraints
- **Budget:** $0-5 USD/mes en tiers gratuitos durante MVP
- **Timeline:** MVP en 3-4 meses con equipo de 2-3 desarrolladores
- **Resources:** Equipo técnico pequeño, posible necesidad de expertise en ML
- **Technical:** Limitaciones de cold starts en Cloud Run, procesamiento CPU-only

### Key Assumptions
- Los usuarios tienen smartphones con cámaras decentes (2018+)
- Acceso a internet estable durante el uso
- Los alimentos están claramente visibles en las fotos
- Los usuarios están dispuestos a confirmar/ajustar detecciones
- Base de datos FDC cubre la mayoría de alimentos locales relevantes
- YOLOv8 puede ser fine-tuned para detección de alimentos con datos limitados
- Costes de inferencia se mantienen bajos con optimización

## Risks & Open Questions

### Key Risks
- **Precisión del ML:** Modelos genéricos YOLO pueden no detectar alimentos locales específicos
- **Costes operativos:** El procesamiento ML podría superar el presupuesto gratuito
- **Retención de usuarios:** La fricción de confirmación podría reducir adopción
- **Competencia:** Grandes players (Google, MyFitnessPal) podrían copiar funcionalidad
- **Privacidad:** Preocupaciones sobre almacenamiento de imágenes de comida

### Open Questions
- ¿Cómo manejar alimentos que no están en la base de datos FDC?
- ¿Qué nivel de precisión de porciones es aceptable para usuarios?
- ¿Deberíamos permitir entrada manual como fallback?
- ¿Cómo priorizar la expansión de clases de alimentos?
- ¿Deberíamos tener modo completamente anónimo sin registro?
- ¿Qué nivel de detalle nutricional es suficiente para MVP?

### Areas Needing Further Research
- **Precisión de YOLOv8 en alimentos:** Testing con dataset de comida real
- **Costes inferencia Cloud Run:** Benchmarking con diferentes tamaños de imagen
- **Experiencia usuario comparativa:** Estudio de apps de seguimiento existentes
- **Requerimientos legales:** GDPR para imágenes de alimentos y datos de salud
- **Métodos de monetización:** Freemium vs premium features vs B2B

## Appendices

### A. Research Summary

**Análisis competitivo:**
- **MyFitnessPal:** 200M+ downloads, pero fricción alta en registro manual
- **LoseIt!:** Similar a MyFitnessPal, enfoque en pérdida de peso
- **Yazio:** Interfaz más moderna, mismo problema de entrada manual
- **Foodvisor:** Francés, usa tecnología similar pero no disponible globalmente

**Oportunidad de mercado:**
- Market size: $15B para apps de health & fitness
- Tasa de crecimiento: 23% CAGR
- Gap en mercado: Ningún jugador dominante en análisis visual automatizado

**Validación técnica:**
- YOLOv8n: 28.4 mAP@50 en COCO, suficiente para detección básica
- FoodData Central: 378,000+ alimentos, API gratuita disponible
- Cloud Run: 2M solicitudes/mes gratuitas, suficiente para MVP

### B. Stakeholder Input

**Equipo técnico:**
- Preocupación por complejidad de ML y necesidad de dataset de entrenamiento
- Preferencia por arquitectura serverless para minimizar costes
- Sugerencia de empezar con detección de alimentos básicos (frutas, vegetales)

**Potenciales usuarios (encuestas informales):**
- "Odio tener que registrar cada alimento manualmente"
- "Si fuera tan fácil como tomar una foto, lo usaría todo el tiempo"
- "Me preocupa que no reconozca los alimentos que como"

**Advisor médico:**
- "La precisión nutricional es crítica, especialmente para pacientes con condiciones específicas"
- "La confirmación del usuario es un buen enfoque para mejorar precisión"

### C. References

**Enlaces y documentos relevantes:**
- [FoodData Central API](https://fdc.nal.usda.gov/api-key-signup.html)
- [YOLOv8 Documentation](https://docs.ultralytics.com/)
- [Neon Serverless Postgres](https://neon.tech/)
- [Cloud Run Pricing](https://cloud.google.com/run/pricing)
- [Supabase Auth](https://supabase.com/docs/guides/auth)

**Documentos del proyecto:**
- `docs/TRD.md` - Technical Requirements Document
- `docs/UX.md` - User Experience Specifications
- `docs/testingdevelopment.md` - Testing Strategy
- `docs/developmentroadmap.md` - Development Roadmap

## Next Steps

### Immediate Actions
1. **Validación técnica:** Probar YOLOv8 con dataset de alimentos
2. **Setup infraestructura:** Configurar Cloud Run + Neon + Supabase
3. **Colección de datos:** Iniciar recopilación de imágenes de alimentos locales
4. **MVP scoping final:** Refinar alcance basado en pruebas técnicas

### PM Handoff

This Project Brief provides the full context for FoodLens. Please start in 'PRD Generation Mode', review the brief thoroughly to work with the user to create the PRD section by section as the template indicates, asking for any necessary clarification or suggesting improvements.