# Task: Convert an HTML Landing Page into a Production-Ready Elementor Widget Plugin

## Objective

I will provide:

1. One complete HTML file containing the landing page, including its embedded CSS and JavaScript.
2. A `SKILL.md` file containing the technical knowledge and implementation guidelines for WordPress and Elementor widget development.
3. Optionally, images, fonts, other assets, an existing plugin, or a ZIP archive that may be used as implementation references.

Your task is to develop a complete, installable WordPress plugin that converts the supplied landing page into independently configurable Elementor widgets.

**You must implement the actual plugin. Do not stop at analysis, planning, or architecture recommendations.**

The supplied `SKILL.md` is the primary technical reference. Follow its implementation principles and use the actual project requirements to determine which techniques are appropriate.

---

## 1. Read and Inspect All Inputs

Before implementation:

- Read the complete `SKILL.md`.
- Inspect the entire HTML source, including embedded CSS and JavaScript.
- Inspect all supplied images, fonts, and other assets.
- Inspect any existing plugin source or ZIP provided as a reference.
- Identify the page structure, meaningful sections, repeated content, interactions, and required assets.

Do not repeatedly inspect files that have already been fully examined.

If an existing plugin is supplied, inspect its relevant implementation before making changes. Preserve useful working code and avoid overwriting unrelated files.

Do not begin implementation until the source structure and required assets are understood.

---

## 2. Determine the Widget Architecture

Divide the landing page into meaningful, independently manageable Elementor widgets.

The actual widget architecture must be determined from the supplied HTML, not from a predefined list.

Typical examples may include:

- Header
- Hero
- About
- Features
- Services
- Products
- Menu
- Gallery
- Testimonials
- Team
- Pricing
- Contact
- Footer

Follow these principles:

- Do not place the entire landing page inside one giant widget.
- Do not create a separate widget for every nested `div`, decorative element, or minor component.
- Keep closely related elements together when they form one functional section.
- Create separate widgets when sections have meaningful independent layout, content, or configuration requirements.
- Preserve the original section order.
- Ensure the complete page can be reconstructed by placing the generated widgets in the correct order.

Create a concise implementation map internally, then proceed directly with development.

The map must not become a reason to stop and request approval.

---

## 3. Persian Elementor Interface

All user-facing widget names and Elementor settings must be in Persian.

This includes:

- Widget names.
- Widget category names.
- Control section titles.
- Control labels and descriptions.
- Placeholders.
- Select option labels.
- Repeater field labels and item titles.
- Plugin-related admin notices.

Internal implementation identifiers must remain in English, including:

- PHP classes and methods.
- Function names.
- Control IDs.
- CSS classes.
- JavaScript variables.
- Asset handles.

The actual landing page content must preserve its original language. Do not automatically translate or rewrite the supplied content.

Use consistent WordPress translation conventions where appropriate.

---

## 4. Images and Assets

Preserving the original images and visual assets is important.

Use the following priority:

1. User-provided image and asset files.
2. Images and assets referenced by the supplied HTML, including `img`, `srcset`, CSS backgrounds, and local resources.
3. Relevant original assets from the landing page's official source, when available.
4. Relevant alternative images only when suitable original assets cannot be found.

Do not use arbitrary stock images or generic placeholders when suitable original assets exist.

Prefer including required image assets inside the plugin rather than relying on temporary local paths or fragile external URLs.

Preserve image proportions, cropping, placement, and intended use.

Expose images through Elementor Media or Repeater controls wherever users should be able to change them.

Preserve supplied fonts and other required assets where practical.

---

## 5. Content and Design Customization

The generated widgets must provide meaningful Elementor editing capabilities.

### Content

Expose relevant content through Elementor controls, including applicable:

- Headings and descriptions.
- Text content.
- Images and alternative text.
- Links and URLs.
- Buttons and labels.
- Icons.
- Repeated collections.
- Layout and display options.

Use Elementor Repeater controls for collections users need to manage independently, such as galleries, products, features, team members, testimonials, services, and similar content.

Users must be able to add, edit, remove, and reorder repeater items.

