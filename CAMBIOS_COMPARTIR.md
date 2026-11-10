# Cambios en la funcionalidad de Compartir - MINIPLANETAS

## Resumen
Se ha mejorado el sistema de compartir para incluir opciones nativas de compartir en Facebook, X (Twitter) y Bluesky, además de mantener las opciones existentes.

## Cambios realizados

### 1. Actualización de la función `sharePlanet()` en [slug].astro (líneas 583-920)

#### Cambios principales:
- **Creación de un menú visual de opciones de compartir** que aparece al hacer click en el botón "Compartir"
- **Nuevo sistema modular** con la función `sharePlanetVia(method)` que maneja diferentes métodos de compartir
- **Opciones disponibles:**
  1. **Compartir (Native)** - Usa la API nativa del dispositivo (Web Share API)
  2. **Facebook** - Abre el cuadro de diálogo de Facebook Sharer
  3. **X (Twitter)** - Abre la intención de tweet en X
  4. **Bluesky** - Abre la página de redacción de Bluesky con el texto
  5. **Copiar** - Copia el enlace al portapapeles

#### Características técnicas:
- El menú se crea dinámicamente en el DOM
- Cierre automático al hacer click fuera del menú
- Soporte para teclado (tecla Escape cierra el menú)
- Diseño responsive para dispositivos móviles
- Los enlaces de redes sociales se generan dinámicamente con parámetros correctos
- Mantiene la compatibilidad con la funcionalidad de compartir imágenes en el dispositivo

### 2. Agregación de event listeners (línea ~1010)
```javascript
shareMenu?.querySelectorAll('[data-share-method]').forEach((btn) => {
    btn.addEventListener('click', (e) => {
        const method = btn.getAttribute('data-share-method');
        if (method) {
            sharePlanetVia(method);
        }
    });
});
```

### 3. Manejo de la tecla Escape (línea ~1031)
Se actualizó el event listener de la tecla Escape para cerrar tanto el menú de compartir como el visor.

### 4. Estilos CSS nuevos (líneas ~1578-1637)

#### Clases nuevas:
- `.share-menu-container` - Contenedor del menú
- `.share-menu` - El menú desplegable con animación
- `.share-option` - Botones individuales de opciones
- `.share-icon` - Iconos de las redes sociales
- `.share-label` - Etiquetas de texto

#### Características de estilo:
- Animación suave de entrada/salida (280ms cubic-bezier)
- Fondo con blur y gradiente
- Botones con efecto hover (traslación y cambio de color)
- Responsive design para pantallas pequeñas
- Iconos emoji para cada red social:
  - 📤 Compartir (Native)
  - f Facebook
  - 𝕏 X (Twitter)
  - 🦋 Bluesky
  - 📋 Copiar

## URLs de integración con redes sociales

### Facebook Sharer
```
https://www.facebook.com/sharer/sharer.php?u={url}&quote={texto}
```

### X (Twitter) Intent
```
https://twitter.com/intent/tweet?url={url}&text={texto}
```

### Bluesky Compose Intent
```
https://bsky.app/intent/compose?text={texto}%0A%0A{url}
```

## Cómo funciona

1. El usuario hace click en el botón "Compartir"
2. Se abre un menú con 5 opciones de compartir
3. Al seleccionar una opción:
   - **Native/Facebook/X/Bluesky:** Se abre una ventana nueva con el servicio correspondiente
   - **Copiar:** Se copia el enlace al portapapeles
4. El menú se cierra automáticamente tras la acción

## Compatibilidad

- ✅ Todos los navegadores modernos
- ✅ Dispositivos móviles (iOS/Android)
- ✅ Desktop (Windows/Mac/Linux)
- ✅ Fallback a copiar enlace si no está disponible Web Share API

## Variables utilizadas

- `shareUrl` - URL actual del planeta
- `shareTitle` - Título de la página (nombre del planeta)
- `shareText` - Texto descriptivo para compartir ("Descubre {Nombre del planeta}")
- `imageUrl` - URL de la imagen del planeta para compartir
- `absoluteImageUrl` - URL absoluta de la imagen

## Testing recomendado

1. Verificar que el menú aparece/desaparece correctamente
2. Probar cada opción de compartir
3. Validar en diferentes navegadores
4. Verificar en dispositivos móviles
5. Comprobar que los enlaces generados son correctos
6. Validar que las imágenes se comparten cuando es posible

## Archivos modificados

- `src/pages/planetas/[slug].astro`
  - Líneas 583-920: Nueva función `sharePlanet()` y `sharePlanetVia()`
  - Línea ~1010: Event listeners para los botones del menú
  - Línea ~1031: Manejo de tecla Escape
  - Líneas ~1578-1637: Estilos CSS del menú
