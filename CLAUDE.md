@AGENTS.md

# Cliente: José S. Taura (tjtaura.com)

Web de consultor empresarial (auditorías, coaching, Baleares y Península). Cliente de Lucas y Leo Digital.

## Stack
- Next.js 16 (App Router) + React 19 + Tailwind 4 + framer-motion + lucide-react. Una sola página (`src/app/page.tsx`) más `/politica-privacidad`.
- Estilos propios en `src/styles/taura.css`; JS auxiliar en `public/js/main.js`.
- Export estático: `output: "export"` y `distDir: "docs"` (la carpeta `docs/` es el build, no editarla a mano).

## Comandos
- `npm run dev` — desarrollo local (localhost:3000).
- `npm run build:prod` — build para tjtaura.com (sin basePath).
- `npm run build:github` — build para preview en GitHub Pages (basePath `/jtaura`).

## Reglas
- Responder en castellano. Sin emojis en la web: iconos Lucide.
- No guardar contraseñas ni accesos del cliente en el repo. Los accesos están en `../acceso loading.txt` (fuera del código): no copiarlos aquí ni mostrarlos.
- Repo: github.com/Polchu2899/jtaura (cuenta polchu, público). La cuenta lucasyleodigital solo tiene lectura: para hacer push hay que añadirla como colaborador o usar la cuenta Polchu2899. Incluye Google Analytics G-N36FGSVNFK en `layout.tsx`: no quitarlo.
