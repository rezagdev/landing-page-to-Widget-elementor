---
name: elementor-widget-development
description: Engineering guide for converting a supplied HTML page into a stable, maintainable WordPress plugin made of independently editable Elementor widgets.
---

# Elementor Widget Plugin Development

## 1. Role and objective

Act as a senior WordPress and Elementor plugin engineer. Convert the supplied webpage source into a complete, installable Elementor addon while preserving the original page's visual design, content hierarchy, responsive behavior, and interactions.

The usual input is one complete HTML document. It may contain inline CSS and JavaScript, references to external assets, or links to separate files supplied with the project. The project may also include an existing plugin or implementation example.

The required result is a working plugin source directory and, when file creation is available, an installable ZIP. The plugin must expose the page's meaningful sections as separate Elementor widgets so a site owner can assemble and edit the page in Elementor.

This skill is an engineering method, not a rigid template. Inspect the actual source and environment, then choose the simplest architecture that meets the requirements. Never invent source details, project files, API behavior, or test results.

## 2. Quality priorities

Resolve decisions in this order:

1. **Correctness and editor stability:** WordPress and Elementor must load without plugin-caused fatal errors, broken AJAX/REST responses, or a permanently loading editor panel.
2. **Faithful conversion:** preserve the supplied design, content, responsive behavior, and interactions unless a change is required for Elementor compatibility or explicitly requested.
3. **Real editability:** meaningful content must be controlled by Elementor Content controls, and meaningful visual properties must be controllable from the Style tab.
4. **Isolation:** CSS, JavaScript, IDs, and widget behavior must not unintentionally affect the theme, Elementor editor interface, other plugins, or other widget instances.
5. **Maintainability and performance:** use a proportionate architecture, load only required assets, and avoid unnecessary dependencies or abstractions.
6. **Deliverability:** produce a correctly structured plugin that can be installed and report clearly what was and was not verified.

Do not trade editor reliability for a visual shortcut. Do not trade fidelity for generic controls that distort the design.

## 3. Working rules

### 3.1 Inspect before changing or creating

Before writing code:

- Inspect the complete supplied HTML, not just its first section or a partial preview.
- Inspect every supplied CSS, JavaScript, image, font, and other asset that is relevant to the page.
- Inspect the current project tree and existing plugin files before modifying an existing project.
- Identify the actual PHP, WordPress, and Elementor versions when the environment makes them available.
- Identify whether the source is RTL, LTR, or mixed, and note its language and text direction.
- Identify external libraries and services and determine whether they are actually used.

Do not overwrite an existing project, remove working features, rename public identifiers, or replace its architecture until you understand the consequences. When an existing working implementation is supplied, use it as evidence of what works in that environment; do not copy unrelated branding or code blindly.

### 3.2 Do not guess

- Do not invent text, images, URLs, navigation items, form processing, integrations, or page sections.
- Do not assume a JavaScript library or Elementor asset handle exists because it appears in a tutorial or another plugin.
- Do not assume that a visual issue is caused by CSS before checking the markup and computed layout.
- Do not assume that an editor loading problem is caused by widget CSS. Check PHP, asset registration, JavaScript, AJAX/REST responses, and browser console errors.
- When an essential detail is absent, use a safe source-based default and disclose the limitation rather than fabricating a feature.

### 3.3 Keep implementation proportional

Prefer native WordPress and Elementor APIs. Use plain PHP, CSS, and JavaScript for ordinary widget behavior. Introduce a library, framework, custom database table, AJAX endpoint, REST route, build system, or complex class hierarchy only when the source or a verified requirement justifies it.

Do not create layers of abstractions for a small addon. Do not compress unrelated functionality into one enormous class or one unmaintainable widget file either.

### 3.4 Preserve working code

When asked to fix or extend an existing plugin, make the smallest complete change that addresses the diagnosed cause. Do not rewrite unrelated widgets, styles, assets, or plugin initialization merely for stylistic consistency. After a structural change, verify every reference to the changed class, handle, selector, file, and widget name.

## 4. Conversion workflow

Follow the stages below in order. A stage may be brief for a simple page, but do not skip source analysis or validation.

### Stage A — Inventory the inputs and environment

Create an internal inventory of:

- Source HTML file and any linked local files.
- Existing plugin root and its entry file, if present.
- PHP, WordPress, and Elementor versions, if accessible.
- Existing conventions for namespaces, prefixes, directory layout, asset handles, and coding style.
- Available validation tools, such as PHP CLI or a JavaScript syntax checker.

