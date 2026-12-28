# Control de ingreso y egreso de personal con QR

Aplicación web para registrar entradas y salidas de personal mediante credenciales QR, con roles y bitácora de auditoría.

> **Estado:** proyecto propio de aprendizaje, sin uso en producción. Este repositorio presenta el proyecto; el código fuente es privado.

## El problema

Los registros en papel se prestan a errores y duplicados, y no permiten saber con rapidez quién está dentro del lugar.

## La solución

Cada persona tiene un código QR único. Al escanearlo con la cámara, el sistema registra la entrada o la salida y actualiza la lista de personal presente.

## Seguridad y trazabilidad

- **Acceso por roles:** Administrador, Operador y Visualizador.
- **Rutas protegidas:** el panel requiere iniciar sesión.
- **Credenciales renovables:** se puede generar un QR nuevo para una persona.
- **Control de duplicados:** evita registrar dos veces el mismo escaneo.
- **Bitácora de auditoría:** deja constancia de los movimientos.

## Funcionalidades

- Gestión de colaboradores
- Personal presente en tiempo real
- Historial de movimientos y carga manual
- Reportes de asistencia, tardanzas y horas trabajadas
- Exportación a CSV y PDF

## Tecnologías

| Área | Herramientas |
|---|---|
| Aplicación | Next.js, API Routes, React, TypeScript |
| Interfaz | Tailwind CSS, Recharts |
| Códigos QR | html5-qrcode, qrcode |
| Reportes | jsPDF, jsPDF-AutoTable |
| Datos | Almacenamiento local para pruebas, Supabase opcional |

## Qué aprendí

- Generar, leer y renovar credenciales QR
- Proteger rutas y manejar sesiones
- Diseñar permisos y registros de auditoría

## Próximos pasos

- Geolocalización al escanear
- Alertas automáticas
- Módulo de licencias y vacaciones

## Autor

Desarrollo individual de Ricardo Romero · [GitHub](https://github.com/ricarromero) · [LinkedIn](https://linkedin.com/in/ricardo-octavio-romero-896860263)
