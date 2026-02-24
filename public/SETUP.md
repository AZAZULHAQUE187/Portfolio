# Setup Instructions

## Prerequisites

Before you can run this portfolio, you need to install Node.js and npm.

### Installing Node.js

1. **Download Node.js:**
   - Visit [https://nodejs.org/](https://nodejs.org/)
   - Download the LTS (Long Term Support) version for Windows
   - The installer includes npm (Node Package Manager)

2. **Install Node.js:**
   - Run the downloaded installer
   - Follow the installation wizard
   - Make sure to check "Add to PATH" during installation
   - Restart your terminal/PowerShell after installation

3. **Verify Installation:**
   Open a new PowerShell window and run:
   ```powershell
   node --version
   npm --version
   ```
   You should see version numbers for both commands.

## Running the Portfolio

Once Node.js is installed:

1. **Install Dependencies:**
   ```bash
   npm install
   ```

2. **Start Development Server:**
   ```bash
   npm run dev
   ```

3. **Open in Browser:**
   - The app will run at `http://localhost:5173`
   - Open this URL in your web browser

## Building for Production

To create a production build:

```bash
npm run build
```

The optimized files will be in the `dist` folder.

## Deploying to Vercel

1. Install Vercel CLI:
   ```bash
   npm install -g vercel
   ```

2. Deploy:
   ```bash
   vercel
   ```

Or simply:
- Push your code to GitHub
- Connect your repository to Vercel at [vercel.com](https://vercel.com)
- Vercel will automatically build and deploy your site

## Customization

### Update Your Information

1. **Hero Section** (`src/components/Hero.jsx`):
   - Replace "Your Name" with your actual name
   - Update your title and description
   - Add your social media links

2. **About Section** (`src/components/About.jsx`):
   - Update the about text
   - Change years of experience and project count

3. **Skills Section** (`src/components/Skills.jsx`):
   - Add or remove skills based on your expertise
   - Update skill categories

4. **Projects Section** (`src/components/Projects.jsx`):
   - Replace example projects with your actual projects
   - Update project images, descriptions, and links

5. **Contact Section** (`src/components/Contact.jsx`):
   - Update your email, phone, and location
   - Configure form submission (add backend or use a service like Formspree)

6. **Footer** (`src/components/Footer.jsx`):
   - Update social links
   - Change your name in the footer

### Change Colors

Edit `tailwind.config.js`:

```js
colors: {
  primary: '#0ea5e9',    // Your primary color
  secondary: '#8b5cf6',  // Your secondary color
  dark: '#0f172a',       // Background color
  'dark-light': '#1e293b', // Secondary background
}
```

### Add Your Photo

Replace the emoji in `src/components/About.jsx` with an actual image:

```jsx
<img
  src="/path/to/your/photo.jpg"
  alt="Your Name"
  className="w-full h-full object-cover"
/>
```

## Troubleshooting

### Port Already in Use

If port 5173 is already in use, you can specify a different port:

```bash
npm run dev -- --port 3000
```

### Build Errors

Make sure all dependencies are installed:

```bash
rm -rf node_modules package-lock.json
npm install
```

### Styling Issues

If Tailwind styles aren't working, rebuild:

```bash
npm run build
```

## Support

If you encounter any issues, check:
- Node.js version is 14 or higher
- All dependencies are installed
- No conflicting packages

For more help, refer to:
- [Vite Documentation](https://vitejs.dev/)
- [React Documentation](https://react.dev/)
- [Tailwind CSS Documentation](https://tailwindcss.com/)

