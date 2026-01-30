# ContactHub - Frontend

A modern web interface for the Contacts Management API, featuring Picsart's vibrant brand colors and a clean, intuitive design. Built with vanilla JavaScript, HTML5, and CSS3.

## Design Philosophy

This frontend showcases a **modern gradient aesthetic** inspired by Picsart's brand identity:
- **Picsart Brand Colors:**
  - Violet Eggplant (#C209C1)
  - Electric Violet (#5A00EE)
  - Charade (#282B36)
- **Poppins** bold typography for headers and buttons
- **DM Sans** clean font for body text and forms
- Vibrant purple-to-violet gradients throughout
- Dark theme with high contrast
- Smooth animations and polished interactions
- Fully responsive design

## Features

### 🔐 Authentication
- **Separate Login & Registration Pages** - Clean, focused user experience
- User registration with username, email, and password
- Secure login with email and password
- JWT token-based authentication
- Persistent sessions (localStorage)
- Easy switching between login and registration

### 📇 Contact Management
- View all contacts in a beautiful grid layout
- Add new contacts with comprehensive details
- Edit existing contacts inline
- Delete contacts with confirmation dialog
- Real-time contact counter
- Empty state messaging

### 🎨 User Experience
- Modern, gradient-based design with Picsart colors
- Smooth page transitions and animations
- Form validation with visual feedback
- Success/error toast notifications
- Modal-based contact editing
- Fully responsive (mobile, tablet, desktop)
- Keyboard accessible

## Installation & Setup

### Prerequisites
- A modern web browser (Chrome, Firefox, Safari, Edge)
- Backend API running on `http://localhost:3000`

### Quick Start

1. **Start the Backend Server:**
   ```bash
   cd path/to/backend
   npm start
   ```

2. **Open the Frontend:**
   
   **Option A - Direct File Access:**
   - Simply double-click `index.html`
   - Or drag it into your browser
   
   **Option B - Local Server (Recommended):**
   
   Using Python:
   ```bash
   # Python 3
   python -m http.server 8000
   
   # Python 2
   python -m SimpleHTTPServer 8000
   ```
   
   Using Node.js:
   ```bash
   npx http-server -p 8000
   ```
   
   Using VS Code:
   - Install "Live Server" extension
   - Right-click `index.html` → "Open with Live Server"

3. **Access the Application:**
   - Direct: `file:///path/to/index.html`
   - Server: `http://localhost:8000`

## User Guide

### First-Time Registration

1. When you open the app, you'll see the **Login** page
2. Click "**Create one**" link at the bottom
3. Fill in the registration form:
   - Username
   - Email address
   - Password
4. Click "**Create Account**"
5. You'll be automatically logged in!

### Logging In

1. Enter your email and password
2. Click "**Sign In**"
3. If you don't have an account, click "**Create one**"

### Managing Your Contacts

**View Contacts:**
- All your contacts appear in a grid after login
- Each card shows name, email, phone, company, address, and notes
- Contact count displayed in the header

**Add a Contact:**
1. Click "**+ Add New Contact**" button
2. Fill in the form (First and Last name required)
3. Click "**Save Contact**"

**Edit a Contact:**
1. Click "**Edit**" button on any contact card
2. Modify the information in the modal
3. Click "**Save Contact**"

**Delete a Contact:**
1. Click "**Delete**" button on a contact card
2. Confirm deletion in the popup

**Logout:**
- Click "**Logout**" button in the top-right corner

## Features Breakdown

### Authentication System
- **Separate Views:** Login and registration on separate pages for clarity
- **Easy Switching:** Toggle between login/register with one click
- **JWT Tokens:** Secure authentication stored in localStorage
- **Auto-Login:** Automatically restores session on page reload
- **Token Management:** Sends Authorization header with every API request

### Contact Form Fields
- **First Name*** (required)
- **Last Name*** (required)
- Email (optional)
- Phone (optional)
- Address (optional)
- Company (optional)
- Notes (optional)

### Responsive Design
- **Desktop:** Full multi-column grid layout
- **Tablet:** 2-column grid with optimized spacing
- **Mobile:** Single-column stacked layout

## Color Palette

Using official Picsart brand colors:

```css
--violet-eggplant: #C209C1    /* Primary gradient start */
--electric-violet: #5A00EE    /* Primary gradient end */
--charade: #282B36             /* Dark background accent */
--white: #FFFFFF               /* Text and highlights */
```

Extended palette for UI elements:
```css
--bg-primary: #1a1d28         /* Main background */
--bg-secondary: #23262f       /* Input backgrounds */
--bg-card: #2a2d3a            /* Card backgrounds */
--text-primary: #FFFFFF       /* Main text */
--text-secondary: #a8a8b3     /* Secondary text */
--error: #ff4757              /* Error messages */
--success: #2ed573            /* Success messages */
```

## Customization

### Changing the API Endpoint

Edit line 620 in `index.html`:

```javascript
const API_BASE_URL = 'http://localhost:3000/api';
```

### Modifying Colors

Update CSS variables in the `:root` section (around line 12):

```css
:root {
    --violet-eggplant: #C209C1;
    --electric-violet: #5A00EE;
    /* Add your custom colors */
}
```

### Changing Fonts

Replace the Google Fonts import in the `<head>` section:

```html
<link href="https://fonts.googleapis.com/css2?family=YOUR_FONT&display=swap" rel="stylesheet">
```

Update font-family in CSS:

```css
body {
    font-family: 'YOUR_FONT', sans-serif;
}
```

## Browser Support

- ✅ Chrome/Edge 90+
- ✅ Firefox 88+
- ✅ Safari 14+
- ✅ Opera 76+

**Features Used:**
- CSS Grid & Flexbox
- CSS Custom Properties (Variables)
- CSS Animations & Transitions
- Fetch API
- Async/Await
- LocalStorage API

## File Structure

```
frontend/
├── index.html              # Complete single-page application
└── FRONTEND_README.md      # This file
```

## API Integration

### Endpoints Used

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/api/auth/register` | Register new user |
| POST | `/api/auth/login` | Login user |
| GET | `/api/contacts` | Get all user contacts |
| GET | `/api/contacts/:id` | Get single contact |
| POST | `/api/contacts` | Create new contact |
| PUT | `/api/contacts/:id` | Update contact |
| DELETE | `/api/contacts/:id` | Delete contact |

### Authentication Flow

1. User logs in or registers
2. Server returns JWT token
3. Token stored in localStorage
4. Token sent in `Authorization: Bearer TOKEN` header
5. Token expires after 24 hours

## Troubleshooting

### CORS Errors
**Problem:** Browser blocks API requests
**Solution:**
- Run frontend through a local server (not `file://`)
- Ensure backend has CORS enabled
- Check backend is running on `http://localhost:3000`

### Login Not Working
**Solutions:**
- Clear localStorage: `localStorage.clear()` in console
- Check backend server is running
- Verify credentials (try test account: john@example.com / password123)
- Check browser console for errors

### Contacts Not Displaying
**Solutions:**
- Verify you're logged in (logout button should be visible)
- Check browser console for API errors
- Try logging out and back in
- Ensure backend has mock data loaded

### Page Not Styling Properly
**Solutions:**
- Hard refresh: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (Mac)
- Clear browser cache
- Check for JavaScript errors in console
- Verify all CSS loaded correctly

### Can't Switch Between Login/Register
**Solutions:**
- Check JavaScript console for errors
- Refresh the page
- Clear browser cache

## Security Considerations

⚠️ **Important for Production:**

1. **LocalStorage Security:**
   - JWT tokens in localStorage are vulnerable to XSS
   - Consider using httpOnly cookies in production
   - Implement Content Security Policy (CSP)

2. **HTTPS:**
   - Always use HTTPS in production
   - Never send credentials over HTTP

3. **Token Expiration:**
   - Tokens expire after 24 hours
   - Implement token refresh mechanism for production

4. **Input Validation:**
   - Client-side validation is for UX only
   - Always validate on backend

## Performance

- **File Size:** ~32KB (single HTML file, uncompressed)
- **Dependencies:** Zero JavaScript libraries
- **Load Time:** <100ms on modern browsers
- **Animations:** 60fps on hardware-accelerated devices
- **Network:** Minimal API calls, efficient data fetching

## Accessibility

- ✅ Semantic HTML5 structure
- ✅ Keyboard navigation support
- ✅ Focus states on all interactive elements
- ✅ Clear visual hierarchy
- ✅ High contrast text (WCAG AA compliant)
- ✅ Responsive touch targets (44x44px minimum)
- ⚠️ Screen reader support can be enhanced

## Future Enhancements

Potential features to add:
- [ ] Search and filter contacts
- [ ] Sort contacts (by name, date, company)
- [ ] Bulk delete contacts
- [ ] Export contacts (CSV, JSON)
- [ ] Import contacts from file
- [ ] Contact categories/tags
- [ ] Profile pictures for contacts
- [ ] Dark/light theme toggle
- [ ] Password strength indicator
- [ ] "Remember me" option
- [ ] Password reset flow
- [ ] Email verification

## Testing Accounts

Use these pre-loaded accounts for testing:

1. john@example.com / password123 (has 3 contacts)
2. jane@example.com / securePass456
3. mike.wilson@email.com / mike2024!
4. sarah.c@email.com / terminator99
5. david.brown@email.com / brownie789

## Tech Stack

**Frontend:**
- HTML5
- CSS3 (Custom Properties, Grid, Flexbox, Animations)
- Vanilla JavaScript (ES6+)

**Typography:**
- Poppins (headings, buttons)
- DM Sans (body text, forms)

**Colors:**
- Picsart brand palette

**No Build Tools Required!**
- Single HTML file
- No npm dependencies
- No bundlers or transpilers
- Pure vanilla implementation

## Credits

**Design Inspiration:** Picsart brand identity
**Colors:** Picsart official brand palette
**Fonts:** 
- Poppins by Indian Type Foundry
- DM Sans by Colophon Foundry

## Support

**Need Help?**
- Check the backend README for API documentation
- Review browser console for error messages
- Ensure backend is running before using frontend
- Try the test accounts for quick access

## License

Part of the Contacts Management System project.

---

**Enjoy managing your contacts with style!** 💜✨