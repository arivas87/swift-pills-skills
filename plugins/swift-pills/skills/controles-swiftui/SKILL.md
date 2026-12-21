---
name: controles-swiftui
description: "Controles e interacción en SwiftUI: @FocusState, Toggle y botones personalizados (Liquid Glass), swipeActions, contextMenu, drag & drop con Transferable, WebView y AsyncImage con caché. Úsala al construir formularios, controles propios, menús contextuales, colecciones con gestos, contenido web o imágenes remotas."
metadata:
  fuentes:
    - https://www.swiftpills.dev/posts/gauge-progressview-o-slider-en-swiftui-cual-usar-en-cada-caso/
    - https://www.swiftpills.dev/posts/cuatro-formas-de-previsualizar-documentos-en-swiftui-y-no-conoces-cual-usar-aqui-esta-la-guia-definitiva/
    - https://www.swiftpills.dev/posts/listas-interactivas-en-macos-con-swiftui-seleccion-doble-clic-y-menus-contextuales-unificados/
    - https://www.swiftpills.dev/posts/transferable-el-protocolo-que-revoluciona-copiar-compartir-y-arrastrar-datos-en-swiftui/
    - https://www.swiftpills.dev/posts/asyncimage-cache-http-ios-27/
    - https://www.swiftpills.dev/posts/drag-containers-swiftui-ios-27/
    - https://www.swiftpills.dev/posts/reordenacion-nativa-contenedores-swiftui-ios27/
    - https://www.swiftpills.dev/posts/acciones-deslizamiento-layouts-personalizados-swiftui-ios-27/
    - https://www.swiftpills.dev/posts/cambiar-forma-botones-lg/
    - https://www.swiftpills.dev/posts/webview-nativo-swiftui-ios-26/
    - https://www.swiftpills.dev/posts/togglestyle-personalizados-swiftui-sf-symbols/
    - https://www.swiftpills.dev/posts/controlando-foco-swiftui-focusstate/
    - https://www.swiftpills.dev/posts/glass-effect-container-liquid-glass-swiftui/
    - https://www.swiftpills.dev/posts/menus-contextuales-en-swiftui-mucho-mas-que-una-pulsacion-larga/
  actualizada: 2026-12-21
---

# Controles e interacción en SwiftUI

## Foco con @FocusState

```swift
enum Field: Hashable { case recipient, street, postalCode }
@FocusState private var focusedField: Field?        // nil = ningún campo enfocado

TextField("Destinatario", text: $recipient)
    .focused($focusedField, equals: .recipient)
    .submitLabel(.next)
    .onSubmit { focusedField = .street }
```

- La relación es bidireccional: el toque actualiza el estado y asignar desde código mueve el foco. Con `nil` se cierra el teclado.
- Para validar, lleva el foco al primer campo con error.
- Usa un caso por cada posición; dos campos con el mismo valor son ambiguos.
- Para componentes reutilizables, recibe `FocusState<Field?>.Binding`. El `@FocusState` vive en la vista que decide la navegación.
- `.searchFocused($isSearchFocused)` para `.searchable`. Hay más APIs de foco: `focusable()`, `focusScope`, `defaultFocus`. No lo confundas con `dismiss`.

## Elegir el control

- `Gauge` para un valor medido de solo lectura, con estilos `.linearCapacity` y `.accessoryCircular`.
- `ProgressView` para el avance de una tarea.
- `Slider` para un valor que el usuario ajusta.

## ToggleStyle personalizados

```swift
struct SymbolToggleStyle: ToggleStyle {
    var onSymbol = "checkmark.circle.fill", offSymbol = "circle", mixedSymbol = "minus.circle.fill"
    func makeBody(configuration: Configuration) -> some View {
        Button { configuration.isOn.toggle() } label: {
            HStack {
                configuration.label
                Spacer()
                Image(systemName: configuration.isMixed ? mixedSymbol : configuration.isOn ? onSymbol : offSymbol)
                    .contentTransition(.symbolEffect(.replace))
            }
            .contentShape(.rect)
        }
        .buttonStyle(.plain)
    }
}
extension ToggleStyle where Self == SymbolToggleStyle { static var symbol: Self { .init() } }
```

- `Toggle("Todo", sources: $items, isOn: \.isEnabled)` produce `isMixed` cuando los valores no coinciden.
- Para decorar sin reimplementar, usa `Toggle(configuration).padding().background(...)`.
- `.toggleStyle(.symbol)` en un contenedor se propaga a sus hijos.

## Botones Liquid Glass

- `.buttonStyle(.glass)` o `.glassProminent` (iOS 26). Cambia la forma con `.buttonBorderShape(.circle)`, `.capsule` o `.roundedRectangle(radius:)`, **no** con `clipShape`: este recorta después y rompe los efectos y estados.
- Usa círculo para iconos sueltos y cápsula para botones con texto. Se puede aplicar a un contenedor y sobrescribir en un hijo.
- En versiones anteriores, envuelve el estilo en un `ViewModifier` con `#available(iOS 26, *)` y `.bordered` como alternativa.

