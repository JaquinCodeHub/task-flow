# 🛣️ Mapa de rutas Backend API REST - Aplicación Kanban tipo Trello

> **Comentarios:**  
> - API RESTful para aplicación Kanban tipo Trello con colaboración en tiempo real.
> - Arquitectura basada en microservicios con autenticación JWT y WebSockets.
> - Soporte para drag & drop, notificaciones push y sincronización en tiempo real.
> - Implementa CORS, rate limiting, validación de entrada y audit trail.

---

## Configuración Base de la API

```yaml
Base URL: https://api.kanban-app.com/v1
Content-Type: application/json
Authorization: Bearer {jwt_token}
WebSocket URL: wss://api.kanban-app.com/ws
Rate Limiting: 1000 requests/hour per user
```

---

## Autenticación y Gestión de Usuarios

### Registro y Login

| Método | Endpoint                      | Descripción                                  | Autenticación | Rate Limit    |
|--------|-------------------------------|----------------------------------------------|---------------|---------------|
| POST   | `/auth/register`              | Registro de nuevo usuario                    | ❌ Público    | 10/hour       |
| POST   | `/auth/login`                 | Inicio de sesión con email/password         | ❌ Público    | 20/hour       |
| POST   | `/auth/logout`                | Cerrar sesión (invalidar token)             | ✅ JWT        | 100/hour      |
| POST   | `/auth/refresh`               | Renovar access token con refresh token      | ❌ Público    | 50/hour       |
| POST   | `/auth/forgot-password`       | Solicitar reset de contraseña               | ❌ Público    | 5/hour        |
| POST   | `/auth/reset-password`        | Restablecer contraseña con token            | ❌ Público    | 10/hour       |
| POST   | `/auth/verify-email`          | Verificar email con token de verificación   | ❌ Público    | 10/hour       |
| POST   | `/auth/resend-verification`   | Reenviar email de verificación              | ❌ Público    | 3/hour        |

#### Ejemplos de Request/Response:

**POST /auth/register**
```json
// Request
{
  "email": "user@example.com",
  "password": "SecureP@ss123",
  "username": "johndoe",
  "fullName": "John Doe"
}

// Response 201
{
  "success": true,
  "message": "Usuario registrado exitosamente. Verifica tu email.",
  "data": {
    "userId": "550e8400-e29b-41d4-a716-446655440000",
    "email": "user@example.com",
    "username": "johndoe",
    "emailVerified": false
  }
}
```

**POST /auth/login**
```json
// Request
{
  "email": "user@example.com",
  "password": "SecureP@ss123",
  "rememberMe": true
}

// Response 200
{
  "success": true,
  "data": {
    "accessToken": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...",
    "refreshToken": "550e8400-e29b-41d4-a716-446655440000",
    "expiresIn": 3600,
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440000",
      "email": "user@example.com",
      "username": "johndoe",
      "fullName": "John Doe",
      "avatarUrl": "https://cdn.kanban-app.com/avatars/johndoe.jpg",
      "emailVerified": true,
      "lastSeenAt": "2025-08-26T01:02:55Z"
    }
  }
}
```

### Gestión de Perfil de Usuario

| Método | Endpoint                      | Descripción                                  | Autenticación | Permisos      |
|--------|-------------------------------|----------------------------------------------|---------------|---------------|
| GET    | `/users/me`                   | Obtener perfil del usuario actual           | ✅ JWT        | Own Profile   |
| PUT    | `/users/me`                   | Actualizar perfil del usuario actual        | ✅ JWT        | Own Profile   |
| PUT    | `/users/me/password`          | Cambiar contraseña del usuario              | ✅ JWT        | Own Profile   |
| POST   | `/users/me/avatar`            | Subir nueva foto de perfil                   | ✅ JWT        | Own Profile   |
| DELETE | `/users/me/avatar`            | Eliminar foto de perfil actual              | ✅ JWT        | Own Profile   |
| GET    | `/users/me/preferences`       | Obtener preferencias del usuario            | ✅ JWT        | Own Profile   |
| PUT    | `/users/me/preferences`       | Actualizar preferencias del usuario         | ✅ JWT        | Own Profile   |
| GET    | `/users/me/notifications`     | Obtener notificaciones del usuario          | ✅ JWT        | Own Profile   |
| PUT    | `/users/me/notifications/{id}/read` | Marcar notificación como leída        | ✅ JWT        | Own Profile   |
| GET    | `/users/search`               | Buscar usuarios para invitaciones           | ✅ JWT        | Any User      |
| GET    | `/users/{userId}`             | Obtener perfil público de usuario           | ✅ JWT        | Any User      |

