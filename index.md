## How to Use SwiftUI in an Old UIKit iOS Project (Step‑by‑Step Guide)

Modernizing a large, battle‑tested UIKit app can feel risky. **SwiftUI** offers a faster, more declarative way to build UI, but most real‑world products still have years of UIKit code they can’t just throw away.

This post shows **how to embed SwiftUI inside an existing UIKit iOS project**, how to wrap old UIKit views so they work nicely in SwiftUI, and **when this hybrid approach is worth it**.

---

## 1. When (and Why) to Bring SwiftUI into UIKit

**SwiftUI** is:

- **Declarative**: you describe *what* the UI should look like, not *how* to build it step‑by‑step.
- **Reactive**: when state changes, the UI updates automatically.
- **Cross‑platform**: the same code can target iOS, macOS, watchOS, and tvOS.

But most production apps:

- **Are UIKit‑based**.
- **Support older iOS versions**.
- **Have a lot of custom UIKit views and controllers**.

**The good news:** you don’t need a full rewrite. You can **incrementally adopt SwiftUI**:

- Start with one new screen or component.
- Embed it into your existing navigation.
- Gradually expand as you gain confidence.

---

## 2. Prerequisites and Project Setup

### 2.1 Requirements

- **Xcode**: 15+ (SwiftUI works from Xcode 11 onward, but newer Xcode versions fix many early bugs).
- **iOS Deployment Target**:
  - **Minimum for SwiftUI**: iOS 13.
  - If your app supports iOS \< 13, you must **conditionally use SwiftUI** (e.g., only for newer OS versions) or keep certain flows UIKit‑only.

### 2.2 Adding SwiftUI to an Existing UIKit Target

1. **Enable Swift** (if your project is Objective‑C only):
   - Add a new Swift file (e.g., `Dummy.swift`).
   - Let Xcode create the bridging header if needed.

2. **Create a SwiftUI View**:
   - `File → New → File… → SwiftUI View`.
   - Name it something like `ProfileSummaryView.swift`.

Example SwiftUI view:

```swift
import SwiftUI

struct ProfileSummaryView: View {
    let username: String
    let bio: String

    var body: some View {
        VStack(spacing: 16) {
            Text(username)
                .font(.title)
                .fontWeight(.bold)

            Text(bio)
                .font(.body)
                .foregroundColor(.secondary)
                .multilineTextAlignment(.center)

            Button(action: {
                print("Edit profile tapped")
            }) {
                Text("Edit Profile")
                    .padding(.horizontal, 24)
                    .padding(.vertical, 12)
                    .background(Color.accentColor)
                    .foregroundColor(.white)
                    .cornerRadius(12)
            }
        }
        .padding()
    }
}
```

You now have a SwiftUI view ready to be embedded into UIKit.

---

## 3. Embedding SwiftUI Inside UIKit with `UIHostingController`

The main bridge from **UIKit → SwiftUI** is `UIHostingController`.

### 3.1 Replacing a Detail Screen with SwiftUI

Imagine you have a `ProfileViewController` in UIKit and you want part (or all) of it to be SwiftUI.

```swift
import UIKit
import SwiftUI

class ProfileViewController: UIViewController {

    private let username = "Sahan"
    private let bio = "iOS engineer, coffee addict, and SwiftUI explorer."

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .systemBackground
        title = "Profile"

        embedSwiftUIView()
    }

    private func embedSwiftUIView() {
        let swiftUIView = ProfileSummaryView(
            username: username,
            bio: bio
        )

        let hostingController = UIHostingController(rootView: swiftUIView)

        addChild(hostingController)
        hostingController.view.translatesAutoresizingMaskIntoConstraints = false
        view.addSubview(hostingController.view)

        NSLayoutConstraint.activate([
            hostingController.view.topAnchor.constraint(equalTo: view.safeAreaLayoutGuide.topAnchor),
            hostingController.view.leadingAnchor.constraint(equalTo: view.leadingAnchor),
            hostingController.view.trailingAnchor.constraint(equalTo: view.trailingAnchor),
            hostingController.view.bottomAnchor.constraint(equalTo: view.bottomAnchor)
        ])

        hostingController.didMove(toParent: self)
    }
}
```

**What’s happening:**

