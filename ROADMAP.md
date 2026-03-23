# 🗺️ SentineLLM - Hoja de Ruta del Proyecto

> **Última actualización:** 6 de febrero de 2026
> **Estado del proyecto:** MVP → Primeras iteraciones post-MVP

---

## 🎯 Objetivo Q1 2026: Cobertura de Código 80%

### Estado Actual de Cobertura

**Python (Core + API + Proxy):**

- Actual: **66%**
- Objetivo: **80%**
- Crítico (detectors/validators): **95%+** ✅

### Plan de Acción - Cobertura

#### Fase 1: Testing de Módulos Sin Cobertura (Feb 2026)

- [ ] `core/orchestrator.py`: 0% → 80% (5-7 días)
- [ ] `cli/setup.py`: 10% → 60% (3-4 días)
- [ ] `cli/config_wizard.py`: 17% → 60% (3-4 días)
- [ ] `core/prompt_validator.py`: 76% → 85% (2 días)
- [ ] `proxy/server.py`: 0% → 80% (2-3 días)

**Estrategia:**

- Usar fixtures para tests CLI
- Mock questionary para automatización
- Integration tests para flujos completos
- Mock httpx para tests del proxy

#### Fase 2: Proxy Integration Tests (Feb 2026)

- [ ] Tests unitarios del proxy server
- [ ] Tests de validación con PromptValidator
- [ ] Tests de forwarding con httpx mock
- [ ] Tests de manejo de errores (timeout, 403, 500)
- [ ] Tests end-to-end con FastAPI TestClient

#### Fase 3: CI/CD Expansion (Feb 2026)

- [x] Job de TypeScript en security pipeline
- [x] ESLint + npm audit
- [x] Coverage enforcement (70% threshold)
- [ ] Automated coverage trending

**Meta Final:** Cobertura combinada Python + TypeScript = 80%

---

## 📍 Estado Actual

### ✅ COMPLETADO (90% MVP)

#### Core del Proyecto

- [x] Arquitectura base (core, filters, utils, cli)
- [x] Detección de 7 tipos de secretos:
  - AWS Access Keys (AKIA) + validación checksum
  - AWS Secret Keys (regex + entropía)
  - GitHub Tokens (ghp*, gho*, ghu*, ghs*, ghr\_)
  - Bearer Tokens
  - JWT Tokens
  - Tarjetas de crédito (algoritmo de Luhn)
  - Claves privadas PEM
- [x] Cálculo de entropía Shannon
- [x] 61 patrones de inyección en 5 idiomas (EN, ES, PT, FR, DE)
  - Incluye: override de instrucciones, extracción de system prompt, tokens especiales (Llama/Mistral), evasión por encoding, jailbreaks (DAN/developer mode), ingeniería social
- [x] Integración con Ollama (detección semántica)
- [x] Circuit breaker + health checks
- [x] Soporte VPC multi-instance

#### Testing

- [x] 464 tests unitarios pasando (100% success rate)
- [x] 80% coverage total
- [x] Módulos críticos >90%:
  - detector.py: 98%
  - entropy.py: 100%
  - validator.py: 95%
  - llm_detector.py: 95%
  - prompt_injection.py: 87%
  - config_loader.py: 92%
  - constants.py: 100%

#### DevOps

- [x] Pre-commit hooks (ruff, detect-secrets, bandit)
- [x] CI/CD con GitHub Actions
- [x] Tests en Python 3.10, 3.11, 3.12
- [x] Coverage enforcement (70% threshold)

#### Documentación

- [x] README bilingüe (EN/ES)
- [x] Architecture.md
- [x] Security-cicd.md
- [x] SECURITY.md (responsible disclosure)
- [x] Ejemplos funcionales (demo.py, interactive_demo.py)

#### CLI

- [x] CLI interactivo bilingüe (EN/ES)
- [x] Wizard de configuración (onboard)
- [x] Demo interactivo con escenarios

