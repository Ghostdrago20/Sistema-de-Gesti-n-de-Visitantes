# Diagramas UML del Sistema de Gestión de Visitantes y Control de Equipos

## 1. Diagrama de Casos de Uso Detallado

```mermaid
graph TB
    subgraph "Actores del Sistema"
        A1[Administrador del Sistema]
        A2[Personal de Recepción]
        A3[Visitante]
        A4[Sistema de Tiempo Real]
    end
    
    subgraph "Módulo de Gestión de Visitantes"
        UC1[Registrar Nuevo Visitante]
        UC2[Consultar Lista de Visitantes]
        UC3[Registrar Salida de Visitante]
        UC4[Buscar Visitante por Criterios]
        UC5[Filtrar Visitantes por Fecha]
        UC6[Filtrar Visitantes por Estado]
        UC7[Exportar Reporte de Visitantes]
        UC8[Ver Detalles de Visitante]
    end
    
    subgraph "Módulo de Gestión de Equipos"
        UC9[Registrar Nuevo Equipo]
        UC10[Consultar Inventario de Equipos]
        UC11[Actualizar Información de Equipo]
        UC12[Registrar Movimiento de Equipo]
        UC13[Ver Historial de Equipo]
        UC14[Buscar Equipo por Criterios]
        UC15[Filtrar Equipos por Tipo]
        UC16[Filtrar Equipos por Estado]
        UC17[Exportar Reporte de Equipos]
        UC18[Gestionar Mantenimiento]
    end
    
    subgraph "Módulo de Autenticación y Seguridad"
        UC19[Iniciar Sesión]
        UC20[Cerrar Sesión]
        UC21[Verificar Permisos]
        UC22[Auditar Acciones]
    end
    
    subgraph "Módulo de Dashboard y Reportes"
        UC23[Ver Dashboard Principal]
        UC24[Ver Estadísticas en Tiempo Real]
        UC25[Ver Alertas del Sistema]
        UC26[Generar Reportes Personalizados]
        UC27[Exportar Datos]
    end
    
    subgraph "Módulo de Configuración"
        UC28[Configurar Piso de Recepción]
        UC29[Gestionar Usuarios]
        UC30[Configurar Parámetros del Sistema]
    end
    
    %% Relaciones Administrador
    A1 --> UC1
    A1 --> UC2
    A1 --> UC3
    A1 --> UC4
    A1 --> UC5
    A1 --> UC6
    A1 --> UC7
    A1 --> UC8
    A1 --> UC9
    A1 --> UC10
    A1 --> UC11
    A1 --> UC12
    A1 --> UC13
    A1 --> UC14
    A1 --> UC15
    A1 --> UC16
    A1 --> UC17
    A1 --> UC18
    A1 --> UC19
    A1 --> UC20
    A1 --> UC21
    A1 --> UC22
    A1 --> UC23
    A1 --> UC24
    A1 --> UC25
    A1 --> UC26
    A1 --> UC27
    A1 --> UC28
    A1 --> UC29
    A1 --> UC30
    
    %% Relaciones Personal de Recepción
    A2 --> UC1
    A2 --> UC2
    A2 --> UC3
    A2 --> UC4
    A2 --> UC5
    A2 --> UC6
    A2 --> UC7
    A2 --> UC8
    A2 --> UC9
    A2 --> UC10
    A2 --> UC11
    A2 --> UC12
    A2 --> UC13
    A2 --> UC14
    A2 --> UC15
    A2 --> UC16
    A2 --> UC17
    A2 --> UC18
    A2 --> UC19
    A2 --> UC20
    A2 --> UC21
    A2 --> UC22
    A2 --> UC23
    A2 --> UC24
    A2 --> UC25
    A2 --> UC26
    A2 --> UC27
    A2 --> UC28
    
    %% Relaciones Visitante
    A3 --> UC1
    
    %% Relaciones Sistema
    A4 --> UC24
    A4 --> UC25
    A4 --> UC22
```

## 2. Diagrama de Clases Detallado

