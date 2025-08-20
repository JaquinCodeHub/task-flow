# 📋 TaskFlow - Gestión de Tareas en Tableros Kanban

## 📌 Descripción funcional
Aplicación web tipo **Trello** para la **gestión de tareas mediante tableros Kanban**.  

Permite:
- Crear tableros, listas y tarjetas.  
- Mover elementos con **drag & drop**.  
- Colaborar en tiempo real con otros usuarios.  
- Mantener un sistema de autenticación y control de permisos para garantizar la seguridad.  

---

## ✨ Funcionalidades clave
- 🔐 Registro y login de usuarios.  
- 🗂️ Creación de **tableros, listas y tarjetas**.  
- 📝 Edición y eliminación de tarjetas.  
- 🎯 Arrastrar y soltar (**drag & drop**) de tarjetas entre listas.  
- ⚡ Actualizaciones en tiempo real.  
- 👥 Control de permisos por usuario.  

---

## 🛠️ Tecnologías utilizadas

### **Frontend**
- [Vue 3](https://vuejs.org/) + [Vite](https://vitejs.dev/) → Framework rápido y moderno para la UI.  
- [Pinia](https://pinia.vuejs.org/) → Gestión de estado global.  
- [Vue Draggable / Drag & Drop API](https://developer.mozilla.org/en-US/docs/Web/API/HTML_Drag_and_Drop_API) → Interacciones con tarjetas.  
- [TailwindCSS o Vuetify] → Estilos y componentes (según preferencia).  

### **Backend**
- [Spring Boot](https://spring.io/projects/spring-boot) → API REST robusta y escalable.  
- [Spring Security](https://spring.io/projects/spring-security) → Autenticación y autorización.  
- [JWT Auth](https://jwt.io/) → Seguridad basada en tokens.  
- [JPA/Hibernate](https://spring.io/projects/spring-data-jpa) → Acceso a base de datos.  

### **Base de datos**
- [SQLite](https://www.sqlite.org/) (desarrollo) o [PostgreSQL](https://www.postgresql.org/) (producción).  

---

## 📌 Descripción resumida
**TaskFlow** es una aplicación colaborativa de gestión de tareas tipo Trello, que combina **Spring Boot (backend API)** y **Vue 3 con Vite (frontend)** para ofrecer una experiencia rápida, interactiva y en tiempo real con control de usuarios y permisos.  

---