---

## Gestión de Workspaces

| Método | Endpoint                              | Descripción                                  | Autenticación | Permisos           |
|--------|---------------------------------------|----------------------------------------------|---------------|--------------------|
| GET    | `/workspaces`                         | Listar workspaces del usuario               | ✅ JWT        | Member             |
| POST   | `/workspaces`                         | Crear nuevo workspace                        | ✅ JWT        | Any User           |
| GET    | `/workspaces/{workspaceId}`           | Obtener detalles del workspace              | ✅ JWT        | Member             |
| PUT    | `/workspaces/{workspaceId}`           | Actualizar workspace                         | ✅ JWT        | Admin/Owner        |
| DELETE | `/workspaces/{workspaceId}`           | Eliminar workspace                           | ✅ JWT        | Owner              |
| GET    | `/workspaces/{workspaceId}/members`   | Listar miembros del workspace               | ✅ JWT        | Member             |
| POST   | `/workspaces/{workspaceId}/members`   | Invitar miembro al workspace                | ✅ JWT        | Admin/Owner        |
| PUT    | `/workspaces/{workspaceId}/members/{userId}` | Actualizar rol de miembro            | ✅ JWT        | Admin/Owner        |
| DELETE | `/workspaces/{workspaceId}/members/{userId}` | Remover miembro del workspace        | ✅ JWT        | Admin/Owner        |
| GET    | `/workspaces/{workspaceId}/boards`    | Listar tableros del workspace               | ✅ JWT        | Member             |

#### Ejemplo de Request/Response:

**POST /workspaces**
```json
// Request
{
  "name": "Proyecto Alpha",
  "description": "Workspace para el desarrollo del proyecto Alpha",
  "visibility": "private",
  "color": "#4A90E2",
  "icon": "briefcase"
}

// Response 201
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Proyecto Alpha",
    "description": "Workspace para el desarrollo del proyecto Alpha",
    "slug": "proyecto-alpha",
    "color": "#4A90E2",
    "icon": "briefcase",
    "visibility": "private",
    "ownerId": "550e8400-e29b-41d4-a716-446655440001",
    "createdAt": "2025-08-26T01:02:55Z",
    "updatedAt": "2025-08-26T01:02:55Z"
  }
}
```

---

## Gestión de Tableros (Boards)

| Método | Endpoint                              | Descripción                                  | Autenticación | Permisos           |
|--------|---------------------------------------|----------------------------------------------|---------------|--------------------|
| GET    | `/boards`                             | Listar tableros del usuario                 | ✅ JWT        | Member             |
| POST   | `/boards`                             | Crear nuevo tablero                          | ✅ JWT        | Workspace Member   |
| GET    | `/boards/{boardId}`                   | Obtener tablero completo con listas/tarjetas| ✅ JWT        | Board Member       |
| PUT    | `/boards/{boardId}`                   | Actualizar tablero                           | ✅ JWT        | Board Admin        |
| DELETE | `/boards/{boardId}`                   | Eliminar tablero                             | ✅ JWT        | Board Owner        |
| POST   | `/boards/{boardId}/close`             | Cerrar tablero                               | ✅ JWT        | Board Admin        |
| POST   | `/boards/{boardId}/reopen`            | Reabrir tablero                              | ✅ JWT        | Board Admin        |
| PUT    | `/boards/{boardId}/star`              | Marcar tablero como favorito                | ✅ JWT        | Board Member       |
| DELETE | `/boards/{boardId}/star`              | Desmarcar tablero como favorito             | ✅ JWT        | Board Member       |
| GET    | `/boards/{boardId}/members`           | Listar miembros del tablero                 | ✅ JWT        | Board Member       |
| POST   | `/boards/{boardId}/members`           | Invitar miembro al tablero                  | ✅ JWT        | Board Admin        |
| PUT    | `/boards/{boardId}/members/{userId}`  | Actualizar rol de miembro                   | ✅ JWT        | Board Admin        |
| DELETE | `/boards/{boardId}/members/{userId}`  | Remover miembro del tablero                 | ✅ JWT        | Board Admin        |
| GET    | `/boards/{boardId}/activity`          | Obtener actividad del tablero               | ✅ JWT        | Board Member       |
| GET    | `/boards/{boardId}/labels`            | Obtener etiquetas del tablero               | ✅ JWT        | Board Member       |
| POST   | `/boards/{boardId}/labels`            | Crear etiqueta en tablero                   | ✅ JWT        | Board Member       |
| PUT    | `/boards/{boardId}/labels/{labelId}`  | Actualizar etiqueta                         | ✅ JWT        | Board Member       |
| DELETE | `/boards/{boardId}/labels/{labelId}`  | Eliminar etiqueta                           | ✅ JWT        | Board Member       |