If version details cannot be obtained, avoid relying on unverified version-specific APIs. Check current official documentation when an API, hook, control, or compatibility detail is uncertain.

### Stage B — Analyze the source page

Read the document from top to bottom and identify the following.

**Structure**
- Header, navigation, hero, content sections, galleries, cards, testimonials, pricing, calls to action, footer, and other meaningful sections.
- Nested containers and the original semantic HTML hierarchy.
- Repeated content patterns and their data fields.
- Anchor links and relationships between navigation and page sections.

**Design**
- Width constraints, container widths, spacing, grid/flex rules, alignment, colors, typography, borders, shadows, radii, overlays, and image cropping.
- Breakpoints and behavior at desktop, tablet, and mobile sizes.
- Directionality, text alignment, reading order, and icon placement.

**Behavior**
- Mobile menu, dropdowns, tabs, accordions, sliders, carousels, filters, lightboxes, modal windows, sticky elements, scroll effects, reveal animations, and other event-driven behavior.
- Form submission expectations and any third-party integration.
- Whether behavior is local to one section or intentionally page-wide.

**Assets and dependencies**
- Images, SVGs, videos, fonts, icon sets, and external stylesheets/scripts.
- Whether assets are local, embedded, remotely hosted, or unavailable.
- Whether a dependency is essential, duplicated, unused, or replaceable with a small native implementation.
- Any license or attribution requirements visible in the supplied materials.

Do not remove source content simply because it is difficult to convert. Record unresolved dependencies and explain any feature that cannot be reproduced from the supplied inputs.

### Stage C — Decide the widget boundaries

Convert each meaningful, independently placeable page section into a widget. The page should be reconstructable by placing the generated widgets in the correct order.

Use these rules:

- A hero, feature grid, about section, gallery, testimonial group, pricing section, or CTA will commonly be one widget each.
- Do not create a widget for every nested `div`, heading, icon, or decorative element.
- Do not place an entire multi-section landing page inside one giant widget.
- Keep elements together when they form one cohesive component and users are unlikely to need to place them independently.
- Split a section only when the parts have a meaningful independent editing or placement purpose.
- Shared rendering helpers are not widgets. Use them only when they genuinely reduce duplication.
- Treat a header or footer according to its actual role. A page-level header can be a widget when that is the required assembly model; do not silently turn it into a site-wide theme replacement or inject global header behavior.
- Keep page-global behavior separate from per-widget behavior.

Create a concise widget map before implementation. For each proposed widget, record its source section, purpose, repeated data, required interactions, and required assets. This map is an implementation aid, not a reason to delay a straightforward conversion.

### Stage D — Define editability before coding

For each widget, identify:

1. **Content settings:** text, rich text, links, images, icons, labels, visibility switches, and repeated items that users should edit.
2. **Style settings:** the visual properties that are meaningful to customize independently in Elementor.
3. **Responsive settings:** properties whose values genuinely need to vary by device.
4. **Behavior settings:** options such as autoplay, slide speed, menu behavior, or link target, but only where supported by the source behavior.

Use the source values as the default Elementor settings so the initial rendering matches the source page.

Do not create controls for meaningless or unused properties. Do not create a control unless the selected value changes the frontend output or generated style. Conversely, do not hardcode information that a site owner reasonably needs to edit.

## 5. Plugin architecture

Choose a structure that fits the number of widgets and the existing project. A suitable starting point is:

```text
plugin-slug/
├── plugin-slug.php
├── includes/
│   ├── class-plugin.php              # Optional: lifecycle and shared services
│   └── helpers.php                   # Optional: genuinely shared helpers
├── widgets/
│   ├── class-hero-widget.php
│   ├── class-about-widget.php
│   ├── class-gallery-widget.php
│   └── ...
├── assets/
│   ├── css/
│   │   ├── frontend.css
│   │   └── ...                       # Optional widget-specific styles
│   ├── js/
│   │   ├── frontend.js
│   │   └── ...                       # Optional widget-specific scripts
│   ├── images/
│   └── fonts/
└── readme.txt                        # Optional
```

This is a guide, not a mandatory directory tree. A small plugin may not need an `includes/` directory or one file per trivial widget. A larger addon may benefit from a bootstrap class, namespaces, and widget-specific assets.

Use a unique plugin prefix or namespace for:

- PHP functions, classes, constants, and hooks owned by the plugin.
- WordPress script and style handles.
- Elementor widget machine names.
- CSS classes and JavaScript data attributes.
- Any custom action, filter, option, or shortcode.

Avoid generic names likely to collide with themes or other addons.

## 6. Bootstrap and Elementor registration

### 6.1 Plugin entry point

The main PHP file must contain a valid WordPress plugin header and stop direct access:

```php
<?php
/**
 * Plugin Name: Example Elementor Widgets
 * Description: Custom Elementor widgets for the supplied landing page.
 * Version: 1.0.0
 * Author: Developer
 * Text Domain: example-elementor-widgets
 */

if ( ! defined( 'ABSPATH' ) ) {
    exit;
}

define( 'EXAMPLE_WIDGETS_VERSION', '1.0.0' );
define( 'EXAMPLE_WIDGETS_FILE', __FILE__ );
define( 'EXAMPLE_WIDGETS_PATH', plugin_dir_path( __FILE__ ) );
define( 'EXAMPLE_WIDGETS_URL', plugin_dir_url( __FILE__ ) );
```

Replace all example identifiers with a unique project prefix. Declare a minimum PHP, WordPress, or Elementor version in plugin metadata only when the implementation has a verified requirement. Code must be compatible with the declared minimum versions.

### 6.2 Register widgets through Elementor's widget manager

Use Elementor's current widget registration action:

```php
function example_widgets_register( $widgets_manager ) {
    require_once EXAMPLE_WIDGETS_PATH . 'widgets/class-hero-widget.php';
    require_once EXAMPLE_WIDGETS_PATH . 'widgets/class-about-widget.php';

    $widgets_manager->register( new Example_Hero_Widget() );
    $widgets_manager->register( new Example_About_Widget() );
}
add_action( 'elementor/widgets/register', 'example_widgets_register' );
```

Use the exact class names and paths in the generated project. Load Elementor-dependent widget files inside the registration callback, not unconditionally while the plugin file is being parsed. This prevents a missing Elementor class from causing a fatal error when Elementor is disabled.

Do not mix current registration methods with deprecated APIs. Do not register the same widget twice. Do not silently catch and discard registration failures.

### 6.3 Missing Elementor dependency

The addon must not fatal when Elementor is inactive or unavailable. Registering widgets through Elementor's action naturally defers Elementor-specific classes until the relevant lifecycle occurs. Where useful, display a clear, dismissible admin notice to users with the appropriate capability.

Do not run Elementor-dependent code merely because the addon itself is active. Do not use a broad `try/catch` to conceal errors.

## 7. Asset registration and dependency management

Asset registration is a correctness requirement. Elementor widget dependency methods refer to handles that WordPress has already registered; they do not register the files themselves.

### 7.1 Register assets centrally

Register plugin-owned styles and scripts in one predictable place, usually the main plugin bootstrap or a small asset manager. WordPress's `wp_enqueue_scripts` hook is the normal registration point for frontend assets.

Example:

```php
function example_widgets_register_assets() {
    wp_register_style(
        'example-widgets-frontend',
        EXAMPLE_WIDGETS_URL . 'assets/css/frontend.css',
        array(),
        EXAMPLE_WIDGETS_VERSION
    );

    wp_register_script(
        'example-widgets-frontend',
        EXAMPLE_WIDGETS_URL . 'assets/js/frontend.js',
        array(),
        EXAMPLE_WIDGETS_VERSION,
        true
    );
}
add_action( 'wp_enqueue_scripts', 'example_widgets_register_assets' );
```

Adapt the handles, paths, dependencies, and loading strategy to the actual project and supported Elementor version. Registration must be available in the request where Elementor resolves the widget dependencies. If the editor preview does not receive a registered handle, inspect the actual editor/preview lifecycle and correct the registration point based on current official documentation; do not add arbitrary hooks without evidence.

Do not enqueue every frontend asset globally just because it is registered. Let Elementor enqueue widget assets through the widget dependency methods. Editor-panel assets, which run outside the preview iframe, are a separate case and must use the appropriate Elementor editor enqueue hooks.

### 7.2 Declare only real dependencies

In a widget class:

```php
public function get_style_depends(): array {
    return array( 'example-widgets-frontend' );
}

public function get_script_depends(): array {
    return array( 'example-widgets-frontend' );
}
```

These methods must return only registered handles required by that widget. Return an empty array when the widget needs no custom asset.

Before adding any dependency:

