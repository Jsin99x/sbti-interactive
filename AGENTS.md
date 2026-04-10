# SBTI 人格测试 - 交互版

## Project Overview

SBTI Personality Test - Interactive Edition is a purely frontend static web application for a Chinese personality assessment quiz. The project is a single-page application (SPA) built entirely in vanilla HTML, CSS, and JavaScript without any external frameworks or build tools.

The test was originally created by a Bilibili content creator (@蛆肉儿串儿, UID: 417038183) as a humorous personality assessment tool. The interactive version was developed by @sx349, and further iterated by @Jsin99x.

### What This Project Does

- Presents users with a 31-question personality assessment (including 2 special "drink gate" questions)
- Evaluates personality across 15 dimensions grouped into 5 models:
  - **自我模型 (Self Model)**: S1 自尊自信, S2 自我清晰度, S3 核心价值
  - **情感模型 (Emotional Model)**: E1 依恋安全感, E2 情感投入度, E3 边界与依赖
  - **态度模型 (Attitude Model)**: A1 世界观倾向, A2 规则与灵活度, A3 人生意义感
  - **行动驱力模型 (Action Drive Model)**: Ac1 动机导向, Ac2 决策风格, Ac3 执行模式
  - **社交模型 (Social Model)**: So1 社交主动性, So2 人际边界感, So3 表达与真实度
- Matches users to one of 25+ personality types (e.g., CTRL 拿捏者, BOSS 领导者, FUCK 草者, DRUNK 酒鬼, etc.)
- Features a live status bar showing real-time personality matching during the test
- Includes special "hidden" personality types triggered by specific answer combinations

## Project Structure

```
/Users/hengan/Downloads/sbti-interactive-main/
├── index.html              # Main application file (~2278 lines, ~86KB)
├── download_images.py      # Python utility to fetch personality type images
├── image/                  # Personality type result images (27 PNG/JPG files)
│   ├── CTRL.png
│   ├── BOSS.png
│   ├── DRUNK.png
│   └── ... (24 more)
├── index_files/
│   └── beacon.min.js       # Cloudflare Pages Analytics script
└── AGENTS.md               # This file
```

## Technology Stack

- **Frontend**: Pure HTML5, CSS3, Vanilla JavaScript (ES6+)
- **Styling**: CSS custom properties (variables) for theming
- **No Build Process**: Direct browser execution, no compilation required
- **No Dependencies**: Zero npm packages or external frontend libraries
- **Analytics**: Cloudflare Pages Analytics (beacon.min.js)
- **Utility Scripts**: Python 3 with `requests` library for image downloading

## Architecture

### Single-Page Application (SPA)

The application uses a simple screen-based navigation system:

1. **Intro Screen (`#intro`)**: Landing page with start button
2. **Test Screen (`#test`)**: Question list with progress tracking and live status bar
3. **Result Screen (`#result`)**: Personality type display with detailed analysis

### Core Data Structures

All data is embedded directly in the HTML within `<script>` tags:

- `dimensionMeta`: Metadata for 15 scoring dimensions
- `questions`: Array of 30 regular test questions
- `specialQuestions`: 2 special "drink gate" questions (hobby + alcohol attitude)
- `TYPE_LIBRARY`: Detailed descriptions for all 25+ personality types
- `TYPE_IMAGES`: Mapping of type codes to image file paths
- `NORMAL_TYPES`: Pattern matching data for 25 normal personality types
- `DIM_EXPLANATIONS`: Interpretation text for each dimension score level

### Scoring Algorithm

1. Each question maps to one of 15 dimensions
2. Answers have values 1-3 (or 1-4 for special questions)
3. Raw scores per dimension are summed (range: 2-6 per dimension based on 2 questions each)
4. Scores convert to levels: L (≤3), M (=4), H (≥5)
5. User's 15-dimension level pattern is compared against known personality patterns
6. Best match determined by minimum Hamming distance + exact match count
7. Special cases:
   - If "drink gate" answers indicate heavy alcohol consumption → DRUNK (酒鬼) type
   - If best match similarity < 60% → HHHH (傻乐者) fallback type