```mermaid
classDiagram
    %% Entidades Principales
    class Visitor {
        -String id
        -String name
        -String company
        -String identification
        -String phone
        -String purpose
        -String host
        -DateTime entry_time
        -DateTime exit_time
        -Date entry_date
        -String status
        -String created_by
        -String created_by_name
        -String reception_floor
        -DateTime created_at
        -DateTime updated_at
        +create() Visitor
        +update(updates) Visitor
        +checkOut() Visitor
        +getStatus() String
        +getDuration() Duration
    }
    
    class Equipment {
        -String id
        -String name
        -String type
        -String serial
        -String current_location
        -String assigned_to
        -String owner
        -String status
        -String condition
        -Date purchase_date
        -String transferred_by
        -String office
        -String created_by
        -String created_by_name
        -String reception_floor
        -DateTime created_at
        -DateTime updated_at
        +create() Equipment
        +update(updates) Equipment
        +changeLocation(location) Equipment
        +changeStatus(status) Equipment
        +getHistory() EquipmentHistory[]
    }
    
    class EquipmentHistory {
        -String id
        -String equipment_id
        -String action
        -String user_name
        -String location
        -Date date
        -String created_by
        -String created_by_name
        -DateTime created_at
        +addEntry(equipmentId, action, user, location) EquipmentHistory
        +getByEquipment(equipmentId) EquipmentHistory[]
        +getByDateRange(start, end) EquipmentHistory[]
    }
    
    class User {
        -String id
        -String email
        -String full_name
        -String role
        -DateTime created_at
        -DateTime last_login
        +authenticate(email, password) User
        +logout() void
        +hasPermission(permission) boolean
        +getProfile() UserProfile
    }
    
    %% Servicios
    class VisitorService {
        -supabase: SupabaseClient
        +getAllVisitors() Visitor[]
        +getVisitorsByStatus(status) Visitor[]
        +createVisitor(visitorData) Visitor
        +updateVisitor(id, updates) Visitor
        +checkOutVisitor(id) Visitor
        +searchVisitors(term) Visitor[]
        +getVisitorsByDateRange(start, end) Visitor[]
    }
    
    class EquipmentService {
        -supabase: SupabaseClient
        +getAllEquipment() Equipment[]
        +getEquipmentByStatus(status) Equipment[]
        +createEquipment(equipmentData) Equipment
        +updateEquipment(id, updates) Equipment
        +getEquipmentHistory(equipmentId) EquipmentHistory[]
        +addHistoryEntry(equipmentId, action, user, location) EquipmentHistory
        +searchEquipment(term) Equipment[]
        +generateNextId() String
    }
    
    class DashboardService {
        -supabase: SupabaseClient
        +getDashboardStats() DashboardStats
        +getRecentVisitors(limit) Visitor[]
        +getEquipmentAlerts(limit) Equipment[]
        +getMonthlyStats() MonthlyStats
        +getTodayStats() TodayStats
    }
    
    class SessionService {
        -supabase: SupabaseClient
        +signIn(email, password) Session
        +signOut() void
        +getCurrentSession() Session
        +refreshSession() Session
        +isAuthenticated() boolean
    }
    
    %% Componentes de UI
    class VisitorManagement {
        -visitors: Visitor[]
        -loading: boolean
        -searchTerm: string
        -statusFilter: string
        -dateRange: string
        +loadVisitors() void
        +handleAddVisitor(formData) void
        +handleCheckOut(visitorId) void
        +handleSearch(term) void
        +handleFilter(filter) void
        +exportReport() void
    }
    
    class EquipmentManagement {
        -equipment: Equipment[]
        -loading: boolean
        -searchTerm: string
        -statusFilter: string
        -typeFilter: string
        +loadEquipment() void
        +handleAddEquipment(formData) void
        +handleEditEquipment(equipmentId, updates) void
        +handleSearch(term) void
        +handleFilter(filter) void
        +exportReport() void
    }
    
    class Dashboard {
        -stats: DashboardStats
        -recentVisitors: Visitor[]
        -equipmentAlerts: Equipment[]
        -currentTime: Date
        +loadDashboardData() void
        +formatTime(date) string
        +formatDate(date) string
        +refreshStats() void
    }
    
    %% Relaciones
    Visitor ||--o{ User : created_by
    Equipment ||--o{ User : created_by
    EquipmentHistory ||--o{ Equipment : equipment_id
    EquipmentHistory ||--o{ User : created_by
    
    VisitorService --> Visitor : manages
    EquipmentService --> Equipment : manages
    EquipmentService --> EquipmentHistory : manages
    DashboardService --> Visitor : queries
    DashboardService --> Equipment : queries
    SessionService --> User : authenticates
    
    VisitorManagement --> VisitorService : uses
    EquipmentManagement --> EquipmentService : uses
    Dashboard --> DashboardService : uses
    Dashboard --> VisitorManagement : displays
    Dashboard --> EquipmentManagement : displays
```

## 3. Diagrama de Secuencia - Flujo Completo de Registro de Visitante

