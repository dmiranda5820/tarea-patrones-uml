# Guía Git y entrega – Actividad 6

## 1. Comandos Git 

```bash
# Entra a la carpeta de tu repositorio local
cd ruta/a/tu-repositorio

# Verifica en qué rama estás y que el remoto esté configurado
git status
git remote -v

# develop actualizado
git checkout develop
git pull origin develop

# Crea y cambia a la rama de la actividad
git checkout -b feature/responsive-layout

# Copia aquí: style.css, index.html, reportar.html, rescates.html, assets/img/logo.svg
git status
git add .
git commit -m "feat: integra UI Kit y layout responsivo (Flexbox, Grid, media queries)"

# Publica la rama
git push -u origin feature/responsive-layout

# Evidencia extra: historial y ramas
git log --oneline -5
git branch -a
```

Si `develop` no existe en tu repo: `git checkout -b develop` y `git push -u origin develop`, o parte de `main`.

## 2. Capturas de consola obligatorias 
1. `git status` / `git remote -v`
2. `git checkout -b feature/responsive-layout`
3. `git add .` + `git status` (archivos en verde)
4. `git commit -m "..."` con su resultado
5. `git push -u origin feature/responsive-layout` con el resultado exitoso
6. `git log --oneline -5`
7. Página de GitHub con la rama y los commits

## 3. Capturas del diseño 
- Escritorio (≥1200px): index, reportar, rescates
- Tablet (768px / iPad): al menos index
- Móvil (375px / iPhone SE): las 3 páginas (menú vertical, tabla en tarjetas, formulario al 100%)
- "Antes" (HTML sin estilos) y "después"

## 4. Validación
- HTML: https://validator.w3.org/
- CSS: https://jigsaw.w3.org/css-validator/

## 5. Tras el push
(Opcional) Pull Request feature/responsive-layout → develop.