---

## 🎯 FASE 1: Pulir Standalone (ESTA SEMANA - 2-3 días)

**Objetivo:** Preparar SentineLLM como biblioteca profesional lista para LinkedIn/GitHub

### Crítico (Antes de publicar)

#### 1. Licencia ⚠️ CRÍTICO

- [x] Crear archivo `LICENSE` (MIT recomendado)
- [x] Agregar badge en README
- [x] Actualizar pyproject.toml con info del autor

**Razón:** Sin licencia = nadie puede usar el código legalmente
**Estado:** ✅ COMPLETADO (2 Feb 2026)

#### 2. Fix Demo Imports ⚠️ IMPORTANTE

- [ ] Crear `setup.py` o actualizar `pyproject.toml` para instalación
- [ ] Verificar `PYTHONPATH=.` en instrucciones de README
- [ ] O: Cambiar imports relativos en examples/
- [ ] Probar: `python examples/demo.py` (sin PYTHONPATH)

**Razón:** Demo debe funcionar sin trucos

#### 3. CLI --help Support

- [ ] Agregar soporte para `--help` estándar
- [ ] Refactorizar sentinellm.py para argparse
- [ ] Mantener compatibilidad con wizard interactivo

**Razón:** Comportamiento esperado en CLIs modernos

#### 4. README Improvements

- [ ] Sección "Known Limitations"
- [ ] Aclarar: "Detection library, not automatic interceptor"
- [ ] Ejemplo de integración manual
- [ ] Agregar quickstart con instalación pip

**Razón:** Ser honesto sobre capacidades

#### 5. Estructura del Proyecto

- [ ] Mover código no implementado a "Future Work" en README
- [ ] Limpiar directorios vacíos o agregar .gitkeep
- [ ] Verificar que todo en README existe y funciona

---

## 🚀 FASE 2: OpenClaw Integration (2-4 SEMANAS)

**Objetivo:** Posicionar SentineLLM como guardian de OpenClaw

### Investigación y Diseño (2-3 días)

- [ ] Analizar arquitectura de OpenClaw en profundidad
- [ ] Identificar puntos exactos de integración
- [ ] Decidir: Proxy vs Plugin vs Fork
- [ ] Diseñar API de integración

### Implementación Proxy HTTP (1 semana)

- [ ] Desarrollar interceptor con mitmproxy
- [ ] Scan requests a Claude/OpenAI APIs
- [ ] Redactar secrets en responses
- [ ] Logging estructurado de amenazas
- [ ] Configuración de certificados SSL
- [ ] Docker image para deploy fácil

**Estructura:**

```
sentinellm-proxy/
├── Dockerfile
├── interceptor.py
├── config.yaml
└── README.md
```

### Demo y Testing (3-4 días)

- [ ] Setup OpenClaw local
- [ ] Configurar proxy
- [ ] Casos de prueba:
  - Usuario envía AWS key → bloqueado
  - Respuesta con secret → redactado
  - Inyección detectada → bloqueado
- [ ] Video demo (30-60 segundos)
- [ ] Screenshots para README

### Documentación OpenClaw (2-3 días)

- [x] `docs/openclaw-integration.md` - Guía del proxy
- [x] `docs/proxy.md` - Documentación completa del proxy
- [ ] Troubleshooting común
- [ ] Comparativa: Con vs Sin SentineLLM
- [ ] Video demo de integración

### Comunidad (1 semana)

- [ ] Post en Discord de OpenClaw sobre integración con proxy
- [ ] Post en LinkedIn con demo
- [ ] Solicitar feedback de la comunidad
- [ ] Ejemplos de integración con LangChain y otros frameworks

---

## 💼 FASE 3: Hosted Service (2-6 MESES)

**Objetivo:** Monetización y escalabilidad

### Infraestructura (1 mes)

