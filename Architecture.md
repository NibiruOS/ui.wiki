# Architecture
This section explain the framework low-level design.

## API / Implementation
The `org.nibiru.ui.core` project provides basic interfaces and generic classes. For each platform, there is a project containing implementations that are specific to the given platform. The name convention is similar (`org.nibiru.ui.android`, `org.nibiru.ui.ios`, `org.nibiru.ui.gwt`, etc.)
 
All the widgets are defined in `org.nibiru.ui.core.api` package. Such package provides generic interfaces for each component.

Implementations for each widget are found on projects specific for each platform, although there are also generic widgets defined in the core project.

## Dependency Injection / Inversion Of Control
The glue for all the components is the dependency injection pattern. The classes are configured using [JSR330](https://jcp.org/en/jsr/detail?id=330) annotations. This allows using any dependency injection framework. For simplcity, [Dagger 2](http://google.github.io/dagger/) configuration is provided. Since Dagger 2 uses a code generation approach (no reflection is needed), it can be used on all the platforms.

Each time you need to instantiate a component, you should just inject a `javax.inject.Provider<T>`, where `T` is the widget type. In some specific cases ([ComboBox](Widget-Reference-ComboBox) and [RadioButtonGroup](Widget-Reference-RadioButtonGroup)), you may need to inject a factory, in order to keep type safety.

Each widget has a `asNative()` method that returns the native widget. You will need to use this method to add the widget/panel to the native container (usually a root container or panel).

## Builder-based DSL
Usually, you will not need to inject a `Provider` for a widget. Instead, you will use a builder. The builder internally uses a `Provider` to instantiate the widget, but provides methods for allowing a less verbose widget creation. This is the internal DSL (Domain Specific Language) for UI creation.

The DSL takes advantage of the Java type system to ensure that each parameter set has a correct type.

The DSL fits well with the compound model for the UI. In many cases you will be able to define the UI in a single sentence, such as in this example:

    @Inject
    public LoginDisplay(UiMessages uiMessages,
                        Provider<VerticalPanelBuilder> verticalPanel,
                        Provider<RelativePanelBuilder> relativePanel,
                        Provider<ImageBuilder> image,
                        Provider<LabelBuilder> label,
                        Provider<FormBuilder> form,
                        Provider<TextBoxBuilder> textBox,
                        Provider<PasswordBoxBuilder> passwordBox,
                        Provider<ButtonBuilder> button,
                        Provider<PopupBuilder> popup) {
    ...

        container = relativePanel.get()
                .width(Size.MATCH_PARENT)
                .height(Size.MATCH_PARENT)
                .prepare(logoImage)
                    .alignTop(0)
                    .centerHorizontally(0)
                    .add()
                .prepare(pageTitle)
                    .centerHorizontally(0)
                    .below(logoImage, 10)
                    .add()
                .prepare(relativePanel.get()
                        .width(Size.MATCH_PARENT)
                        .height(Size.WRAP_CONTENT)
                        .styleClass(Styles.FORM)
                        .prepare(form.get()
                                .field(label.get()
                                        .styleClass(Styles.LABEL)
                                        .value(uiMessages.username())
                                        .build(), username = textBox.get().width(Size.exactly(150)).styleClass(Styles.EDIT_TEXT).value("").build())
                                .field(label.get()
                                        .styleClass(Styles.LABEL)
                                        .value(uiMessages.password())
                                        .build(), password = passwordBox.get().width(Size.exactly(150)).styleClass(Styles.PASSWORD_TEXT).value("").build())
                                .button(loginButton = button.get()
                                        .value(uiMessages.ok())
                                        .build())
                                .build())
                            .alignTop(10)
                            .centerHorizontally(0)
                            .add()
                        .build())
                    .below(pageTitle, 0)
                    .add()
                .build();

In some cases (such as circular dependencies), you may need to use intermediate variables.

## Bindings
Component properties are exposed as [Nibiru Model](../../../model) objects. This allows implementing type-safe bindings. Please refer to [Nibiru Model](../../../model) documentation.

## Layouts
Layouts are implemented in a generic way. Each platform just provides an implementation of an absolute layout. More complex layouts (vertical, horizontal, relative, grid, etc.) are implemented using generic components. This way, the layout behavior is unified across the different platforms. Also, it enables implementing some features not available on certain platforms, such as relative layouts or styles.

TODO: Explain the layout algorithm.

## Styles
The style framework provides a cross-platform, type safe way to define styles. Since styles are defined using Java classes, you can manage instances as you want (for example, singleton instances for shared styles). You can also take advantage of inheritance.

## Custom components
Since the entire framework is based on dependency injection, building new components is really easy.

### Custom Widgets

### Custom Layouts

## Technology stack
 * [HTML](http://en.wikipedia.org/wiki/HTML) platform: [GWT](http://www.gwtproject.org), [MGWT](http://www.m-gwt.com/).
 * [Android](https://www.android.com/) platform: native components.
 * [iOS](http://www.apple.com/ios) platform: [Multi-OS Engine](https://software.intel.com/en-us/multi-os-engine).
