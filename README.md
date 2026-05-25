# Sistema de Control de Ingreso y Egreso de Personal con QR

Aplicación web para controlar la asistencia del personal mediante el escaneo de códigos QR dinámicos.

El sistema permite registrar ingresos y egresos, gestionar colaboradores, consultar reportes y administrar credenciales desde un panel web.

> Este repositorio funciona como presentación pública del proyecto.  
> El código fuente completo se mantiene en un repositorio privado por motivos de seguridad, configuración interna y protección del desarrollo.

## 📌 Problema

Muchas empresas, instituciones u obras necesitan controlar la asistencia del personal de manera ordenada, rápida y segura.

Los registros manuales pueden generar errores, duplicaciones, pérdida de información o falta de trazabilidad.

## 💡 Solución

El sistema permite controlar ingresos y egresos mediante códigos QR únicos para cada colaborador.

Cada escaneo registra automáticamente la entrada o salida correspondiente, calcula horarios y centraliza la información en un panel administrativo.

## 🚀 Funcionalidades principales

- Login seguro
- Control de acceso por roles
- Gestión de colaboradores
- Generación de códigos QR únicos
- Regeneración de credenciales
- Escaneo por cámara web
- Registro automático de entrada y salida
- Prevención de escaneos duplicados
- Dashboard con métricas de asistencia
- Vista de personal presente en tiempo real
- Historial de movimientos
- Reportes de asistencia, tardanzas y horas trabajadas
- Exportación a CSV/PDF
- Carga manual administrativa
- Bitácora de auditoría

## 🛠️ Stack tecnológico

- Next.js
- React
- TypeScript
- Tailwind CSS
- API Routes de Next.js
- Supabase
- Recharts
- html5-qrcode
- qrcode
- jsPDF
- jsPDF-AutoTable

## 👥 Roles del sistema

- Administrador
- Operador
- Visualizador

Cada rol accede únicamente a las funciones necesarias para su tarea.

## 🧱 Arquitectura general

El sistema utiliza Next.js como framework principal, combinando frontend y backend dentro del mismo proyecto.

Cuenta con:

- Rutas privadas
- Middleware de protección
- API Routes para la lógica backend
- Persistencia local para pruebas
- Integración opcional con Supabase para producción
- Panel administrativo responsive

## 📸 Capturas

Próximamente se agregarán capturas del sistema.

## 📚 Aprendizajes

Durante el desarrollo de este proyecto trabajé en:

- Control de asistencia
- Generación y lectura de códigos QR
- Manejo de roles y permisos
- Diseño de dashboards
- Reportes y exportaciones
- Seguridad básica de sesiones
- Organización de un sistema web completo con Next.js

## 🔒 Estado del código

El código fuente completo se mantiene en un repositorio privado.

Este repositorio público tiene como objetivo presentar el proyecto, su arquitectura, funcionalidades y alcance técnico.

## 🔮 Mejoras futuras

- Geolocalización al momento del escaneo
- Reconocimiento facial como respaldo
- Alertas automáticas por WhatsApp o Telegram
- Módulo de licencias y vacaciones
