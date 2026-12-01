# Background & Effects Constraints

## Four-layer model (see ADR-004)

- Ordered layers 1–4.
- Types limited to solid, linear-gradient, radial-gradient, soft-spot.
- Each layer has opacity and type-specific parameters.
- Mandatory solid (or simple gradient) fallback.

## Performance rules

- No large base64 images as background.
- No network-loaded background assets.
- No heavy continuous animation.
- Limit filter/shadow application on large areas (especially Android).
- Deterministic: no random noise that changes on re-render.
- Android may reduce to fallback + at most one extra layer while preserving identity and contrast.

## Surfaces vs background

Background = note canvas.  
Surfaces = elevated regions (blocks, code, Callouts, etc.). Surfaces have their own contrast requirements against their content.

## Effects

Subtle shadows, radii, limited opacity allowed.  
Any effect that reduces readability below WCAG thresholds is forbidden.