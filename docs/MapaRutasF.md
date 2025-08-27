# 🎨 Mapa de rutas Frontend SPA - Aplicación Kanban tipo Trello

> **Comentarios:**  
> - Single Page Application (SPA) con React/Vue.js para aplicación Kanban tipo Trello.
> - Routing del lado del cliente con autenticación, guards de rutas y lazy loading.
> - Implementa drag & drop, sincronización en tiempo real y gestión de estado global.
> - Optimizado para PWA con offline support y notificaciones push.

---

## Configuración Base del Frontend

```javascript
// Configuración de rutas
Base URL: https://kanban-app.com
Framework: React 18 + React Router v6 / Vue 3 + Vue Router 4
State Management: Redux Toolkit / Pinia
Real-time: Socket.io Client
UI Framework: Tailwind CSS + Headless UI
Drag & Drop: @dnd-kit/core
PWA: Workbox
```

---

## Estructura de Rutas Principales

```
/                          → Landing Page (público)
/auth                      → Rutas de autenticación
/app                       → Aplicación principal (autenticado)
/invite/{token}            → Aceptar invitaciones (público)
/404                       → Página no encontrada
/500                       → Error del servidor
```

---

## Rutas Públicas (No autenticadas)

| Ruta                        | Componente               | Descripción                                    | Meta                          |
|-----------------------------|--------------------------|------------------------------------------------|-------------------------------|
| `/`                         | `LandingPage`            | Página de inicio con demo y pricing           | Public, SEO optimized         |
| `/features`                 | `FeaturesPage`           | Características de la aplicación              | Public, Marketing             |
| `/pricing`                  | `PricingPage`            | Planes y precios                               | Public, Marketing             |
| `/about`                    | `AboutPage`              | Información sobre la empresa                   | Public, Marketing             |
| `/contact`                  | `ContactPage`            | Formulario de contacto                         | Public, Marketing             |
| `/auth/login`               | `LoginPage`              | Formulario de inicio de sesión                 | Public, No auth required      |
| `/auth/register`            | `RegisterPage`           | Formulario de registro                         | Public, No auth required      |
| `/auth/forgot-password`     | `ForgotPasswordPage`     | Solicitar reset de contraseña                  | Public, No auth required      |
| `/auth/reset-password/:token` | `ResetPasswordPage`    | Restablecer contraseña                         | Public, Token validation     |
| `/auth/verify-email/:token` | `EmailVerificationPage`  | Verificar email                                | Public, Token validation     |
| `/invite/:token`            | `InvitationPage`         | Aceptar invitación a workspace/board           | Public, Token validation     |
| `/demo`                     | `DemoBoard`              | Demo interactivo del tablero Kanban           | Public, Read-only demo        |

### Ejemplo de componente público:

```jsx
// pages/auth/LoginPage.jsx
import { useState } from 'react';
import { useNavigate, Link } from 'react-router-dom';
import { useAuth } from '../hooks/useAuth';

export default function LoginPage() {
  const [credentials, setCredentials] = useState({ email: '', password: '' });
  const [isLoading, setIsLoading] = useState(false);
  const { login } = useAuth();
  const navigate = useNavigate();

  const handleSubmit = async (e) => {
    e.preventDefault();
    setIsLoading(true);
    
    try {
      await login(credentials);
      navigate('/app', { replace: true });
    } catch (error) {
      // Manejar error
    } finally {
      setIsLoading(false);
    }
  };

  return (
    <div className="min-h-screen flex items-center justify-center">
      <div className="max-w-md w-full space-y-8">
        <h2 className="text-3xl font-bold text-center">Iniciar Sesión</h2>
        
        <form onSubmit={handleSubmit} className="space-y-6">
          <input
            type="email"
            placeholder="Email"
            value={credentials.email}
            onChange={(e) => setCredentials(prev => ({ ...prev, email: e.target.value }))}
            className="w-full px-3 py-2 border rounded-md"
            required
          />
          
          <input
            type="password"
            placeholder="Contraseña"
            value={credentials.password}
            onChange={(e) => setCredentials(prev => ({ ...prev, password: e.target.value }))}
            className="w-full px-3 py-2 border rounded-md"
            required
          />
          
          <button 
            type="submit" 
            disabled={isLoading}
            className="w-full bg-blue-600 text-white py-2 rounded-md hover:bg-blue-700 disabled:opacity-50"
          >
            {isLoading ? 'Iniciando sesión...' : 'Iniciar Sesión'}
          </button>
        </form>
        
        <div className="text-center space-y-2">
          <Link to="/auth/forgot-password" className="text-blue-600 hover:underline">
            ¿Olvidaste tu contraseña?
          </Link>
          <p>
            ¿No tienes cuenta? 
            <Link to="/auth/register" className="text-blue-600 hover:underline ml-1">
              Regístrate aquí
            </Link>
          </p>
        </div>
      </div>
    </div>
  );
}
```