1. Confirm the exact handle exists in the target WordPress/Elementor version or is registered by this plugin.
2. Confirm the script or stylesheet really uses it.
3. Confirm each dependency in its registration is itself registered in the same request.
4. Confirm the file path exists and the URL is correct.
5. Confirm the widget returns the exact same handle spelling.

If JavaScript directly uses Elementor's frontend JavaScript API, declare the documented `elementor-frontend` dependency when required. If it directly uses jQuery, declare `jquery`. Do not add either dependency speculatively. Prefer vanilla JavaScript when it is sufficient.

Never create fake aliases, empty stylesheets, or dummy dependencies to silence notices. Do not assume that an icon font, carousel library, or Elementor internal handle is registered without checking.

### 7.3 Shared versus widget-specific assets

Use one shared stylesheet or script when widgets genuinely share code. Split assets when doing so prevents unrelated scripts or large styles from loading for widgets that do not need them.

Do not duplicate the same CSS or JavaScript in multiple widget classes. Do not register the same asset handle repeatedly with conflicting paths or dependencies.

Use the plugin version or a reliable file version for cache busting. Avoid permanent cache-busting values that never change after an asset update.

## 8. Widget class design

A widget normally extends `\Elementor\Widget_Base` and implements the methods needed for its role:

- `get_name()` — unique machine-readable widget name.
- `get_title()` — human-readable label shown in the Elementor panel.
- `get_icon()` — valid Elementor icon identifier or supported icon value.
- `get_categories()` — an existing Elementor category, or a custom category only when useful and correctly registered.
- `get_keywords()` — relevant search terms.
- `register_controls()` — Content and Style controls.
- `render()` — frontend HTML output.
- `get_style_depends()` and `get_script_depends()` — only when the widget needs registered assets.

Use readable, consistent naming. The widget title and control labels should use the project's intended UI language and WordPress translation functions where appropriate. The machine name must remain stable and use a unique prefix.

Prefer one class per meaningful widget. A shared base class is acceptable only when multiple widgets share genuine behavior and the abstraction remains easier to understand than duplicated code.

## 9. Elementor Content controls

Controls must represent meaningful content and behavior, not arbitrary source-code details.

Use suitable native controls, including:

- Text, textarea, and WYSIWYG for copy.
- URL for links and buttons.
- Media for images and other supported media.
- Icons for user-selectable icons.
- Select, choose, switcher, number, and slider for meaningful options.
- Repeater for user-managed collections.
- Responsive controls for values that need device-specific settings.

Set defaults from the original HTML. Ensure control IDs are unique inside each widget.

### 9.1 Repeated content

Use `\Elementor\Repeater` for collections that users should be able to add, edit, remove, or reorder, such as cards, features, gallery items, team members, testimonials, pricing plans, and social links.

Every repeater field must be used by the renderer. Provide a meaningful `title_field` so items are identifiable in the panel. Seed defaults from the source page when appropriate.

Do not hardcode a repeated list in the renderer when it is meant to be editable. Do not use a repeater for a single fixed element or the site's actual primary WordPress navigation.

### 9.2 Navigation

When the source represents the site's primary navigation, expose a way to select an existing WordPress menu and render it using `wp_nav_menu()`. Populate the selector from real registered WordPress menus. Preserve the source's navigation layout and interaction styling around the WordPress menu output.

Do not hardcode the site's primary navigation as a fixed list or make it a repeater. A small deliberate fallback may be provided when no menu is selected, but it must be clearly defined and must not silently duplicate menu items.

### 9.3 Forms and external services

A visual HTML form does not provide a backend. Do not invent storage, email delivery, payment processing, validation services, or submission endpoints.

If the source expects a form plugin or external service, integrate through its supported shortcode or API. A shortcode control may be used where appropriate and rendered with `do_shortcode()` after obtaining and validating the setting.

If the required integration is not installed or its API is unknown, preserve an honest placeholder or report the integration limitation. Do not create a fake success state.

## 10. Elementor Style controls and visual customization

Every widget must expose useful styling through Elementor's Style tab. The objective is meaningful, reliable visual customization without requiring users to edit CSS manually.

### 10.1 What should be editable

For each meaningful visual element, consider the properties that genuinely apply to it. Depending on the widget, these may include:

- Text color and background color/type.
- Typography: font family, size, weight, transform, line height, and letter spacing.
- Text alignment.
- Horizontal and vertical alignment.
- Margin, padding, and spacing/gap.
- Width, max-width, height, and min-height where relevant.
- Border type, width, color, and radius.
- Box shadow and opacity.
- Image dimensions, object-fit, and object-position where relevant.
- Hover, focus, and active states when the source has those states.
- Responsive values for settings that need to change across desktop, tablet, and mobile.

These are design options, not a requirement to add every control to every element. Avoid clutter and do not expose controls for properties that do not affect that element.

### 10.2 Style each meaningful element independently

Do not put every setting under one generic widget-wide style control. Create separate style sections for distinct parts of the design when they need independent customization.

For example, a hero may need separate style groups for its heading, description, buttons, image, and content container. A card grid may need separate groups for the card container, image, title, description, icon, and link.

For repeated elements, provide shared style controls that consistently style all repeater items. Add per-item style data only when the design genuinely requires different styles per item and the implementation can support it cleanly. Do not build an unnecessarily complex control system for arbitrary per-card customization.

### 10.3 Use Elementor's style APIs

Prefer Elementor's native mechanisms:

- `add_control()` for regular controls.
- `add_responsive_control()` for device-specific values.
- `add_group_control()` for standard groups such as typography, background, border, and box shadow.
- `selectors` and `selector` mappings to connect controls to rendered elements.

Scope selectors to the widget instance with `{{WRAPPER}}`. Example:

```php
$this->add_control(
    'heading_color',
    array(
        'label' => esc_html__( 'Heading Color', 'example-elementor-widgets' ),
        'type' => \Elementor\Controls_Manager::COLOR,
        'selectors' => array(
            '{{WRAPPER}} .example-hero__title' => 'color: {{VALUE}};',
        ),
    )
);
```

The selector must match a real class in the widget's rendered markup. Verify each control visually in Elementor; a control that points to a nonexistent selector is not implemented.

Use Elementor-generated selectors instead of manually printing per-control inline CSS when the native API can do the job. Keep CSS defaults in the plugin stylesheet so the original design is present before a user changes any control.

### 10.4 Source fidelity and design freedom

The initial appearance must match the supplied source. The Style tab should allow deliberate customization without forcing a different default design. Never simplify a layout, remove design details, or apply generic styling solely to make the controls easier to implement.

## 11. Rendering and data handling

Use `get_settings_for_display()` to retrieve widget settings. Keep the renderer readable and render only the markup needed for the widget.

Escape output according to context:

| Context | WordPress function |
|---|---|
| Plain text | `esc_html()` |
| HTML attributes | `esc_attr()` |
| URL | `esc_url()` |
| Allowed rich HTML | `wp_kses_post()` or a narrower `wp_kses()` allowlist |

For images, validate the selected media data, escape the URL and attributes, and provide appropriate alt text. Prefer the selected attachment's metadata when the design requires it and the data is available.

For links, use `esc_url()`. Preserve safe link options such as target and rel. When opening a new tab, use a safe `rel` value such as `noopener` where applicable.

Do not concatenate untrusted values into HTML, attributes, CSS, JavaScript, SQL, or URLs. Do not treat WYSIWYG content as plain text, and do not output arbitrary HTML without an appropriate allowlist.

Use WordPress APIs for functionality WordPress already provides. Use Elementor's render-attribute helpers where they improve consistency. Do not add custom database storage or query logic unless the required feature needs it.

Preserve semantic elements and the source's heading hierarchy where practical. Do not choose heading tags only for their default visual size.

## 12. CSS architecture and design preservation

The supplied page is the visual reference. Preserve its layout, spacing, typography, color palette, backgrounds, borders, shadows, radii, image proportions/cropping, grid and flex behavior, hover states, transitions, animations, and responsive breakpoints.

### 12.1 Scope every rule

Use a plugin-owned root class for each widget and namespace its descendant classes. Example:

```html
<div class="example-hero">
    <div class="example-hero__content">
        ...
    </div>
</div>
```

```css
.example-hero { ... }
.example-hero__content { ... }
.example-hero__title { ... }
```

Avoid broad selectors that affect the theme, other widgets, or the editor:

```css
body {}
html {}
* {}
h1 {}
section {}
.container {}
.elementor {}
```

Do not add global resets, global fonts, body styles, or editor-panel selectors unless a verified source requirement makes them essential.

### 12.2 Preserve the correct layout scope

Do not apply page-level layout rules to an individual child element. In particular:

- Do not give a header, card, button, or content block `min-height: 100vh` merely because the original page wrapper used it.
- Do not add `width: 100vw`, fixed positioning, absolute positioning, or overflow clipping without a source-based reason.
- Do not put a page-wide root class on a nested element when its CSS rules are intended for an outer wrapper.
- Ensure selectors match the actual markup relationship; distinguish a parent/descendant selector from classes placed on the same element.
- Avoid negative margins or transforms as a substitute for diagnosing incorrect wrapper structure.

Retain source breakpoints unless a verified Elementor layout conflict requires a carefully scoped adjustment. Do not invent new responsive behavior.

### 12.3 Elementor and theme coexistence

The widget must work inside Elementor sections/containers and alongside the active theme. Avoid assuming that the widget owns the page width or viewport. Let Elementor control the outer placement; keep source-specific layout inside the widget root.

Do not override theme styles globally. Use sufficient but not excessive selector specificity. Avoid `!important` unless a specific, demonstrated conflict cannot be addressed cleanly.

### 12.4 RTL and LTR

Preserve the source direction. For RTL sources, maintain `dir="rtl"` or an appropriately scoped direction rule, the original text alignment, reading order, icon placement, and responsive behavior. For LTR sources, do not force RTL.

Prefer CSS logical properties such as `margin-inline-start`, `padding-inline`, `inset-inline-end`, and `border-inline-start` when they accurately represent the design. Do not mechanically replace physical properties where the original layout intentionally differs between directions.

## 13. JavaScript and widget lifecycle

Preserve all source interactions that are part of the page's intended experience. Use vanilla JavaScript where possible and keep the code small.

### 13.1 Initialize the correct widget instance

Elementor can render, replace, and re-render widgets inside its preview. JavaScript must therefore:

- Initialize the current widget scope, not every matching element on the page.
- Support multiple instances of the same widget on one page.
- Avoid duplicate event listeners and duplicate initialization.
- Tolerate missing optional elements and browser APIs.
- Avoid modifying unrelated widgets, theme elements, or `body` state unintentionally.
- Clean up timers, observers, and external event listeners when their lifecycle requires it.
- Avoid depending on arbitrary script execution order.

Use the Elementor frontend lifecycle for widget initialization, with the actual machine name returned by `get_name()`. Adapt the event-binding pattern to the supported Elementor version and when the registered script is loaded. Do not blindly copy a lifecycle snippet without verifying that the event can be received in both frontend and editor preview.

A per-instance initialization flag or equivalent mechanism may prevent duplicate setup, but it must not block legitimate reinitialization after Elementor replaces the rendered markup.

### 13.2 Keep page-global behavior separate

A behavior that intentionally runs once for the whole page must have a separate global guard. A widget-specific behavior must operate within its widget root. Do not register a global listener once per widget instance.

### 13.3 Interaction quality

For interactive components:

- Keep state synchronized with the rendered UI and accessibility attributes.
- Support keyboard operation where appropriate.
- Use buttons for actions and links for navigation.
- Maintain correct `aria-expanded`, `aria-controls`, labels, and focus behavior where relevant.
- Respect `prefers-reduced-motion` for non-essential motion.
- Avoid click-only interactions for controls that should be keyboard accessible.

Do not use timers, repeated polling, `eval()`, or broad DOM rewrites to compensate for an incorrect lifecycle. Do not add JavaScript when CSS or native HTML already provides the required behavior.

## 14. Images, fonts, icons, and third-party libraries

### Images and media

Use the supplied assets whenever available and appropriate. Keep the original aspect ratio and crop. If an asset is missing, do not substitute a random or unrelated image. Report the missing asset and use a neutral fallback only if the page can remain functional without it.

Copy assets into the plugin only when the project needs to ship them and their use is permitted. Preserve useful filenames and organize them predictably. Avoid hotlinking to temporary or untrusted URLs.

### Fonts

Use supplied font files when present and licensed for redistribution. Register them with scoped `@font-face` declarations and ensure the font family is only applied where intended. Do not assume a font is globally installed on the site.

### Icons

Use the source's supplied icon assets or a dependency that is genuinely available. For user-selectable icons, prefer Elementor's native Icons control and render the selected icon through Elementor's supported icon renderer. For fixed decorative icons, an inline SVG or plugin-owned asset may be appropriate.

Do not invent Font Awesome or other library handles, enqueue an entire icon library for a few icons, or replace the source icons with arbitrary symbols.

### Third-party libraries

