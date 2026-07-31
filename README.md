# ⭐ Sistema de Gestión de Reseñas Automáticas

## 📝 Descripción del Proyecto
Este proyecto es un flujo de trabajo desarrollado en n8n diseñado para ayudar a PyMEs y negocios a mejorar su reputación online (Google Reviews, Trustpilot, etc.) de forma 100% automatizada. El sistema detecta cuando un servicio o proyecto ha sido marcado como "Finalizado" en una base de datos de Google Sheets y dispara automáticamente un correo electrónico personalizado al cliente solicitando su calificación.

## 🎥 Demostración en Video
[**Mira la demostración en Loom aquí**](https://www.loom.com/share/99ccc334a158493aa9ba7774aa57e09c)

> **Resumen de la demo:** Funcionamiento del Gestor de Reseñas en vivo. El video muestra cómo, al actualizar la celda de "Estado" a "Finalizado" en Google Sheets, n8n detecta el cambio de forma automática, extrae el correo del cliente de la fila correspondiente y envía un email con opciones para calificar el servicio.

## 📸 Capturas del Proyecto

* ![Workflow de n8n](ReseñasAutomaticas/test_pics/Workflow.png)
* ![Base de Datos en Google Sheets](ReseñasAutomaticas/test_pics/TablaDeClientes.png)
* ![Correo Recibido](ReseñasAutomaticas/test_pics/MailRecibido.png)

## 📂 Estructura del Flujo Lógico
El flujo de trabajo sigue la siguiente secuencia:
**Google Sheets Trigger (Actualización de Fila)** -> **Gmail (Envío de Mensaje con enlaces de calificación)**

## ⚙️ Configuración y Nodos Principales

| Nodo / Aplicación | Función Principal |
| :--- | :--- |
| **Google Sheets (Trigger)** | Escucha los cambios en la hoja de cálculo. Se configura para activarse cuando la columna "Estado" cambia a "Finalizado". |
| **Gmail** | Operación `Send Message`. Envía un correo al cliente utilizando los datos extraídos de la hoja (Nombre y Email), con la plantilla pidiendo una reseña de 5 estrellas o derivando a soporte si hubo un problema. |

## 🔐 Requisitos de Credenciales
Para desplegar este proyecto se deben configurar:
* **Google Sheets OAuth2 API:** Para que n8n pueda leer los cambios de estado en la planilla en tiempo real.
* **Gmail OAuth2 API:** Para autorizar el envío de los correos automáticos en nombre de la empresa.

## 🛠️ Posibles Mejoras (Fase 2)
* Integración con Webhooks: Si el cliente hace clic en "Tuve un problema", en lugar de ir a Google Reviews, se le dirige a un webhook de n8n que abre automáticamente un ticket de soporte.
