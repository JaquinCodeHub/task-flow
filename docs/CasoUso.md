# 📋 Casos de Uso - Aplicación Kanban tipo Trello

> **Comentarios:**  
> - Casos de uso específicos para aplicación Kanban tipo Trello con colaboración en tiempo real.
> - Arquitectura distribuida: Backend API REST + Frontend SPA con WebSockets.
> - Enfoque en drag & drop, sincronización en tiempo real y gestión colaborativa.
> - Incluye flujos de invitaciones, notificaciones push y trabajo offline.

---

## Caso de Uso: Registro y Autenticación de Usuario

**Actor Principal:** Usuario no registrado  
**Objetivo:** Crear cuenta y acceder a la aplicación  
**Precondiciones:** Usuario tiene email válido y acceso a internet  

### Flujo Principal - Registro:
1. Usuario accede a `/auth/register` en el frontend.
2. Frontend renderiza `RegisterPage` con formulario de registro.
3. Usuario completa datos: email, password, username, fullName.
4. Frontend valida formato de datos (email válido, password fuerte).
5. Al enviar, frontend hace `POST /auth/register` al backend API.
6. Backend valida unicidad de email/username en base de datos.
7. Si es único, Backend crea hash de password con bcrypt.
8. Backend guarda usuario en tabla `users` con `email_verified = false`.
9. Backend genera token de verificación y envía email de confirmación.
10. Backend responde con status 201 y datos del usuario (sin password).
11. Frontend muestra mensaje: "Cuenta creada. Verifica tu email".
12. Frontend redirige a `/auth/login` con mensaje informativo.

### Flujo Principal - Login:
1. Usuario accede a `/auth/login` en el frontend.
2. Usuario ingresa email y password en formulario.
3. Frontend hace `POST /auth/login` con credentials al backend.
4. Backend busca usuario por email en base de datos.
5. Backend verifica password usando bcrypt.compare().
6. Si es válido, Backend genera JWT token con claims del usuario.
7. Backend crea sesión en tabla `user_sessions` con refresh token.
8. Backend responde con accessToken, refreshToken y datos del usuario.
9. Frontend guarda tokens en localStorage/sessionStorage.
10. Frontend actualiza estado global de autenticación (Redux/Pinia).
11. Frontend redirige a `/app/dashboard` según AuthGuard.
12. Frontend inicia conexión WebSocket con token JWT.

### Flujos Alternativos:
- **Email ya registrado:** Backend responde 409, frontend muestra error específico.
- **Credenciales inválidas:** Backend responde 401, frontend muestra error.
- **Email no verificado:** Backend permite login pero muestra banner de verificación.
- **Múltiples intentos fallidos:** Backend aplica rate limiting, frontend muestra cooldown.

---

## Caso de Uso: Creación de Tablero Kanban

**Actor Principal:** Usuario autenticado  
**Objetivo:** Crear nuevo tablero para organizar tareas  
**Precondiciones:** Usuario autenticado y miembro de un workspace  

### Flujo Principal:
1. Usuario navega a `/app/workspaces` y selecciona workspace.
2. Frontend renderiza `WorkspacePage` con lista de tableros existentes.
3. Usuario hace clic en "Crear Tablero" (+).
4. Frontend abre modal `CreateBoardModal` con formulario.
5. Usuario completa: nombre, descripción, visibilidad, color de fondo.
6. Frontend valida que nombre no esté vacío y genera slug único.
7. Al enviar, frontend hace `POST /boards` con datos al backend.
8. Backend valida permisos del usuario en el workspace.
9. Backend crea slug único basado en nombre + workspace.
10. Backend guarda tablero en tabla `boards` con `created_by_id`.
11. Backend auto-agrega al usuario como member con rol 'admin'.
12. Backend crea listas predeterminadas: "Por Hacer", "En Progreso", "Terminado".
13. Backend registra actividad en tabla `activities`.
14. Backend responde con tablero completo incluyendo listas.
15. Frontend actualiza estado local y cierra modal.
16. Frontend redirige a `/app/b/{boardSlug}` para ver tablero.
17. Frontend establece conexión WebSocket específica del tablero.

### Flujo con Template:
1. En paso 4, usuario selecciona "Usar Template".
2. Frontend muestra galería de templates disponibles.
3. Usuario selecciona template predefinido.
4. Frontend prellenea formulario con estructura del template.
5. Backend clona estructura (listas y tarjetas ejemplo) del template.
6. Backend incrementa `usage_count` del template usado.

