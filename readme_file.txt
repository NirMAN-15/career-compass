# 🧭 Career Compass - IT Career Assessment Platform

> A comprehensive web application to help users discover their ideal IT career path through personalized assessments and learning roadmaps.

## 📖 Project Overview

Career Compass is a multi-page web application designed to guide individuals in finding their perfect IT career match. Through an interactive assessment, users receive:
- Personalized career recommendations
- Detailed skills analysis
- Customized learning roadmaps
- Career match scoring

## 👥 Team Members & Responsibilities

| Member | Page | Branch | Description |
|--------|------|--------|-------------|
| **Person 1** | `index.html` | `feature/home` | Landing page with hero section and features |
| **Person 2** | `dashboard.html` | `feature/dashboard` | User dashboard with statistics and activity |
| **Person 3** | `assessment.html` | `feature/assessment` | Interactive career assessment quiz |
| **Person 4** | `career-matches.html` | `feature/career-matches` | Career recommendations with match scores |
| **Person 5** | `skills.html` | `feature/skills` | Skills analysis and proficiency breakdown |
| **Person 6** | `roadmap.html` | `feature/roadmap` | Personalized learning roadmap with resources |
| **Person 7** | `profile.html` | `feature/profile` | User profile and settings management |

## 🚀 Quick Start Guide

### Prerequisites
- Git installed on your computer
- A GitHub account
- A text editor (VS Code, Sublime Text, etc.)

### Setup Instructions

1. **Clone the repository**
   ```bash
   git clone https://github.com/YOUR-USERNAME/career-compass.git
   cd career-compass
   ```

2. **Create your branch**
   ```bash
   git checkout -b feature/your-page-name
   ```
   Replace `your-page-name` with your assigned page (e.g., `dashboard`, `profile`)

3. **Add your HTML file**
   - Create or copy your assigned HTML file into the project root
   - Example: `dashboard.html`, `profile.html`, etc.

4. **Test your page**
   - Open your HTML file in a web browser
   - Verify all links and navigation work correctly
   - Test on mobile view (responsive design)

5. **Commit your changes**
   ```bash
   git add your-file.html
   git commit -m "Add: Created [page name] with [features]"
   git push origin feature/your-page-name
   ```

6. **Create a Pull Request**
   - Go to the repository on GitHub
   - Click "Pull requests" → "New pull request"
   - Select your branch and create the PR
   - Wait for team review and merge

## 📁 Project Structure

```
career-compass/
├── index.html              # Home/Landing page
├── dashboard.html          # Dashboard page
├── assessment.html         # Assessment quiz page
├── career-matches.html     # Career matches page
├── skills.html            # Skills analysis page
├── roadmap.html           # Learning roadmap page
├── profile.html           # User profile page
└── README.md              # Project documentation
```

## 🎨 Design System

### Color Palette (Dark Knight Blue)
- **Background Primary:** `#0D1117`
- **Background Secondary:** `#161B22`
- **Border Color:** `#30363D`
- **Text Primary:** `#C9D1D9`
- **Text Secondary:** `#8B949E`
- **Accent Blue:** `#388BFD`
- **Accent Blue Hover:** `#58A6FF`

### Typography
- **Font Family:** 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif
- **Headings:** Bold, 600 weight
- **Body Text:** Regular, 400 weight

### Components
All pages include:
- Consistent navigation bar
- Similar card styling
- Matching color scheme
- Responsive design for mobile

## 🔧 Development Workflow

### Branch Naming Convention
- `feature/page-name` - For new pages
- `fix/page-name` - For bug fixes
- `update/page-name` - For updates to existing pages

### Commit Message Format
```
Type: Brief description

Examples:
- Add: Created dashboard page with statistics cards
- Fix: Corrected navigation links on profile page
- Update: Improved styling for career cards
- Remove: Deleted unused CSS classes
```

### Code Standards
1. **Use internal CSS** - All styles within `<style>` tags
2. **Semantic HTML** - Use proper HTML5 elements
3. **Responsive Design** - Test on mobile and desktop
4. **Comments** - Add comments for complex sections
5. **Consistent Indentation** - Use 4 spaces (or 2 consistently)

## 📱 Pages Overview

### 1. Home Page (`index.html`)
- Hero section with call-to-action
- Features grid showcasing benefits
- Navigation to all pages
- Responsive design

