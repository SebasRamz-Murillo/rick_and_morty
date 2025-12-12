# Arquitectura del Proyecto

## Clean Architecture con Bloc/Cubit

Este proyecto implementa **Clean Architecture** para garantizar un código limpio, escalable, testeable y mantenible.

---

## Stack Tecnológico

| Área | Librería | Justificación |
|------|----------|---------------|
| Gestión de Estado | **flutter_bloc** | Robusto, bien documentado, separación clara entre UI y lógica |
| Cliente HTTP | **Dio** | Interceptores, manejo de errores centralizado, fácil configuración |
| Persistencia Local | **Hive** | Rápido, no requiere código nativo, API simple |
| Modelos de Datos | **freezed + json_serializable** | Inmutabilidad, copyWith automático, generación de código |
| Inyección de Dependencias | **get_it** | Service locator simple y eficiente |

---

## Estructura de Carpetas

```
lib/
├── core/
│   ├── error/
│   │   └── failures.dart          # Clases de error personalizadas
│   ├── network/
│   │   └── dio_client.dart        # Configuración de Dio e interceptores
│   └── utils/
│       └── constants.dart         # Constantes (URLs, keys, etc.)
│
├── features/
│   └── characters/
│       ├── data/
│       │   ├── datasources/
│       │   │   ├── character_remote_datasource.dart   # Llamadas a la API
│       │   │   └── character_local_datasource.dart    # Persistencia (Hive)
│       │   ├── models/
│       │   │   └── character_model.dart               # Modelo con fromJson/toJson
│       │   └── repositories/
│       │       └── character_repository_impl.dart     # Implementación del repositorio
│       │
│       ├── domain/
│       │   ├── entities/
│       │   │   └── character.dart                     # Entidad de dominio
│       │   ├── repositories/
│       │   │   └── character_repository.dart          # Contrato/interfaz del repositorio
│       │   └── usecases/
│       │       ├── get_characters.dart                # Obtener lista paginada
│       │       ├── get_character_detail.dart          # Obtener detalle
│       │       └── toggle_favorite.dart               # Marcar/desmarcar favorito
│       │
│       └── presentation/
│           ├── bloc/
│           │   ├── character_bloc.dart                # Bloc para listado
│           │   └── favorites_cubit.dart               # Cubit para favoritos
│           ├── pages/
│           │   ├── character_list_page.dart           # Pantalla principal
│           │   └── character_detail_page.dart         # Pantalla de detalle
│           └── widgets/
│               └── character_card.dart                # Card reutilizable
│
├── injection_container.dart       # Configuración de get_it
└── main.dart                      # Entry point
```

---

## Capas de la Arquitectura

### 1. Presentation Layer (Capa de Presentación)

**Responsabilidad:** UI y gestión de estado.

- **Pages:** Pantallas de la aplicación
- **Widgets:** Componentes reutilizables
- **Bloc/Cubit:** Manejo de estado y eventos

```dart
// Ejemplo: CharacterBloc
class CharacterBloc extends Bloc<CharacterEvent, CharacterState> {
  final GetCharacters getCharacters;

  CharacterBloc({required this.getCharacters}) : super(CharacterInitial());
}
```

### 2. Domain Layer (Capa de Dominio)

**Responsabilidad:** Lógica de negocio pura. No depende de ninguna otra capa.

- **Entities:** Objetos de negocio
- **Use Cases:** Acciones específicas del negocio
- **Repository Interfaces:** Contratos para la capa de datos

```dart
// Ejemplo: UseCase
class GetCharacters {
  final CharacterRepository repository;

  GetCharacters(this.repository);

  Future<Either<Failure, List<Character>>> call(int page) {
    return repository.getCharacters(page);
  }
}
```

### 3. Data Layer (Capa de Datos)

**Responsabilidad:** Obtener y persistir datos.

- **Models:** DTOs con serialización JSON
- **Data Sources:** Fuentes de datos (API, local storage)
- **Repository Implementation:** Implementación de los contratos del dominio

```dart
// Ejemplo: Repository Implementation
class CharacterRepositoryImpl implements CharacterRepository {
  final CharacterRemoteDataSource remoteDataSource;
  final CharacterLocalDataSource localDataSource;

  @override
  Future<Either<Failure, List<Character>>> getCharacters(int page) async {
    try {
      final characters = await remoteDataSource.getCharacters(page);
      return Right(characters);
    } catch (e) {
      return Left(ServerFailure());
    }
  }
}
```

---

## Flujo de Datos

```
┌─────────────────────────────────────────────────────────────────┐
│                        PRESENTATION                              │
│  ┌─────────┐      ┌─────────────┐      ┌─────────────────────┐  │
│  │   UI    │ ──▶  │  Bloc/Cubit │ ──▶  │      UseCase        │  │
│  └─────────┘      └─────────────┘      └─────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
                                                   │
                                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                          DOMAIN                                  │
│                 ┌─────────────────────────┐                      │
│                 │  Repository (Interface) │                      │
│                 └─────────────────────────┘                      │
└─────────────────────────────────────────────────────────────────┘
                                                   │
                                                   ▼
┌─────────────────────────────────────────────────────────────────┐
│                           DATA                                   │
│  ┌─────────────────────┐      ┌──────────────────────────────┐  │
│  │ Repository (Impl)   │ ──▶  │       Data Sources           │  │
│  └─────────────────────┘      │  ┌────────┐  ┌────────────┐  │  │
│                               │  │ Remote │  │   Local    │  │  │
│                               │  │  (API) │  │  (Hive)    │  │  │
│                               │  └────────┘  └────────────┘  │  │
│                               └──────────────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

---

## Dependencias (pubspec.yaml)

```yaml
dependencies:
  flutter:
    sdk: flutter

  # State Management
  flutter_bloc: ^8.1.3
  equatable: ^2.0.5

  # Networking
  dio: ^5.4.0

  # Local Storage
  hive: ^2.2.3
  hive_flutter: ^1.1.0

  # Dependency Injection
  get_it: ^7.6.4

  # Functional Programming
  dartz: ^0.10.1

  # Code Generation
  freezed_annotation: ^2.4.1
  json_annotation: ^4.8.1

dev_dependencies:
  flutter_test:
    sdk: flutter

  # Code Generation
  build_runner: ^2.4.7
  freezed: ^2.4.5
  json_serializable: ^6.7.1
  hive_generator: ^2.0.1

  # Linting
  flutter_lints: ^3.0.1
```

---

## Ventajas de esta Arquitectura

| Ventaja | Descripción |
|---------|-------------|
| **Separación de responsabilidades** | Cada capa tiene una función específica |
| **Testabilidad** | Fácil crear unit tests para cada capa |
| **Mantenibilidad** | Cambios localizados sin efectos secundarios |
| **Escalabilidad** | Agregar features sin modificar código existente |
| **Independencia de frameworks** | La lógica de negocio no depende de Flutter |

---

## Referencias

- [Rick and Morty API Documentation](https://rickandmortyapi.com/documentation)
- [flutter_bloc Documentation](https://bloclibrary.dev/)
- [Clean Architecture by Uncle Bob](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
