# FlowFin — Backend

## Propósito

Este repositorio es la API REST y capa de integración de **FlowFin**, un asistente de IA de finanzas personales. Su responsabilidad es conectarse a la cuenta de Gmail del usuario, extraer correos de gastos e ingresos, procesarlos con IA para clasificar transacciones, almacenar los datos financieros y exponerlos al frontend.

## Qué hace esta aplicación

FlowFin lee los correos electrónicos del usuario (via Gmail OAuth2) para identificar automáticamente transacciones financieras — gastos e ingresos — usando IA. Con esos datos el usuario puede consultar en lenguaje natural conceptos de su situación financiera y el sistema le responde con la gráfica más adecuada para visualizarlo.

## Stack

- **Framework**: NestJS 11
- **Lenguaje**: TypeScript (modo strict)
- **Testing**: Jest (unit) + Jest e2e
- **Runtime**: Node.js

## Áreas funcionales

Las siguientes son las áreas de dominio que este backend debe cubrir. La arquitectura interna (módulos, servicios, controladores) se irá definiendo a medida que se construya cada área:

- **Autenticación**: Registro/login de usuario y flujo OAuth2 con Gmail para obtener acceso a los correos.
- **Integración de correos**: Lectura de correos de Gmail y extracción del contenido relevante (remitente, monto, fecha, descripción).
- **Procesamiento IA de transacciones**: Clasificación de correos como gasto o ingreso, asignación de categoría, y extracción de datos estructurados usando IA.
- **Almacenamiento financiero**: Persistencia de las transacciones clasificadas y consulta de histórico.
- **Reportes y resúmenes**: Endpoints que agregan los datos financieros para alimentar las gráficas predefinidas del frontend (ingresos totales, gastos totales, por período).
- **Consulta conversacional con IA**: Endpoint que recibe un prompt del usuario sobre un concepto financiero (ej. "¿cuánto gasté en restaurantes este mes?") y devuelve la especificación de la gráfica que la IA determina como más adecuada para responder visualmente la consulta (tipo de gráfica, datos, configuración).

## Convenciones

- Un módulo NestJS por dominio funcional.
- Los servicios contienen la lógica de negocio; los controladores solo orquestan HTTP.
- Toda lógica de negocio no trivial debe tener pruebas unitarias.
- Los módulos de integración externa (Gmail, IA) deben ser intercambiables mediante interfaces.