```mermaid
sequenceDiagram
    participant U as Usuario
    participant UI as VisitorManagement
    participant VS as VisitorService
    participant AUTH as SessionService
    participant DB as Supabase
    participant RT as Real-time
    
    Note over U,RT: Flujo de Registro de Visitante
    
    U->>UI: Abre formulario de registro
    UI->>AUTH: Verifica autenticación
    AUTH-->>UI: Usuario autenticado
    
    U->>UI: Completa datos del visitante
    Note over U,UI: Datos: nombre, empresa, identificación, teléfono, propósito, anfitrión
    
    U->>UI: Envía formulario
    UI->>VS: createVisitor(visitorData)
    
    VS->>AUTH: getCurrentUserId()
    AUTH-->>VS: userId
    
    VS->>VS: Prepara datos completos
    Note over VS: Agrega: created_by, reception_floor, created_by_name, timestamps
    
    VS->>DB: INSERT INTO visitors
    DB-->>VS: visitor creado
    
    VS-->>UI: visitor object
    UI->>UI: Actualiza lista local
    UI->>RT: Notifica cambio en tiempo real
    RT-->>UI: Actualiza dashboard
    
    UI-->>U: Muestra confirmación de registro
    UI-->>U: Actualiza lista de visitantes
```

## 4. Diagrama de Secuencia - Flujo de Actualización de Equipo

```mermaid
sequenceDiagram
    participant U as Usuario
    participant UI as EquipmentManagement
    participant ES as EquipmentService
    participant AUTH as SessionService
    participant DB as Supabase
    participant RT as Real-time
    
    Note over U,RT: Flujo de Actualización de Equipo
    
    U->>UI: Selecciona equipo para editar
    UI->>ES: getEquipmentById(id)
    ES->>DB: SELECT FROM equipment WHERE id
    DB-->>ES: equipment data
    ES-->>UI: equipment object
    UI-->>U: Muestra formulario con datos actuales
    
    U->>UI: Modifica datos del equipo
    Note over U,UI: Puede cambiar: ubicación, asignado, estado, condición, etc.
    
    U->>UI: Envía formulario actualizado
    UI->>ES: updateEquipment(id, updates)
    
    ES->>AUTH: getCurrentUserId()
    AUTH-->>ES: userId
    
    ES->>DB: UPDATE equipment SET ...
    DB-->>ES: equipment actualizado
    
    ES->>ES: addHistoryEntry(equipmentId, "Actualización", user, location)
    ES->>DB: INSERT INTO equipment_history
    DB-->>ES: history entry creado
    
    ES-->>UI: equipment actualizado
    UI->>UI: Actualiza lista local
    UI->>RT: Notifica cambio en tiempo real
    RT-->>UI: Actualiza dashboard
    
    UI-->>U: Muestra confirmación de actualización
    UI-->>U: Actualiza información del equipo
```

## 5. Diagrama de Estados - Ciclo de Vida de Visitante

```mermaid
stateDiagram-v2
    [*] --> Registrado: Usuario registra visitante
    
    Registrado --> Activo: Se completa registro
    Note right of Activo: Estado: active<br/>entry_time: timestamp<br/>exit_time: null
    
    Activo --> Completado: Usuario registra salida
    Note right of Completado: Estado: completed<br/>exit_time: timestamp
    
    Completado --> [*]: Visita finalizada
    
    Registrado --> [*]: Cancelación de registro
    Activo --> Activo: Actualización de datos
    Completado --> Completado: Consulta de información
```

## 6. Diagrama de Estados - Ciclo de Vida de Equipo

```mermaid
stateDiagram-v2
    [*] --> Registrado: Usuario registra equipo
    
    Registrado --> Activo: Se completa registro
    Note right of Activo: Estado: active<br/>Disponible para uso
    
    Activo --> Mantenimiento: Requiere reparación
    Note right of Mantenimiento: Estado: maintenance<br/>Fuera de servicio
    
    Mantenimiento --> Activo: Reparación completada
    Mantenimiento --> Inactivo: Equipo obsoleto
    
    Activo --> Inactivo: Equipo retirado
    Note right of Inactivo: Estado: inactive<br/>No disponible
    
    Inactivo --> Activo: Reactivación
    Inactivo --> [*]: Eliminación del inventario
    
    Activo --> Activo: Actualización de datos
    Mantenimiento --> Mantenimiento: Actualización de estado
    Inactivo --> Inactivo: Consulta de información
```

## 7. Diagrama de Componentes del Sistema

