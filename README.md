# Product Documentation Presentation

A professional Marp presentation for product documentation, featuring custom themes, mathematical equations, and modern styling.

## 📧 Contact
**Author:** 24f3004473@ds.study.iitm.ac.in

## 🚀 Features

- ✅ Custom theme with gradient backgrounds
- ✅ Page numbers on all slides
- ✅ Background images
- ✅ Mathematical equations using KaTeX
- ✅ Code syntax highlighting
- ✅ Professional styling with Marp directives
- ✅ Export to HTML, PDF, or PPTX formats

## 📁 Project Structure

```
Task2/
├── slides.md           # Main presentation file
├── themes/
│   └── custom.css      # Custom theme styling
├── images/
│   └── background.svg  # Background image
├── .gitignore         # Git ignore file
└── README.md          # This file
```

## 🛠️ Installation

### Prerequisites
- Node.js (v14 or higher)
- npm (comes with Node.js)

### Install Marp CLI

```bash
# Install Marp CLI globally
npm install -g @marp-team/marp-cli
```

## 📝 Usage

### Build the Presentation

```bash
# Build HTML version
marp slides.md -o slides.html

# Build PDF version
marp slides.md --pdf --allow-local-files -o slides.pdf

# Build PowerPoint version
marp slides.md --pptx -o slides.pptx
```

### Preview in VS Code

1. Install the "Marp for VS Code" extension
2. Open `slides.md`
3. Click the preview button or press `Ctrl+K V`

## 🎨 Customization

### Theme

Edit `themes/custom.css` to customize:
- Colors and gradients
- Fonts and typography
- Layout and spacing
- Code block styling

### Slides

Edit `slides.md` to modify:
- Content and structure
- Images and media
- Mathematical equations
- Code examples

## 📐 Mathematical Equations

The presentation includes examples of KaTeX math equations:

- Inline math: `$E = mc^2$`
- Block math: `$$\frac{d}{dx}e^x = e^x$$`
- Algorithm complexity: $O(n \log n)$

## 🖼️ Images

Place images in the `images/` directory and reference them in slides:

```markdown
![](images/your-image.png)
![bg](images/background.svg)
```

## 🌐 GitHub Setup

### Initialize Git Repository

```bash
git init
git add .
git commit -m "Initial commit: Marp presentation"
```

### Push to GitHub

```bash
# Create a new repository on GitHub, then:
git remote add origin https://github.com/YOUR_USERNAME/YOUR_REPO.git
git branch -M main
git push -u origin main
```

### Raw GitHub URL

After pushing to GitHub, your raw slides URL will be:
```
https://raw.githubusercontent.com/YOUR_USERNAME/YOUR_REPO/main/slides.md
```

## 📚 Resources

- [Marp Official Documentation](https://marp.app/)
- [Marp CLI](https://github.com/marp-team/marp-cli)
- [Marp for VS Code](https://marketplace.visualstudio.com/items?itemName=marp-team.marp-vscode)
- [KaTeX Documentation](https://katex.org/)

## 📄 License

MIT License - Feel free to use and modify for your needs.

## 📮 Support

For questions or issues, contact: 24f3004473@ds.study.iitm.ac.in