### Flujos Alternativos:
- **Sin permisos en workspace:** Backend responde 403, frontend muestra error.
- **Slug duplicado:** Backend genera slug alternativo con sufijo numérico.
- **Template no disponible:** Frontend muestra templates públicos disponibles.

---

## Caso de Uso: Drag & Drop de Tarjetas (Tiempo Real)

**Actor Principal:** Usuario colaborador en tablero  
**Objetivo:** Mover tarjeta entre listas con sincronización en tiempo real  
**Precondiciones:** Usuario en tablero, WebSocket conectado, tarjeta existe  

### Flujo Principal:
1. Usuario está en `/app/b/{boardSlug}` con tablero cargado.
2. Frontend renderiza listas y tarjetas usando biblioteca drag & drop (@dnd-kit).
3. Usuario inicia drag en tarjeta específica.
4. Frontend dispara evento `onDragStart`, establece `activeCard` en estado.
5. Frontend muestra preview visual de la tarjeta siendo arrastrada.
6. Usuario arrastra sobre lista de destino diferente.
7. Frontend calcula nueva posición usando algoritmo de ordenamiento.
8. Usuario suelta tarjeta (`onDragEnd`).
9. Frontend actualiza estado local optimisticamente (UI inmediata).
10. Frontend hace `PUT /cards/{cardId}/move` con `targetListId` y `position`.
11. Backend valida permisos del usuario en el tablero.
12. Backend inicia transacción de base de datos.
13. Backend actualiza `list_id` y `position` en tabla `cards`.
14. Backend recalcula posiciones de tarjetas afectadas si es necesario.
15. Backend registra actividad: "Usuario movió tarjeta X de Lista A a Lista B".
16. Backend confirma transacción y responde con tarjeta actualizada.
17. Backend emite evento WebSocket `card_moved` a todos los usuarios conectados.
18. Frontend de otros usuarios recibe evento y actualiza estado sin parpadeo.
19. Frontend confirma el cambio optimista o revierte si hay error.

### Cálculo de Posición:
```javascript
// Algoritmo de posicionamiento lexicográfico
function calculateNewPosition(targetList, dropIndex) {
  const cards = targetList.cards;
  
  if (cards.length === 0) {
    return 65536; // Primera posición
  }
  
  if (dropIndex === 0) {
    return cards[0].position / 2; // Antes de la primera
  }
  
  if (dropIndex >= cards.length) {
    return cards[cards.length - 1].position + 65536; // Al final
  }
  
  // Entre dos tarjetas
  const prevPos = cards[dropIndex - 1].position;
  const nextPos = cards[dropIndex].position;
  return (prevPos + nextPos) / 2;
}
```

### Flujos Alternativos:
- **WebSocket desconectado:** Frontend cola movimiento y lo envía al reconectar.
- **Conflicto de posición:** Backend recalcula posiciones y emite actualización.
- **Error de permisos:** Frontend revierte cambio optimista y muestra error.
- **Tarjeta no existe:** Backend responde 404, frontend refresca estado del tablero.

---

## Caso de Uso: Colaboración en Tiempo Real

**Actor Principal:** Múltiples usuarios colaboradores  
**Objetivo:** Trabajar simultáneamente en el mismo tablero  
**Precondiciones:** Usuarios autenticados, miembros del mismo tablero  

### Flujo Principal:
1. **Usuario A** está trabajando en `/app/b/proyecto-alpha`.
2. **Usuario B** navega al mismo tablero simultáneamente.
3. Ambos frontends establecen conexiones WebSocket independientes.
4. Backend registra ambas conexiones en memoria (Redis) con `boardId`.
5. **Usuario A** edita título de una tarjeta "Diseño UI".
6. Frontend A hace `PUT /cards/{cardId}` con nuevo título.
7. Backend valida y actualiza tarjeta en base de datos.
8. Backend emite evento `card_updated` vía WebSocket a usuarios conectados.
9. Frontend B recibe evento y actualiza la tarjeta en tiempo real.
10. **Usuario B** ve el cambio instantáneamente sin refrescar página.

### Indicadores de Presencia:
1. Backend mantiene lista de usuarios activos por tablero en Redis.
2. Frontend envía heartbeat cada 30 segundos vía WebSocket.
3. Backend actualiza `last_seen_at` y emite `user_activity`.
4. Frontend muestra avatares de usuarios activos en header del tablero.
5. Al desconectar, backend emite `user_left` y remueve de lista activa.