---

## Rutas de Aplicación Principal (Autenticadas)

### Layout de Aplicación

| Ruta                        | Componente               | Descripción                                    | Guards                        |
|-----------------------------|--------------------------|------------------------------------------------|-------------------------------|
| `/app`                      | `AppLayout`              | Layout principal con navegación y sidebar     | AuthGuard                     |
| `/app/dashboard`            | `Dashboard`              | Panel principal del usuario                    | AuthGuard                     |
| `/app/workspaces`           | `WorkspacesPage`         | Lista de workspaces del usuario               | AuthGuard                     |
| `/app/boards`               | `BoardsPage`             | Lista de todos los tableros del usuario       | AuthGuard                     |
| `/app/notifications`        | `NotificationsPage`      | Centro de notificaciones                       | AuthGuard                     |
| `/app/profile`              | `ProfilePage`            | Perfil y configuración del usuario            | AuthGuard                     |
| `/app/settings`             | `SettingsPage`           | Configuraciones de la aplicación              | AuthGuard                     |

### Gestión de Workspaces

| Ruta                                    | Componente               | Descripción                                    | Guards                        |
|-----------------------------------------|--------------------------|------------------------------------------------|-------------------------------|
| `/app/workspaces/create`                | `CreateWorkspacePage`    | Crear nuevo workspace                          | AuthGuard                     |
| `/app/w/:workspaceSlug`                 | `WorkspacePage`          | Vista del workspace con tableros               | AuthGuard, WorkspaceMember    |
| `/app/w/:workspaceSlug/settings`        | `WorkspaceSettingsPage`  | Configuraciones del workspace                  | AuthGuard, WorkspaceAdmin     |
| `/app/w/:workspaceSlug/members`         | `WorkspaceMembersPage`   | Gestión de miembros del workspace             | AuthGuard, WorkspaceAdmin     |

### Gestión de Tableros

| Ruta                                    | Componente               | Descripción                                    | Guards                        |
|-----------------------------------------|--------------------------|------------------------------------------------|-------------------------------|
| `/app/b/:boardSlug`                     | `BoardPage`              | Vista principal del tablero Kanban            | AuthGuard, BoardMember        |
| `/app/b/:boardSlug/settings`            | `BoardSettingsPage`      | Configuraciones del tablero                   | AuthGuard, BoardAdmin         |
| `/app/b/:boardSlug/members`             | `BoardMembersPage`       | Gestión de miembros del tablero               | AuthGuard, BoardAdmin         |
| `/app/b/:boardSlug/activity`            | `BoardActivityPage`      | Historial de actividad del tablero            | AuthGuard, BoardMember        |
| `/app/b/:boardSlug/cards/:cardId`       | `CardModalPage`          | Vista detallada de tarjeta (modal)            | AuthGuard, BoardMember        |

### Ejemplo de componente de tablero principal:

