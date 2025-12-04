# 🎮 Tic Tac Toe

> A modern, feature-rich Tic Tac Toe game built with React. Enjoy smooth gameplay, immersive sound effects, dynamic theming, and avatars!

<div align="center">

[![React](https://img.shields.io/badge/React-19.1-61DAFB?style=flat-square&logo=react)](https://react.dev)
[![Styled Components](https://img.shields.io/badge/Styled_Components-6.1-DB7093?style=flat-square&logo=styledcomponents)](https://styled-components.com)
[![Node.js](https://img.shields.io/badge/Node-14+-339933?style=flat-square&logo=node.js)](https://nodejs.org)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)

[View Demo](https://github.com/tebogo222/tic-tac-toe) • [Report Bug](https://github.com/tebogo222/tic-tac-toe/issues) • [Request Feature](https://github.com/tebogo222/tic-tac-toe/issues)

</div>

---

## ✨ Features

- **🎨 Dynamic Theming** - Switch between light and dark themes seamlessly
- **🎵 Sound Effects** - Immersive audio feedback for game actions
- **👤 Custom Avatars** - Personalized player avatars powered by `react-nice-avatar`
- **🎼 Music Player** - Integrated music player for an enhanced gaming experience
- **📱 Responsive Design** - Beautiful UI that works on all devices
- **⚡ Smooth Animations** - Polished interactions and transitions
- **🎯 Game Rounds** - Track wins and play multiple rounds
- **🌐 Client-side Routing** - Navigation between pages with React Router

---

## 🚀 Quick Start

### Prerequisites

- **Node.js** v14 or higher
- **npm** v6 or higher

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/tebogo222/tic-tac-toe.git
   cd tic-tac-toe
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm start
   ```

4. **Open your browser**
   - Navigate to [http://localhost:3000](http://localhost:3000)
   - The app will reload automatically as you make changes

---

## 📦 Available Commands

```bash
# Start development server
npm start

# Build for production
npm run build

# Run tests in watch mode
npm test

# Eject configuration (⚠️ irreversible)
npm run eject
```

---

## 🏗️ Project Structure

```
src/
├── components/           # Reusable UI components
│   ├── Button/          # Custom button component
│   ├── GameCell/        # Individual game cell
│   ├── Header/          # App header
│   ├── Modal/           # Modal system
│   ├── MusicPlayer/     # Music player component
│   └── Player/          # Player information
├── pages/               # Page components
│   ├── Home/            # Home page
│   ├── Game/            # Game page
│   └── Details/         # Details page
├── contexts/            # React Context API
│   ├── GameContext.js   # Game state management
│   ├── ThemeContext.js  # Theme management
│   ├── ModalContext.js  # Modal state
│   └── SfxContext.js    # Sound effects context
├── hooks/               # Custom React hooks
│   ├── useModal.js      # Modal management hook
│   └── useSound.js      # Sound management hook
├── utils/               # Utility functions
│   ├── GameUtils/       # Game logic utilities
│   └── MusicUtils/      # Music playlist utilities
├── styles/              # Global styling
│   ├── Global.styled.js # Global styles
│   ├── theme.js         # Theme configuration
│   └── General.styled.js
├── Router.js            # Route configuration
├── App.js               # Main app component
└── index.js             # Entry point
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|-----------|---------|
| **React 19.1** | UI library |
| **Styled Components 6.1** | CSS-in-JS styling |
| **React Router DOM 7.8** | Client-side routing |
| **React Icons 5.5** | Icon library |
| **React Nice Avatar 1.5** | Avatar generation |
| **React Scripts 5.0** | Build tooling |

---

## 🎮 How to Play

1. **Start a new game** from the Home page
2. **Take turns** clicking on empty cells to place your mark
3. **Get three in a row** (horizontally, vertically, or diagonally) to win
4. **Switch themes** for a personalized experience
5. **Enjoy music and sound effects** as you play

---

## 🌐 Browser Support

| Browser | Version | Status |
|---------|---------|--------|
| Chrome | Latest | ✅ Supported |
| Firefox | Latest | ✅ Supported |
| Safari | Latest | ✅ Supported |
| Edge | Latest | ✅ Supported |

---

## 📝 Development

### Creating New Components

Components use **Styled Components** for styling. Follow the convention:
```
components/
├── ComponentName/
│   ├── ComponentName.jsx      # Component logic
│   └── ComponentName.styled.js # Styles
```

### Using Context

Access global state through custom hooks:
```javascript
import { useContext } from 'react';
import { ThemeContext } from '../contexts/ThemeContext';

function MyComponent() {
  const { theme, toggleTheme } = useContext(ThemeContext);
  // Use theme context...
}
```

---

## 🐛 Troubleshooting

### Port 3000 already in use?
```bash
# Windows - find process using port 3000
netstat -ano | findstr :3000

# Linux/Mac - find process using port 3000
lsof -i :3000
```

### Dependencies installation issues?
```bash
# Clear npm cache
npm cache clean --force

# Reinstall dependencies
rm -r node_modules package-lock.json
npm install
```

---

## 🤝 Contributing

Contributions are welcome! To contribute:

1. **Fork** the repository
2. **Create** a feature branch (`git checkout -b feature/AmazingFeature`)
3. **Commit** your changes (`git commit -m 'Add AmazingFeature'`)
4. **Push** to the branch (`git push origin feature/AmazingFeature`)
5. **Open** a Pull Request

---

## 📄 License

This project is licensed under the **MIT License** - see the [LICENSE](LICENSE) file for details.

---

## 👨‍💻 Author

**Tebogo Music**

- 🐙 GitHub: [@tebogo222](https://github.com/tebogo222)
- 📧 Feel free to reach out with questions or suggestions!

---

## 🙏 Acknowledgments

- [Create React App](https://create-react-app.dev/) - Project bootstrapping
- [Styled Components](https://styled-components.com/) - Component styling
- [React Icons](https://react-icons.github.io/react-icons/) - Icon library
- [React Nice Avatar](https://www.npmjs.com/package/react-nice-avatar) - Avatar generation

---

<div align="center">

**[⬆ Back to top](#-tic-tac-toe)**

Made with ❤️ by [Tebogo Music](https://github.com/tebogo222)

</div>

### Analyzing the Bundle Size

This section has moved here: [https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size](https://facebook.github.io/create-react-app/docs/analyzing-the-bundle-size)

### Making a Progressive Web App

This section has moved here: [https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app](https://facebook.github.io/create-react-app/docs/making-a-progressive-web-app)

### Advanced Configuration

This section has moved here: [https://facebook.github.io/create-react-app/docs/advanced-configuration](https://facebook.github.io/create-react-app/docs/advanced-configuration)

### Deployment

This section has moved here: [https://facebook.github.io/create-react-app/docs/deployment](https://facebook.github.io/create-react-app/docs/deployment)

### `npm run build` fails to minify

This section has moved here: [https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify](https://facebook.github.io/create-react-app/docs/troubleshooting#npm-run-build-fails-to-minify)
