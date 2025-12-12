# Desafío Técnico - Rick and Morty App

## Introducción y Objetivo

El objetivo de este desafío es evaluar tus habilidades en **arquitectura de software**, **manejo de estado**, **consumo de APIs REST** y **persistencia de datos** en Flutter.

No buscamos solo que la aplicación "funcione", sino que el código sea **limpio**, **escalable**, **mantenible** y demuestre buenas prácticas de ingeniería de software.

Debes construir una aplicación móvil que consuma la API pública de Rick and Morty para explorar personajes y gestionar una lista local de favoritos.

---

## Requerimientos Funcionales

### A. Pantalla Principal (Listado)

- **Visualización:** Mostrar una lista de personajes con su imagen (avatar), nombre y especie.
- **Paginación (Infinite Scroll):** La API entrega los datos paginados. La aplicación debe cargar automáticamente la siguiente página de personajes al llegar al final de la lista (scroll infinito).
- **Filtro:** Implementar una barra de búsqueda para filtrar personajes por nombre (usando el endpoint de filtrado de la API).

### B. Pantalla de Detalle

- **Navegación:** Al tocar un personaje, navegar a una pantalla de detalle.
- **Información:** Mostrar datos extendidos:
  - Origen
  - Última ubicación conocida
  - Episodios en los que aparece
- **Animación:** Implementar una transición "Hero Animation" en la imagen del personaje desde la lista al detalle.

### C. Favoritos (Persistencia Local)

- **Funcionalidad:** En la pantalla de detalle, permitir marcar/desmarcar un personaje como "Favorito".
- **Persistencia:** La lista de favoritos debe persistir localmente. Si la app se cierra y se abre, los favoritos deben conservarse.
- **Sincronización:** Los cambios en favoritos deben reflejarse inmediatamente en la UI sin necesidad de recargar.

---

## Requerimientos Técnicos (Mandatorios)

### D. Stack Tecnológico

| Área | Opciones |
|------|----------|
| Gestión de Estado | Bloc/Cubit, Provider o Riverpod (evitar `setState` para lógica compleja) |
| Cliente HTTP | Dio o http con manejo de interceptores o manejo centralizado de errores |
| Persistencia | Hive, Isar, SQFLite o SharedPreferences (con capa de repositorio) |

### E. Calidad de Código

- Uso de Linter estándar de Flutter.
- Modelos de datos tipados (puedes usar `json_serializable` o `freezed`).

---

## Entregables

1. El código fuente deberá entregarse en un **repositorio público** (GitHub/GitLab/Bitbucket).
2. Un archivo `README.md` en la raíz que incluya:
   - Instrucciones para ejecutar la app.
   - Breve explicación de la arquitectura y librerías elegidas.
3. Generar el **APK** o indicar si funciona en iOS/Android.
4. Todos los entregables, incluyendo archivos y enlaces, se deben adjuntar en la respuesta del correo electrónico.

---

## Fecha de Entrega

**Miércoles 17 de Diciembre de 2025 a las 23:00**
