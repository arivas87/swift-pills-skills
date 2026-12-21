---
name: swift-multiplataforma
description: "Swift fuera de las apps de Apple: Android con swift-java, Windows, Embedded Swift, WebAssembly con Elementary, Server-Sent Events con Vapor y swift-subprocess. Úsala para compartir lógica Swift con Android, Windows, servidor o web, escribir firmware o herramientas de línea de comandos, o gestionar configuración en servicios Swift."
metadata:
  fuentes:
    - https://www.swiftpills.dev/posts/swift-subprocess-el-futuro-del-scripting-en-swift-o-solo-una-ilusion/
    - https://www.swiftpills.dev/posts/gestionar-configuracion-en-swift-sigue-siendo-un-dolor-de-cabeza-con-codigo-disperso-y-acoplado-swift-configuration-1-0-cambia-las-reglas/
    - https://www.swiftpills.dev/posts/swift-en-android-es-oficial/
    - https://www.swiftpills.dev/posts/swift-en-windows-un-ano-de-refinamiento/
    - https://www.swiftpills.dev/posts/elementary-y-elementaryui-swift-del-servidor-al-navegador/
    - https://www.swiftpills.dev/posts/embedded-swift-mejoras-swift-6-4/
    - https://www.swiftpills.dev/posts/swift-cierra-2025-como-un-lenguaje-verdaderamente-universal-del-servidor-al-microcontrolador/
    - https://www.swiftpills.dev/posts/server-sent-events-con-vapor/
  actualizada: 2026-12-21
---

# Swift multiplataforma

**Patrón común:** la lógica de negocio, los modelos, el parseo y los algoritmos van en un paquete Swift compartido; la interfaz es nativa en cada plataforma. Reserva `#if os(...)` para la integración con la plataforma. Swift Testing funciona en todas ellas.

## Android

- El SDK oficial está disponible desde las previews de Swift 6.3. Compila a nativo con LLVM e incluye Foundation y Dispatch.
- Interoperabilidad con **swift-java**: `jextract` genera bindings para llamar a Swift desde Java (con el modo JNI admite versiones antiguas de Android) y `wrap-java` permite usar APIs de Java desde Swift.
- Usa `@available(Android 33, *)` e `if #available(Android 33, *)` para APIs recientes, con compatibilidad desde API 28.

## Windows

- No hay estabilidad de ABI: liga la app a una versión concreta del runtime. **No dependas del orden de `Path`**, porque con varias toolchains puede cargarse el runtime equivocado.
- **`-static-stdlib`** (Experimental Swift SDK) para herramientas de un solo binario y para CI: versión fija, LTO y eliminación de código muerto. A cambio, el binario es mayor y una corrección de seguridad obliga a recompilar. Solo afecta a las librerías de Swift.
- **Side-by-side** (manifiestos SxS) para apps que comparten DLL.
- `libswiftCore.lib` es la librería estática y `swiftCore.lib` la de importación de la DLL: compilador, autoenlace y linker deben coincidir.
- Instalación: `winget install --id Swift.Toolchain` junto con el SDK de Windows y las herramientas de C++ de Visual Studio. Para editar, la extensión oficial de VS Code.
- Win32: `-enable-experimental-feature ImportMacroAliases` permite llamar a `CreateFile` sin el sufijo `W`. La toolchain genera SBOM.

## Embedded Swift (experimental)

Es un subconjunto de Swift para microcontroladores, firmware y bare metal: sin reflexión ni metadatos dinámicos y con los genéricos especializados en compilación.

- **Swift 6.4** añade existenciales `any` también para valores, `throws` sin tipo, metatipos completos (`any Command.Type`), `Double(String)` y task groups con errores.
- Pasar un existencial a una API genérica sigue sin estar permitido.
- `any Error` puede reservar memoria en el heap: en firmware sin asignaciones dinámicas, usa `throws(MiError)`.
- Activa los diagnósticos `PerformanceHints` para ver costes ocultos como llamadas indirectas o metadatos.
- Swift 6.3 trajo `InlineArray`, `Span` y mejor interoperabilidad con C.

## Web: Elementary y ElementaryUI

