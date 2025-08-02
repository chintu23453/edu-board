# EduBoard – Student Progress Dashboard

A fully responsive student dashboard UI built with Tailwind CSS and semantic HTML5. This project provides a modern, accessible interface for students to track their academic progress, view assignments, and manage their profile information.

## 🚀 Features

### Layout Structure
- **Fixed Sidebar Navigation**: Clean navigation with Dashboard, Subjects, Attendance, Profile, and Settings links
- **Top Navbar**: Student name, avatar, and notification bell with badge
- **Responsive Design**: Works seamlessly on mobile, tablet, and desktop devices

### Dashboard Sections

#### 1. Overview Cards
- **GPA Card**: Displays current GPA with graduation cap icon
- **Attendance Card**: Shows attendance percentage with calendar icon
- **Assignments Due Card**: Count of pending assignments with task icon
- **Total Credits Card**: Accumulated credits with certificate icon

#### 2. Subject Progress Table
- Interactive table with subject information
- Visual progress bars with gradient fills
- Grade indicators with color-coded badges
- Credit tracking for each subject

#### 3. Upcoming Deadlines
- Card-based layout for assignment deadlines
- Color-coded urgency indicators (red, yellow, blue)
- Detailed assignment descriptions
- Due date timestamps

#### 4. Student Profile
- Comprehensive student information display
- Profile picture and personal details
- Academic information (Roll No, Email, College, Department)
- Year and semester information

## 🎨 Design Features

### Color Palette
- **Primary Blue**: #2196F3 (Material Design Blue)
- **Pastel Blue**: #E3F2FD (Light blue background)
- **Dark Blue**: #1976D2 (Accent color)
- **Supporting Colors**: Green, Orange, Purple for different metrics

### Styling Guidelines
- **Tailwind CSS Only**: No custom CSS, pure utility classes
- **Semantic HTML5**: Proper use of `<nav>`, `<header>`, `<main>`, `<section>`, `<article>`
- **Accessibility**: ARIA labels, alt attributes, proper contrast ratios
- **Hover Effects**: Subtle shadows and transitions for interactive elements

### Responsive Breakpoints
- **Mobile**: Single column layout, collapsible sidebar
- **Tablet**: 2-column grid for cards, expanded layout
- **Desktop**: Full 4-column grid, fixed sidebar

## 🛠️ Technologies Used

- **HTML5**: Semantic markup structure
- **Tailwind CSS**: Utility-first CSS framework
- **Font Awesome**: Icon library for UI elements
- **JavaScript**: Minimal interactivity for mobile menu

## 📱 Responsive Features

### Mobile Navigation
- Hamburger menu for mobile devices
- Slide-out navigation overlay
- Touch-friendly interface elements

### Adaptive Layout
- Grid system adapts to screen size
- Cards stack on smaller screens
- Table becomes scrollable on mobile

## 🚀 Getting Started

### Prerequisites
- Modern web browser (Chrome, Firefox, Safari, Edge)
- No build tools or dependencies required

### Installation & Running

1. **Clone or Download** the project files
2. **Open** `index.html` in your web browser
3. **Enjoy** the fully functional dashboard!

### File Structure
```
eduboard/
├── index.html          # Main dashboard file
├── README.md          # Project documentation
└── (no additional files needed)
```

## 🎯 Key Features Implemented

### ✅ Completed Requirements
- [x] Fixed sidebar navigation with all required links
- [x] Top navbar with student info and notifications
- [x] Four responsive overview cards with icons
- [x] Progress table with gradient progress bars
- [x] Upcoming deadlines section with styled cards
- [x] Student profile information display
- [x] Fully responsive design (mobile, tablet, desktop)
- [x] Semantic HTML5 structure
- [x] Tailwind CSS utility classes only
- [x] Accessible design with proper ARIA labels
- [x] Pastel blue color palette with good contrast
- [x] Hover effects and transitions
- [x] Placeholder data and avatar images

### 🎨 Design Highlights
- **Modern UI**: Clean, professional appearance
- **Visual Hierarchy**: Clear information organization
- **Interactive Elements**: Hover states and transitions
- **Color Coding**: Intuitive color system for different metrics
- **Typography**: Consistent font sizing and weights

## 📊 Sample Data

The dashboard includes realistic sample data:
- **Student**: Alex Johnson (Computer Science Major)
- **GPA**: 3.85
- **Attendance**: 92%
- **Subjects**: Computer Science, Mathematics, Physics
- **Assignments**: Data Structures, Calculus Midterm, Physics Lab Report

## 🔧 Customization

### Adding New Sections
1. Create new `<section>` elements in the main content area
2. Use Tailwind utility classes for styling
3. Follow the existing design patterns

### Modifying Colors
1. Update the Tailwind config in the `<script>` tag
2. Modify the custom color definitions
3. Update corresponding utility classes throughout

### Adding More Data
1. Extend the table rows in the progress section
2. Add more cards to the overview section
3. Include additional deadline items

## 🌟 Browser Support

- **Chrome**: 90+
- **Firefox**: 88+
- **Safari**: 14+
- **Edge**: 90+

## 📝 License

This project is open source and available under the MIT License.

## 🤝 Contributing

Feel free to submit issues, feature requests, or pull requests to improve the dashboard.

---

**EduBoard** - Empowering students with a modern, intuitive dashboard experience. 