- `UIHostingController` wraps your SwiftUI view as a normal `UIViewController`.
- You add it as a child view controller, then pin its view with Auto Layout.

This lets you **drop SwiftUI views into any existing `UIViewController`**.

### 3.2 Pushing a SwiftUI Screen from UIKit Navigation

You can also **push an entire SwiftUI screen**:

```swift
func showSettings() {
    let settingsView = SettingsView() // a SwiftUI view

    let hostingController = UIHostingController(rootView: settingsView)
    navigationController?.pushViewController(hostingController, animated: true)
}
```

From UIKit’s perspective, this is just another view controller on the stack.

---

## 4. Going the Other Way: Using UIKit Inside SwiftUI

Sometimes you have:

- A complex legacy UIKit control.
- A third‑party UIKit‑only component.

You can wrap these in SwiftUI using **`UIViewRepresentable`** or **`UIViewControllerRepresentable`**.

### 4.1 Wrapping a `UIView` with `UIViewRepresentable`

Example: a custom UIKit `TagListView`.

```swift
import SwiftUI
import UIKit

// Your existing UIKit view
class TagListView: UIView {
    var tags: [String] = [] {
        didSet { reload() }
    }

    private func reload() {
        // Layout tags as labels/buttons…
    }
}

// SwiftUI wrapper
struct TagListSwiftUIView: UIViewRepresentable {
    var tags: [String]

    func makeUIView(context: Context) -> TagListView {
        let view = TagListView()
        return view
    }

    func updateUIView(_ uiView: TagListView, context: Context) {
        uiView.tags = tags
    }
}
```

Usage inside SwiftUI:

```swift
struct InterestsView: View {
    let tags: [String]

    var body: some View {
        VStack(alignment: .leading, spacing: 8) {
            Text("Interests")
                .font(.headline)
            TagListSwiftUIView(tags: tags)
                .frame(maxWidth: .infinity, alignment: .leading)
        }
        .padding()
    }
}
```

### 4.2 Wrapping a `UIViewController` with `UIViewControllerRepresentable`

Example: a UIKit image picker.

```swift
import SwiftUI
import UIKit

struct ImagePickerView: UIViewControllerRepresentable {
    @Environment(\.presentationMode) private var presentationMode
    var onImagePicked: (UIImage?) -> Void

    func makeUIViewController(context: Context) -> UIImagePickerController {
        let picker = UIImagePickerController()
        picker.delegate = context.coordinator
        picker.allowsEditing = true
        picker.sourceType = .photoLibrary
        return picker
    }

    func updateUIViewController(_ uiViewController: UIImagePickerController,
                                context: Context) {
        // No-op
    }

    func makeCoordinator() -> Coordinator {
        Coordinator(parent: self)
    }

    final class Coordinator: NSObject, UIImagePickerControllerDelegate, UINavigationControllerDelegate {
        let parent: ImagePickerView

        init(parent: ImagePickerView) {
            self.parent = parent
        }

        func imagePickerController(_ picker: UIImagePickerController,
                                   didFinishPickingMediaWithInfo info: [UIImagePickerController.InfoKey : Any]) {
            let image = info[.editedImage] as? UIImage ?? info[.originalImage] as? UIImage
            parent.onImagePicked(image)
            parent.presentationMode.wrappedValue.dismiss()
        }

        func imagePickerControllerDidCancel(_ picker: UIImagePickerController) {
            parent.onImagePicked(nil)
            parent.presentationMode.wrappedValue.dismiss()
        }
    }
}
```

Usage in SwiftUI:

```swift
struct EditAvatarView: View {
    @State private var isShowingPicker = false
    @State private var avatarImage: UIImage?

    var body: some View {
        VStack(spacing: 16) {
            if let image = avatarImage {
                Image(uiImage: image)
                    .resizable()
                    .scaledToFill()
                    .frame(width: 120, height: 120)
                    .clipShape(Circle())
            } else {
                Circle()
                    .strokeBorder(style: StrokeStyle(lineWidth: 2, dash: [5]))
                    .frame(width: 120, height: 120)
                    .overlay(Text("Choose Photo"))
            }

            Button("Change Photo") {
                isShowingPicker = true
            }
        }
        .sheet(isPresented: $isShowingPicker) {
            ImagePickerView { image in
                avatarImage = image
            }
        }
    }
}
```

