# CLAUDE.md - AI Assistant Guide

## Repository Overview

**Repository Name**: Researcher-D.github.io
**Type**: GitHub Pages Personal Website
**Primary Language**: Korean (한국어)
**Tech Stack**: Static HTML5
**Purpose**: Personal biography and timeline website titled "대한의 기록" (Daehan's Records)

This is a minimalist personal website hosted on GitHub Pages that chronicles the author's life experiences, memories, and interests from birth (April 30, 1994) to present.

## Repository Structure

```
Researcher-D.github.io/
├── index.html          # Main webpage - biographical timeline
├── README.md           # Repository title only
└── CLAUDE.md          # This file - AI assistant guide
```

### Key Files

#### `index.html` (122 lines)
- **Purpose**: Single-page biographical website in Korean
- **Structure**: Simple HTML5 document with semantic markup
- **Content Sections**:
  - Birth information and early childhood (lines 9-37)
  - First computer experiences and gaming memories (lines 41-56)
  - Early internet experiences with Daum (lines 60-76)
  - Broadcasting interests inspired by MBC documentary (lines 80-87)
  - Copyright law activism and advocacy (lines 91-111)
  - Continuation notice (lines 115-119)
- **Notable Features**:
  - Rich external links to YouTube videos, Naver Maps, blog posts, and news articles
  - Personal narrative style with timestamps and specific locations
  - Uses `<a>` tags extensively for hyperlinked storytelling
  - Korean language content throughout

#### `README.md` (3 lines)
- Contains only repository name and Korean title
- Minimal documentation (no setup instructions or project description)

## Content Characteristics

### Language
- **Primary**: Korean (한국어)
- **Encoding**: UTF-8
- **Language tag**: `<html lang="ko">`

### External References
The site links to various external resources:
- YouTube videos (gameplay footage, music videos, documentaries)
- Naver Maps (locations like bathhouses and restaurants)
- News articles (Korea Times, ETNews)
- Blog posts and web archives
- Namu Wiki (Korean community wiki)
- Personal Google Drive files

### Personal Nature
This is a **deeply personal** website containing:
- Birth date and location
- Real name (원대한 - Won Daehan)
- Age and gender
- Childhood memories
- Personal anecdotes and life experiences
- Legal advocacy work

## Development Workflow

### Git Practices

**Branch Strategy**:
- Development occurs on feature branches with prefix `claude/`
- Branch naming: `claude/claude-md-mi47bzlsiu6gx2b3-<session-id>`
- Clean, linear history preferred

**Commit Messages**:
- Historical pattern: Simple "Update index.html" messages
- **Recommended**: More descriptive messages like:
  - "Add section about early gaming experiences"
  - "Update external links for accessibility"
  - "Fix Korean typography and spacing"
  - "Add new biographical entry for [year/event]"

**Push Protocol**:
```bash
git push -u origin claude/<branch-name>
```
- Always use `-u` flag for new branches
- Branch must start with 'claude/' prefix
- Retry up to 4 times with exponential backoff on network failures

### Hosting
- **Platform**: GitHub Pages
- **URL**: https://researcher-d.github.io
- **Deployment**: Automatic from main branch
- **Build**: None required (static HTML)

## Key Conventions for AI Assistants

### 1. Language Sensitivity
- **CRITICAL**: Preserve Korean language content exactly
- Do not translate Korean text without explicit permission
- Maintain proper Korean spacing and punctuation (한글 맞춤법)
- When adding content, match the existing informal, narrative tone

### 2. Content Updates
When modifying `index.html`:
- **Preserve structure**: Follow the existing pattern of numbered/question-marked sections
- **Link format**: Use descriptive Korean text for link anchors
- **HTML style**: Maintain simple, semantic HTML5 without CSS/JS frameworks
- **Indentation**: Use spaces (2-space indent appears standard)
- **Line breaks**: Use `<br>` tags as currently implemented
- **Paragraphs**: Wrap content sections in `<p>` tags

### 3. External Links
- **Validate**: Ensure all external links are accessible before adding
- **Archive**: Consider using web.archive.org for fragile external resources
- **Context**: Provide meaningful Korean descriptions for linked content
- **Privacy**: Be cautious about adding new personal information or links

### 4. HTML Best Practices
Current code uses:
- ✅ Proper DOCTYPE declaration
- ✅ UTF-8 character encoding
- ✅ Semantic HTML tags (`<p>`, `<h4>`, `<a>`)
- ✅ Korean language attribute

Areas for potential improvement (only if requested):
- Could add meta viewport for mobile responsiveness
- Could add CSS for styling (currently unstyled)
- Could add meta description for SEO
- Could improve accessibility with ARIA labels

### 5. Testing Checklist
Before committing changes:
- [ ] Validate HTML syntax
- [ ] Check all external links are accessible
- [ ] Verify Korean text displays correctly (UTF-8 encoding)
- [ ] Test on multiple browsers if adding new features
- [ ] Ensure mobile responsiveness if adding CSS
- [ ] Verify chronological/narrative flow makes sense

### 6. Privacy & Sensitivity
⚠️ **Important Considerations**:
- This is a **public** website with **real personal information**
- Exercise extreme caution when:
  - Adding new personal details
  - Including identifying information
  - Linking to private or sensitive content
  - Modifying birth date, name, or biographical facts
- **Always confirm** with the repository owner before:
  - Adding new biographical sections
  - Changing existing personal information
  - Including photos or media
  - Linking to social media profiles

## Common Tasks

### Adding a New Biographical Entry

1. Identify the appropriate chronological position
2. Follow the existing pattern:
   ```html
   <p>
     ??.
     <br>
     [Korean narrative text with <a href="...">hyperlinks</a>]
     <br>
     [Additional details and context]
   </p>

   <br>
   ```
3. Use "??." for unnumbered sections (most common)
4. Add descriptive hyperlinks to relevant external resources
5. Maintain informal, personal narrative voice

### Updating External Links

1. Use `Grep` tool to find all instances: `grep -n "old-url"`
2. Replace with `Edit` tool to maintain exact formatting
3. Test new URL accessibility before committing
4. Consider adding web.archive.org backup if link is fragile

### Improving Accessibility

If requested to enhance accessibility:
1. Add `alt` attributes if images are added
2. Ensure proper heading hierarchy (currently just `<h4>`)
3. Add `title` attributes to links for additional context
4. Consider adding `lang` attributes to foreign language content within Korean text

### Adding CSS Styling

If visual improvements are requested:
1. Create inline `<style>` tag in `<head>` or external CSS file
2. Maintain simple, clean design aesthetic
3. Ensure mobile responsiveness
4. Preserve readability of Korean text
5. Test across devices

## Technical Specifications

**HTML Version**: HTML5
**Character Encoding**: UTF-8
**Viewport**: Not currently defined (desktop-first)
**Dependencies**: None (no JavaScript, no CSS frameworks)
**Browser Compatibility**: All modern browsers
**Validation**: Should validate against W3C HTML5 standards

## Repository Metadata

**Owner**: Researcher-D
**Created**: Based on commits, active since at least the current branch
**Last Updated**: Check git log for most recent commit date
**License**: Not specified (assume all rights reserved for personal content)
**Contributors**: Primarily single author (owner)

## AI Assistant Guidelines

### DO:
✅ Preserve Korean language content exactly as written
✅ Maintain the personal, narrative storytelling style
✅ Follow existing HTML structure and patterns
✅ Validate external links before adding
✅ Use descriptive commit messages
✅ Test changes thoroughly
✅ Ask for clarification on personal/sensitive content
✅ Respect the chronological flow of the biography
✅ Keep the minimalist technical approach

### DON'T:
❌ Translate Korean content without permission
❌ Add personal information without explicit approval
❌ Break existing external links
❌ Over-engineer with unnecessary frameworks
❌ Alter biographical facts or dates
❌ Add tracking scripts or analytics without consent
❌ Change the tone or narrative voice
❌ Remove or modify existing content without justification
❌ Push to wrong branch or skip the `claude/` prefix

## Useful Commands

```bash
# View current file structure
ls -la

# Check git status
git status

# View recent commits
git log --oneline -10

# Validate HTML (if validator installed)
# Note: Not currently available in this environment

# Create feature branch
git checkout -b claude/feature-description-<session-id>

# Stage changes
git add index.html

# Commit with descriptive message
git commit -m "Add biographical section about [topic]"

# Push to remote
git push -u origin claude/<branch-name>
```

## Future Enhancements (Potential)

Based on current structure, potential improvements could include:
- CSS styling for better visual presentation
- Mobile-responsive design
- Additional biographical sections as life continues
- Photo gallery or media section
- Timeline visualization
- RSS feed for updates
- Multi-language support (Korean + English translations)
- Print stylesheet for archival purposes

**Note**: Any enhancements should preserve the simple, personal nature of the site.

## Support & Contact

For questions about this repository:
- Review existing commit history for patterns
- Check linked external resources for context
- Respect the personal nature of the content
- When in doubt, ask the repository owner

---

**Last Updated**: 2025-11-18
**CLAUDE.md Version**: 1.0
**Maintained by**: AI assistants working with Researcher-D
