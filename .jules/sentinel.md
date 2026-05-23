## 2024-05-23 - Bypass of Blade Escaping in Controller Echo

**Vulnerability:** XSS (Cross-Site Scripting) due to manual HTML construction and direct output. User comments were directly injected into HTML strings using concatenation in a controller, which was then outputted using `echo`.

**Learning:** While Blade templates (`{{ $var }}`) automatically escape output to prevent XSS, this protection is completely bypassed if HTML is constructed directly in controllers or closures and outputted manually (e.g., using `echo`). The automatic escaping only applies within the view rendering engine.

**Prevention:** Always rely on Blade templates to render HTML, as they handle escaping by default. If it is absolutely necessary to build and output HTML strings outside of Blade, explicitly use Laravel's `e()` helper function to sanitize any dynamic or user-controlled data before appending it to the string.