Provide sensible default values based on the original HTML.

Do not hardcode content that users are expected to manage through Elementor.

### Style

Widgets must provide meaningful visual customization through the Elementor Style tab.

Depending on the elements present in each widget, expose appropriate controls for:

- Colors and backgrounds.
- Typography.
- Text alignment.
- Width and height.
- Margin and padding.
- Borders and border radius.
- Shadows and opacity.
- Hover and active states.
- Responsive styling.

Provide independent style controls for meaningful elements where appropriate. For example, a Hero widget may need separate styling for its heading, description, buttons, and content container.

Repeater-based widgets should expose useful styling options for their repeated elements when appropriate.

Keep Content and Style controls properly organized.

Every control must affect the actual frontend output. Do not add decorative or non-functional controls merely to increase the number of settings.

**The original HTML design must remain the default appearance.** Users should be able to customize important visual properties without manually editing CSS.

Follow the supplied Skill for the correct Elementor control APIs and implementation patterns.

---

## 6. WordPress Menus and External Integrations

If the source contains the main website navigation:

- Integrate it with native WordPress menu functionality.
- Allow users to select an existing WordPress menu.
- Preserve the original appearance and dropdown behavior.
- Preserve mobile navigation functionality.
- Use a fallback only when no menu is selected and the design requires one.

Do not implement the actual website navigation as a hardcoded list or Repeater.

For forms and third-party functionality:

- Preserve the original visual structure where possible.
- Use supported plugin integrations or shortcodes when appropriate.
- Do not invent custom form processing, email delivery, payment systems, or backend functionality that does not exist in the source.

---

## 7. Preserve the Original Design and Functionality

The supplied HTML is the visual and functional reference for the conversion.

Preserve the original:

- Layout and section order.
- Spacing and dimensions.
- Typography and fonts.
- Colors and backgrounds.
- Borders, shadows, and radii.
- Images and cropping.
- Alignment and positioning.
- Grid and flex layouts.
- Hover and active states.
- Animations and interactions.
- Responsive breakpoints.
- Desktop, tablet, and mobile layouts.
- RTL/LTR direction.
- Text, labels, and content.

Preserve original HTML classes and IDs wherever practical.

Do not redesign, simplify, or arbitrarily alter the landing page.

Do not invent new visual effects, interactions, or behaviors.

Do not force `100vh`, introduce arbitrary breakpoints, or change the original responsive behavior without a concrete source-based reason.

If exact reproduction is technically impossible, implement the closest faithful equivalent.

---

## 8. CSS, JavaScript, and RTL

Extract and organize the original CSS and JavaScript into the plugin's asset structure as appropriate.

Preserve the original styling and actual functionality.

JavaScript interactions may include navigation, dropdowns, tabs, accordions, sliders, galleries, lightboxes, modals, filters, and animations.

The implementation must:

- Follow the supplied Skill's Elementor lifecycle and asset-management guidance.
- Work with multiple instances of the same widget.
- Avoid duplicate initialization and event listeners.
- Handle Elementor editor rerenders appropriately.
- Avoid unnecessary global selectors and side effects.
- Avoid unnecessary libraries or frameworks.
- Preserve the original responsive behavior.
- Keep unrelated page elements unaffected.

Preserve the source direction:

- RTL sources must remain RTL.
- LTR sources must remain LTR.
- Preserve the original reading order, text alignment, icon placement, and navigation behavior.

Use the supplied Skill for the technical details of CSS isolation, JavaScript initialization, asset dependencies, and Elementor compatibility.

---

## 9. WordPress and Elementor Compatibility

The generated plugin must follow native WordPress and Elementor development practices.

Ensure that:

- The plugin has a valid WordPress plugin header.
- Direct file access is prevented.
- Plugin identifiers and asset handles are unique.
- Elementor availability is handled correctly.
- Widget classes are loaded at the appropriate Elementor lifecycle stage.
- Widgets are registered using the supported registration API.
- CSS and JavaScript assets are registered correctly.
- Every declared asset dependency is real and registered.
- Referenced files and asset paths exist.
- The plugin does not rely on deprecated or unverified APIs.
- The plugin fails gracefully when Elementor is unavailable.

