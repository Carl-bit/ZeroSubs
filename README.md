# ZeroSubs

Plataforma de aprendizaje de idiomas impulsada por IA, **sin anuncios ni suscripciones agresivas**. Los ejercicios se generan de forma dinámica según el perfil del usuario y usan cultura pop real (películas, música y videojuegos) como contexto.

> **Proyecto personal de aprendizaje (2026), en desarrollo.** Lo uso para practicar arquitectura full stack, colas de trabajo e integración de modelos de IA locales y en la nube.

## Diferencias frente a una app tradicional

| Área | ZeroSubs | App tradicional |
|---|---|---|
| Modelo | Sin anuncios ni paywall | Freemium con anuncios |
| Ejercicios | Generados por IA según perfil e intereses | Banco estático |
| Contexto | Diálogos reales de películas y series | Frases genéricas |
| Contenido propio | Subir PDF o SRT para estudiar | No disponible |

## Estado actual

- [x] Monorepo con backend, frontend, app móvil, tipos compartidos y Docker Compose.
- [x] Esquema de base de datos con Prisma (PostgreSQL).
- [x] Capa de IA con proveedores intercambiables: **Ollama** (local, desarrollo) y **Claude API** (producción).
- [x] Pipeline de subtítulos con proveedores en cadena (OpenSubtitles, SubDL) y transcripción local con faster-whisper como respaldo, procesado en segundo plano con **BullMQ + Redis**.
- [x] Script de carga inicial de subtítulos (`scripts/seed-subtitles.ts`).
- [ ] Autenticación y onboarding de usuarios.
- [ ] Motor de ejercicios y feedback.
- [ ] Interfaz web y app móvil.
- [ ] Gamificación y leaderboard.

El detalle de fases está en [`ROADMAP.md`](ROADMAP.md).

## Arquitectura

```
Usuario -> React (web) / Expo (móvil) -> API Express + TypeScript
                                            |-- PostgreSQL (Prisma)
                                            |-- Redis (caché y colas BullMQ)
                                            |-- Proveedor de IA (Ollama / Claude API)
                                            |-- Workers de subtítulos y transcripción
```

La IA se usa solo donde aporta: los subtítulos se buscan primero en fuentes existentes y la transcripción con IA queda únicamente como respaldo.

## Tecnologías

| Capa | Tecnología |
|---|---|
| Frontend web | React, Vite, Tailwind CSS, GSAP |
| App móvil | Expo Router, React Native |
| Backend | Node.js, Express 5, TypeScript, Zod |
| Datos | PostgreSQL, Prisma, Redis |
| Colas | BullMQ |
| IA | Ollama (local), Claude API (producción), faster-whisper |
| Infra | Docker Compose |

## Cómo ejecutarlo

Ver [`DEV.md`](DEV.md) y [`docker/SETUP.md`](docker/SETUP.md).

```bash
# Infraestructura (PostgreSQL, Redis, Ollama, workers)
cd docker
cp .env.example .env   # editar secretos y llaves de API
docker compose -f docker/compose.yml up -d

# Backend
cd ../backend
npm install
npm run db:generate
npm run db:migrate
npm run dev        # http://localhost:3000
```

## Qué estoy aprendiendo

- Diseñar una capa de IA desacoplada del proveedor.
- Procesar tareas pesadas en segundo plano con colas.
- Combinar fuentes externas con IA para reducir costos.

## Desarrollo asistido por IA

Este proyecto lo desarrollé apoyándome en asistentes de IA como herramienta para avanzar más rápido en la programación. Yo definí el alcance, la arquitectura y las reglas del proyecto, y revisé, probé y ajusté cada resultado antes de integrarlo. La IA aceleró la escritura de código; las decisiones de diseño y la validación fueron mías.