### Liquid Glass en vistas propias: GlassEffectContainer (iOS 26)

- Agrupa en un `GlassEffectContainer` las vistas con `.glassEffect()` que deban fundirse o transformarse entre sí; SwiftUI las dibuja juntas. No lo uses para controles del sistema (toolbars, barras), que ya gestionan su cristal.
- El `spacing` del contenedor no es el del stack: decide a qué distancia empiezan a atraerse los bordes del cristal. Ajústalo con el tamaño real de los controles, sin tocar el `spacing` del `HStack`.
- Aplica `.glassEffect()` **después** de los modificadores de tamaño, relleno y aspecto: el cristal toma la geometría final.
- Para que varios controles compartan una sola forma también en reposo, usa `.glassEffectUnion(id:namespace:)` con el mismo id y `@Namespace`. Cada control sigue siendo un botón independiente: mantén su etiqueta y `.accessibilityAddTraits(.isSelected)` en el elegido.

```swift
@available(iOS 26.0, *)
struct MapModePicker: View {
    @Binding var mode: MapMode
    @Namespace private var glass
    var body: some View {
        GlassEffectContainer(spacing: 16) {
            HStack(spacing: 8) {
                ForEach(MapMode.allCases) { option in
                    Button { mode = option } label: {
                        Image(systemName: option.symbol).frame(width: 44, height: 44)
                    }
                    .buttonStyle(.plain)
                    .accessibilityLabel(option.title)
                    .accessibilityAddTraits(mode == option ? .isSelected : [])
                    .glassEffect()
                    .glassEffectUnion(id: "mapMode", namespace: glass)
                }
            }
        }
    }
}
```

- Para animar la aparición de una forma junto a otra, da a cada efecto un id distinto con `.glassEffectID(_:in:)` en el mismo `@Namespace` e inserta la vista dentro de `withAnimation`. La transición por defecto, `.matchedGeometry`, hace que el cristal salga de la forma cercana.
- Si la forma nueva aparece lejos, usa `.glassEffectTransition(.materialize)` para que el material se anime en su sitio; `.identity` la suprime.
- Unión e id son cosas distintas: `glassEffectUnion` dibuja una sola forma; `glassEffectID` identifica formas separadas para coordinar su animación.

## swipeActions fuera de List (iOS 27)

```swift
ScrollView {
    LazyVStack { ForEach(items) { card($0).swipeActions(edge: .trailing, allowsFullSwipe: false) { ... } } }
}
.swipeActionsContainer()      // en el ScrollView; sin esto, el gesto falla en silencio
```

- La variante `swipeActions { } onPresentationChanged: { isPresented in }` informa de un estado transitorio. Protege la escritura: `else if activeID == item.id { activeID = nil }`.
- Las acciones destructivas llevan `role: .destructive` y `allowsFullSwipe: false` o confirmación.
- Ofrece siempre una alternativa visible o un menú contextual, sobre todo en versiones anteriores, donde el gesto no existe.

## Menús contextuales

El contenido de `.contextMenu` es un `@ViewBuilder` que se reconstruye **cada vez que se abre**: lee el estado actual ahí mismo, sin cachear títulos ni copias del modelo.

```swift
.contextMenu {
    Button(receta.esFavorita ? "Quitar de favoritas" : "Marcar favorita",
           systemImage: receta.esFavorita ? "star.slash" : "star") { alternarFavorita() }
    Button("Publicar", systemImage: "paperplane") { publicar() }
        .disabled(!receta.estaCompleta)          // visible pero inactiva: el usuario descubre que existe
    Section("Compartir") {
        ShareLink(item: receta.nombre)
        Button("Copiar ingredientes", systemImage: "doc.on.doc") { copiar() }
            .keyboardShortcut("c", modifiers: [.command, .shift])   // se muestra en iPad y Mac
    }
    Menu("Eliminar", systemImage: "trash") {     // submenú: segundo paso antes de lo destructivo
        Button("Confirmar eliminación", role: .destructive) { borrar() }
    }
}
```