### 2. Dashboard (`dashboard.html`)
- Welcome banner
- Statistics cards (match score, skill score, etc.)
- Quick action buttons
- Recent activity timeline

### 3. Assessment (`assessment.html`)
- Progress bar
- Multiple choice and checkbox questions
- Navigation between questions
- Interactive option selection

### 4. Career Matches (`career-matches.html`)
- Career cards with match percentages
- Skills tags and descriptions
- Salary and job growth information
- View roadmap buttons

### 5. Skills Analysis (`skills.html`)
- Overall skill score
- Individual skill breakdowns
- Progress bars for each domain
- Strengths and weaknesses sections
- Personalized recommendations

### 6. Learning Roadmap (`roadmap.html`)
- Career-specific learning path
- Timeline with milestones
- Duration estimates
- Resource links for each milestone
- Progress tracking

### 7. Profile (`profile.html`)
- Personal information form
- Career interests selection
- Notification preferences
- Account settings

## 🌐 Navigation

All pages include a consistent navigation bar with links to:
- Home
- Dashboard
- Assessment
- Matches
- Skills
- Roadmap
- Profile

## 🧪 Testing Checklist

Before submitting your pull request:
- [ ] Page loads without errors
- [ ] All navigation links work correctly
- [ ] Page is responsive (mobile, tablet, desktop)
- [ ] CSS styling is consistent with other pages
- [ ] No console errors in browser
- [ ] Text is readable and properly formatted
- [ ] Forms (if any) function correctly
- [ ] Buttons and links have hover effects

## 🤝 Collaboration Guidelines

### Communication
- Notify team when starting work on your page
- Ask questions in team chat if stuck
- Share progress updates regularly
- Help review other team members' pull requests

### Merging Strategy
1. Team leader reviews all pull requests
2. At least one other team member should review
3. All feedback must be addressed before merging
4. Merge to `main` only after approval

### Conflict Resolution
If you encounter merge conflicts:
```bash
git checkout main
git pull origin main
git checkout feature/your-branch
git merge main
# Resolve conflicts in your editor
git add .
git commit -m "Fix: Resolved merge conflicts"
git push origin feature/your-branch
```

## 📚 Resources

### Learning Git
- [Git Documentation](https://git-scm.com/doc)
- [GitHub Guides](https://guides.github.com/)
- [Git Tutorial Video](https://www.youtube.com/watch?v=RGOj5yH7evk)

### HTML/CSS Resources
- [MDN Web Docs](https://developer.mozilla.org/)
- [W3Schools](https://www.w3schools.com/)
- [CSS Tricks](https://css-tricks.com/)

### Design Inspiration
- [Dribbble](https://dribbble.com/)
- [Behance](https://www.behance.net/)
- [Awwwards](https://www.awwwards.com/)

## 🐛 Common Issues & Solutions

### Issue: "Permission denied" when pushing
**Solution:** Make sure you've been added as a collaborator and have accepted the invitation.

### Issue: Navigation links don't work
**Solution:** Check that all HTML files are in the same directory and file names match exactly (case-sensitive).

### Issue: Styles look different from examples
**Solution:** Ensure you're using the exact color codes from the design system above.

### Issue: Page not responsive on mobile
**Solution:** Add the viewport meta tag and use media queries for smaller screens.

## 📊 Project Timeline

| Week | Task | Status |
|------|------|--------|
| Week 1 | Repository setup & team assignment | ✅ |
| Week 2 | Individual page development | 🔄 |
| Week 3 | Pull requests & code review | ⏳ |
| Week 4 | Testing & bug fixes | ⏳ |
| Week 5 | Documentation & final submission | ⏳ |

## 🏆 Success Criteria

- [x] All 7 HTML pages created
- [ ] Each page uses internal CSS
- [ ] Consistent design across all pages
- [ ] Navigation works between all pages
- [ ] Responsive design implemented
- [ ] All pull requests reviewed and merged
- [ ] README documentation complete
- [ ] Project tested and functional

## 📄 License

This project is created for educational purposes as a team assignment.

## 👏 Acknowledgments

- Design inspired by GitHub's dark theme
- Icons from emoji set
- Team collaboration using GitHub

---

**Note:** Replace `YOUR-USERNAME` with the actual GitHub username of the repository owner.

For questions or issues, contact the team leader or open an issue on GitHub.

**Last Updated:** November 2024