### Live Status Bar Feature

- Sticky bar showing real-time best personality match
- Displays all 15 dimension scores with color-coded levels
- Expandable dropdown showing all personality type match rankings
- Visual indicators for "drink gate" trigger conditions

## Development Guidelines

### Code Style

- **CSS**: Uses CSS custom properties for consistent theming
  - Primary colors: `--bg`, `--panel`, `--text`, `--accent`, `--accent-strong`
  - Consistent border radius: `--radius: 22px`
  - Box shadows and gradients for card aesthetics
- **JavaScript**: 
  - Functional programming style with module pattern via `app` object
  - Event delegation for dynamic question rendering
  - Template literals for HTML generation
- **HTML**: Semantic HTML5 elements (`section`, `article`, etc.)

### Adding New Questions

Add to the `questions` array with this structure:

```javascript
{
  id: "q31",
  dim: "S1",  // Must match a key in dimensionMeta
  text: "Question text here",
  options: [
    { label: "Option A", value: 1 },
    { label: "Option B", value: 2 },
    { label: "Option C", value: 3 }
  ]
}
```

### Adding New Personality Types

1. Add entry to `TYPE_LIBRARY`:
```javascript
NEWTYPE: {
  code: "NEWTYPE",
  cn: "中文名",
  intro: "Short intro phrase",
  desc: "Full personality description"
}
```

2. Add pattern to `NORMAL_TYPES`:
```javascript
{
  code: "NEWTYPE",
  pattern: "HHH-HMH-MHH-HHH-MHM"  // 15 chars (H/M/L) in 5 groups of 3
}
```

3. Add image mapping to `TYPE_IMAGES`
4. Place corresponding image file in `image/` directory

### Image Management

Images are referenced locally via relative paths (`./image/`). The `download_images.py` script can fetch images from the original source:

```bash
python download_images.py
```

This will download all 27 personality type images from `https://sbti.unun.dev/image/`.

## Deployment

### Static Hosting

This is a static site that can be deployed to any static hosting service:

- **Cloudflare Pages** (currently used, based on analytics beacon)
- GitHub Pages
- Netlify
- Vercel
- Any web server serving static files

### No Build Step Required

Simply serve the directory contents:

```bash
# Python 3
python -m http.server 8000

# Node.js (npx)
npx serve .

# Or copy all files to your web server document root
```

## Testing

There is no automated test suite. Testing is manual:

1. Open `index.html` in a browser
2. Complete the test with various answer combinations
3. Verify all personality types can be triggered
4. Test "drink gate" special path (select "饮酒" + "酒精令我信服")
5. Test fallback case (select completely inconsistent answers for HHHH type)
6. Verify responsive layout on mobile and desktop

## Browser Compatibility

- Modern browsers supporting ES6+ (Chrome, Firefox, Safari, Edge)
- Uses CSS Grid and Flexbox for layouts
- Uses CSS custom properties (variables)
- Responsive design with media queries for mobile (< 860px, < 600px breakpoints)

## Security Considerations

- No user data collection (aside from Cloudflare analytics)
- No server-side processing
- No authentication or authorization
- No external API calls (except analytics)
- All user answers stored only in JavaScript memory (`app.answers` object)
- No persistent storage (localStorage/sessionStorage not used)

## Notable Features

1. **Easter Egg**: The "drink gate" questions are a humorous addition that can override the normal result with the DRUNK (酒鬼) type
2. **Real-time Feedback**: Live status bar updates as user answers questions
3. **Shuffled Questions**: Questions are randomized on each test attempt
4. **Special Insertion**: "Drink gate" question is inserted at random position
5. **Fallback Personality**: HHHH (傻乐者) is a catch-all for unusual answer patterns

## Credits and Attribution

- **Original Author**: Bilibili @蛆肉儿串儿 (UID: 417038183)
- **Interactive Version**: GitHub @sx349
- **Second Iteration**: GitHub @Jsin99x

The original test was created to encourage a friend to stop drinking alcohol.

## License

The project description states "还请不要用于盈利呀" (please don't use for profit). This is intended for entertainment purposes only.