```mermaid
graph TB
    subgraph "Frontend (React/TypeScript)"
        C1[App Component]
        C2[VisitorManagement Component]
        C3[EquipmentManagement Component]
        C4[Dashboard Component]
        C5[Navigation Component]
        C6[LoginPage Component]
    end
    
    subgraph "Services Layer"
        S1[VisitorService]
        S2[EquipmentService]
        S3[DashboardService]
        S4[SessionService]
    end
    
    subgraph "State Management"
        ST1[React State]
        ST2[Local Storage]
        ST3[Session Storage]
    end
    
    subgraph "Backend (Supabase)"
        B1[Authentication API]
        B2[Database API]
        B3[Real-time API]
        B4[Storage API]
    end
    
    subgraph "Database (PostgreSQL)"
        D1[visitors table]
        D2[equipment table]
        D3[equipment_history table]
        D4[auth.users table]
    end
    
    subgraph "External Services"
        E1[Supabase Auth]
        E2[Supabase Database]
        E3[Supabase Real-time]
    end
    
    %% Frontend connections
    C1 --> C2
    C1 --> C3
    C1 --> C4
    C1 --> C5
    C1 --> C6
    
    %% Services connections
    C2 --> S1
    C3 --> S2
    C4 --> S3
    C6 --> S4
    
    %% State connections
    C2 --> ST1
    C3 --> ST1
    C4 --> ST1
    C5 --> ST2
    C6 --> ST3
    
    %% Backend connections
    S1 --> B2
    S2 --> B2
    S3 --> B2
    S4 --> B1
    
    %% Database connections
    B1 --> D4
    B2 --> D1
    B2 --> D2
    B2 --> D3
    
    %% External services
    B1 --> E1
    B2 --> E2
    B3 --> E3
```

## 8. Diagrama de Despliegue

```mermaid
graph TB
    subgraph "Cliente (Browser)"
        B1[React Application]
        B2[HTML/CSS/JS Assets]
        B3[Local Storage]
    end
    
    subgraph "CDN/Static Hosting"
        CDN1[Vite Build Assets]
        CDN2[Static Files]
    end
    
    subgraph "Supabase Cloud"
        S1[Authentication Service]
        S2[PostgreSQL Database]
        S3[Real-time Engine]
        S4[API Gateway]
        S5[Row Level Security]
    end
    
    subgraph "External Integrations"
        E1[Email Service]
        E2[File Storage]
        E3[Monitoring]
    end
    
    %% Client connections
    B1 --> CDN1
    B1 --> S4
    B1 --> S3
    
    %% CDN connections
    CDN1 --> B2
    
    %% Supabase connections
    S4 --> S1
    S4 --> S2
    S3 --> S2
    S2 --> S5
    
    %% External connections
    S1 --> E1
    S2 --> E2
    S4 --> E3
```

## 9. Diagrama de Flujo de Datos

```mermaid
flowchart TD
    A[Usuario] --> B[Interfaz Web]
    B --> C{Autenticación}
    C -->|Válida| D[Servicios de Aplicación]
    C -->|Inválida| E[Página de Login]
    
    D --> F[VisitorService]
    D --> G[EquipmentService]
    D --> H[DashboardService]
    
    F --> I[Base de Datos - visitors]
    G --> J[Base de Datos - equipment]
    G --> K[Base de Datos - equipment_history]
    H --> I
    H --> J
    
    I --> L[Respuesta JSON]
    J --> L
    K --> L
    
    L --> M[Actualización de UI]
    M --> N[Renderizado de Componentes]
    N --> O[Interacción del Usuario]
    O --> B
    
    %% Real-time updates
    I --> P[Real-time Engine]
    J --> P
    K --> P
    P --> Q[WebSocket Connection]
    Q --> R[Actualización Automática UI]
    R --> N
```

## 10. Diagrama de Arquitectura de Seguridad

```mermaid
graph TB
    subgraph "Cliente"
        C1[Browser]
        C2[JWT Token]
        C3[HTTPS Connection]
    end
    
    subgraph "Supabase Edge"
        E1[API Gateway]
        E2[Rate Limiting]
        E3[Request Validation]
    end
    
    subgraph "Authentication Layer"
        A1[Supabase Auth]
        A2[JWT Verification]
        A3[User Session Management]
    end
    
    subgraph "Database Security"
        D1[Row Level Security]
        D2[User-based Policies]
        D3[Data Encryption]
        D4[Audit Logging]
    end
    
    subgraph "Network Security"
        N1[HTTPS/TLS]
        N2[CORS Configuration]
        N3[Firewall Rules]
    end
    
    %% Security flow
    C1 --> C3
    C3 --> N1
    N1 --> E1
    E1 --> E2
    E2 --> E3
    E3 --> A1
    A1 --> A2
    A2 --> A3
    A3 --> D1
    D1 --> D2
    D2 --> D3
    D3 --> D4
    
    %% Token management
    C2 --> A2
    A2 --> A3
    A3 --> C2
```

Estos diagramas UML proporcionan una visión completa de la arquitectura, funcionamiento y relaciones del Sistema de Gestión de Visitantes y Control de Equipos, facilitando la comprensión técnica y el mantenimiento del sistema.
