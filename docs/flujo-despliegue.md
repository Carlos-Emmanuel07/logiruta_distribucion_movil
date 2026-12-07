# Flujo de despliegue y distribución — LogiRuta

## 1. Plataformas y canales
- **LogiRuta Cliente:** app pública para usuarios finales en Android y iOS. Usa canales oficiales (Google Play Store y Apple App Store) y pruebas previas antes de abrirla a todos.
- **LogiRuta Conductor:** app interna para repartidores. No debe ir abierta en tiendas públicas ni en búsquedas generales; se maneja con acceso controlado/restringido para la empresa.

## 2. Empaquetado
- **Android:** se usa AAB (Android App Bundle) para publicación en Google Play, generado en Android Studio o CI, además de conocer APK para pruebas puntuales.
- **iOS:** se usa IPA generado desde Xcode con firma y perfil correspondientes para el flujo de Apple.

## 3. Pasos del despliegue y automatización
1. Subir cambios a GitHub usando ramas y versiones claras.
2. Ejecutar compilación y empaquetado (AAB / IPA) de forma automatizada con CI/CD (por ejemplo, GitHub Actions) sin depender de una sola laptop.
3. Firmar el paquete de forma segura (sin subir llaves o contraseñas al repo).
4. Validar permisos, interfaz, rendimiento y privacidad (especialmente ubicación en segundo plano).
5. Enviar al canal correspondiente (interno/restringido para Conductor; tienda oficial para Cliente).

## 4. Cuentas y privacidad
- Las cuentas de desarrollador se registran a nombre de la empresa y se reparten roles/permisos para no concentrar el acceso en una sola persona.
- La solicitud de ubicación en segundo plano debe tener política de privacidad clara, aviso visible al usuario y justificación real de uso.