- [ ] API REST con FastAPI
- [ ] Endpoints:
  - `POST /scan/inbound`
  - `POST /scan/outbound`
  - `GET /health`
  - `GET /stats`
- [ ] Autenticación (API keys)
- [ ] Rate limiting
- [ ] Database para logs (PostgreSQL)

### Dashboard (2-3 semanas)

- [ ] Frontend con React/Vue
- [ ] Vista de amenazas en tiempo real
- [ ] Gráficos de detecciones
- [ ] Exportar reportes (PDF, CSV)
- [ ] Configuración de alertas

### Deployment (1 semana)

- [ ] Docker Compose para desarrollo
- [ ] Kubernetes manifests
- [ ] Terraform para AWS/GCP
- [ ] CI/CD para deploy automático

### Monitoring (1 semana)

- [ ] Prometheus + Grafana
- [ ] Alertas en Slack/Email
- [ ] Uptime monitoring
- [ ] Performance metrics

### Compliance (1-2 meses)

- [ ] GDPR compliance
- [ ] SOC2 documentation
- [ ] Penetration testing
- [ ] Security audit

---

## 📊 Métricas de Éxito

### Fase 1 (Standalone)

- [ ] GitHub repo público
- [ ] 100+ stars en 1 mes
- [ ] 10+ contributors
- [ ] 1000+ downloads en PyPI
- [ ] Post LinkedIn con 50+ reacciones

### Fase 2 (OpenClaw)

- [ ] PR aceptado en openclaw/openclaw (opcional)
- [ ] 500+ usuarios del proxy
- [ ] Mención en comunidad OpenClaw
- [ ] 5+ testimonios de usuarios

### Fase 3 (Hosted)

- [ ] 100+ usuarios beta
- [ ] 10+ clientes pagando
- [ ] $5k+ MRR
- [ ] 99.9% uptime

---

## 🎨 Backlog de Features

### Alta Prioridad

- [ ] Más patrones de secretos:
  - Slack tokens
  - Discord bot tokens
  - Stripe API keys
  - Database connection strings
- [ ] Detección de PII (emails, teléfonos, SSN)
- [ ] Whitelist de secretos conocidos (dev tokens)
- [ ] Custom regex patterns vía config

### Media Prioridad

- [ ] Dashboard local (simple web UI)
- [ ] Exportar logs a Splunk/ELK
- [ ] Integración con SIEM
- [ ] Webhooks para alertas
- [ ] Soporte para más idiomas (CN, JP, RU)

### Baja Prioridad

- [ ] Machine Learning para detección avanzada
- [ ] Análisis de contexto conversacional
- [ ] Auto-remediation de secretos
- [ ] Browser extension
- [ ] VS Code extension

---

## 🐛 Bugs Conocidos y Limitaciones

### Bugs

- [ ] CLI no acepta `--help` (debe ser comando explícito)
- [ ] Demo requiere `PYTHONPATH=.` para funcionar
- [ ] CLI modules tienen baja coverage (10-17%) → ACEPTABLE (no críticos)

### Limitaciones Actuales

- ⚠️ **No intercepta automáticamente** (requiere integración manual)
- ⚠️ **Cobertura de idiomas limitada:**
  - EN/ES: 70% (bueno)
  - PT/FR/DE: 40-50% (básico)
- ⚠️ **No detecta ofuscación avanzada:**
  - Base64 encoding
  - ROT13
  - Custom encodings
- ⚠️ **No protege contra:**
  - Skills/plugins maliciosos
  - Browser control abuse
  - Comandos bash complejos (AST parsing)

### Limitaciones Arquitectónicas

- 📝 Es una **biblioteca**, no un **interceptor automático**
- 📝 Requiere **integración explícita** en código
- 📝 No hay **middleware de FastAPI** aún (carpeta vacía)
- 📝 No hay **REST API** aún (carpeta vacía)

---

## 🔄 Decisiones Estratégicas

### ✅ Decidido

