# DanDaDan Character Showcase

![Preview](preview.gif)

## About

An interactive horizontal scrolling showcase featuring characters from the popular manga/anime series **DanDaDan** (ダンダダン). This web application presents four main characters with smooth GSAP-powered animations and transitions.

### Featured Characters
- **オカルト君 (Okarun)** - The occult-obsessed protagonist
- **綾瀬 桃 (Momo)** - The psychic girl with supernatural powers  
- **白鳥愛羅 (Airi)** - The mysterious character
- **ジジ (Jiji)** - The energetic character

### Features
- **Smooth Horizontal Scrolling**: Navigate through character slides with mouse wheel, touch gestures, or keyboard
- **GSAP Animations**: Professional-grade animations with text effects and image transitions
- **Responsive Design**: Optimized for both desktop and mobile devices
- **Interactive Navigation**: Multiple input methods (wheel, touch, keyboard arrows, spacebar)
- **Dynamic Typography**: Variable font width animations for character names
- **Layered Visuals**: Multiple image layers with parallax-style movements

## How to Run

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation & Setup

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   vite-section-animation-dandadan
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Start the development server**
   ```bash
   npm run dev
   ```
   The application will be available at `http://localhost:5173`

### Available Scripts

- `npm run dev` - Start the development server with hot reload
- `npm run build` - Build the project for production
- `npm run preview` - Preview the production build locally

### Navigation Controls
- **Mouse Wheel**: Scroll up/down to navigate between characters
- **Touch**: Swipe up/down on touch devices
- **Keyboard**: 
  - Arrow keys (↑/↓ or ←/→)
  - Spacebar or Enter (next character)

## Technology Stack

- **Vite** - Fast build tool and development server
- **GSAP** - Professional animation library
  - Observer plugin for input detection
  - TextPlugin for dynamic text effects
- **Sass/SCSS** - CSS preprocessing
- **JavaScript (ES6+)** - Modern JavaScript features

## Project Structure

```
src/
├── main.js          # Main application logic and GSAP animations
├── style.scss       # Styles and responsive design
├── counter.js       # Utility functions
└── javascript.svg   # Assets
```

## Credits

**DanDaDan** (ダンダダン) - Original manga by Yukinobu Tatsu  
**Development**: Kakavasha  
**Animation Library**: GreenSock (GSAP)

---

*This project is a fan tribute to the DanDaDan series and is not affiliated with the official creators.*