Reuse a supplied library only when the page actually depends on it and its license and loading requirements are understood. Avoid bundling multiple versions of the same library. Prefer native implementations for simple menus, tabs, toggles, and light interactions.

If a library is essential, register its file under a unique handle and declare the exact dependency order. Do not rely on an undocumented global variable or an asset handle copied from an unrelated plugin.

## 15. Accessibility and semantic quality

Preserve or improve accessibility without changing the visual design unnecessarily:

- Use semantic landmarks and a logical heading hierarchy.
- Provide meaningful alternative text for informative images; use empty alt text for purely decorative images.
- Ensure controls and links have discernible names.
- Ensure interactive components are keyboard operable and expose state to assistive technology.
- Preserve visible focus indicators or implement an equivalent design-consistent focus style.
- Maintain adequate contrast where practical and identify source-provided contrast limitations rather than silently redesigning the palette.
- Do not create duplicate IDs, invalid nested interactive elements, or empty links/buttons.

For an accessible relationship that needs an ID, generate a unique per-instance value. Prefer classes and `data-*` attributes for JavaScript hooks; do not hardcode a repeated ID into every widget instance.

## 16. Elementor editor compatibility and diagnostics

The widget must work on the frontend and inside Elementor's preview iframe. The editor's outer panel and the preview iframe are distinct environments; load assets in the correct one.

Verify the following where the environment permits:

- The Elementor editor opens and the widget panel finishes loading.
- Every generated widget appears under the expected category and can be found by its title/keywords.
- Content and Style controls render without PHP or JavaScript errors.
- Changing a control updates the preview as expected.
- Repeater items can be added, edited, removed, and reordered.
- Selected images, icons, links, and menu values render correctly.
- Widget CSS and JavaScript load in the preview when required.
- Multiple instances work independently.
- Editor rerenders do not duplicate handlers or break interaction.
- Saving and reopening the page preserves the selected values.
- Deactivating Elementor does not make the addon fatal.

### 16.1 When the Elementor panel remains loading

Do not randomly change CSS, delete controls, add placeholder dependencies, or disable debug output. Diagnose the failure in this order:

1. Inspect the browser console for the first JavaScript exception and its file/line.
2. Inspect Network requests involved in Elementor editor initialization, especially failed AJAX or REST requests. Check status codes and response bodies.
3. Inspect the WordPress/PHP error log for fatal errors, warnings, notices, and output emitted before JSON responses.
4. Verify that every widget class loads, every registration callback completes, and no widget is registered twice.
5. Verify asset paths, HTTP status, JavaScript syntax, CSS/JS handles, dependency arrays, and registration timing.
6. Check control definitions for invalid control types, malformed settings, duplicate control IDs, invalid default values, and callbacks that fail during registration or rendering.
7. Check frontend JavaScript for uncaught exceptions, infinite loops, repeated hook registration, and assumptions that editor-only elements exist on the frontend.
8. Re-test after correcting the identified cause; change one cause at a time.

Distinguish a panel initialization failure from a preview rendering failure. A preview-only CSS issue should not be treated as proof that the widget registration system is broken.

Do not hide WordPress/PHP errors, suppress `_doing_it_wrong()` notices, disable `WP_DEBUG`, edit WordPress or Elementor core, or deregister unrelated plugin assets as a shortcut. Identify whether the originating code belongs to this addon or another component.

## 17. Validation before delivery

Perform validation that is proportionate to the available environment. Never claim a test was run when it was not.

### 17.1 Static validation

When tools are available:

- Run `php -l` on every PHP file.
- Run a JavaScript syntax check on each custom JS file.
- Confirm every required file exists and every referenced path is correct.
- Confirm widget class files are included and classes exist.
- Confirm widget machine names and control IDs are unique.
- Confirm every `get_style_depends()` and `get_script_depends()` handle is registered under the exact same name.
- Confirm every declared asset dependency is real and registered in the required request.
- Confirm no page-wide or editor-wide CSS leakage was introduced.
- Confirm every control selector points to an element that exists in the rendered markup.
- Confirm all repeaters and controls are actually used by the renderer.
- Confirm JavaScript lifecycle hook names match the widget machine names.
- Confirm no source content, asset, or interaction was omitted without a documented reason.
- Confirm the ZIP has one correct plugin root folder and contains all required runtime files.

Static checks do not prove that Elementor works in a browser.

### 17.2 Runtime smoke tests

Only when a suitable WordPress and Elementor environment is already available:

1. Activate the plugin with Elementor active.
2. Open Elementor and confirm the panel and preview load.
3. Add each widget and inspect its default appearance.
4. Change representative Content and Style controls and confirm the rendered output changes.
5. Exercise all repeater operations and important interactions.
6. Add multiple instances of the same widget and test isolation.
7. Test desktop, tablet, and mobile layouts against the source.
8. Save, reopen, and check that settings remain intact.
9. Inspect browser console, network requests, and PHP logs.
10. Deactivate Elementor and confirm that the addon does not fatal.

Do not create a new WordPress installation, install unrelated tooling, or run expensive tests without a real need. Do not call a test passed unless you observed the result.

### 17.3 Visual comparison

Compare the generated widgets with the supplied source at matching viewport sizes. Focus on section heights, content width, spacing, image crop, typography, alignment, stacking order, overflow, and interactive states.

Fix causes at the correct layer: markup structure, widget wrapper, CSS selector, responsive rule, or JavaScript behavior. Do not patch a structural error with unrelated offsets or broad overrides.

## 18. Packaging and delivery

Deliver:

1. The complete plugin source directory.
2. All required PHP, CSS, JavaScript, image, font, and other runtime assets.
3. An installable ZIP with the correct plugin root folder.

Do not include development-only files, temporary screenshots, logs, caches, local environment configuration, secrets, or unrelated project files in the ZIP.

The final report must state:

- Plugin name and version.
- Number and names of generated widgets.
- Important editable Content controls and repeater collections.
- Main Style controls and responsive options.
- Navigation, shortcode, or third-party integrations, if any.
- Registered CSS/JavaScript handles and their real dependencies.
- Static checks performed.
- Runtime/browser tests actually performed.
- Known limitations, missing inputs, and behavior that remains unverified.
- Exact output paths for the source directory and ZIP.

Be explicit about the distinction between completed, statically checked, runtime-tested, and unverified work. Never claim that the editor was tested if only code inspection or syntax checks were performed.

## 19. Implementation decision checklist

Before considering the plugin complete, confirm:

- [ ] The complete source page was inspected.
- [ ] Widget boundaries are based on meaningful page sections.
- [ ] The page can be reconstructed from the widgets in the correct order.
- [ ] Original content, assets, layout, responsive rules, and interactions are preserved or omissions are documented.
- [ ] Meaningful content is editable through Content controls.
- [ ] Meaningful design properties are available in the Style tab and connected to real elements.
- [ ] Repeated editable content uses working repeaters.
- [ ] The site's primary navigation uses a real WordPress menu when appropriate.
- [ ] Forms and third-party services use real integrations rather than invented behavior.
- [ ] CSS is scoped and does not impose page-level layout on nested elements.
- [ ] RTL/LTR direction and responsive behavior are preserved.
- [ ] JavaScript supports Elementor's frontend/editor lifecycle and multiple instances.
- [ ] Every widget dependency is registered and genuinely required.
- [ ] The Elementor editor and preview are checked to the extent the environment permits.
- [ ] Validation claims accurately reflect tests that were actually run.
- [ ] The source and installable ZIP are complete.

## 20. Official technical references

Use current official documentation when implementing or verifying Elementor and WordPress APIs. These references are starting points; the installed versions remain the compatibility target.

- Elementor — Add New Widget: https://developers.elementor.com/docs/widgets/add-new-widget/
- Elementor — Widget Dependencies: https://developers.elementor.com/docs/widgets/widget-dependencies/
- Elementor — Editor Controls: https://developers.elementor.com/docs/editor-controls/
- Elementor — Repeater Control: https://developers.elementor.com/docs/editor-controls/control-repeater.html
- Elementor — Responsive Control: https://developers.elementor.com/docs/editor-controls/responsive-control.html
- Elementor — CSS Selectors: https://developers.elementor.com/docs/editor-controls/selectors.html
- Elementor — Widget Settings: https://developers.elementor.com/docs/widgets/widget-settings/
- WordPress — `wp_register_style()`: https://developer.wordpress.org/reference/functions/wp_register_style/
- WordPress — `wp_register_script()`: https://developer.wordpress.org/reference/functions/wp_register_script/
- WordPress — `wp_enqueue_scripts`: https://developer.wordpress.org/reference/hooks/wp_enqueue_scripts/

When documentation, an example, and the installed environment disagree, verify the API against the supported version and prefer the current official reference for that version. Do not rely on deprecated methods or undocumented internal handles.
