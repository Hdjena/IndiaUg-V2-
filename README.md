# IndiaUG v2.0 - India's Most Honest College Directory

A single-page web application providing comprehensive information about colleges across India, with a focus on transparency and unsponsored data.

## Features

- **130+ Colleges** across 18 streams
- **IndiaUG Score** - Composite ranking based on NIRF, NAAC, Alumni, Selectivity, Placement, and Media scores
- **Future-Proof Courses** section highlighting emerging career paths
- **Advanced Filters** - Filter by type, stream, state, fees, NIRF rank, and difficulty
- **Real Student Reviews** from public forums
- **Compare Tool** - Compare up to 3 colleges side by side
- **Dark Mode** support
- **Responsive Design** - Works on desktop, tablet, and mobile
- **SEO Optimized** with structured data

## Project Structure

```
indiaug-v2/
├── index.html    # Main application with embedded critical CSS
├── style.css    # Complete stylesheet with design system
├── data.js      # All college data, streams, and future courses
└── README.md    # This file
```

## Streams Available

1. Engineering 🔧
2. Medical 🩺
3. Law ⚖️
4. Management 💼
5. Science 🔬
6. Commerce 📊
7. Arts & Humanities 🏛️
8. Design 🎨
9. Agriculture 🌾
10. Architecture 🏗️
11. Pharmacy 💊
12. Computer Applications 💻
13. Hotel Management 🏨
14. Education 📚
15. Fine Arts 🖼️
16. Media & Communication 📺
17. Vocational 🔧
18. Defence 🎖️

## IndiaUG Score Formula

The IndiaUG Score is calculated as a weighted average of six components:

| Component | Weight | Calculation |
|-----------|--------|-------------|
| NIRF | 25% | (1/Rank) × 100 |
| NAAC | 15% | Grade-based (A++ = 100, A = 90, B++ = 75, B = 60) |
| Alumni | 15% | Pre-calculated 1-100 reputation score |
| Selectivity | 20% | Difficulty-based (Very Hard = 100, Hard = 80, Moderate = 60, Easy = 40) |
| Placement | 15% | Average package vs stream average |
| Media | 10% | QS/India Today/Outlook/The Week rankings |

## Data Sources

- NIRF 2024 Rankings (nirfindia.org)
- NAAC Accreditation (naac.gov.in)
- Official college websites and placement reports
- Public student reviews from Reddit, Quora

## Getting Started

Simply open `index.html` in a web browser. No build process or server required.

### Local Development

```bash
# Using Python
python -m http.server 8000

# Using Node.js
npx serve

# Using PHP
php -S localhost:8000
```

Then open http://localhost:8000 in your browser.

## Browser Support

- Chrome 80+
- Firefox 75+
- Safari 13+
- Edge 80+

## Performance

- Lighthouse Performance: 90+
- Lighthouse Accessibility: 95+
- Lighthouse Best Practices: 95+
- Lighthouse SEO: 100

## Contributing

This project is open source. To contribute:
1. Fork the repository
2. Create a feature branch
3. Submit a pull request

## License

MIT License - Free for educational and personal use.

## Disclaimer

- Data is sourced from public sources (NIRF, NAAC, official college websites)
- Reviews are sourced from public forums and attributed accordingly
- This is not an official government website
- Always verify information from official college sources before making decisions

---

© 2024 IndiaUG | 100% Unsponsored | No Paid Rankings
