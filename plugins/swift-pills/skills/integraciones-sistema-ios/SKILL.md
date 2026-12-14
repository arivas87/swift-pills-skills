---
name: integraciones-sistema-ios
description: "Integraciones con el sistema en iOS y watchOS: Universal Links y AASA, App Intents, ToolIntent y app skills para Siri, notificaciones con respuesta de texto, Now Playing, WatchConnectivity y entrenamientos en watchOS. Úsala al abrir la app desde enlaces o Siri, integrar controles multimedia o notificaciones interactivas, o desarrollar para watchOS."
metadata:
  fuentes:
    - https://www.swiftpills.dev/posts/tu-app-sigue-obligando-a-los-usuarios-a-elegir-idioma-manualmente-ios-26-language-discovery-cambia-las-reglas-del-juego/
    - https://www.swiftpills.dev/posts/probando-universal-links-en-desarrollo-y-la-cdn-de-apple-te-frena-el-modo-alternativo-es-tu-salvavidas/
    - https://www.swiftpills.dev/posts/universal-links-a-escala/
    - https://www.swiftpills.dev/posts/deslizar-desde-cualquier-punto-de-la-pantalla-para-volver-atras-en-uikit-una-experiencia-nativa-mejorada/
    - https://www.swiftpills.dev/posts/sabias-que-puedes-permitir-a-los-usuarios-responder-directamente-desde-una-notificacion-sin-abrir-tu-app/
    - https://www.swiftpills.dev/posts/desarrollar-para-watchos-no-es-ios-en-miniatura-son-mundos-diferentes/
    - https://www.swiftpills.dev/posts/busqueda-en-app-desde-siri-app-intents/
    - https://www.swiftpills.dev/posts/now-playing-ios-27-sesiones-multimedia/
    - https://www.swiftpills.dev/posts/acciones-propias-siri-app-intents/
    - https://www.swiftpills.dev/posts/app-skills-siri-ai-acciones-complejas/
  actualizada: 2026-12-14
---

# Integraciones con el sistema

## Universal Links

Son un contrato entre el **binario** (el entitlement `applinks:dominio`), el **servidor** (el AASA) y el **código** (el parser que decide la pantalla).

- `applinks:*.museo.example` **no** incluye `museo.example`: declara ambos.
- Publica el AASA en `https://dominio/.well-known/apple-app-site-association`: sin extensión, con HTTPS y **sin redirecciones**.
- En `components`, las reglas se evalúan **en orden** y gana la primera que coincide: pon las exclusiones (`"exclude": true`) antes que las reglas generales. Usa `"/"` para el path, `"?"` para la query y `"#"` para el fragmento; tienen que cumplirse todos los componentes declarados. Las `substitutionVariables` y `$(lang)` o `$(region)` evitan duplicar rutas localizadas. Usa `percentEncoded` de forma explícita.
- Que el JSON sea válido no significa que el AASA lo sea. Valídalo en CI con un esquema y una matriz `opens_app` / `opens_web`, sin olvidar las URLs que deben quedarse en la web.
- **CDN de Apple** (iOS 14+): el dispositivo lee `https://app-site-association.cdn-apple.com/a/v1/<dominio>`, que tarda horas en propagarse y no se puede invalidar. Vigila que el origen y la CDN coincidan, comparándolos de forma estructural.
- **En desarrollo:** `applinks:staging.dominio?mode=developer`, firmando con un perfil de desarrollo y activando Associated Domains Development en Ajustes → Desarrollador. Existen también `mode=managed` (MDM) y `developer+managed`. Nunca los dejes en producción. Para staging hacen falta un dominio y HTTPS reales.
- **Parser en Swift:** valida el esquema `https`, una lista de hosts permitidos y los segmentos y parámetros con `URLComponents`, y conviértelo en un enum de destinos. En `.onOpenURL`, navega solo si se reconoce el destino.
- **Diagnostica por capas:** entitlements firmados, origen (certificado, HTTP, cabeceras, redirecciones), contenido y orden de las reglas, CDN, Universal Links Diagnostics y logs de `swcd`, la app y el contexto. Prueba desde Mail o Notas, no escribiendo la URL en Safari. iOS recuerda si el usuario eligió abrir el enlace en la web.

## Siri y App Intents (iOS 27)

### Búsqueda desde Siri

```swift
@available(iOS 27.0, *)
@AppIntent(schema: .system.searchInApp)
struct SearchToolsIntent: ShowInAppSearchResultsIntent {
    static let searchScopes: [StringSearchScope] = [.general]
    var criteria: StringSearchCriteria
    @MainActor func perform() async throws -> some IntentResult {
        ToolNavigation.shared.showSearch(for: criteria.term)   // el mismo estado que usa la UI
        return .result()
    }
}
```