- Usa `Button(_:systemImage:role:action:)`: icono siempre, y `role: .destructive` en las acciones que borran. Dos `Text` en la etiqueta del botón dan título y subtítulo.
- Agrupa con `Section("Título")` o `Divider()`; un `Section` sin título actúa como divisor.
- Esconde las acciones destructivas en un `Menu` anidado en lugar de lanzar una alerta de confirmación desde el menú.
- Oculta con `if` lo que no tiene sentido en ese estado; usa `.disabled` cuando quieras que la acción siga siendo descubrible.
- Controles dentro del menú: `Toggle` (muestra la marca), `Picker` con `.pickerStyle(.menu)` (submenú) o `.inline` (opciones en el mismo nivel), `ControlGroup` con `.controlGroupStyle(.compactMenu)` para una fila de iconos (iOS 16.4) y `.pickerStyle(.palette)` para una selección rápida de colores con `.tint` en cada etiqueta (iOS 17).
- `.menuOrder(.fixed)` conserva el orden aunque el menú se abra hacia arriba. `.menuActionDismissBehavior(.disabled)` lo deja abierto tras pulsar, para contadores o interruptores.
- Vista previa propia (iOS 16): `.contextMenu { ... } preview: { ResumenReceta(receta).frame(width: 280) }`, con un tamaño fijo. Si solo quieres conservar las esquinas de la vista original, usa `.contentShape(.contextMenuPreview, RoundedRectangle(cornerRadius: 12))`.
- **Un menú para toda la lista (iOS 16):** en lugar de un `.contextMenu` por fila, usa `.contextMenu(forSelectionType: Item.ID.self) { ids in ... } primaryAction: { ids in abrir(ids) }` sobre la `List` con `selection`. Recibes las filas seleccionadas; un conjunto vacío significa que se pulsó en blanco (ofrece «Nuevo…»). `primaryAction` responde al toque en iOS y al doble clic o Return en macOS.
- Comprueba la versión mínima de cada API antes de usarla y aporta una alternativa con `#available`.

## Reordenación (iOS 27)

```swift
LazyVStack { ForEach(projects) { Text($0.name) }.reorderable() }
    .reorderContainer(for: Project.self) { difference in projects.apply(difference: difference) }
```

## Drag & drop

- **Transferable:** usa `CodableRepresentation(contentType: .miTipo)` con un `UTType(exportedAs:)` declarado en el proyecto, `DataRepresentation`, `FileRepresentation` para ficheros grandes y `ProxyRepresentation(exporting: \.titulo)` como alternativa de texto. `String`, `Data`, `URL`, `Image` y `AttributedString` ya son `Transferable`.
- Básico: `.draggable(nota)` y `.dropDestination(for: Nota.self) { items, location in ...; return true }`.
- **Drag Containers (iOS 27):** la celda solo expone el id y el contenedor resuelve el payload.

```swift
TicketCard(ticket: t).draggable(containerItemID: t.id)
// contenedor:
.dragContainer(for: Ticket.self) { ids in let s = Set(ids); return tickets.filter { s.contains($0.id) && $0.canMove } }
.dragContainerSelection(selectedIDs)          // si arrastras uno seleccionado, se mueven todos los seleccionados
.dragConfiguration(DragConfiguration(allowMove: true))
```

- Devolver `[]` cancela el arrastre.
- `itemID: \.code` para tipos que no son `Identifiable`.
- Usa `@Namespace` con `in:` y `containerNamespace:` si hay varios contenedores del mismo tipo.
- `DragConfiguration` declara operaciones, no muta el modelo.

## WebView nativo (iOS 26)

- Necesita `import SwiftUI` e `import WebKit` en el mismo archivo (cross-import overlay). Lo mínimo es `WebView(url:)`.
- Con estado: `@State private var page = WebPage()`, `WebView(page)` y `.task { page.load(URLRequest(url: url)) }`. `WebPage` es `@Observable` y expone `title`, `isLoading`, `estimatedProgress`, `url`, `backForwardList` y `hasOnlySecureContent`.
- `load` devuelve una secuencia de eventos de navegación (`for try await`). `try await page.callJavaScript("return ...")` es async: trata el contenido como externo.
- Modificadores: `.webViewContentBackground(.hidden)`, `.webViewMagnificationGestures`, `.webViewLinkPreviews`, `.webViewTextSelection` y `.findNavigator(isPresented:)`.
- Para versiones anteriores, aísla la vista moderna con `@available` y mantén un `UIViewRepresentable` de `WKWebView`.

## AsyncImage y caché (iOS 27)

- `AsyncImage` usa la caché HTTP estándar: depende de las cabeceras del servidor (`Cache-Control: public, max-age=31536000, immutable`, `ETag`).
- Versiona las URLs (`avatar-v17.png` o `?v=17`). Nunca uses un `?cacheBust` aleatorio.
- `AsyncImage(request:)` con `cachePolicy` (`.returnCacheDataElseLoad` para recursos inmutables) y `timeoutInterval`. Evita `.reloadIgnoringLocalCacheData` como arreglo general.
- `.asyncImageURLSession(Sessions.catalog)` con una sesión **estable** (estática) y su `URLCache`. Nunca crees una `URLSession` en `body`.
- Para galerías grandes, prefetch, downsampling o prioridades, usa una pipeline o librería de imágenes dedicada.

## Documentos y macOS

- Quick Look (`.quickLookPreview($url)`, con `import QuickLook`) para lo más simple. PDFKit (`PDFView` en un representable) para PDFs avanzados. `WebView` o `WKWebView` para incrustar. `UIDocumentInteractionController` para las acciones del sistema.
- Listas de macOS: `List(items, selection: $selectionID)` con el menú por selección de la sección anterior. El doble clic y Return van en `primaryAction`; no uses `onTapGesture(count: 2)`. `.contentShape(.rect)` hace pulsable toda la fila.

Ver también `texto-y-formato-swiftui`, `animaciones-swiftui` y `presentaciones-swiftui`.
