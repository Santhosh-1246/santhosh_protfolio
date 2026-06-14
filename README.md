# Portfolio Website - Santhosh S

A modern, professional, and fully responsive personal portfolio website built with HTML, CSS, and JavaScript.

## 🚀 Features

- **Modern UI/UX Design**: Clean and professional interface with smooth animations
- **Fully Responsive**: Works perfectly on all devices (desktop, tablet, mobile)
- **Smooth Animations**: Scroll animations, hover effects, and transitions
- **Interactive Elements**: Dynamic skill bars, project cards with hover effects
- **Sections Included**:
  - Home (Hero section with introduction)
  - About (Personal information and background)
  - Skills (Technical skills with progress bars)
  - Projects (Project showcase with cards)
  - Resume (Download and view resume options)
  - Contact (Contact form and information)

## 📁 Project Structure

```
protfolio/
│
├── index.html          # Main HTML file
├── styles.css          # All CSS styles and animations
├── script.js           # JavaScript for interactivity
└── README.md          # This file
```

## 🛠️ Technologies Used

- **HTML5**: Semantic markup
- **CSS3**: Modern styling with animations and responsive design
- **JavaScript**: Interactive features and scroll animations
- **Font Awesome**: Icons
- **Google Fonts**: Poppins and Inter fonts

## 🎨 Design Features

- **Color Theme**: Modern gradient colors (Indigo, Pink, Cyan)
- **Typography**: Professional fonts (Poppins & Inter)
- **Animations**: 
  - Fade-in animations on scroll
  - Hover effects on cards and buttons
  - Smooth transitions
  - Parallax effects
- **Responsive Design**: Mobile-first approach with breakpoints

## 📖 How to Run

### Method 1: Direct Browser Opening (Simplest)

1. Navigate to the project folder:
   ```bash
   cd C:\Users\LENOVO\Documents\protfolio
   ```

2. Open `index.html` directly in your web browser:
   - Double-click the `index.html` file, OR
   - Right-click → Open with → Choose your browser (Chrome, Firefox, Edge, etc.)

### Method 2: Using a Local Server (Recommended)

#### Option A: Using Python (if installed)

1. Open terminal/command prompt in the project directory:
   ```bash
   cd C:\Users\LENOVO\Documents\protfolio
   ```

2. For Python 3:
   ```bash
   python -m http.server 8000
   ```

3. Open your browser and visit:
   ```
   http://localhost:8000
   ```

#### Option B: Using Node.js (if installed)

1. Install a simple HTTP server globally:
   ```bash
   npm install -g http-server
   ```

2. Navigate to project directory:
   ```bash
   cd C:\Users\LENOVO\Documents\protfolio
   ```

3. Start the server:
   ```bash
   http-server
   ```

4. Open your browser and visit the URL shown (usually `http://localhost:8080`)

#### Option C: Using VS Code Live Server Extension

1. Install the "Live Server" extension in VS Code
2. Right-click on `index.html`
3. Select "Open with Live Server"

### Method 3: Using XAMPP/WAMP (For PHP/Server Features)

1. Copy the project folder to `htdocs` (XAMPP) or `www` (WAMP)
2. Start Apache server
3. Visit `http://localhost/protfolio`

## ✏️ Customization

### Update Personal Information

1. **Name and Title**: Edit in `index.html`:
   - Line ~30: Hero section name and title
   - Line ~50: About section content

2. **Skills**: Modify the skills section in `index.html` (around line 100):
   - Add/remove skill cards
   - Update skill levels in `data-level` attribute

3. **Projects**: Update project cards in `index.html` (around line 150):
   - Modify project titles, descriptions, and tags
   - Update project links

4. **Contact Information**: Edit contact section in `index.html` (around line 300):
   - Update email, phone, and location
   - Modify social media links

5. **Resume**: Update resume section:
   - Add your actual resume PDF
   - Update education and experience details

### Change Colors

Edit CSS variables in `styles.css` (lines 2-15):
```css
:root {
    --primary-color: #6366f1;    /* Change primary color */
    --secondary-color: #ec4899;  /* Change secondary color */
    --accent-color: #06b6d4;     /* Change accent color */
    /* ... other variables */
}
```

### Add Images

Replace image placeholders:
1. Add your images to an `images` folder
2. Update `image-placeholder` divs in HTML with:
   ```html
   <img src="images/your-image.jpg" alt="Description">
   ```

## 🌐 Browser Compatibility

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Opera (latest)

## 📱 Responsive Breakpoints

- **Desktop**: 1200px and above
- **Tablet**: 768px - 1199px
- **Mobile**: Below 768px

## 🎯 Features Breakdown

### Navigation
- Fixed navbar with scroll effect
- Smooth scroll to sections
- Mobile hamburger menu
- Active section highlighting

### Hero Section
- Animated background shapes
- Gradient text effects
- Social media links
- Scroll indicator

### Skills Section
- Animated progress bars
- Icon-based skill cards
- Hover effects

### Projects Section
- Project cards with hover animations
- Overlay effects on hover
- Project tags
- External links

### Contact Form
- Form validation
- Success notifications
- Responsive layout

## 🔧 Troubleshooting

### Images not showing?
- Check image paths are correct
- Ensure images are in the correct folder
- Use relative paths (e.g., `images/photo.jpg`)

### Animations not working?
- Ensure JavaScript is enabled in your browser
- Check browser console for errors
- Make sure `script.js` is properly linked

### Styles not loading?
- Verify `styles.css` is in the same folder as `index.html`
- Check the link tag in HTML head section
- Clear browser cache

## 📝 Notes

- The contact form currently shows a success message but doesn't send emails. To enable email functionality, you'll need to integrate with a backend service or email API.
- Social media links are placeholders - update them with your actual profiles.
- Resume download links need to be updated with your actual resume PDF.

## 🚀 Deployment

### Deploy to GitHub Pages

1. Create a GitHub repository
2. Push your files to the repository
3. Go to Settings → Pages
4. Select main branch and save
5. Your site will be live at `https://yourusername.github.io/repository-name`

### Deploy to Netlify

1. Drag and drop your project folder to Netlify
2. Your site will be live instantly

### Deploy to Vercel

1. Install Vercel CLI: `npm i -g vercel`
2. Run `vercel` in your project directory
3. Follow the prompts

## 📄 License

This project is open source and available for personal use.

## 👤 Author

**Santhosh S**
- Python Developer
- Web Developer
- B.Tech Graduate

---

**Enjoy your new portfolio! 🎉**

For any questions or issues, feel free to reach out.