### Prevención de Conflictos:
1. **Usuario A** empieza a editar tarjeta, frontend envía `user_typing`.
2. **Usuario B** ve indicador "Usuario A está editando..." en la tarjeta.
3. Backend usa optimistic locking con timestamps para detectar conflictos.
4. Si hay conflicto, backend responde con estado actual y frontend merge cambios.

### Eventos en Tiempo Real:
```javascript
// Eventos WebSocket que se propagan automáticamente:
const realTimeEvents = {
  'card_created': ({ cardId, listId, title, createdBy }) => {
    // Añadir tarjeta a lista sin refrescar
  },
  'card_moved': ({ cardId, fromListId, toListId, newPosition }) => {
    // Mover tarjeta entre listas visualmente
  },
  'card_updated': ({ cardId, changes, updatedBy }) => {
    // Actualizar propiedades de tarjeta
  },
  'card_deleted': ({ cardId, listId, deletedBy }) => {
    // Remover tarjeta con animación
  },
  'list_created': ({ listId, boardId, name, createdBy }) => {
    // Añadir nueva lista al tablero
  },
  'member_joined': ({ boardId, userId, role, addedBy }) => {
    // Mostrar notificación de nuevo miembro
  },
  'user_typing': ({ cardId, userId, isTyping }) => {
    // Mostrar/ocultar indicador de escritura
  }
};
```

---

## Caso de Uso: Gestión de Invitaciones

**Actor Principal:** Administrador de tablero  
**Objetivo:** Invitar nuevos colaboradores al tablero  
**Precondiciones:** Usuario con rol admin/owner en tablero  

### Flujo Principal - Enviar Invitación:
1. Usuario admin navega a `/app/b/{boardSlug}/members`.
2. Frontend renderiza `BoardMembersPage` con lista de miembros actuales.
3. Usuario hace clic en "Invitar Miembros".
4. Frontend abre modal `InviteMembersModal` con formulario.
5. Usuario ingresa emails separados por comas y selecciona rol.
6. Frontend valida formato de emails y disponibilidad de rol.
7. Al enviar, frontend hace `POST /invitations/board` con datos.
8. Backend valida permisos del usuario para invitar.
9. Para cada email, backend verifica si usuario ya es miembro.
10. Backend genera token único de invitación con expiración (7 días).
11. Backend guarda invitación en tabla `invitations` con status 'pending'.
12. Backend envía email con enlace: `https://kanban-app.com/invite/{token}`.
13. Backend registra actividad: "Usuario invitó a email@domain.com".
14. Backend responde con lista de invitaciones enviadas.
15. Frontend actualiza UI y muestra confirmación.

### Flujo Principal - Aceptar Invitación:
1. **Usuario invitado** recibe email y hace clic en enlace.
2. Navegador abre `/invite/{token}` (ruta pública).
3. Frontend hace `GET /invitations/{token}` para validar token.
4. Backend verifica que token existe y no ha expirado.
5. Backend responde con detalles de la invitación (board, workspace, rol).
6. Frontend renderiza `InvitationPage` con información del tablero.
7. Si usuario no está autenticado, muestra opción login/registro.
8. Usuario autenticado hace clic "Aceptar Invitación".
9. Frontend hace `POST /invitations/{token}/accept`.
10. Backend actualiza status de invitación a 'accepted'.
11. Backend agrega usuario a tabla `board_members` con rol especificado.
12. Backend notifica al invitador: "Email@domain.com aceptó la invitación".
13. Backend responde con datos del tablero.
14. Frontend redirige a `/app/b/{boardSlug}` con mensaje de bienvenida.

### Flujos Alternativos:
- **Email ya es miembro:** Backend omite y notifica que ya tiene acceso.
- **Token expirado:** Frontend muestra error y opción de solicitar nueva invitación.
- **Usuario no registrado:** Frontend redirige a registro con pre-llenado de email.
- **Invitación cancelada:** Backend responde 404, frontend muestra mensaje apropiado.

---

## Caso de Uso: Comentarios y Menciones

**Actor Principal:** Usuario colaborador  
**Objetivo:** Comunicarse mediante comentarios en tarjetas  
**Precondiciones:** Usuario autenticado, acceso al tablero, tarjeta existe  

