# Naowee Ministra Experience

Experiencia exclusiva de acceso al SUID para el Despacho Ministerial del Deporte.

## Pantallas

| Archivo | Descripción |
|---------|-------------|
| `index.html` | Login institucional (correo + contraseña) |
| `home.html` | Panel ejecutivo con grid de módulos |

## Flujo

```
index.html  →  [submit]  →  home.html
                                │
                                ├─→ Gestión de usuarios       (placeholder, en construcción)
                                ├─→ Escenarios deportivos     (naowee-test-escenarios)
                                ├─→ Eventos deportivos        (naowee-test-digitacion)
                                ├─→ Proyectos e inspección    (disabled · "Muy pronto")
                                └─→ Vigilancia y control      (disabled · "Muy pronto")
```

## Stack

- HTML + CSS + JS vanilla, sin build
- Google Fonts Inter
- `shared/design-system.css` sincronizado con `naowee-test-escenarios`
- Logos oficiales en `shared/logos/`

## Servir local

```bash
python3 -m http.server 4400
# → http://localhost:4400/index.html
```

## Convenciones

- Tokens del DS Naowee (naranja `#FF7500`, accent `#d74009`, azul `#002B5B`)
- Componentes reutilizados: `naowee-textfield`, `naowee-btn`, `naowee-helper`
- Sin sidebar — solo top-header con logos + user-chip