```jsx
// pages/BoardPage.jsx
import { useEffect, useState } from 'react';
import { useParams } from 'react-router-dom';
import { DndContext, DragOverlay } from '@dnd-kit/core';
import { useBoard } from '../hooks/useBoard';
import { useRealTime } from '../hooks/useRealTime';
import { BoardHeader } from '../components/Board/BoardHeader';
import { BoardList } from '../components/Board/BoardList';
import { CardModal } from '../components/Card/CardModal';

export default function BoardPage() {
  const { boardSlug } = useParams();
  const { board, lists, loading, error, moveCard, updateCard } = useBoard(boardSlug);
  const { isConnected } = useRealTime(board?.id);
  
  const [activeCard, setActiveCard] = useState(null);
  const [selectedCard, setSelectedCard] = useState(null);

  const handleDragStart = (event) => {
    const { active } = event;
    setActiveCard(active.data.current);
  };

  const handleDragEnd = (event) => {
    const { active, over } = event;
    
    if (!over) return;
    
    const activeCard = active.data.current;
    const overList = over.data.current;
    
    if (activeCard.listId !== overList.id) {
      moveCard({
        cardId: activeCard.id,
        targetListId: overList.id,
        position: calculateNewPosition(over.data.current.cards, active.data.current)
      });
    }
    
    setActiveCard(null);
  };

  if (loading) return <BoardSkeleton />;
  if (error) return <ErrorPage error={error} />;
  if (!board) return <NotFoundPage />;

  return (
    <div className="h-screen flex flex-col bg-gradient-to-br from-blue-400 to-purple-600">
      {/* Header del tablero */}
      <BoardHeader 
        board={board} 
        isConnected={isConnected}
        onUpdateBoard={updateBoard}
      />
      
      {/* Contenido principal con listas */}
      <div className="flex-1 overflow-x-auto overflow-y-hidden">
        <DndContext onDragStart={handleDragStart} onDragEnd={handleDragEnd}>
          <div className="flex gap-4 p-4 h-full">
            {lists.map(list => (
              <BoardList
                key={list.id}
                list={list}
                onCardClick={setSelectedCard}
                onUpdateCard={updateCard}
              />
            ))}
            
            {/* Botón para agregar nueva lista */}
            <AddListButton boardId={board.id} />
          </div>
          
          {/* Overlay para drag & drop */}
          <DragOverlay>
            {activeCard && (
              <CardPreview card={activeCard} isDragging />
            )}
          </DragOverlay>
        </DndContext>
      </div>
      
      {/* Modal de tarjeta */}
      {selectedCard && (
        <CardModal
          cardId={selectedCard.id}
          onClose={() => setSelectedCard(null)}
          onUpdate={updateCard}
        />
      )}
    </div>
  );
}
```

---

## Rutas de Búsqueda y Filtros

| Ruta                                    | Componente               | Descripción                                    | Guards                        |
|-----------------------------------------|--------------------------|------------------------------------------------|-------------------------------|
| `/app/search`                           | `SearchPage`             | Búsqueda global (tableros, tarjetas, usuarios)| AuthGuard                     |
| `/app/search/boards`                    | `SearchBoardsPage`       | Búsqueda específica de tableros               | AuthGuard                     |
| `/app/search/cards`                     | `SearchCardsPage`        | Búsqueda específica de tarjetas               | AuthGuard                     |
| `/app/my-cards`                         | `MyCardsPage`            | Tarjetas asignadas al usuario                 | AuthGuard                     |
| `/app/my-cards/due-today`               | `DueTodayPage`           | Tarjetas que vencen hoy                       | AuthGuard                     |
| `/app/my-cards/overdue`                 | `OverduePage`            | Tarjetas vencidas                             | AuthGuard                     |

---

## Rutas de Configuración y Administración

