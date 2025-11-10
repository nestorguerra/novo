# Soporte Decisión: Obesidad

Mini‑app web (HTML + Tailwind CDN + JS vanilla) para apoyo a la decisión clínica **basada en la GPC de SEEN (2003)**. No recoge datos ni requiere backend: todo corre en el navegador.

> **Aviso**: Uso educativo/prototipo. No sustituye el criterio clínico ni guías vigentes. Ajusta a normativa y evidencia actuales antes de uso asistencial.

## Cómo usarlo localmente
1. Descarga el repositorio y abre `index.html` en tu navegador.
2. No hay dependencias ni build. Puedes usar *Live Server* de VS Code si prefieres recarga en caliente.

## Despliegue en GitHub Pages (recomendado)
Este repo incluye un *workflow* de GitHub Actions para publicar automáticamente la página.

**Pasos**:
1. Crea un repositorio en GitHub (por ejemplo, `soporte-decision-obesidad`).  
2. Sube todo el contenido de este ZIP a la rama `main`.
3. Ve a **Settings → Pages** y en **Build and deployment** selecciona **Source: GitHub Actions**.  
   Con cada `push` a `main`, se publicará en `https://<tu-usuario>.github.io/<tu-repo>/`.

> Alternativa: si prefieres no usar Actions, en **Settings → Pages** elige **Deploy from a branch**, `main` y carpeta `/ (root)`.

## Estructura
```
/
├─ index.html
├─ LICENSE
├─ .nojekyll
└─ .github/
   └─ workflows/
      └─ pages.yml
```

## Licencia
MIT © 2025 Néstor Guerra