### Flujo Principal - Crear Comentario:
1. Usuario abre tarjeta específica (modal o página dedicada).
2. Frontend renderiza `CardModal` con sección de comentarios.
3. Usuario escribe comentario en textarea con soporte de menciones.
4. Al escribir "@", frontend muestra dropdown con miembros del tablero.
5. Usuario selecciona "@johndoe" de la lista autocompletada.
6. Frontend detecta menciones y las resalta visualmente.
7. Usuario hace clic "Comentar".
8. Frontend hace `POST /cards/{cardId}/comments` con contenido y menciones.
9. Backend valida permisos del usuario en el tablero.
10. Backend guarda comentario en tabla `comments`.
11. Backend procesa menciones y las guarda en tabla `comment_mentions`.
12. Backend crea notificaciones para usuarios mencionados.
13. Backend emite evento `comment_added` vía WebSocket.
14. Frontend de otros usuarios actualiza lista de comentarios en tiempo real.
15. Usuarios mencionados reciben notificación push: "Te mencionaron en 'Tarjeta X'".

### Detección de Menciones:
```javascript
// Algoritmo de detección de menciones en frontend
function parseMentions(content) {
  const mentionRegex = /@(\w+)/g;
  const mentions = [];
  let match;
  
  while ((match = mentionRegex.exec(content)) !== null) {
    const username = match[1];
    const position = match.index;
    
    // Verificar que usuario existe en tablero
    const user = boardMembers.find(member => member.username === username);
    if (user) {
      mentions.push({
        userId: user.id,
        username: username,
        position: position
      });
    }
  }
  
  return mentions;
}

// Renderizado de menciones
function renderCommentWithMentions(content, mentions) {
  let renderedContent = content;
  
  mentions.reverse().forEach(mention => {
    const beforeMention = renderedContent.substring(0, mention.position);
    const afterMention = renderedContent.substring(mention.position + mention.username.length + 1);
    
    renderedContent = beforeMention + 
      `<span class="mention" data-user-id="${mention.userId}">@${mention.username}</span>` + 
      afterMention;
  });
  
  return renderedContent;
}
```

### Flujo de Notificaciones:
1. Backend detecta mención a usuario específico.
2. Backend crea notificación en tabla `notifications`.
3. Backend envía push notification si usuario tiene PWA instalada.
4. Backend envía email si usuario configuró notificaciones por email.
5. Frontend muestra badge de notificación no leída en tiempo real.

---

## Caso de Uso: Trabajo Offline (PWA)

**Actor Principal:** Usuario móvil con conectividad intermitente  
**Objetivo:** Continuar trabajando sin conexión a internet  
**Precondiciones:** PWA instalada, Service Worker activo, datos en caché  

### Flujo Principal:
1. Usuario está trabajando en tablero con conexión estable.
2. Frontend cachea estado actual del tablero en IndexedDB.
3. Service Worker intercepta requests y cachea recursos estáticos.
4. **Conexión se pierde** (usuario en metro, túnel, etc.).
5. Frontend detecta pérdida de conexión vía `navigator.onLine`.
6. Frontend muestra banner: "Trabajando offline. Los cambios se sincronizarán".
7. Usuario continúa editando tarjetas, moviéndolas, creando comentarios.
8. Frontend guarda cambios en cola offline (IndexedDB).
9. Frontend actualiza UI inmediatamente para mantener fluidez.
10. **Conexión se restaura.**
11. Frontend detecta reconexión y procesa cola de cambios pendientes.
12. Frontend envía cambios acumulados al backend en orden cronológico.
13. Backend procesa cambios y responde con estado actualizado.
14. Frontend resuelve conflictos si otros usuarios hicieron cambios.
15. Frontend oculta banner offline y confirma sincronización exitosa.

### Gestión de Conflictos Offline:
```javascript
// Resolver conflictos al sincronizar
async function syncOfflineChanges() {
  const offlineQueue = await getOfflineQueue();
  const conflicts = [];
  
  for (const change of offlineQueue) {
    try {
      const response = await applyChange(change);
      await removeFromOfflineQueue(change.id);
    } catch (error) {
      if (error.status === 409) { // Conflict
        conflicts.push({
          change: change,
          serverState: error.data,
          clientState: change.data
        });
      }
    }
  }
  
  // Mostrar modal de resolución de conflictos
  if (conflicts.length > 0) {
    showConflictResolutionModal(conflicts);
  }
}
```

### Capacidades Offline:
- **Leer:** Tableros, listas, tarjetas previamente cargadas
- **Editar:** Títulos, descripciones, fechas de vencimiento
- **Mover:** Tarjetas entre listas (se sincroniza al reconectar)
- **Crear:** Nuevas tarjetas (asigna IDs temporales)
- **Comentar:** Comentarios quedan pendientes de envío