This pattern lets you **reuse UIKit controllers without rewriting them**.

---

## 5. Sharing State Between UIKit and SwiftUI

Hybrid apps need a clean way to share:

- User/session data
- View models
- Loading/error state

### 5.1 Use `ObservableObject` as a Shared Source of Truth

Create a shared view model:

```swift
import SwiftUI
import Combine

class ProfileViewModel: ObservableObject {
    @Published var username: String
    @Published var bio: String

    init(username: String, bio: String) {
        self.username = username
        self.bio = bio
    }

    func refresh() {
        // Call API, update username/bio on success
    }
}
```

### 5.2 Inject the View Model into SwiftUI

```swift
struct ProfileSummaryView: View {
    @ObservedObject var viewModel: ProfileViewModel

    var body: some View {
        VStack(spacing: 16) {
            Text(viewModel.username)
                .font(.title)
                .fontWeight(.bold)

            Text(viewModel.bio)
                .font(.body)
                .foregroundColor(.secondary)

            Button("Refresh") {
                viewModel.refresh()
            }
        }
        .padding()
    }
}
```

Embed from UIKit:

```swift
class ProfileViewController: UIViewController {

    private let viewModel = ProfileViewModel(
        username: "Sahan",
        bio: "iOS engineer, coffee addict, and SwiftUI explorer."
    )

    override func viewDidLoad() {
        super.viewDidLoad()
        view.backgroundColor = .systemBackground
        title = "Profile"

        let swiftUIView = ProfileSummaryView(viewModel: viewModel)
        let hostingController = UIHostingController(rootView: swiftUIView)

        addChild(hostingController)
        view.addSubview(hostingController.view)
        hostingController.view.frame = view.bounds
        hostingController.view.autoresizingMask = [.flexibleWidth, .flexibleHeight]
        hostingController.didMove(toParent: self)
    }

    func updateBioFromUIKit(_ newBio: String) {
        viewModel.bio = newBio
    }
}
```

**Key idea:** UIKit and SwiftUI both reference the same `ProfileViewModel` instance, so changes from either side are visible everywhere.

### 5.3 Callbacks: Let SwiftUI Talk Back to UIKit

Use closures for actions that UIKit needs to handle:

```swift
struct ProfileSummaryView: View {
    @ObservedObject var viewModel: ProfileViewModel
    var onEditTapped: () -> Void

    var body: some View {
        VStack(spacing: 16) {
            Text(viewModel.username)
                .font(.title)
                .fontWeight(.bold)

            Text(viewModel.bio)
                .font(.body)

            Button("Edit Profile") {
                onEditTapped()
            }
        }
        .padding()
    }
}
```

In UIKit:

```swift
private func embedSwiftUIView() {
    let swiftUIView = ProfileSummaryView(
        viewModel: viewModel,
        onEditTapped: { [weak self] in
            self?.presentEditFlow()
        }
    )

    let hostingController = UIHostingController(rootView: swiftUIView)
    // addChild / constraints as before…
}
```

This keeps responsibilities clear: **SwiftUI handles rendering; UIKit coordinates navigation.**

---

## 6. Pros and Cons of Using SwiftUI in a UIKit Project

### 6.1 Pros

- **Faster UI development**
  - Less boilerplate than UIKit (`UITableViewDataSource`, constraints, etc.).
  - Complex layouts are often easier to express.

- **Live previews**
  - Xcode’s SwiftUI previews let you see UI changes instantly.
  - Great for iterating on small components in isolation.

- **Reactive, testable state**
  - `ObservableObject` + `@State` / `@Binding` promotes unidirectional data flow.
  - Business logic can live in plain Swift types, easier to unit‑test.

- **Cross‑Apple‑platform alignment**
  - Similar code can be reused across iOS, watchOS, macOS, tvOS.
  - Easier to expand your app to new platforms.

- **Modern system integration**
  - Dark Mode, Dynamic Type, accessibility, and localization integrate more naturally.
  - Animation APIs are concise and powerful.

- **Incremental migration path**
  - You can modernize **one screen at a time** instead of a risky big‑bang rewrite.
  - Lowers migration risk for large, revenue‑critical apps.

### 6.2 Cons