- Licencia: MIT (open source friendly)
- Target inicial: Biblioteca genérica → Especialización OpenClaw
- Testing: 70% threshold (calidad > cantidad)
- Idiomas: Foco EN/ES, otros como bonus
- Deployment: Open source + hosted opcional

### 🤔 Por Decidir

- [ ] Nombre final (¿SentineLLM o SentinelLLM?)
- [ ] Pricing para hosted version
- [ ] Freemium vs Premium features
- [ ] Partnerships con OpenClaw
- [ ] Contribuir a OWASP Top 10 LLM

---

## 📅 Timeline Estimado

```
Semana 1-2 (Feb 2-16):  ✅ Fase 1 - Standalone MVP
                        - LICENSE, README, demos
                        - Post LinkedIn
                        - Publicar GitHub

Semana 3-6 (Feb 17-Mar 16): 🚀 Fase 2 - OpenClaw Integration
                            - Proxy HTTP
                            - Demo funcional
                            - Post comunidad

Mes 2-6 (Marzo-Julio):  💼 Fase 3 - Hosted Service
                        - API REST
                        - Dashboard
                        - Beta testing
                        - Primeros clientes
```

---

## 🎯 Próximos Pasos INMEDIATOS

**HOY (2 Feb 2026):**

1. [ ] Crear LICENSE (MIT)
2. [ ] Fix ejemplos (PYTHONPATH o setup.py)
3. [ ] Actualizar README con limitations

**MAÑANA:** 4. [ ] CLI --help support 5. [ ] Verificar todos los ejemplos funcionan 6. [ ] Preparar screenshots

**ESTA SEMANA:** 7. [ ] Publicar en GitHub (público) 8. [ ] Post LinkedIn con video demo 9. [ ] Compartir en comunidades Python/AI

---

## 💡 Notas y Aprendizajes

### Insights del Proyecto

- OpenClaw tiene 148k stars → mercado explosivo
- Agentes autónomos = tendencia #1 en 2026
- Zero competencia en security para agentes
- Timing perfecto (early mover advantage)

### Riesgos Identificados

- OpenClaw cambia rápido (148k stars en meses)
- Proxy puede romperse con updates de OpenClaw
- Certificados SSL complican setup
- Plugin oficial requiere aprobación del maintainer

### Oportunidades

- Primer "security layer" para agentes IA
- Comunidad OpenClaw muy activa (viral)
- Empresas necesitan esto AHORA
- Puede aplicarse a otros agentes (AutoGPT, etc.)

---

## 📚 Recursos y Referencias

### Documentación Clave

- [OpenClaw GitHub](https://github.com/openclaw/openclaw)
- [OpenClaw Docs](https://docs.openclaw.ai/)
- [OWASP Top 10 LLMs](https://owasp.org/www-project-top-10-for-large-language-model-applications/)
- [mitmproxy Docs](https://docs.mitmproxy.org/)

### Tecnologías Usadas

- Python 3.10+
- FastAPI (futuro)
- Ollama (semantic detection)
- mitmproxy (proxy HTTP)
- pytest (testing)
- GitHub Actions (CI/CD)

---

## 🤝 Contribuciones y Colaboración

### Áreas que Necesitan Ayuda

- [ ] Más patrones de inyección (idiomas)
- [ ] Testing en Windows
- [ ] Documentación en otros idiomas
- [ ] Casos de uso reales
- [ ] Performance optimization

### Cómo Contribuir

1. Fork del repo
2. Crear branch: `feature/nueva-funcionalidad`
3. Tests pasando (80%+ coverage)
4. PR con descripción clara
5. Code review

---

## 📞 Contacto y Soporte

- **GitHub Issues:** Para bugs y features
- **LinkedIn:** Para networking y feedback
- **Discord (futuro):** Comunidad de usuarios

---

**¿Preguntas? ¿Sugerencias? Actualiza este documento según evolucione el proyecto.**
