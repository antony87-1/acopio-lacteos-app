# Comparación de frameworks multiplataforma

## Objetivo

Se comparan Kotlin Multiplatform (KMP), Flutter y React Native para elegir tecnología en proyectos móviles y justificar el uso de KMP en QoriMilk. La comparación considera información oficial disponible a agosto de 2026.

## Cuadro comparativo

| Dimensión | Kotlin Multiplatform | Flutter | React Native |
|---|---|---|---|
| **Lenguaje y curva de aprendizaje** | Usa Kotlin. Es una transición directa para equipos Android; exige aprender `source sets`, Gradle y la separación entre código común y específico. | Usa Dart y un modelo declarativo basado en widgets. El equipo debe incorporar un lenguaje y ecosistema nuevos. | Usa JavaScript o TypeScript con React y JSX. Es accesible para equipos web, aunque requiere conocer también herramientas y conceptos móviles nativos. |
| **Estrategia de UI** | Permite elegir: UI nativa por plataforma o UI compartida con Compose Multiplatform. Compose es estable para Android, iOS y Desktop (JetBrains, 2025). | Comparte la UI mediante su propio árbol de widgets y motor de renderizado; no traduce normalmente cada widget a un control del sistema (Flutter, 2026a). | Los componentes React se representan mediante componentes nativos de la plataforma; la Nueva Arquitectura utiliza Fabric y JSI (Meta, 2024). |
| **Qué se comparte** | Comparte lógica, datos, red y pruebas; opcionalmente también la UI. Las APIs particulares se aíslan con implementaciones específicas como `expect`/`actual` (JetBrains, 2026a). | Comparte la mayor parte de la lógica y la UI. Configuración, permisos, integraciones especiales y algunos complementos conservan código por plataforma. | Comparte componentes y lógica en JavaScript/TypeScript. Los módulos nativos, configuración de compilación y adaptaciones particulares se mantienen por plataforma. |
| **Rendimiento y resultado técnico** | Genera artefactos adecuados para cada objetivo: JVM en Android/Desktop y binarios nativos mediante Kotlin/Native en iOS. Mantiene acceso directo a APIs de plataforma. | En producción compila Dart a código máquina para plataformas nativas y usa su motor para dibujar la interfaz; en web compila a JavaScript o WebAssembly (Flutter, 2026a). | Ejecuta JavaScript normalmente con Hermes y monta vistas nativas. JSI permite comunicación directa entre JavaScript y C++ sin la serialización del puente antiguo (Meta, 2024). |
| **Ecosistema y madurez** | KMP fue declarado estable en noviembre de 2023; Compose Multiplatform es estable actualmente en Android, iOS y Desktop (JetBrains, 2023; JetBrains, 2025). Su ecosistema crece, pero algunas librerías aún no cubren todos los objetivos. | Su primera versión estable fue Flutter 1.0 en diciembre de 2018. Cuenta con documentación extensa, paquetes y soporte oficial para móvil, web y escritorio (Sneath, 2018; Flutter, 2026b). | Es de código abierto desde 2015 y posee un ecosistema amplio relacionado con React y npm. La Nueva Arquitectura pasó a ser predeterminada en React Native 0.76 en 2024 (Occhino, 2015; Meta, 2024). |
| **Respaldo y uso en producción** | Desarrollado por JetBrains. Casos oficiales incluyen Sony, H&M, Duolingo, Philips y otras organizaciones que comparten lógica o UI (JetBrains, 2026b). | Respaldado por Google. Se usa en aplicaciones de Google y de empresas como BMW, ByteDance y Betterment (Sneath, 2022). | Creado y respaldado por Meta, con participación comunitaria. El escaparate oficial incluye Facebook, Microsoft Office, Amazon y Shopify (Meta, s. f.). |
| **Entorno de desarrollo y Windows** | En Windows se pueden desarrollar y compilar Android y Desktop. El código compartido de iOS puede prepararse, pero compilar, ejecutar y publicar iOS requiere macOS y Xcode. | En Windows se desarrollan Android, web y Windows. La compilación de iOS requiere macOS y Xcode (Flutter, 2026c). | En Windows se desarrolla Android; la compilación nativa de iOS requiere macOS y Xcode. Windows Desktop depende de una plataforma adicional mantenida principalmente por Microsoft. |

## Conclusión del equipo

Elegiríamos **Kotlin Multiplatform** cuando sea importante compartir reglas de negocio sin perder acceso a GPS, cámara, almacenamiento y otras APIs nativas, o cuando un equipo ya domine Kotlin. Es una buena opción para QoriMilk porque permite centralizar la lógica de productores, acopios, rutas, incidencias y sincronización, mientras mantiene adaptaciones por plataforma.

Elegiríamos **Flutter** para un producto nuevo que necesite una interfaz muy uniforme, rápida de construir y compartida entre móvil, web y escritorio. Su principal costo sería incorporar Dart y aceptar que la UI depende del motor y del sistema de widgets de Flutter.

Elegiríamos **React Native** cuando el equipo tenga experiencia sólida en React y TypeScript, quiera aprovechar su ecosistema y el objetivo principal sea Android/iOS. Las integraciones nativas y la compatibilidad de dependencias deben evaluarse desde el inicio.

El curso usa **KMP** porque combina reutilización de código con interoperabilidad nativa y permite aprender a separar lógica común de implementaciones específicas. Además, el alcance Android y Desktop puede desarrollarse desde Windows, dejando iOS preparado para compilarse posteriormente en macOS. Esta elección también coincide con las necesidades de QoriMilk: funcionamiento sin conexión, reglas compartidas de conciliación y acceso a capacidades del dispositivo.

## Referencias

Flutter. (2026a). *Flutter architectural overview*. https://docs.flutter.dev/resources/architectural-overview

Flutter. (2026b). *Supported deployment platforms*. https://docs.flutter.dev/reference/supported-platforms

Flutter. (2026c). *Build for and integrate with multiple platforms*. https://docs.flutter.dev/platform-integration

JetBrains. (2023). *What's new in Kotlin 1.9.20*. Kotlin Documentation. https://kotlinlang.org/docs/whatsnew1920.html

JetBrains. (2025). *Stability of supported platforms*. Kotlin Multiplatform Documentation. https://kotlinlang.org/docs/multiplatform/supported-platforms.html

JetBrains. (2026a). *What is Kotlin Multiplatform*. Kotlin Multiplatform Documentation. https://kotlinlang.org/docs/multiplatform/kmp-overview.html

JetBrains. (2026b). *Kotlin case studies*. https://kotlinlang.org/case-studies/

Meta Platforms, Inc. (s. f.). *Who is using React Native?* https://reactnative.dev/showcase.html

Meta Platforms, Inc. (2024). *The New Architecture is here*. React Native. https://reactnative.dev/blog/2024/10/23/the-new-architecture-is-here

Occhino, T. (2015, 26 de marzo). *React Native: Bringing modern web techniques to mobile*. React Native. https://reactnative.dev/blog/2015/03/26/react-native-bringing-modern-web-techniques-to-mobile

Sneath, T. (2018, 4 de diciembre). *Flutter 1.0: Google's portable UI toolkit*. Google Developers Blog. https://developers.googleblog.com/en/flutter-10-googles-portable-ui-toolkit/

Sneath, T. (2022, 3 de febrero). *Announcing Flutter for Windows*. Google Developers Blog. https://developers.googleblog.com/announcing-flutter-for-windows/