#### Ejemplo de Request/Response:

**GET /boards/{boardId}**
```json
// Response 200
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440000",
    "name": "Desarrollo Frontend",
    "description": "Tablero para tareas de desarrollo frontend",
    "slug": "desarrollo-frontend",
    "backgroundColor": "#4A90E2",
    "backgroundImage": null,
    "visibility": "workspace",
    "isStarred": true,
    "isClosed": false,
    "allowComments": true,
    "workspaceId": "550e8400-e29b-41d4-a716-446655440001",
    "createdAt": "2025-08-26T01:02:55Z",
    "lastActivityAt": "2025-08-26T01:02:55Z",
    "currentUserPermissions": {
      "canEdit": true,
      "canDelete": false,
      "canInviteMembers": true,
      "canManageLabels": true
    },
    "lists": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440002",
        "name": "Por Hacer",
        "color": "#DDD",
        "position": 65536,
        "isArchived": false,
        "cardCount": 5
      }
    ],
    "members": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440003",
        "userId": "550e8400-e29b-41d4-a716-446655440004",
        "role": "admin",
        "user": {
          "id": "550e8400-e29b-41d4-a716-446655440004",
          "username": "johndoe",
          "fullName": "John Doe",
          "avatarUrl": "https://cdn.kanban-app.com/avatars/johndoe.jpg"
        },
        "joinedAt": "2025-08-26T01:02:55Z"
      }
    ],
    "labels": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440005",
        "name": "Urgente",
        "color": "#F87171"
      }
    ]
  }
}
```

---

## Gestión de Listas (Lists)

| Método | Endpoint                              | Descripción                                  | Autenticación | Permisos           |
|--------|---------------------------------------|----------------------------------------------|---------------|--------------------|
| POST   | `/boards/{boardId}/lists`             | Crear nueva lista en tablero                 | ✅ JWT        | Board Member       |
| GET    | `/lists/{listId}`                     | Obtener detalles de lista                    | ✅ JWT        | Board Member       |
| PUT    | `/lists/{listId}`                     | Actualizar lista                             | ✅ JWT        | Board Member       |
| DELETE | `/lists/{listId}`                     | Eliminar lista                               | ✅ JWT        | Board Member       |
| POST   | `/lists/{listId}/archive`             | Archivar lista                               | ✅ JWT        | Board Member       |
| POST   | `/lists/{listId}/restore`             | Restaurar lista archivada                    | ✅ JWT        | Board Member       |
| PUT    | `/boards/{boardId}/lists/reorder`     | Reordenar listas en tablero                  | ✅ JWT        | Board Member       |
| GET    | `/lists/{listId}/cards`               | Obtener tarjetas de lista                    | ✅ JWT        | Board Member       |
| POST   | `/lists/{listId}/cards`               | Crear tarjeta en lista                       | ✅ JWT        | Board Member       |

#### Ejemplo de Request/Response:

**POST /boards/{boardId}/lists**
```json
// Request
{
  "name": "En Progreso",
  "color": "#F59E0B",
  "position": 131072
}

// Response 201
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440006",
    "name": "En Progreso",
    "color": "#F59E0B",
    "boardId": "550e8400-e29b-41d4-a716-446655440000",
    "position": 131072,
    "isArchived": false,
    "cardCount": 0,
    "createdAt": "2025-08-26T01:02:55Z"
  }
}
```

---

## Gestión de Tarjetas (Cards)

