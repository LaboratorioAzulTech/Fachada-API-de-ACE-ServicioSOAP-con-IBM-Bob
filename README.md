# IBM Bob + IBM App Connect Enterprise
## Creating a REST Facade for an Existing SOAP Service | Creación de una Fachada REST para un Servicio SOAP Existente

---

## Overview | Descripción General


This repository contains the resources used in a demonstration of how **IBM Bob** can extend an existing IBM App Connect Enterprise (ACE) solution by creating a REST API facade for an existing SOAP service.

The scenario starts with an existing integration flow that exposes a service through SOAP. IBM Bob analyzes the current implementation and generates a second integration flow that exposes the same business functionality through a REST API.

This approach allows REST consumers to access existing SOAP-based services without requiring changes to the original SOAP implementation.


Este repositorio contiene los recursos utilizados en una demostración de cómo **IBM Bob** puede extender una solución existente de IBM App Connect Enterprise (ACE), creando una fachada REST para un servicio SOAP.

El escenario parte de un flujo de integración existente que expone un servicio mediante SOAP. IBM Bob analiza la implementación actual y genera un segundo flujo de integración que permite exponer la misma funcionalidad de negocio mediante un API REST.

Este enfoque permite que consumidores REST accedan a servicios existentes basados en SOAP sin necesidad de modificar la implementación SOAP original.

---

## 🎥 Video Demonstration | Video Demostrativo


Watch the demonstration to see how IBM Bob analyzes an existing SOAP service and creates a new REST facade using IBM App Connect Enterprise.


En el video se muestra cómo IBM Bob analiza un servicio SOAP existente y crea una nueva fachada REST utilizando IBM App Connect Enterprise.

[▶ Ver el video](ADD_VIDEO_LINK)

---

## 🎯 Lab Objective | Objetivo del Laboratorio


Create a REST facade for an existing SOAP-based integration service using IBM Bob.

The objective is to demonstrate how AI-assisted development can reuse existing integration capabilities and expose them through a different communication protocol, allowing REST clients to consume functionality originally designed for SOAP.


Crear una fachada REST para un servicio de integración SOAP existente utilizando IBM Bob.

El objetivo es demostrar cómo el desarrollo asistido por inteligencia artificial puede reutilizar capacidades de integración existentes y exponerlas mediante un protocolo de comunicación diferente, permitiendo que clientes REST consuman funcionalidades originalmente diseñadas para SOAP.

---

## 🔎 Demonstration Scenario | Escenario de Demostración

**English**

The demonstration follows this architecture:

1. An existing ACE flow exposes a business service through SOAP.
2. IBM Bob analyzes the existing SOAP implementation and its interface.
3. Bob generates a second integration flow that exposes a REST API.
4. The REST facade invokes the existing SOAP-based functionality.
5. The facade handles the necessary request and response transformations.
6. REST clients consume the service through an HTTP endpoint.

**Español**

La demostración contempla la siguiente arquitectura:

1. Un flujo existente de ACE expone un servicio de negocio mediante SOAP.
2. IBM Bob analiza la implementación SOAP existente y su interfaz.
3. Bob genera un segundo flujo de integración que expone un API REST.
4. La fachada REST invoca la funcionalidad existente basada en SOAP.
5. La fachada realiza las transformaciones necesarias de solicitud y respuesta.
6. Los consumidores REST acceden al servicio mediante un endpoint HTTP.

---

## Solution Architecture | Arquitectura de la Solución

The solution introduces a REST facade without replacing the original SOAP service.

**Communication flow:**

REST Client → REST API Facade (ACE) → Existing SOAP Service (ACE) → Backend System

The REST facade acts as an intermediary between REST consumers and the existing SOAP service. It provides a REST interface while reusing the original business functionality.


La solución incorpora una fachada REST sin reemplazar el servicio SOAP original.

**Flujo de comunicación:**

Cliente REST → Fachada API REST (ACE) → Servicio SOAP Existente (ACE) → Sistema Backend

La fachada REST funciona como intermediario entre los consumidores REST y el servicio SOAP existente. Proporciona una interfaz REST mientras reutiliza la funcionalidad de negocio original.

---

##  Demonstration Steps | Pasos de la Demostración


1. Open the existing IBM ACE project containing the SOAP integration flow.
2. Provide IBM Bob with the existing project and the REST facade requirements.
3. Ask Bob to analyze the SOAP interface and existing processing logic.
4. Request the creation of a new REST API integration flow.
5. Review the generated REST API, flow structure, and service invocation.
6. Import or refresh the generated resources in IBM App Connect Toolkit.
7. Verify compilation and deploy the application to an Integration Server.
8. Test the original SOAP service and the new REST facade.
9. Compare the results to verify that both interfaces provide the expected business functionality.

---

1. Abrir el proyecto existente de IBM ACE que contiene el flujo de integración SOAP.
2. Proporcionar a IBM Bob el proyecto existente y los requerimientos de la fachada REST.
3. Solicitar a Bob que analice la interfaz SOAP y la lógica de procesamiento existente.
4. Solicitar la creación de un nuevo flujo de integración con un API REST.
5. Revisar el API REST generado, la estructura del flujo y la invocación del servicio.
6. Importar o actualizar los recursos generados en IBM App Connect Toolkit.
7. Verificar la compilación y desplegar la aplicación en un Integration Server.
8. Probar el servicio SOAP original y la nueva fachada REST.
9. Comparar los resultados para verificar que ambas interfaces proporcionen la funcionalidad de negocio esperada.

---

## 🧠 Technologies and Tools | Tecnologías y Herramientas


- **IBM Bob:** AI-assisted development environment.
- **IBM App Connect Enterprise:** Enterprise integration platform.
- **SOAP Web Services:** Existing service interface.
- **REST API:** New interface exposed by the facade.
- **IBM App Connect Toolkit:** Project review, compilation, and deployment.
- **Integration Server:** Runtime environment.
- **Postman:** REST and SOAP service testing, when applicable.

---

- **IBM Bob:** Entorno de desarrollo asistido por inteligencia artificial.
- **IBM App Connect Enterprise:** Plataforma de integración empresarial.
- **Servicios Web SOAP:** Interfaz del servicio existente.
- **API REST:** Nueva interfaz expuesta por la fachada.
- **IBM App Connect Toolkit:** Revisión, compilación y despliegue del proyecto.
- **Integration Server:** Entorno de ejecución.
- **Postman:** Pruebas de los servicios REST y SOAP, cuando corresponda.

---
---

**IBM Bob + IBM App Connect Enterprise | AI-Assisted Integration Development | Desarrollo de Integraciones Asistido por IA**
