# CHHAVI — Interactive Workspace Portfolio

An immersive, interactive portfolio website designed as a creative workspace experience.

## Features

- **Theater Curtains Intro**: Elegant opening animation with typewriter effect
- **Interactive Workspace**: 3D desk environment with clickable objects
- **Tech Portfolio**: Laptop opens to display GitHub projects and achievements
- **Graphic Design Gallery**: Poster stack expands into full design showcase
- **Research & Writing**: Book holder reveals academic publications and writing samples
- **Achievement Shelf**: Displays internships, awards, certifications, and milestones
- **Skills Drawer**: Categorized skill cards for programming, design, research, and tools
- **Timeline Calendar**: Flipping pages showing career milestones
- **Whiteboard**: Handwritten-style current projects and research interests
- **About Section**: Polaroid photo with personal story and philosophy
- **Contact**: Interactive sticky notes with contact form and social links
- **Music Player**: Retro desk player with play/pause/skip controls
- **Day/Night Mode**: Toggle between warm studio and focused night modes
- **Window Animation**: Subtle moving clouds and environmental ambience

## Setup Instructions

### Local Development

1. **Clone or download the repository**
   ```bash
   cd /path/to/stitch_chhavi_s_creative_workspace_portfolio
   ```

2. **Start a local server**
   
   Using Python 3:
   ```bash
   python3 -m http.server 8080
   ```
   
   Or using Node.js:
   ```bash
   npx http-server -p 8080
   ```

3. **Open in browser**
   ```
   http://localhost:8080/code.html
   ```

### File Structure

```
stitch_chhavi_s_creative_workspace_portfolio/
├── code.html              # Main portfolio file
├── DESIGN.md              # Design system documentation
├── README.md              # This file
├── chhavi-resume.pdf      # Technical resume
├── Resume.png             # Graphic design resume
├── Image.png              # Profile photo
└── Graphic Designs/       # Design portfolio assets
    ├── WORLD SPACE week.jpg
    ├── team poster for linkedIn.jpg
    ├── CRATER.png
    ├── I'M A.jpg
    ├── 1.png, 1 2.png, 1 3.png, 1 4.png
    ├── 2.png, 2 2.png, 2 3.png, 2 4.png
    ├── 3.png, 3 3.png
    └── 4.png, 4 3.png
```

## Navigation

### Desktop Experience
- **Scroll or click** the tassel to open curtains and enter workspace
- **Click objects** on the desk to explore different sections
- **Use floating dock** at bottom for quick navigation
- **Click desk lamp** to close workspace and return to intro
- **Toggle day/night** using the icon in navigation dock

### Mobile Experience
- **Tap** to interact with all elements
- **Swipe** to navigate between design gallery images
- Responsive layout adapts to screen size

## Interactive Objects

| Object | Section | Description |
|--------|---------|-------------|
| Laptop | Tech Portfolio | GitHub projects, hackathon wins, technical work |
| Poster Stack | Design Portfolio | Graphic design gallery with categories |
| Book Holder | Research & Writing | Publications, essays, academic work |
| Achievement Shelf | Milestones | Internships, awards, certifications |
| Drawer | Skills | Programming, design, research, tools |
| Calendar | Timeline | Career milestones and achievements |
| Whiteboard | Current Work | Active projects and research interests |
| Polaroid | About Me | Personal story and philosophy |
| Sticky Notes | Contact | Contact form and social links |
| Music Player | Audio | Background music controls |
| Desk Lamp | Master Control | Close workspace / return to intro |
| Window | Ambience | Animated sky with moving clouds |

## Technologies Used

- **HTML5** - Structure and semantics
- **Tailwind CSS** - Utility-first styling (via CDN)
- **Vanilla JavaScript** - Interactions and animations
- **Google Fonts** - Playfair Display, Inter, Space Mono, Caveat
- **Material Symbols** - Iconography
- **CSS Animations** - Smooth transitions and effects

## Design System

The portfolio uses a premium "Digital Studio" aesthetic with:
- **Warm lighting** and wood textures
- **Paper and cork textures** for tactile feel
- **Day/Night modes** for different atmospheres
- **Smooth physics-based transitions**
- **Premium typography** mixing serif, sans, mono, and handwriting fonts

See `DESIGN.md` for complete design system documentation.

## Customization

### Updating Projects
Edit the `techProjects` array in code.html (around line 1070) to add/update technical projects.

### Updating Designs
Edit the `designProjects` array (around line 1128) to add/update graphic design works.

### Updating Skills
Edit the `skillsData` object (around line 1036) to modify skill categories.

### Updating Timeline
Edit the `timelineMilestones` array (around line 1269) to update career milestones.

### Updating Research
Edit the `researchPapers` array (around line 1235) to add publications and writing samples.

## Browser Compatibility

- Chrome/Edge: ✅ Full support
- Firefox: ✅ Full support
- Safari: ✅ Full support
- Mobile browsers: ✅ Responsive design

## Credits

- **Portfolio Owner**: Chhavi
- **GitHub**: https://github.com/chhaavii
- **Design System**: Based on "Atelier" concept
- **Fonts**: Google Fonts (Playfair Display, Inter, Space Mono, Caveat)
- **Icons**: Material Symbols Outlined
- **Textures**: TransparentTextures.com

## License

This portfolio is a personal project. Please contact Chhavi for any inquiries.

---

**Built with creativity and precision ✨**
