<div align="center">
  <img width="100%" src="https://capsule-render.vercel.app/api?type=soft&color=0:0d1b2a,100:1b3a6b&height=175&section=header&text=Hern%C3%A1n%20Ezequiel%20Zapata&fontSize=40&fontColor=ffffff&fontAlignY=42&desc=Full-Stack%20Developer&descAlignY=68&descSize=19" alt="Banner Hernán Ezequiel Zapata" />
</div>

<p align="center">
  <code>Angular</code> • <code>TypeScript</code> • <code>NestJS</code> • <code>Node.js</code> • <code>MongoDB</code> • <code>PostgreSQL</code>
</p>

<div align="center">
  <a href="https://www.linkedin.com/in/ezequiel-zapata-b09898426/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="ezequielzapata71@gmail.com">
    <img src="https://img.shields.io/badge/Email-24292F?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</div>

---

## Stack Tecnológico

**Frontend & Mobile**

![Angular](https://img.shields.io/badge/Angular-DD0031?style=for-the-badge&logo=angular&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Ionic](https://img.shields.io/badge/Ionic-3880FF?style=for-the-badge&logo=ionic&logoColor=white)
![Capacitor](https://img.shields.io/badge/Capacitor-119EFF?style=for-the-badge&logo=capacitor&logoColor=white)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css&logoColor=white)
![PWA](https://img.shields.io/badge/PWA-5A0FC8?style=for-the-badge&logo=pwa&logoColor=white)
![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white)

**Backend & APIs**

![NestJS](https://img.shields.io/badge/NestJS-E0234E?style=for-the-badge&logo=nestjs&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-339933?style=for-the-badge&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-000000?style=for-the-badge&logo=express&logoColor=white)
![JWT](https://img.shields.io/badge/JWT-000000?style=for-the-badge&logo=jsonwebtokens&logoColor=white)

**Bases de Datos & Cloud**

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=for-the-badge&logo=mongodb&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Cloudinary](https://img.shields.io/badge/Cloudinary-3448C5?style=for-the-badge&logo=cloudinary&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)

**Datos, Otros Lenguajes & Herramientas**

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![Scikit-Learn](https://img.shields.io/badge/Scikit--Learn-F7931E?style=for-the-badge&logo=scikitlearn&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=for-the-badge&logo=postman&logoColor=white)

---

## Proyectos Destacados

### [ChatFlow — Red Social Full-Stack](https://github.com/Ezequielzap/chatflow-red-social) · [Demo en vivo](https://chatflow-red-social.vercel.app/)
Aplicación web progresiva (**PWA**) de red social desplegada en producción (Vercel + Render).
- **Backend (NestJS + MongoDB Atlas):** API REST modular, autenticación stateless con JWT (`JwtAuthGuard`, `AdminGuard`, decorador `@UsuarioActual`), carga de imágenes por streams en Cloudinary con rollback, baja lógica y 3 **Aggregation Pipelines** para métricas por rango de fechas.
- **Frontend (Angular + Signals):** Reactividad con Signals, interceptor HTTP (`Bearer token`), control de expiración/refresco de sesión, pipes y directivas personalizadas (estructurales y de atributo) y dashboard analítico con **Chart.js**.

### [CineFlow — Sistema de Gestión y Venta de Cine](https://github.com/Ezequielzap/cineflow-app) · [Demo en vivo](https://cineflow-app.vercel.app/)
Plataforma integral de boletería, confitería y administración de complejos cinematográficos.
- **Tiempo Real y Concurrencia:** Mapa interactivo de 20 filas (estándar, accesible y VIP) sincronizado en vivo con **Supabase Realtime (PostgreSQL)**, algoritmo anti-butacas huérfanas y buffer automático de 30 minutos de limpieza entre funciones.
- **Ticketing y Operación:** Emisión automática de comprobantes en **PDF con código QR** (`jsPDF` + `qrcode`), terminal de empleado con escáner QR por cámara (`html5-qrcode`), reportes exportables a PDF/Excel (BOM UTF-8) y pruebas unitarias con **Vitest**.

### [Futbol Heritage — Tienda Online Full-Stack](https://github.com/Ezequielzap/futbol-heritage)
Aplicación e-commerce cliente-servidor desarrollada de forma colaborativa sobre base de datos relacional **MySQL**.
- **Backend (Node.js + Express 5 + EJS):** Arquitectura MVC, pool de conexiones con `mysql2/promise`, autenticación con `bcrypt` y `express-session`, API REST (`/api/products`, `/api/users`, `/api/sales`) y panel administrativo renderizado en servidor (`/dashboard`).

### ATAE — Aplicación Móvil de Restaurante *(Proyecto en equipo)*
App móvil híbrida para Android orientada a la operación integral de un restaurante multi-rol (clientes, mozos, cocina, barra y administración).
- **Stack Mobile:** Construida con **Ionic 9, Angular y Capacitor 8**, integrando cámara nativa y escáner QR (**MLKit**) para gestión de mesas, flujo de pedidos en tiempo real sobre **Supabase** y gráficos de métricas con Chart.js.

---

## Sobre mí

- **Técnico Universitario en Programación** — Universidad Tecnológica Nacional (UTN), Facultad Regional Avellaneda. Egresado en 2026 *(título en trámite)*.
- Desarrollo aplicaciones web y móviles completas, desde el modelado de datos hasta el despliegue en producción: **Angular + TypeScript** (e **Ionic**) en el frontend, y **NestJS + MongoDB**, **Node.js + Express + MySQL** o **Supabase (PostgreSQL)** en el backend.
- Experiencia práctica en **APIs REST, autenticación JWT (Guards e Interceptors), Aggregation Pipelines, Row Level Security, Realtime, PWAs, generación/escaneo de QR y pruebas unitarias con Vitest**.
- Trabajo colaborativo con **Git y GitHub** (ramas por sprint/funcionalidad, Pull Requests y entregas iterativas) y base sólida en **Python (análisis de datos), Java (POO) y patrones de diseño**.
- **Abierto a oportunidades** como Desarrollador Full-Stack, Backend o Frontend Junior.

---

## Contacto

<p>
  <a href="https://www.linkedin.com/in/ezequiel-zapata-b09898426/" target="_blank">
    <img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" />
  </a>
  <a href="ezequielzapata71@gmail.com">
    <img src="https://img.shields.io/badge/Email-24292F?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" />
  </a>
</p>