### Limitaciones Offline:
- **No crear:** Nuevos tableros o listas
- **No invitar:** Nuevos miembros
- **No sincronizar:** Cambios de otros usuarios
- **No subir:** Archivos adjuntos

---

## Caso de Uso: Notificaciones Push (PWA)

**Actor Principal:** Usuario con PWA instalada  
**Objetivo:** Recibir notificaciones inmediatas de actividad relevante  
**Precondiciones:** PWA instalada, permisos de notificación concedidos  

### Flujo Principal:
1. Usuario instala PWA desde navegador (Add to Home Screen).
2. En primer uso, frontend solicita permisos de notificación.
3. Usuario acepta permisos, frontend registra Service Worker.
4. Frontend solicita suscripción push al navegador.
5. Navegador genera endpoint único y claves de cifrado.
6. Frontend envía suscripción al backend via `POST /users/me/push-subscription`.
7. Backend guarda suscripción asociada al usuario.
8. **Evento significativo ocurre** (tarjeta asignada, mención, etc.).
9. Backend determina usuarios que deben ser notificados.
10. Backend consulta preferencias de notificación del usuario.
11. Si notificaciones push están habilitadas, backend envía push message.
12. Service Worker del navegador recibe mensaje push.
13. Service Worker muestra notificación nativa del sistema operativo.
14. Usuario hace clic en notificación.
15. PWA se abre/enfoca en la tarjeta o tablero relevante.

### Tipos de Notificaciones Push:
```javascript
// Configuración de tipos de notificación
const notificationTypes = {
  'card_assigned': {
    title: 'Tarjeta asignada',
    body: 'Te han asignado: {cardTitle}',
    icon: '/icons/assignment.png',
    actions: [
      { action: 'view', title: 'Ver tarjeta' },
      { action: 'dismiss', title: 'Cerrar' }
    ]
  },
  'card_due_soon': {
    title: 'Tarjeta por vencer',
    body: '{cardTitle} vence en {timeLeft}',
    icon: '/icons/clock.png',
    actions: [
      { action: 'complete', title: 'Marcar completada' },
      { action: 'snooze', title: 'Recordar en 1h' }
    ]
  },
  'comment_mention': {
    title: 'Te mencionaron',
    body: '{username} te mencionó en {cardTitle}',
    icon: '/icons/mention.png',
    actions: [
      { action: 'reply', title: 'Responder' },
      { action: 'view', title: 'Ver comentario' }
    ]
  },
  'board_invitation': {
    title: 'Invitación a tablero',
    body: '{username} te invitó a {boardName}',
    icon: '/icons/invitation.png',
    actions: [
      { action: 'accept', title: 'Aceptar' },
      { action: 'decline', title: 'Rechazar' }
    ]
  }
};
```

### Flujos Alternativos:
- **Permisos denegados:** Frontend muestra tutorial para habilitar manualmente.
- **PWA no instalada:** Notificaciones web normales (si navegador soporta).
- **Múltiples dispositivos:** Usuario recibe notificación en dispositivo más reciente.
- **Usuario offline:** Notificaciones se quedan pendientes hasta reconexión.

---

## Buenas Prácticas y Consideraciones Técnicas

### Frontend (SPA):
- **Estado Optimista:** Updates inmediatos en UI, revertir si hay error
- **Debouncing:** Búsquedas y auto-guardado con delays apropiados
- **Virtual Scrolling:** Para tableros con cientos de tarjetas
- **Lazy Loading:** Componentes y rutas se cargan según demanda
- **Error Boundaries:** Manejo granular de errores sin crash total
- **Accessibility:** ARIA labels, navegación por teclado, alto contraste
- **Performance:** React.memo, useMemo, useCallback para re-renders mínimos

### Backend (API):
- **Rate Limiting:** Diferentes límites por endpoint y tipo de usuario
- **Caching:** Redis para sesiones, caché de consultas frecuentes
- **Database Optimizations:** Índices compuestos, consultas optimizadas
- **Real-time Scaling:** Redis Pub/Sub para múltiples instancias de servidor
- **Security:** Validación de entrada, sanitización, CORS configurado
- **Monitoring:** Logs estructurados, métricas de performance, alertas

### DevOps y Deployment:
- **CI/CD:** Tests automatizados, deployments zero-downtime
- **Monitoring:** APM tools, error tracking, performance monitoring
- **Scaling:** Auto-scaling de contenedores, load balancing
- **Backup:** Snapshots automáticos de BD, disaster recovery plan
- **CDN:** Assets estáticos servidos desde CDN global

---