Do not introduce fake asset handles, dummy dependencies, or empty stylesheets to suppress WordPress notices.

In particular, do not introduce these as unverified dependencies:

`font-awesome-5`

`custom-html-widget-editor`

Do not suppress errors or modify unrelated plugins, themes, WordPress core, or Elementor core to hide compatibility problems.

Follow the supplied Skill for the exact technical implementation requirements.

---

## 10. Scope and Source Handling

The supplied HTML, CSS, and JavaScript are the source implementation to be converted.

Do not perform a separate security audit of the supplied frontend source.

Do not rewrite, remove, or alter legitimate source markup, styling, or JavaScript solely because of speculative security concerns.

Preserve the source's actual appearance and functionality.

This restriction applies to the supplied frontend source only. The generated PHP and WordPress integration must still follow the security, validation, and output-escaping practices described in the Skill.

Do not execute arbitrary PHP supplied through editable Elementor controls.

---

## 11. Execution Efficiency

Work directly on the requested implementation.

- Do not repeatedly explain the architecture.
- Do not produce lengthy planning documents.
- Do not create unnecessary abstractions or temporary files.
- Do not install dependencies unless required.
- Do not create a new WordPress environment.
- Do not run unrelated terminal commands.
- Do not explore unrelated websites, databases, files, or plugins.
- Do not redesign working code without a concrete reason.
- Do not repeatedly test the same functionality without a specific failure.
- Do not overwrite unrelated project files.

Make reasonable technical decisions independently.

Do not ask for approval after creating the widget plan.

If a specific implementation issue occurs, investigate the relevant code and correct the actual cause rather than applying speculative workarounds.

---

## 12. Final Review

Perform one proportionate final review before delivery.

Check:

1. The main plugin file and required widget files exist.
2. Widget registration references valid classes.
3. Elementor-dependent classes are loaded at the correct lifecycle stage.
4. Asset handles match their registrations.
5. Required CSS, JavaScript, and other asset files exist.
6. No obvious PHP or JavaScript syntax errors remain.
7. The plugin directory is structured correctly.

Run `php -l` when PHP CLI is already available and the check is straightforward.

If a WordPress and Elementor environment is already available, perform a practical smoke test when it can be done without creating a new environment or installing unnecessary tools.

Do not perform exhaustive testing, browser automation, or repeated validation without a concrete reason.

Do not claim that a runtime test was performed unless it actually was.

Fix obvious errors found during this review before packaging.

---

## 13. Final Deliverables

Provide a complete, installable WordPress plugin.

The deliverables must include:

1. Complete plugin source directory.
2. All required PHP files.
3. All required CSS files.
4. All required JavaScript files.
5. All required images, fonts, and other assets.
6. An installable ZIP archive with the correct plugin root directory.

The ZIP must be ready for installation through the WordPress Plugins interface.

The user must not need to manually copy code or create missing plugin files.

---

## 14. Final Report

After implementation, provide a concise report containing:

- Plugin name and version.
- Number of generated widgets.
- Generated widget names.
- Main editable content controls.
- Repeater collections.
- Important Style tab controls.
- WordPress menu integration status.
- Shortcode or third-party integrations, if any.
- Main CSS and JavaScript assets.
- Checks actually performed.
- Known limitations or unverified behavior.

Be precise and honest about the implementation and validation results.

Do not claim the plugin is fully tested if only static checks or a quick review were performed.

---

# Final Instruction

Start by reading the complete `SKILL.md` and inspecting all supplied source files and assets.

Then determine the appropriate widget architecture, implement the complete plugin, perform the final review, and package the plugin into an installable ZIP.

Do not stop after analysis or a proposal.

Do not request approval before implementation.

Make reasonable technical decisions and proceed.

**The final objective is a faithful conversion of the supplied HTML landing page into a production-ready Elementor plugin with independently manageable widgets, a Persian configuration interface, meaningful content and design controls, and the original page's appearance and functionality preserved.**
