# Shard 5: Frontend - Core React Infrastructure

## Tech Stack
- **Framework**: React 18+ (Functional Components)
- **Build Tool**: Vite (for ESM speed)
- **Styling**: Tailwind CSS + Framer Motion (for animations)
- **Icons**: Lucide React

## Application State
A central `ChatContext` manages:
- `messages[]`: The array of interactive components.
- `currentStatus`: String (e.g., "Claude is reading your files...").
- `activeProject`: The directory current CLI is targeting.
- `connection`: Boolean (WS connection health).

## Responsive Strategy
- **Desktop**: Three-column layout (Project Tree | Chat | File Preview).
- **Mobile**: Collapsible Sidebar with bottom-sheet command input.
- **Dark Mode**: High-contrast OLED black by default to match terminal aesthetic.
