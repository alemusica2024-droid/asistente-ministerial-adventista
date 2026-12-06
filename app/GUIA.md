# Asistente Ministerial Adventista — versión 0.1 (prototipo)

Aplicación web estática, sin dependencias, en español. Esta rama conserva los archivos originales y agrega `app/`.

## Uso

1. Una vez que se disponga de alojamiento HTTPS autorizado, abre la URL de `app/` en Chrome.
2. Selecciona módulo, método, tema, duración, audiencia y notas. Pulsa Preparar instrucciones.
3. Copia las instrucciones, abre ChatGPT y pégalas manualmente. La aplicación no transmite datos automáticamente.
4. Pega el mensaje resultante en Mi biblioteca, guarda y exporta TXT o usa Imprimir / PDF (según el navegador).
5. Cuando Chrome permita instalación, usa Instalar aplicación o Añadir a pantalla de inicio. El service worker intenta guardar la aplicación para uso sin conexión. La biblioteca y las plantillas no requieren API.

## Estado y limitaciones

- Incluye los 28 prompts originales completos extraídos del documento de especificación, siete por categoría. Las opciones personalizadas se anexan sin alterar el original.
- Escuela Sabática: cálculo de fechas y preparación de instrucciones de estudio. **No hay consulta en vivo ni validación automática de fuentes en esta versión.** No muestra una lección oficial inventada. La consulta deberá realizarse en ChatGPT con búsqueda web.
- Biblioteca local: creación, edición, búsqueda, etiquetas, duplicación, eliminación, TXT y opción de impresión del navegador. No sincroniza ni cifra el almacenamiento. Exporta antes de borrar datos o cambiar de dispositivo.
- No incluye integración API, backend, credenciales, Word o PowerPoint. No usa servicios de pago. No se ha desplegado ni publicado. Instalación, interacción en Android/tablet y PDF aún requieren prueba en navegador; no se garantizan.
- Se eligió JavaScript sin dependencias en lugar de TypeScript para reducir configuración en este primer prototipo. El backend seguro queda para una fase posterior.

## Prueba de desarrollo

Con Node.js 18 o posterior: `node --test app/core.test.cjs`. Para una prueba local, servir `app/` mediante un servidor HTTP en localhost (por ejemplo `python -m http.server 8000 --directory app`). Para instalación desde otro dispositivo se requiere HTTPS; GitHub no ejecuta HTML del repositorio privado como aplicación.

## Despliegue

Pendiente de elegir y autorizar alojamiento privado o restringido. No publicar el repositorio ni las plantillas sin permiso. Para la modalidad integrada, configurar un backend autenticado, claves solo en servidor, límites de consumo y facturación explícitamente autorizada.
