# MJCET / Osmania University B.E. Class of 2028 Timetable Planner

A clean, minimalist, mobile-first static web application for students of MJCET (B.E. Class of 2028) to plan and review their Semester V main exams alongside backlog subjects.

**Live:** https://be-tt.murtaza.rocks (unofficial; check dates against the official OU timetable)

## ✨ Features
- 📱 **Mobile-First Design**: Optimized for single-column screen layouts across mobile and desktop.
- ➕ **Granular Backlog Selector**: Select previous semester backlog subjects to dynamically merge them chronologically into the main calendar.
- ⚡ **Clash & Conflict Notices**: Instantly highlights same-day double headers or same-session slot overlaps.
- 📥 **Save as PNG**: High-resolution image export capability utilizing `html2canvas` directly from the dashboard.
- 🎨 **Minimal Glassmorphic Theme**: Clean black-dark space aesthetic with smooth CSS keyframe fade transitions.

## 🛠️ Project Setup

### Commands
| Command | Action |
| :--- | :--- |
| `pnpm install` | Installs dependencies |
| `pnpm dev` | Starts local dev server at `localhost:4321` |
| `pnpm build` | Builds the static website to `./dist/` |
| `pnpm preview` | Previews the build locally |

## 📦 Tech Stack
- **Framework**: Astro (Static output)
- **Data Model**: YAML (`src/data/timetable.yaml`)
- **Styling**: Vanilla CSS (Tailored variables)
- **Tooling**: pnpm, Vite, html2canvas
