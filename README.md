# UI CSS Vault

Curated, modular CSS & HTML UI components with shared Design Tokens (`shared/tokens.css`) and Light/Dark Mode support.  
Kho lưu trữ các component HTML/CSS/JS tái sử dụng, chuẩn hóa sẵn biến màu Sáng/Tối để dùng nhanh cho các dự án web.

> **Live Showcase:** [https://thomasmjake.github.io/ui-css-vault/](https://thomasmjake.github.io/ui-css-vault/)

---

### Structure | Cấu trúc thư mục

```text
ui-css-vault/
├── index.html                 # Interactive Showcase Gallery (Light/Dark + Filter)
├── assets/showcase.css        # Gallery styles
├── shared/tokens.css          # Shared CSS custom properties (Light/Dark, spacing, typography)
└── components/
    ├── sidebar/               # Collapsible icon sidebar
    ├── auth-modal-lrf/        # Login / Register modal with password toggle
    ├── navbar-hero/           # Fixed navbar + centered hero section
    ├── profile-card/          # Compact social profile card
    └── video-hero/            # Full-screen video hero with fluid clamp() typography
```

### Adding a New Component | Thêm component mới

1. Create a folder under `components/<component-name>/` with `index.html` and `style.css`.
2. Reuse `shared/tokens.css` variables (`--ui-bg`, `--ui-surface`, `--ui-text`, `--ui-accent`) so it supports Light/Dark Mode out of the box.
3. Add a card entry in root `index.html` so it appears in the live showcase.
