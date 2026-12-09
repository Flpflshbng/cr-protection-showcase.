CR Protection (vitrina)

SaaS multi-tenant de ciberseguridad para pequeñas y medianas empresas en Chile. Este repositorio es una vitrina pública de la arquitectura y de las decisiones de diseño de seguridad. El código fuente de producción es privado.

Estado: en desarrollo, actualmente en pausa. Lo que se describe abajo corresponde al diseño objetivo, no a un producto lanzado.

English version: README.md

Qué es

CR Protection ayuda a pequeñas empresas (de 5 a 100 trabajadores) a medir y mejorar su nivel de ciberseguridad. Cada organización cliente tiene su propio espacio aislado con evaluaciones, alertas e informes.

Mercado objetivo: pymes del sur de Chile.

Alcance planificado
Evaluación de seguridad: 22 controles (6 críticos, 8 altos, 8 medios) que entregan un puntaje de 0 a 100.
Alertas con seguimiento de resolución por organización.
Informe mensual generado en el servidor y enviado por correo al administrador del cliente.
Registro de auditoría inmutable de las acciones relevantes.
Módulo forense con cadena de custodia para evidencia digital (planificado para una versión posterior).
Diseñado considerando la Ley 21.663 (marco de ciberseguridad) y la Ley 21.459 (delitos informáticos). Es un objetivo de diseño, no una certificación legal.
Stack tecnológico
Frontend: Flutter Web 3.x, Riverpod (estado), GoRouter (navegación)
Backend: Supabase (Auth con PKCE, Row Level Security, Realtime, Storage, Edge Functions en Deno / TypeScript)
Base de datos: PostgreSQL 15
Correo: Resend
CI/CD: GitHub Actions
Destino de despliegue: Netlify o Vercel
Estructura del proyecto
lib/
  core/        supabase, auth, router, theme
  features/    auth, dashboard, clients, assessments, alerts, reports
  shared/      widgets, models

Convenciones: archivos en snake_case, clases en PascalCase, métodos en camelCase.

Decisiones de diseño de seguridad
Aislamiento entre clientes con RLS. Todas las tablas tienen Row Level Security activado y una columna org_id. Las políticas la comparan con la organización del usuario autenticado.
Registro de auditoría solo de inserción. La tabla audit_log acepta únicamente INSERT. Los roles de la aplicación no pueden hacer UPDATE ni DELETE.
Sin secretos en el cliente. El bundle de Flutter Web es público, por eso la configuración se inyecta al compilar con --dart-define y se guarda como secretos de GitHub Actions. La llave service role de Supabase vive solo dentro de las Edge Functions.
PKCE explícito. El tipo de flujo de autenticación se define de forma explícita como PKCE en el punto de entrada de la app.
Integridad de la evidencia (módulo forense). Las tablas de evidencia son inmutables mediante triggers (sin DELETE y sin UPDATE en campos críticos), las marcas de tiempo se asignan en el servidor y las entradas de custodia se agregan con una función SECURITY DEFINER.
Rendimiento de consultas. Índices compuestos alineados con los filtros de RLS, por ejemplo en alerts(org_id, resolved_at).
Ejemplo: aislamiento entre clientes (ilustrativo)
sql
-- Función auxiliar: organización del usuario autenticado
create or replace function public.user_org_id()
returns uuid
language sql
stable
security definer
set search_path = public
as $$
  select org_id from public.profiles where id = auth.uid()
$$;

alter table public.alerts enable row level security;

create policy "alerts_select_own_org" on public.alerts
  for select to authenticated
  using (org_id = public.user_org_id());

create policy "alerts_insert_own_org" on public.alerts
  for insert to authenticated
  with check (org_id = public.user_org_id());

create index alerts_org_resolved_idx on public.alerts (org_id, resolved_at);
Ejemplo: auditoría solo de inserción (ilustrativo)
sql
alter table public.audit_log enable row level security;

create policy "audit_log_insert_own_org" on public.audit_log
  for insert to authenticated
  with check (org_id = public.user_org_id());

create policy "audit_log_select_own_org" on public.audit_log
  for select to authenticated
  using (org_id = public.user_org_id());

-- No existen políticas de UPDATE ni DELETE, así que RLS las deniega.
-- Además se revocan los privilegios como segunda capa.
revoke update, delete on public.audit_log from authenticated, anon;
Flujo del informe mensual
Un job programado (pg_cron) se ejecuta el primer día de cada mes, o un administrador lo dispara para una organización.
Una Edge Function lee las evaluaciones, los controles y las alertas de esa organización.
Construye un informe en HTML y lo guarda en Supabase Storage, en la carpeta de la organización.
Registra el informe y una entrada de auditoría en la base de datos.
Envía el informe por correo al administrador del cliente mediante Resend.
Qué NO está en este repositorio

Código de producción, datos reales, credenciales, precios e información de clientes.

Autor

Felipe Riquelme Ruiz, fundador de CR Technologies, Puerto Montt, Chile. Contacto: fa.riquelmeruiz@gmail.com
