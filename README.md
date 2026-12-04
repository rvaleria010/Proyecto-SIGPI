# SIGPI

Sistema Inteligente para la Gestión y Priorización de Incidencias de Soporte Técnico.

SIGPI está organizado como un monorepo con un backend FastAPI y un frontend React. El backend concentra las reglas de negocio, persistencia y API; el frontend consume esos contratos para presentar la operación institucional.


**NOTA**

Este repositorio es un fork cuyo repositorio original fue creado por y a quiénes corresponden todos los derechos:
- Jesús Iniesta Valverde
- Emmanuel Bernal
- Haide Sánchez
- Laura Rodríguez

Consúltese en: https://github.com/Jesus-Iniesta/sigpi


## Stack

- **Backend:** Python 3.14, FastAPI, SQLAlchemy, Alembic y PostgreSQL.
- **Frontend:** React, TypeScript estricto, Vite, React Router y TanStack Query.
- **UI y calidad:** Tailwind CSS compatible con shadcn/ui, ESLint y Prettier.
- **Gestor frontend:** pnpm `12.5.1`.


# Proyecto-Escolar

## Especificaciones de lo que se desea desarrollar:

Sistema web para registrar, clasificar, priorizar y dar seguimiento a incidencias de soporte técnico del DTIC para la facultad de ingeniería. Proyecto escolar.

- Autenticación y roles: Login local para correos con terminación uaemex.mx. Roles con permisos (administrador, jefe de servicio, técnico, clasificador, auditor, solicitante). 
- Alta de solicitudes: Formulario del solicitante y registro asistido del técnico por teléfono o presencial (portal).
- Prioridad: Se calcula con la matriz urgencia x impacto (de la prioridad 1 a la 4).
- Clasificación automática: Propone categoría, urgencia e impacto por palabras clave y Naive Bayes en Python puro. Con confianza menos a 0.75 la solicitud va a la cola de revisión humana y cada corrección se guarda como ejemplo.
- Seguimiento: Bitácora, diagnóstico, iniciar, resolver y confirmar.
- Avisos: Notificaciones dentro de la app. 
- Administración y auditoria: Gestión de usuarios y bitácora de auditoría inmutable (triggers que bloquean cambios). 


## Como correrlo 
1.  Descargue el proyecto como .zip
2.  Descomprima el .zip
3.	Ubíquese en la raíz del proyecto
4.	Corra en una máquina Linux 
  
  Nota: esto puede tardar un poco, pero funciona

        docker compose up --build -d
               
        docker compose exec backend alembic upgrade head
        
        docker compose exec backend python -m app.seeds all

5. La aplicación queda disponible en http://localhost:5173
6.	Ingrese con el usuario dado en el correo 





## -------------------------------------------------
## -------------------------------------------------
## -------------------------------------------------

## Alternativa
Si no funciona siga los pasos del archivo PRUEBA--.txt 