| Ruta                                    | Componente               | Descripción                                    | Guards                        |
|-----------------------------------------|--------------------------|------------------------------------------------|-------------------------------|
| `/app/profile/edit`                     | `EditProfilePage`        | Editar perfil del usuario                     | AuthGuard                     |
| `/app/profile/security`                 | `SecuritySettingsPage`   | Configuraciones de seguridad                  | AuthGuard                     |
| `/app/profile/notifications`            | `NotificationSettings`   | Preferencias de notificaciones                | AuthGuard                     |
| `/app/profile/billing`                  | `BillingPage`            | Facturación y suscripciones                   | AuthGuard                     |
| `/app/templates`                        | `TemplatesPage`          | Plantillas de tableros                        | AuthGuard                     |
| `/app/templates/create`                 | `CreateTemplatePage`     | Crear plantilla de tablero                    | AuthGuard                     |

---

## Rutas de Invitaciones y Colaboración

| Ruta                                    | Componente               | Descripción                                    | Guards                        |
|-----------------------------------------|--------------------------|------------------------------------------------|-------------------------------|
| `/app/invitations/sent`                 | `SentInvitationsPage`    | Invitaciones enviadas por el usuario          | AuthGuard                     |
| `/app/invitations/received`             | `ReceivedInvitationsPage`| Invitaciones recibidas pendientes             | AuthGuard                     |
| `/app/w/:workspaceSlug/invite`          | `InviteToWorkspacePage`  | Invitar usuarios al workspace                 | AuthGuard, WorkspaceAdmin     |
| `/app/b/:boardSlug/invite`              | `InviteToBoardPage`      | Invitar usuarios al tablero                   | AuthGuard, BoardAdmin         |

---

## Rutas de Error y Páginas Especiales

| Ruta                                    | Componente               | Descripción                                    | Guards                        |
|-----------------------------------------|--------------------------|------------------------------------------------|-------------------------------|
| `/404`                                  | `NotFoundPage`           | Página no encontrada                           | None                          |
| `/500`                                  | `ServerErrorPage`        | Error interno del servidor                     | None                          |
| `/offline`                              | `OfflinePage`            | Página para modo offline (PWA)                | None                          |
| `/maintenance`                          | `MaintenancePage`        | Página de mantenimiento                        | None                          |
| `/app/unauthorized`                     | `UnauthorizedPage`       | Sin permisos para acceder                      | AuthGuard                     |

---

## Guards de Rutas y Middlewares

### AuthGuard
```jsx
// guards/AuthGuard.jsx
import { Navigate, useLocation } from 'react-router-dom';
import { useAuth } from '../hooks/useAuth';

export function AuthGuard({ children }) {
  const { user, loading } = useAuth();
  const location = useLocation();

  if (loading) {
    return <LoadingSpinner />;
  }

  if (!user) {
    return <Navigate to="/auth/login" state={{ from: location }} replace />;
  }

  return children;
}
```

### BoardMemberGuard
```jsx
// guards/BoardMemberGuard.jsx
import { useEffect, useState } from 'react';
import { useParams, Navigate } from 'react-router-dom';
import { useBoardPermissions } from '../hooks/useBoardPermissions';

export function BoardMemberGuard({ children, requiredRole = 'member' }) {
  const { boardSlug } = useParams();
  const { hasAccess, userRole, loading } = useBoardPermissions(boardSlug);

  if (loading) return <LoadingSpinner />;
  
  if (!hasAccess) {
    return <Navigate to="/app/unauthorized" replace />;
  }

  if (requiredRole === 'admin' && !['admin', 'owner'].includes(userRole)) {
    return <Navigate to="/app/unauthorized" replace />;
  }

  return children;
}
```

---

## Configuración de Router

