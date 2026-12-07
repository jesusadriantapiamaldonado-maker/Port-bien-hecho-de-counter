# Port-bien-hecho-de-counter
# Port de Counter-Strike 1.6 para Android

Proyecto para desarrollar un port Android basado en **Xash3D FWGS**. No es Winlator ni un wrapper de Windows.

## Estado
- [x] Repositorio inicial documentado
- [ ] Integrar y adaptar el motor para el paquete Android propio
- [ ] Diseñar controles táctiles y HUD
- [ ] Probar en dispositivos ARM64
- [ ] Generar y verificar APK instalable

## Base técnica
Motor: https://github.com/FWGS/xash3d-fwgs

Xash3D FWGS declara soporte Android ARM, renderizado GLES y entrada táctil/gamepad. Su documentación Android indica instalar el APK del motor y colocar los datos compatibles del juego en una carpeta `xash` del almacenamiento interno.

**Importante:** este repositorio todavía no contiene un APK ni el código del motor. No se debe afirmar que el port está compilado hasta generar y probar el APK.

## Requisitos de compilación
- Android Studio o Android command-line tools
- Git
- Python
- Ninja
- CMake
- Android SDK y NDK compatibles con la versión del motor

La compilación debe seguir las instrucciones oficiales del repositorio de Xash3D FWGS. Clonar con submódulos; no usar el ZIP automático de GitHub, porque puede omitir dependencias externas.

## Datos del juego
Usa únicamente archivos de juego obtenidos legalmente y compatibles con el motor. El instalador `.exe` de Windows no es un APK ni convierte por sí solo el juego en una aplicación Android.