- **iOS version constraints**
  - SwiftUI is **iOS 13+ only**, with many APIs only available in iOS 14/15/16+.
  - If you support older OS versions, you either:
    - Keep some flows UIKit‑only, or
    - Use availability checks and fallbacks.

- **Framework maturity**
  - SwiftUI is still evolving; some edge cases and bugs exist, especially with complex layouts.
  - Certain UIKit features still have no 1:1 SwiftUI equivalent.

- **Mixed‑stack complexity**
  - Debugging across SwiftUI + UIKit can be harder.
  - New team members must understand **both** worlds.
  - Navigation and lifecycle can get confusing if not clearly separated.

- **Performance pitfalls**
  - Overly nested view hierarchies and heavy `onAppear` work can hurt performance.
  - Measuring and optimizing SwiftUI performance is a bit different from UIKit.

- **Tooling quirks**
  - Previews sometimes fail or become flaky.
  - Error messages can be cryptic, especially for complex generic views.

---

## 7. Practical Tips and Common Gotchas

### 7.1 Start Small and Isolated

- Pick **self‑contained features** for your first SwiftUI experiments:
  - Settings screen
  - Profile summary
  - Onboarding flow
  - A single reusable component (e.g., tag list, rating control)

This limits the blast radius if something goes wrong.

### 7.2 Keep Navigation Ownership Clear

- Let **UIKit own navigation** initially:
  - UIKit decides when to show/push/present SwiftUI views.
  - SwiftUI views expose callbacks (`onDone`, `onSave`, etc.) instead of managing navigation themselves.

This makes it easier to integrate with existing coordinators or routers.

### 7.3 Be Intentional About State

- Avoid having **multiple sources of truth**:
  - Prefer shared `ObservableObject` view models.
  - Avoid mirroring the same properties in both UIKit and SwiftUI without a clear sync mechanism.

### 7.4 Handle Safe Areas and Insets

- When embedding SwiftUI in UIKit:
  - Pin the hosting controller’s view to `view.safeAreaLayoutGuide`.
  - Inside SwiftUI, you can use `.ignoresSafeArea()` or `.safeAreaInset(...)` carefully when needed.

### 7.5 Dark Mode and Theming

- SwiftUI uses **system colors** (`Color.primary`, `Color.secondary`, `Color(.systemBackground)`) that adapt automatically.
- If you have a custom design system:
  - Expose theme colors via `Environment` or a shared singleton.
  - Make sure both UIKit and SwiftUI consume the same source.

### 7.6 Testing and Previewing in Isolation

- Use SwiftUI previews to develop components for an existing UIKit screen:
  - Mock the `ObservableObject` with sample data.
  - Iterate purely in SwiftUI, then embed into UIKit once you’re happy.

This speeds up UI iteration dramatically compared to running the whole app.

---

## 8. Gradual Migration Strategy

If you decide SwiftUI is working well, you can:

- **New features**: build them in SwiftUI by default and embed in UIKit.
- **Refactors**: when touching an old UIKit screen, consider extracting parts into SwiftUI components.
- **Long term**: slowly move navigation and root controllers to SwiftUI (e.g., a SwiftUI `App` entry point) once your minimum supported iOS version and team skills are aligned.

The key is **incremental change**: you’re not rewriting the app, you’re introducing a new UI layer where it makes sense.

---

## 9. Further Resources

For deeper dives and official guidance:

- **Apple Documentation**
  - [SwiftUI Official Documentation](https://developer.apple.com/documentation/swiftui)
  - [Introducing SwiftUI (WWDC Session)](https://developer.apple.com/videos/play/wwdc2019/216/)
  - [Data Essentials in SwiftUI (WWDC Session)](https://developer.apple.com/videos/play/wwdc2020/10040/)

- **Recommended Articles**
  - [Interfacing with UIKit](https://developer.apple.com/tutorials/swiftui/interfacing-with-uikit) (Apple tutorial on UIKit/SwiftUI interop)

---

**Summary:** You don’t have to choose between “all UIKit” and “all SwiftUI.” By using `UIHostingController`, `UIViewRepresentable`, and shared `ObservableObject` view models, you can **gradually modernize your existing UIKit app with SwiftUI**, gaining faster iteration and cleaner UI code while keeping your stable, proven foundation.


