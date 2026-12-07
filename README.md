# Pizzería Napolitana — Restaurante familiar con tres generaciones de historia

Sistema web para gestión y publicación de recetas y pedidos. Sitio público con filtros en tiempo real, galería de fotos y contacto directo por WhatsApp.

🌐 [pizzerialanapolitana.com](https://pizzerialanapolitana.com) · 📦 Release v1.0.0

---

### Stack tecnológico 💻

![HTML5](https://img.shields.io/badge/html5-%23E34f26.svg?style=for-the-badge&logo=html5&logoColor=white) ![CSS](https://img.shields.io/badge/css-%23663399.svg?style=for-the-badge&logo=css&logoColor=white) ![JavaScript](https://img.shields.io/badge/javascript-%23323330.svg?style=for-the-badge&logo=javascript&logoColor=%23F7DF1E) ![Git](https://img.shields.io/badge/git-%23F05033.svg?style=for-the-badge&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/github-%23181717.svg?style=for-the-badge&logo=github&logoColor=white)

<details>
<summary>Ranking por uso 📈</summary>

| Ranking | Tecnología      |
|--------:|-----------------|
| 1       | **HTML5**     |
| 2       | **CSS3**  |
| 3       | **JavaScript**  |
| 4       | Git / GitHub    |

</details>

---

## Setup local ⚙️

**Requisitos:** Cualquier navegador superior a internet explorer (Laragon recomendado)

```bash
git clone https://github.com/manuelhm1993/pizzerialanapolitana.git
cd pizzerialanapolitana
```

---

## Deploy 🚀

Automático en cada push a `master` vía GitHub Pages.

---

## Flujo de trabajo 🔄

Este proyecto sigue un flujo estructurado con GitHub Issues, ramas por feature y Pull Requests.

### Metodología

- **Sprints** definidos con tareas priorizadas por la Matriz de Covey (Q1 urgente, Q2 importante, Q3/Q4 posponer)
- **Cada tarea** es un Issue en el proyecto [pizzerialanapolitana](https://github.com/manuelhm1993/pizzerialanapolitana)
- **Commits semánticos** en español: `feat:`, `fix:`, `refactor:`, `chore:`, `docs:`

### Flujo por tarea

```
1. Crear issue con checklist
2. git checkout -b feature/nombre-tarea
3. Desarrollar · npm run build si hay cambios en resources/
4. git add . && git commit -m "tipo: descripción (#N)"
5. git push origin feature/nombre-tarea
6. Abrir PR con "Closes #N" → merge → eliminar rama
```

### Convención de ramas

| Prefijo | Uso |
|---------|-----|
| `feature/` | Nueva funcionalidad |
| `fix/` | Corrección de bug |
| `refactor/` | Refactorización sin cambio funcional |
| `chore/` | Tareas de mantenimiento, configs |
| `docs/` | Solo documentación |

### Etiquetas de issues

| Label | Descripción |
|-------|-------------|
| `Backend` | Lógica PHP/Laravel, migraciones, modelos |
| `Frontend` | Vistas Blade, Livewire, Tailwind |
| `Bug` | Error identificado en producción o local |

### Prioridades (Covey)

| Badge | Cuadrante | Acción |
|-------|-----------|--------|
| Urgente 🌋 | Q1 — Urgente + Importante | Hacer ahora |
| Alta 🔥 | Q2 — Importante, no urgente | Planificar |
| Media 📋 | Q3 — Urgente, no importante | Delegar o reducir |
| Baja 🥱 | Q4 — Ni urgente ni importante | Eliminar o posponer |

---

Desarrollado por [MHenriquez C.A.](https://mhenriquez.com) · Maracaibo, Venezuela