- **Elementary:** HTML tipado con un result builder, sin Foundation ni reflexión. Implementa `HTMLDocument` con `head` y `body`. Puede renderizar en streaming (`AsyncForEach`). Tiene integraciones para Vapor y Hummingbird. No incluye estado reactivo; para interactividad desde el servidor, combínalo con HTMX.
- **ElementaryUI:** Swift compilado a WebAssembly en el navegador. Usa `@View`, `@State`, `@Binding`, `@Reactive` (equivalente a `@Observable`, compatible con Embedded), `@Environment`, `.onClick`, `task`, `withAnimation` y se monta con `Application(View()).mount(in: "#app")`.
- **Es un framework web, no SwiftUI:** un `div` es un `div` y el diseño lo hace CSS. Siguen importando la semántica HTML y la accesibilidad.
- Usa el target `-embedded` del SDK de Wasm para que el binario sea pequeño, con sus limitaciones (las claves de `ForEach` deben poder convertirse a texto).
- Requisitos: Swift 6.3+, un SDK de Wasm de la misma versión, Node 22+ y la plantilla Vite (`npx degit elementary-swift/starter-vite`).
- Todavía no hay hidratación: usa islas (página generada con Elementary y aplicaciones ElementaryUI montadas en contenedores). Es un proyecto temprano.

## Servidor: Server-Sent Events con Vapor

Usa SSE cuando el servidor solo tiene que **empujar** actualizaciones (progreso, lecturas, estado) y las órdenes del cliente pueden ir en peticiones HTTP normales; si necesitas canal bidireccional, usa WebSocket.

- Formato: `Content-Type: text/event-stream`, texto UTF-8, `event:` para el nombre, `data:` para el contenido (varias líneas `data:` se unen con `\n`) e `id:` para reanudar. **Cada evento termina con una línea en blanco**; la red puede partir o juntar eventos, así que nunca asumas un evento por fragmento.
- En Vapor 4, `Response.Body(managedAsyncStream:)` escribe el cuerpo por partes desde un bloque `async`: la respuesta termina cuando el bloque vuelve y se marca como error si lanza. La librería `vapor-sse` añade `req.sse`, pone las cabeceras y serializa valores `Encodable` como JSON.

```swift
import Vapor
import SSE

struct Lectura: Encodable, Sendable { let sector: String; let litros: Int }

app.get("riego", "eventos") { req in
    req.sse { stream in
        for try await lectura in controlador.lecturas(desde: req.lastEventID) {
            try await stream.send(event: "riego", data: lectura)
        }
        try await stream.send(event: "fin", data: "Ciclo completado")
    }
}
```

- Da a cada evento un `id:` estable. Al reconectar, `EventSource` envía `Last-Event-ID`, que Vapor expone como `req.lastEventID`; el servidor debe conservar los eventos para reanudar desde ahí. Si basta con el estado actual, envía una instantánea al abrir cada conexión.
- En el navegador, registra los eventos por nombre (`addEventListener("riego", ...)`) y llama a `close()` al recibir el evento final: si el servidor cierra y el cliente no, `EventSource` reconecta y el flujo empieza de nuevo.
- En iOS no hay `EventSource`: lee con `URLSession.bytes(for:)` (`for try await line in bytes.lines`), acumula líneas hasta la línea en blanco e implementa tú la reconexión con `Last-Event-ID`.
- Prueba con `curl -N` (sin búfer). Si en local llega evento a evento y en producción todo junto, el proxy está acumulando: desactiva `proxy_buffering` en Nginx para esa ruta. Envía comentarios SSE periódicos (`: ping`) para mantener viva la conexión en periodos sin datos.

## Swift Configuration 1.0

```swift
let config = ConfigReader(providers: [
    EnvironmentVariablesProvider(),                                   // mayor prioridad
    try await FileProvider<JSONSnapshot>(filePath: "/etc/config.json")
])
let timeout = config.int(forKey: "http.timeout", default: 60)
```

- Separa dónde se lee la configuración de dónde viene: las librerías reciben un `ConfigReader` sin imponer el origen.
- Proveedores: variables de entorno, ficheros JSON o YAML, argumentos de línea de comandos y `ConfigProvider` propios.
- Admite recarga en caliente, observadores, espacios de nombres, registro de accesos y **ocultación de secretos** en los logs.

## swift-subprocess

- Sustituye a `Process` con async/await: `run(.name("git"), arguments: [...])`. Es multiplataforma y requiere Swift 6.1.
- Necesita un paquete de SwiftPM con un target ejecutable, así que no es scripting ligero. Úsalo en herramientas CLI y automatización compleja; para tareas triviales, Bash sigue siendo más simple.

Ver también `lenguaje-swift` (`throws` tipados, `anyAppleOS`), `concurrencia-swift` y `firma-y-distribucion` (plugins de SwiftPM).