| Método | Endpoint                              | Descripción                                  | Autenticación | Permisos           |
|--------|---------------------------------------|----------------------------------------------|---------------|--------------------|
| POST   | `/lists/{listId}/cards`               | Crear nueva tarjeta en lista                 | ✅ JWT        | Board Member       |
| GET    | `/cards/{cardId}`                     | Obtener detalles completos de tarjeta       | ✅ JWT        | Board Member       |
| PUT    | `/cards/{cardId}`                     | Actualizar tarjeta                           | ✅ JWT        | Board Member       |
| DELETE | `/cards/{cardId}`                     | Eliminar tarjeta                             | ✅ JWT        | Board Member       |
| POST   | `/cards/{cardId}/archive`             | Archivar tarjeta                             | ✅ JWT        | Board Member       |
| POST   | `/cards/{cardId}/restore`             | Restaurar tarjeta archivada                  | ✅ JWT        | Board Member       |
| PUT    | `/cards/{cardId}/move`                | Mover tarjeta entre listas (drag & drop)    | ✅ JWT        | Board Member       |
| PUT    | `/lists/{listId}/cards/reorder`       | Reordenar tarjetas en lista                  | ✅ JWT        | Board Member       |
| POST   | `/cards/{cardId}/complete`            | Marcar tarjeta como completada              | ✅ JWT        | Board Member       |
| POST   | `/cards/{cardId}/reopen`              | Reabrir tarjeta completada                   | ✅ JWT        | Board Member       |
| GET    | `/cards/{cardId}/assignments`         | Obtener asignaciones de tarjeta             | ✅ JWT        | Board Member       |
| POST   | `/cards/{cardId}/assignments`         | Asignar usuario a tarjeta                    | ✅ JWT        | Board Member       |
| DELETE | `/cards/{cardId}/assignments/{userId}`| Desasignar usuario de tarjeta               | ✅ JWT        | Board Member       |
| GET    | `/cards/{cardId}/watchers`            | Obtener seguidores de tarjeta               | ✅ JWT        | Board Member       |
| POST   | `/cards/{cardId}/watchers`            | Seguir tarjeta                               | ✅ JWT        | Board Member       |
| DELETE | `/cards/{cardId}/watchers/{userId}`   | Dejar de seguir tarjeta                     | ✅ JWT        | Board Member       |
| GET    | `/cards/{cardId}/labels`              | Obtener etiquetas de tarjeta                | ✅ JWT        | Board Member       |
| POST   | `/cards/{cardId}/labels/{labelId}`    | Agregar etiqueta a tarjeta                  | ✅ JWT        | Board Member       |
| DELETE | `/cards/{cardId}/labels/{labelId}`    | Remover etiqueta de tarjeta                 | ✅ JWT        | Board Member       |

#### Ejemplo de Request/Response:

**PUT /cards/{cardId}/move**
```json
// Request
{
  "targetListId": "550e8400-e29b-41d4-a716-446655440007",
  "position": 196608
}

// Response 200
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440008",
    "title": "Implementar autenticación JWT",
    "listId": "550e8400-e29b-41d4-a716-446655440007",
    "position": 196608,
    "movedAt": "2025-08-26T01:02:55Z"
  },
  "meta": {
    "realTimeEvent": {
      "type": "card_moved",
      "boardId": "550e8400-e29b-41d4-a716-446655440000",
      "data": {
        "cardId": "550e8400-e29b-41d4-a716-446655440008",
        "fromListId": "550e8400-e29b-41d4-a716-446655440002",
        "toListId": "550e8400-e29b-41d4-a716-446655440007",
        "newPosition": 196608,
        "movedBy": "550e8400-e29b-41d4-a716-446655440004"
      }
    }
  }
}
```

---

## Gestión de Comentarios

| Método | Endpoint                              | Descripción                                  | Autenticación | Permisos           |
|--------|---------------------------------------|----------------------------------------------|---------------|--------------------|
| GET    | `/cards/{cardId}/comments`            | Obtener comentarios de tarjeta              | ✅ JWT        | Board Member       |
| POST   | `/cards/{cardId}/comments`            | Crear comentario en tarjeta                 | ✅ JWT        | Board Member       |
| GET    | `/comments/{commentId}`               | Obtener detalles de comentario              | ✅ JWT        | Board Member       |
| PUT    | `/comments/{commentId}`               | Actualizar comentario                        | ✅ JWT        | Comment Author     |
| DELETE | `/comments/{commentId}`               | Eliminar comentario                          | ✅ JWT        | Comment Author     |
| POST   | `/comments/{commentId}/replies`       | Responder a comentario                       | ✅ JWT        | Board Member       |