- La consulta que llega desde Siri debe pasar por **la misma lógica** de búsqueda que la del teclado.
- Ya se ejecuta en primer plano: no añadas `openAppWhenRun`. Con varias ventanas, decide qué escena recibe la búsqueda.
- Si hay onboarding o login, conserva la consulta hasta poder mostrarla. Cancela las búsquedas remotas anteriores.
- `IndexedEntity` e `IntentValueQuery` son integraciones complementarias. Prueba primero en Atajos y después con Siri en un dispositivo real.

### Intents propios como herramientas (Siri AI Developer Preview, 27.3)

`@AppIntent(.tool)` hace que el intent conforme `ToolIntent` y Siri lo puede llamar al interpretar una petición en lenguaje natural, rellenando los parámetros a partir de la frase.

```swift
@AppIntent(.tool)
struct LogReadingIntent: AppIntent {
    static let title: LocalizedStringResource = "Registrar lectura"
    static let description = IntentDescription("Guarda las páginas leídas de un libro en una sesión.")

    @Parameter(title: "Libro", description: "El libro que se ha leído")
    var book: BookEntity
    @Parameter(title: "Páginas", description: "Número de páginas leídas en la sesión")
    var pages: Int

    func perform() async throws -> some IntentResult & ProvidesDialog {
        let total = try await ReadingLog.shared.add(pages: pages, to: book)
        return .result(dialog: "Anotadas \(pages) páginas. Llevas \(total).")
    }
}
```

- El **título y la descripción** del intent y de **cada parámetro** son lo que lee el modelo para elegir herramienta, completar argumentos y distinguirla de otras parecidas. Escríbelos concretos y sin ambigüedad; no los trates como texto cosmético.
- Úsalo solo para acciones que se piden en **una frase** y cuyos parámetros salen de esa frase. No lo apliques a `WidgetConfigurationIntent` sin acción real, a pasos intermedios de atajos, a acciones que el usuario debe iniciar explícitamente (pagar, borrar en bloque) ni a intents que ya adoptan un esquema compatible con Siri (`sendMessage`).
- Si el intent adopta un esquema que solo funciona en Atajos, combínalo: `@AppIntent(.tool, schema: .journal.createEntry)`.
- **En cuanto la app declara un solo `ToolIntent`, sus App Shortcuts dejan de estar disponibles para Siri** (siguen en Spotlight y el botón de Acción). No los borres, pero asegúrate de que las herramientas cubren todo lo que resolvían.
- **Entidades:** `@Property`, `@DeferredProperty` y `@ComputedProperty` aceptan `description:`. Controla la exposición con `static let authenticationPolicy: IntentAuthenticationPolicy` en la entidad, `authenticationPolicy: .requiresLocalDeviceAuthentication` en propiedades sensibles y `visibility: .internal` para datos que nunca deben salir de la app (tokens, ids internos). La política de una propiedad solo afecta a lo que Siri muestra: si el **resultado del intent** devuelve datos sensibles, exige la autenticación en el intent.
- **Entidades que crea Siri:** `@AppEntity(.generable)` sobre un `TransientAppEntity` (conforma `GenerableEntity`) permite que Siri construya la entidad desde la frase sin pasar por las queries. Todas sus propiedades deben ser tipos generables y necesita `init()` vacío.
- Para que Siri relacione peticiones con contenido: indexa las entidades en Spotlight o expón una `EnumerableEntityQuery`; asocia vistas o `NSUserActivity` a entidades para el contexto en pantalla («comparte esto»); dona los intents cuando el usuario los usa; da representación `Transferable` a las entidades que viajen a otras apps.

### App skills: tareas de varios pasos

Cuando una petición exige combinar varias herramientas y conocimiento del dominio, añade un **Skills Bundle** (File › New › File from Template › Resource › Skills Bundle, nombre `Skills`, en el target de la app y en *Copy Bundle Resources*).

```text
Skills.skillsbundle/
└── Skills/
    └── preparar-viaje/
        └── SKILL.md
```

```markdown
---
name: preparar-viaje
description: Prepara la app cuando el usuario va a pasar varios días fuera de casa.
---
Si no ha dicho cuántos días estará fuera, pregúntalo primero.
Usa la herramienta de tareas pendientes para obtener las que vencen en ese periodo.
Ofrece completarlas antes de salir o posponerlas al día de vuelta.
No crees recordatorios durante el viaje; programa solo uno para el día de regreso.
```

- Frontmatter con **solo** `name` (1-64 caracteres, minúsculas, dígitos y guiones, sin guiones dobles ni en los extremos, igual que la carpeta) y `description` (una línea, hasta 1024 caracteres). Cuerpo libre de hasta 10 000 caracteres.
- Siri decide si usar la skill **leyendo solo la descripción**: hazla concreta para que la elija y amplia para que cubra las formas habituales de pedirlo.
- Un único `.skillsbundle` por target, una carpeta con un único `SKILL.md` por skill y nada más dentro (ni scripts ni referencias). Los nombres deben ser únicos entre app, extensiones y frameworks embebidos. Si el bundle falta en *Copy Bundle Resources* o no compila, Siri no recibe ninguna skill.
- No es un guion determinista: aporta orden, preferencias entre herramientas, lo que hay que evitar, conocimiento del dominio y cómo aclarar parámetros. Nombra las herramientas por lo que hacen («la herramienta de registrar riego»), **no por su tipo Swift**, y no repitas lo que ya describen los metadatos de App Intents.