```jsx
// App.jsx
import { BrowserRouter, Routes, Route } from 'react-router-dom';
import { AuthGuard } from './guards/AuthGuard';
import { BoardMemberGuard } from './guards/BoardMemberGuard';

function App() {
  return (
    <BrowserRouter>
      <Routes>
        {/* Rutas públicas */}
        <Route path="/" element={<LandingPage />} />
        <Route path="/features" element={<FeaturesPage />} />
        <Route path="/pricing" element={<PricingPage />} />
        <Route path="/demo" element={<DemoBoard />} />
        
        {/* Rutas de autenticación */}
        <Route path="/auth">
          <Route path="login" element={<LoginPage />} />
          <Route path="register" element={<RegisterPage />} />
          <Route path="forgot-password" element={<ForgotPasswordPage />} />
          <Route path="reset-password/:token" element={<ResetPasswordPage />} />
          <Route path="verify-email/:token" element={<EmailVerificationPage />} />
        </Route>
        
        {/* Invitaciones públicas */}
        <Route path="/invite/:token" element={<InvitationPage />} />
        
        {/* Aplicación principal */}
        <Route path="/app" element={<AuthGuard><AppLayout /></AuthGuard>}>
          <Route index element={<Navigate to="dashboard" replace />} />
          <Route path="dashboard" element={<Dashboard />} />
          <Route path="workspaces" element={<WorkspacesPage />} />
          <Route path="boards" element={<BoardsPage />} />
          <Route path="notifications" element={<NotificationsPage />} />
          <Route path="profile" element={<ProfilePage />} />
          <Route path="settings" element={<SettingsPage />} />
          
          {/* Workspaces */}
          <Route path="w/:workspaceSlug" element={<WorkspacePage />} />
          <Route path="w/:workspaceSlug/settings" element={<WorkspaceSettingsPage />} />
          
          {/* Tableros */}
          <Route path="b/:boardSlug" element={
            <BoardMemberGuard>
              <BoardPage />
            </BoardMemberGuard>
          } />
          <Route path="b/:boardSlug/settings" element={
            <BoardMemberGuard requiredRole="admin">
              <BoardSettingsPage />
            </BoardMemberGuard>
          } />
          
          {/* Búsqueda */}
          <Route path="search" element={<SearchPage />} />
          <Route path="my-cards" element={<MyCardsPage />} />
        </Route>
        
        {/* Rutas de error */}
        <Route path="/404" element={<NotFoundPage />} />
        <Route path="/500" element={<ServerErrorPage />} />
        <Route path="*" element={<Navigate to="/404" replace />} />
      </Routes>
    </BrowserRouter>
  );
}
```

---

## Gestión de Estado Global

```jsx
// store/slices/boardSlice.js
import { createSlice, createAsyncThunk } from '@reduxjs/toolkit';
import { boardAPI } from '../api/boardAPI';

export const fetchBoard = createAsyncThunk(
  'board/fetchBoard',
  async (boardSlug) => {
    const response = await boardAPI.getBoard(boardSlug);
    return response.data;
  }
);

export const moveCard = createAsyncThunk(
  'board/moveCard',
  async ({ cardId, targetListId, position }) => {
    const response = await boardAPI.moveCard(cardId, { targetListId, position });
    return response.data;
  }
);

const boardSlice = createSlice({
  name: 'board',
  initialState: {
    currentBoard: null,
    lists: [],
    loading: false,
    error: null
  },
  reducers: {
    // Reducers síncronos para actualizaciones en tiempo real
    cardMovedRealTime: (state, action) => {
      const { cardId, fromListId, toListId, newPosition } = action.payload;
      
      // Mover tarjeta en el estado local
      const fromList = state.lists.find(list => list.id === fromListId);
      const toList = state.lists.find(list => list.id === toListId);
      const card = fromList.cards.find(card => card.id === cardId);
      
      if (card) {
        fromList.cards = fromList.cards.filter(c => c.id !== cardId);
        card.listId = toListId;
        card.position = newPosition;
        toList.cards.push(card);
        toList.cards.sort((a, b) => a.position - b.position);
      }
    },
    
    cardUpdatedRealTime: (state, action) => {
      const updatedCard = action.payload;
      const list = state.lists.find(list => list.id === updatedCard.listId);
      const cardIndex = list.cards.findIndex(card => card.id === updatedCard.id);
      
      if (cardIndex !== -1) {
        list.cards[cardIndex] = updatedCard;
      }
    }
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchBoard.pending, (state) => {
        state.loading = true;
        state.error = null;
      })
      .addCase(fetchBoard.fulfilled, (state, action) => {
        state.loading = false;
        state.currentBoard = action.payload;
        state.lists = action.payload.lists;
      })
      .addCase(fetchBoard.rejected, (state, action) => {
        state.loading = false;
        state.error = action.error.message;
      });
  }
});

export const { cardMovedRealTime, cardUpdatedRealTime } = boardSlice.actions;
export default boardSlice.reducer;
```