#### Ejemplo de Request/Response:

**POST /cards/{cardId}/comments**
```json
// Request
{
  "content": "He terminado la implementación. @johndoe ¿puedes revisar?",
  "mentions": [
    {
      "userId": "550e8400-e29b-41d4-a716-446655440004",
      "position": 45
    }
  ]
}

// Response 201
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440009",
    "content": "He terminado la implementación. @johndoe ¿puedes revisar?",
    "cardId": "550e8400-e29b-41d4-a716-446655440008",
    "userId": "550e8400-e29b-41d4-a716-446655440010",
    "user": {
      "id": "550e8400-e29b-41d4-a716-446655440010",
      "username": "janedoe",
      "fullName": "Jane Doe",
      "avatarUrl": "https://cdn.kanban-app.com/avatars/janedoe.jpg"
    },
    "mentions": [
      {
        "userId": "550e8400-e29b-41d4-a716-446655440004",
        "username": "johndoe",
        "position": 45
      }
    ],
    "isEdited": false,
    "createdAt": "2025-08-26T01:02:55Z"
  }
}
```

---

## Gestión de Archivos y Adjuntos

| Método | Endpoint                              | Descripción                                  | Autenticación | Permisos           |
|--------|---------------------------------------|----------------------------------------------|---------------|--------------------|
| GET    | `/cards/{cardId}/attachments`         | Obtener adjuntos de tarjeta                 | ✅ JWT        | Board Member       |
| POST   | `/cards/{cardId}/attachments`         | Subir archivo a tarjeta                     | ✅ JWT        | Board Member       |
| GET    | `/attachments/{attachmentId}`         | Descargar archivo adjunto                   | ✅ JWT        | Board Member       |
| PUT    | `/attachments/{attachmentId}`         | Actualizar metadatos de adjunto             | ✅ JWT        | Board Member       |
| DELETE | `/attachments/{attachmentId}`         | Eliminar archivo adjunto                    | ✅ JWT        | Board Member       |
| POST   | `/attachments/{attachmentId}/cover`   | Establecer como imagen de portada           | ✅ JWT        | Board Member       |
| DELETE | `/attachments/{attachmentId}/cover`   | Remover como imagen de portada              | ✅ JWT        | Board Member       |

#### Ejemplo de Request/Response:

**POST /cards/{cardId}/attachments**
```json
// Request (multipart/form-data)
{
  "file": "[BINARY_FILE_DATA]",
  "filename": "mockup-design.png",
  "description": "Mockup del diseño de la interfaz"
}

// Response 201
{
  "success": true,
  "data": {
    "id": "550e8400-e29b-41d4-a716-446655440011",
    "filename": "mockup-design.png",
    "mimeType": "image/png",
    "fileSize": 1048576,
    "fileUrl": "https://cdn.kanban-app.com/attachments/mockup-design.png",
    "thumbnailUrl": "https://cdn.kanban-app.com/thumbnails/mockup-design-thumb.png",
    "cardId": "550e8400-e29b-41d4-a716-446655440008",
    "uploadedBy": "550e8400-e29b-41d4-a716-446655440010",
    "isCover": false,
    "createdAt": "2025-08-26T01:02:55Z"
  }
}
```

---

## Gestión de Checklists