### Probar

- Herramientas y skills requieren iOS, iPadOS, macOS o visionOS 27.3 en un **dispositivo con Apple Intelligence** (no el Simulador) y solo se activan en builds de desarrollo o TestFlight interno; en TestFlight externo y App Store se ignoran, así que el código puede publicarse. La API es preview y puede cambiar.
- Prueba variaciones de la misma petición, con la app en primer plano y nombrándola. Además de App Intents Testing, usa el **Siri Integration Advisor** de Xcode 27.3 y el framework **SiriEvaluations** para automatizar peticiones y detectar regresiones.
- Si existen, usa las skills `app-intents-specialist` y `app-intents-whats-new-27`.

## Notificaciones con respuesta de texto (iOS 10+)

- Define una `UNTextInputNotificationAction(identifier:title:options:textInputButtonTitle:textInputPlaceholder:)` dentro de una `UNNotificationCategory` y regístrala al arrancar con `setNotificationCategories`. Asigna `content.categoryIdentifier` a la notificación.
- En `userNotificationCenter(_:didReceive:withCompletionHandler:)`, haz el cast a `UNTextInputNotificationResponse` para leer `userText` y llama **siempre** al `completionHandler`. Si hay trabajo de red, usa tareas en segundo plano.

## Now Playing (iOS 27)

- Adopta `@MainActor @Observable final class LessonSession: @MainActor MediaSessionRepresentable` con `id`, `content` (`GenericContent`, `MusicContent`, `MovieContent` o `BookContent`, con ids estables), `playbackSnapshot` y `commands` (`.play { }`, `.pause { }`), que deben invocar **las mismas acciones** que la UI.
- `MediaPlaybackSnapshot(state:defaultPlaybackRate:elapsedTime:timestamp:)` usa como `timestamp` el **instante real de la medición**. Actualiza al pausar, saltar, cambiar de velocidad o quedarse esperando datos, no cada segundo.
- Configura `AVAudioSession` con `.playback`, crea `MediaSession(model)` y llama a `requestToBecomeApplicationPrimary()`. Guarda la sesión en una propiedad. Para seguir sonando con el dispositivo bloqueado, activa Background Modes → Audio.
- **No mezcles** esta API con `MPNowPlayingInfoCenter` ni `MPRemoteCommandCenter`: el resultado es indefinido. Elige según la versión del sistema. Las sesiones remotas usan `RemoteMediaSessionExtension`.

## Language Discovery (iOS 26)

`Locale.preferredLocales` devuelve los idiomas reales del usuario, deducidos en el dispositivo, con metadatos de dirección del texto, numeración, calendario, moneda y región. No obligues al usuario a elegir en listas ni mantengas tablas culturales escritas a mano.

## Volver atrás desde toda la pantalla (UIKit)

Asigna `interactivePopGestureRecognizer?.delegate = self` en un `UINavigationController` propio, con `gestureRecognizerShouldBegin` que devuelva `viewControllers.count > 1` para no hacer pop del controlador raíz.

## watchOS

- Las versiones de iPhone y Watch desalineadas rompen la instalación, HealthKit y `WCSession`.
- Sincronización: `WCSession` (`sendMessage` puede despertar la app del iPhone; `transferFile` no funciona en el simulador), CloudKit o el almacén clave-valor de iCloud. App Groups no funciona entre iPhone y Watch.
- Cambiar permisos en el iPhone mata la app del Watch: diseña la reconexión y la recuperación de estado.
- **Batería** con `HKWorkoutSession`: refresca menos cuando `isLuminanceReduced` está activo y usa `TimelineSchedule` (1 Hz con la muñeca levantada, cada 10-20 s atenuado) en lugar de redibujar con cada métrica.
- Las fugas se acumulan porque la app casi nunca se reinicia. Un `TabView` anidado provoca fugas.
- Si el reloj se reinicia, `handleActiveWorkoutRecovery` no se llama: comprueba `HKHealthStore().recoverActiveWorkoutSession` al arrancar y guarda tú las métricas propias.
- Usa SwiftUI con watchOS 9 como mínimo. Los crash logs son escasos: registra localmente y envíalos al iPhone por `WCSession`.

Ver también `texto-y-formato-swiftui` (`openURL` frente a `onOpenURL`), `ciclo-de-vida-swiftui` (`.backgroundTask`) y `animaciones-swiftui` (`TimelineView`).
