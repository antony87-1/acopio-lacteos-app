# QoriMilk

> Control del acopio de leche desde la entrega del productor hasta la recepción en planta.

## Problema que resuelve

La empresa trabaja con productores locales y actualmente parte de la información del acopio se registra de forma manual o se encuentra dispersa. Esto dificulta controlar las entregas, las cantidades recolectadas, las rutas, las incidencias y los datos de cada productor.

QoriMilk propone centralizar la información y dar trazabilidad a la leche recolectada en campo, trasladada y finalmente recibida en planta. También busca facilitar el seguimiento administrativo y la detección de diferencias entre el volumen recogido y el volumen recibido.

## Público objetivo

- **Personal de acopio:** registra las entregas realizadas por los productores durante la ruta.
- **Transportistas o responsables de ruta:** consultan recorridos y reportan incidencias durante el traslado.
- **Personal de recepción de planta:** registra la cantidad recibida y realiza el control de llegada.
- **Administración o supervisión:** mantiene la información de productores y consulta el historial del proceso.

> Los usuarios y permisos exactos son una propuesta inicial y deben validarse con la empresa.

## Flujo principal

1. Registrar o seleccionar al productor.
2. Registrar el acopio en campo y la cantidad entregada.
3. Asociar el acopio con una ruta y su traslado.
4. Registrar incidencias, si las hubiera.
5. Registrar la recepción en planta.
6. Comparar la cantidad recolectada con la recibida y señalar diferencias.

## Funcionalidades previstas para el MVP

- Inicio de sesión y acceso según rol.
- CRUD de productores.
- Registro y consulta de rutas de recolección.
- Registro de acopios y cantidades entregadas.
- Registro de incidencias con descripción, ubicación y evidencia fotográfica.
- Registro de la recepción y el control en planta.
- Conciliación entre litros recolectados y litros recibidos.
- Consulta de historial y filtros por fecha, productor, ruta y estado.
- Trabajo sin conexión durante la recolección y sincronización posterior.

## Entidad principal del CRUD

### Acopio

| Atributo | Descripción |
|---|---|
| `id` | Identificador único |
| `productorId` | Productor que realiza la entrega |
| `rutaId` | Ruta de recolección asociada |
| `fechaHora` | Momento del registro |
| `cantidadLitros` | Volumen declarado o medido en campo |
| `ubicacion` | Coordenadas del punto de recolección |
| `estado` | Pendiente, en traslado, recibido u observado |
| `observaciones` | Comentarios adicionales |
| `sincronizado` | Indica si el registro local llegó al servidor |

Entidades relacionadas: **Productor**, **Ruta**, **Incidencia**, **Recepción** y **Usuario**.

## Capacidades nativas previstas

- Geolocalización para identificar el punto de acopio y apoyar el seguimiento de rutas.
- Cámara para adjuntar evidencias a las incidencias.
- Almacenamiento local para operar con conectividad limitada.
- Detección de red y sincronización de registros pendientes.
- Notificaciones para incidencias, entregas pendientes o diferencias de cantidad.

## Equipo

| Integrante | Código | Rol semana 1 |
|---|---|---|
| `Condori Valeriano Antony ` | `202411735` | Coordinación |
| `Condori Valeriano Antony` | `202414030` | Lógica y datos |
| `Huanca Cruz Diana Vanessa` | `202413543` | UI |
| `Perez Foraquita Yanil ` | `202411734` | QA y documentación |

## Tecnologías

- Kotlin Multiplatform.
- Compose Multiplatform.
- Objetivos iniciales: Android y Desktop.
- iOS preparado en la arquitectura; su compilación requiere macOS y Xcode.

## Estado actual

El repositorio se encuentra en la etapa de definición y documentación. Todavía no contiene el proyecto base ni código de la aplicación.

## Pendiente de validación con la empresa

- Roles reales y permisos de cada tipo de usuario.
- Datos obligatorios de productores, rutas, acopios y recepciones.
- Método utilizado para medir la leche y unidad oficial de registro.
- Controles de calidad efectuados en campo y en planta.
- Tolerancia permitida entre la cantidad recolectada y la recibida.
- Flujo de aprobación o atención de incidencias.
- Reglas administrativas, reportes y posible cálculo de pagos.
- Disponibilidad de un servidor o API para la sincronización.