---

## Hooks Personalizados

```jsx
// hooks/useRealTime.js
import { useEffect } from 'react';
import { useDispatch } from 'react-redux';
import { io } from 'socket.io-client';
import { cardMovedRealTime, cardUpdatedRealTime } from '../store/slices/boardSlice';

export function useRealTime(boardId) {
  const dispatch = useDispatch();
  const [socket, setSocket] = useState(null);
  const [isConnected, setIsConnected] = useState(false);

  useEffect(() => {
    if (!boardId) return;

    const newSocket = io(process.env.REACT_APP_WS_URL, {
      auth: {
        token: localStorage.getItem('accessToken')
      }
    });

    newSocket.on('connect', () => {
      setIsConnected(true);
      newSocket.emit('join_board', boardId);
    });

    newSocket.on('disconnect', () => {
      setIsConnected(false);
    });

    newSocket.on('card_moved', (data) => {
      dispatch(cardMovedRealTime(data));
    });

    newSocket.on('card_updated', (data) => {
      dispatch(cardUpdatedRealTime(data));
    });

    setSocket(newSocket);

    return () => {
      newSocket.disconnect();
    };
  }, [boardId, dispatch]);

  return { socket, isConnected };
}
```

---

## Configuración PWA

```javascript
// public/sw.js - Service Worker para PWA
const CACHE_NAME = 'kanban-app-v1';
const urlsToCache = [
  '/',
  '/static/js/bundle.js',
  '/static/css/main.css',
  '/manifest.json'
];

self.addEventListener('install', (event) => {
  event.waitUntil(
    caches.open(CACHE_NAME)
      .then((cache) => cache.addAll(urlsToCache))
  );
});

self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.match(event.request)
      .then((response) => {
        // Retorna caché si está disponible, sino fetch de red
        return response || fetch(event.request);
      })
  );
});

// Push notifications
self.addEventListener('push', (event) => {
  const options = {
    body: event.data ? event.data.text() : 'Nueva actividad en tu tablero',
    icon: '/icons/icon-192x192.png',
    badge: '/icons/badge-72x72.png',
    vibrate: [100, 50, 100],
    data: {
      dateOfArrival: Date.now(),
      primaryKey: '2'
    },
    actions: [
      {
        action: 'explore',
        title: 'Ver tablero',
        icon: '/icons/checkmark.png'
      },
      {
        action: 'close',
        title: 'Cerrar',
        icon: '/icons/xmark.png'
      }
    ]
  };

  event.waitUntil(
    self.registration.showNotification('Kanban App', options)
  );
});
```

---

## Optimizaciones y Buenas Prácticas

- **Lazy Loading:** Componentes se cargan dinámicamente según la ruta
- **Code Splitting:** Separación de bundles por rutas principales
- **Prefetching:** Pre-carga de rutas probables del usuario
- **Virtual Scrolling:** Para listas largas de tarjetas
- **Optimistic Updates:** Updates inmediatos en UI antes de confirmación del servidor
- **Error Boundaries:** Manejo de errores por componente
- **Accessibility:** ARIA labels, navegación por teclado, screen reader support
- **SEO:** Meta tags dinámicos, Open Graph, structured data
- **Performance:** React.memo, useMemo, useCallback para optimización
- **Offline Support:** Service Worker con estrategias de caché inteligentes

---