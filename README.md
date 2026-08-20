# Turnos del consultorio

Sistema para gestionar turnos médicos (varios profesionales, pacientes, roles de
acceso) con recordatorios automáticos por WhatsApp.

- **Backend**: Supabase (Postgres + Auth + Edge Functions + cron), ya está creado
  y funcionando en la nube — no hace falta instalar nada de backend.
- **Frontend**: esta carpeta (React + Vite + TypeScript + Tailwind).

## Puesta en marcha local

```bash
npm install
cp .env.example .env   # ya viene con la URL y la clave pública del proyecto
npm run dev
```

Abrí `http://localhost:5173`. La primera vez que entres vas a ver una pantalla
para crear la cuenta de administrador (todavía no hay ninguna).

## Desplegar para que lo use el consultorio

La forma más simple y gratuita es **Vercel** o **Netlify**:

1. Subí esta carpeta a un repositorio de GitHub (o arrastrá la carpeta directamente
   en Netlify Drop / Vercel).
2. En Vercel: "Add New Project" → importá el repo → framework detectado
   automáticamente como Vite.
3. Configurá las variables de entorno `VITE_SUPABASE_URL` y `VITE_SUPABASE_ANON_KEY`
   con los mismos valores del archivo `.env`.
4. Deploy. En un par de minutos vas a tener una URL pública (ej.
   `https://turnos-tuconsultorio.vercel.app`) para que el equipo la use desde
   cualquier navegador o celular.

El proyecto ya incluye `vercel.json` (y `public/_redirects` para Netlify) con
la configuración necesaria para que las rutas internas de la app (`/agenda`,
`/pacientes`, etc.) funcionen al refrescar la página o entrar por un enlace
directo — no hace falta tocar nada ahí.

## Configurar los recordatorios por WhatsApp

Mirá **SETUP.md** — ahí está la guía paso a paso para crear la cuenta de Twilio
y cargar las credenciales desde la pantalla de Configuración de la app (no hace
falta tocar código ni la base de datos).

## Estructura

- `src/pages/Agenda.tsx` — vista de turnos por día, alta/edición/baja.
- `src/pages/Patients.tsx` — ABM de pacientes.
- `src/pages/Professionals.tsx` — ABM de profesionales (solo admin).
- `src/pages/Team.tsx` — alta de usuarios del sistema (solo admin).
- `src/pages/Settings.tsx` — configuración de recordatorios y credenciales de
  Twilio (solo admin).
- `src/context/AuthContext.tsx` — sesión, rol y datos del usuario logueado.

## Roles

- **Administrador/a**: ve y edita todo, gestiona profesionales, usuarios y
  configuración.
- **Profesional**: ve y gestiona únicamente su propia agenda y los pacientes
  con turnos asignados a él/ella. La restricción se aplica a nivel de base de
  datos (Row Level Security), no solo en la interfaz.

## Backend (Supabase)

El proyecto de Supabase usado es **Detodo** (`fpohiyrvkbkzutqcilzc`). Todas
las tablas de este sistema están en el schema `public` (el único que expone
la API de Supabase por defecto) con el prefijo `turnos_`, para no mezclarse
con el resto de las tablas del proyecto. Incluye:

- Tablas: `turnos_professionals`, `turnos_staff`, `turnos_patients`,
  `turnos_appointments`, `turnos_reminder_settings`,
  `turnos_integration_settings`, `turnos_reminder_logs`.
- Dos Edge Functions: `send-reminders` (envía los WhatsApp, programada con
  cron cada 15 minutos) y `admin-create-staff` (crea usuarios del equipo).
- Todas las tablas tienen Row Level Security habilitado, y se probó de punta
  a punta el envío de recordatorios (la función encuentra los turnos
  correctos y llama a la API de Twilio correctamente).
