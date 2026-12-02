# Registro de Excepciones
| ID | Fecha | Vulnerabilidad | Justificacion |  Riesgo Aceptado | Control Compensatorio | Expiracion | Aprobado por |
| EXC-001 | 2026-10-23 | VULN-002: Falta de parche en Kernel Linux Mint | Actualizar el Kernel rompe el agente de Wazuh. | Bajo | Monitoreo activo con Wazuh (regla 5710) | auditoria semanal con Lynis. | 2027-01-23 | Admin / CISO | EXC-002 | 2026-11-01 | Nessus Essentials: limite de 16 IPs | Licencia gratuita es suficiente para el laboratorio | Bajo | Escaneos manuales programados cada 7 dias | 2026-12-31 | Analista SOC | 

# Plan de Continuidad del Negocio BCP

## 1. Escenario de Desastre
Caida del servidor Ubuntu BLue (donde corre Docker con Wazuh, Nessus y Keycloak)

## 2. Tiempos de Recuperacion
- **RTO (Tiempo de Recuperacion):** 2 horas (tiempo estimado para restaurar snapshots y levantar contenedores)
- **RPO (Perdida de Datos):** 1 hora (frecuencia de los respaldos de los volumenes de Docker)

## 3. Procedimiento de Recuperacion
- Restaurar la VM Ubuntu Blue desde el snapshot mas reciente de VirtualBox.
- Ejecutar `docker compose up -d` en `~/wazuh-docker/single-node`.
- Verificar que los volumenes(`~/keycloak-data`, `~/wazuh-docker/...`) esten montados
- Validar que el agente de Linux Mint vuelva a conectar.

## 4. Prueba de Continuidad
- **Fecha:** 2026-11-15
- **Prueba realizada:** Se detuvo el contenedor de Wazuh (`docker stop`) y se volvio a iniciar (`docker start`)
- **Resultado:** Exitoso. Los agentes reconectaron automaticamente y las alertas historicas se mantuvieron
- **Proxima prueba:** 2026-12-15

# Evaluacion de Terceros

| ID | Proveedor | Servicio | Criticidad | Evaluacion de Seguridad | Riesgo | Estado |
| TERC-001 | Tenable (Nessus) | Escaner de vulnerabilidades | Alta | Empresa lider. Licencia gratuita con limite de 16 IPs y plugins con retraso de 30 dias | Bajo | Aprobado |
| TERC-002 | Girhub | Repositorio de codigo | Media | Plataforma segura. Se usa licencia MIT y no se suben credenciales reales `.gitignore` | Bajo | Aprobado |
| TERC-003 | Docker Hub | Repositorio de imagenes | Alta | Imagenes oficiales verificadas (Wazuh, keycloak, Nessus). Se usa la etiqueta `latest` con precaucion | Medio | Aprobado con monitoreo |
