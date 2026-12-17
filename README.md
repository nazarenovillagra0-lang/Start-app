# START — primera versión

Aplicación web progresiva (PWA) de uso personal, diseñada para Android y con enfoque offline.

## Incluye
- Finanzas: registrar ingresos y gastos, categorías, historial y balance.
- Cocina: guardar recetas, ingredientes, cantidades y preparación.
- Ventas: calcular costo unitario, precio sugerido y ganancia estimada.
- Herramientas: conversiones de unidades y factor para escalar recetas.
- Copias de seguridad: exportar e importar los datos en formato JSON.

## Importante sobre el uso sin internet
La aplicación guarda los datos en el almacenamiento local del navegador. El modo instalable y la caché offline (service worker) requieren abrirla desde una dirección HTTPS o localhost al menos una vez. Abrir el HTML directamente como archivo permite probar las funciones, pero no habilita la instalación PWA/offline garantizada.

## Próximos pasos recomendados
1. Probar el prototipo.
2. Ajustar pantallas y cálculos según el uso real.
3. Publicarlo en un hosting HTTPS para instalarlo en Android.
4. Evaluar empaquetarlo como APK Android si se desea una instalación nativa.

Los datos se guardan en el dispositivo y no se sincronizan automáticamente. Exportá copias de seguridad periódicamente.