| Método | Endpoint                                      | Descripción                                  | Autenticación | Permisos           |
|--------|-----------------------------------------------|----------------------------------------------|---------------|--------------------|
| GET    | `/cards/{cardId}/checklists`                  | Obtener checklists de tarjeta               | ✅ JWT        | Board Member       |
| POST   | `/cards/{cardId}/checklists`                  | Crear checklist en tarjeta                  | ✅ JWT        | Board Member       |
| GET    | `/checklists/{checklistId}`                   | Obtener detalles de checklist               | ✅ JWT        | Board Member       |
| PUT    | `/checklists/{checklistId}`                   | Actualizar checklist                         | ✅ JWT        | Board Member       |
| DELETE | `/checklists/{checklistId}`                   | Eliminar checklist                           | ✅ JWT        | Board Member       |
| GET    | `/checklists/{checklistId}/items`             | Obtener items de checklist                  | ✅ JWT        | Board Member       |
| POST   | `/checklists/{checklistId}/items`             | Crear item en checklist                     | ✅ JWT        | Board Member       |
| PUT    | `/checklist-items/{itemId}`                   | Actualizar item de checklist                | ✅ JWT        | Board Member       |
| DELETE | `/checklist-items/{itemId}`                   | Eliminar item de checklist                  | ✅ JWT        | Board Member       |
| POST   | `/checklist-items/{itemId}/complete`          | Marcar item como completado                 | ✅ JWT        | Board Member       |
| POST   | `/checklist-items/{itemId}/reopen`            | Reabrir item completado                     | ✅ JWT        | Board Member       |
| PUT    | `/checklists/{checklistId}/items/reorder`     | Reordenar items de checklist                | ✅ JWT        | Board Member       |

---

## Gestión de Invitaciones

| Método | Endpoint                              | Descripción                                  | Autenticación | Permisos           |
|--------|---------------------------------------|----------------------------------------------|---------------|--------------------|
| POST   | `/invitations/workspace`              | Enviar invitación a workspace               | ✅ JWT        | Workspace Admin    |
| POST   | `/invitations/board`                  | Enviar invitación a tablero                 | ✅ JWT        | Board Admin        |
| GET    | `/invitations`                        | Obtener invitaciones del usuario            | ✅ JWT        | Own Invitations    |
| GET    | `/invitations/{token}`                | Obtener detalles de invitación por token   | ❌ Público    | Public Token       |
| POST   | `/invitations/{token}/accept`         | Aceptar invitación                          | ✅ JWT        | Invited User       |
| POST   | `/invitations/{invitationId}/cancel`  | Cancelar invitación enviada                 | ✅ JWT        | Invitation Sender  |
| POST   | `/invitations/{invitationId}/resend`  | Reenviar invitación                         | ✅ JWT        | Invitation Sender  |

---

## Actividad y Notificaciones

| Método | Endpoint                              | Descripción                                  | Autenticación | Permisos           |
|--------|---------------------------------------|----------------------------------------------|---------------|--------------------|
| GET    | `/activity/board/{boardId}`           | Obtener actividad de tablero                | ✅ JWT        | Board Member       |
| GET    | `/activity/card/{cardId}`             | Obtener actividad de tarjeta                | ✅ JWT        | Board Member       |
| GET    | `/activity/user/feed`                 | Obtener feed de actividad del usuario       | ✅ JWT        | Own Activity       |
| GET    | `/notifications`                      | Obtener notificaciones del usuario          | ✅ JWT        | Own Notifications  |
| PUT    | `/notifications/{notificationId}/read`| Marcar notificación como leída             | ✅ JWT        | Own Notifications  |
| PUT    | `/notifications/mark-all-read`        | Marcar todas las notificaciones como leídas| ✅ JWT        | Own Notifications  |
| GET    | `/notifications/unread-count`         | Obtener contador de notificaciones no leídas| ✅ JWT        | Own Notifications  |

---

## Búsqueda

| Método | Endpoint                              | Descripción                                  | Autenticación | Permisos           |
|--------|---------------------------------------|----------------------------------------------|---------------|--------------------|
| GET    | `/search/boards`                      | Buscar tableros del usuario                 | ✅ JWT        | User Boards        |
| GET    | `/search/cards`                       | Buscar tarjetas en tableros del usuario     | ✅ JWT        | User Cards         |
| GET    | `/search/users`                       | Buscar usuarios para invitaciones           | ✅ JWT        | Any User           |
| GET    | `/search/global`                      | Búsqueda global (boards, cards, users)      | ✅ JWT        | User Scope         |

#### Ejemplo de Request/Response:

**GET /search/cards?q=authentication&boardId=550e8400-e29b-41d4-a716-446655440000**
```json
// Response 200
{
  "success": true,
  "data": {
    "results": [
      {
        "id": "550e8400-e29b-41d4-a716-446655440008",
        "title": "Implementar autenticación JWT",
        "description": "Configurar JWT para autenticación de usuarios...",
        "listId": "550e8400-e29b-41d4-a716-446655440007",
        "listName": "En Progreso",
        "boardId": "550e8400-e29b-41d4-a716-446655440000",
        "boardName": "Desarrollo Frontend",
        "labels": [
          {
            "id": "550e8400-e29b-41d4-a716-446655440005",
            "name": "Backend",
            "color": "#10B981"
          }
        ],
        "isCompleted": false,
        "dueDate": "2025-08-30",
        "assignedUsers": [
          {
            "id": "550e8400-e29b-41d4-a716-446655440010",
            "username": "janedoe",
            "fullName": "Jane Doe",
            "avatarUrl": "https://cdn.kanban-app.com/avatars/janedoe.jpg"
          }
        ],
        "updatedAt": "2025-08-26T01:02:55Z"
      }
    ],
    "pagination": {
      "total": 1,
      "page": 1,
      "limit": 20,
      "hasMore": false
    }
  }
}
```

---

## WebSocket Events (Tiempo Real)

```javascript
// Conexión WebSocket
const ws = new WebSocket('wss://api.kanban-app.com/ws?token=JWT_TOKEN');

// Eventos que el cliente puede recibir:
```

| Evento                    | Descripción                                  | Payload                                     |
|---------------------------|----------------------------------------------|---------------------------------------------|
| `card_moved`              | Tarjeta movida entre listas                 | `{cardId, fromListId, toListId, position}` |
| `card_created`            | Nueva tarjeta creada                         | `{cardId, listId, title, createdBy}`       |
| `card_updated`            | Tarjeta actualizada                          | `{cardId, changes, updatedBy}`             |
| `card_deleted`            | Tarjeta eliminada                            | `{cardId, listId, deletedBy}`              |
| `list_created`            | Nueva lista creada                           | `{listId, boardId, name, createdBy}`       |
| `list_updated`            | Lista actualizada                            | `{listId, changes, updatedBy}`             |
| `list_deleted`            | Lista eliminada                              | `{listId, boardId, deletedBy}`             |
| `board_updated`           | Tablero actualizado                          | `{boardId, changes, updatedBy}`            |
| `member_joined`           | Nuevo miembro se unió al tablero            | `{boardId, userId, role, addedBy}`         |
| `member_left`             | Miembro salió del tablero                   | `{boardId, userId, removedBy}`             |
| `comment_added`           | Nuevo comentario añadido                     | `{commentId, cardId, content, userId}`     |
| `user_typing`             | Usuario escribiendo comentario               | `{cardId, userId, isTyping}`               |
| `notification_received`   | Nueva notificación recibida                  | `{notificationId, type, title, data}`      |

---

## Códigos de Estado HTTP

| Código | Descripción                                    | Cuándo se usa                              |
|--------|------------------------------------------------|--------------------------------------------|
| 200    | OK                                             | Operación exitosa                          |
| 201    | Created                                        | Recurso creado exitosamente               |
| 204    | No Content                                     | Operación exitosa sin contenido           |
| 400    | Bad Request                                    | Datos inválidos en la petición            |
| 401    | Unauthorized                                   | Token JWT inválido o faltante             |
| 403    | Forbidden                                      | Sin permisos para la operación            |
| 404    | Not Found                                      | Recurso no encontrado                      |
| 409    | Conflict                                       | Conflicto con estado actual del recurso   |
| 422    | Unprocessable Entity                           | Validación de datos falló                 |
| 429    | Too Many Requests                              | Rate limit excedido                        |
| 500    | Internal Server Error                          | Error interno del servidor                 |

---

## Validaciones y Reglas de Negocio

- **Nombres únicos:** Slugs de workspace y board deben ser únicos por usuario/workspace
- **Permisos jerárquicos:** Miembros de workspace tienen acceso a todos sus boards
- **Límites de posición:** Posiciones de listas y tarjetas usan sistema de ordenamiento lexicográfico
- **Soft deletes:** Workspaces, boards y cards se marcan como eliminados, no se borran físicamente
- **Rate limiting:** Diferentes límites según el tipo de operación y usuario
- **File upload limits:** Máximo 10MB por archivo, tipos permitidos configurables
- **Real-time sync:** Todos los cambios se propagan vía WebSocket a miembros conectados
- **Audit trail:** Todas las operaciones CRUD se registran en el log de actividad

---