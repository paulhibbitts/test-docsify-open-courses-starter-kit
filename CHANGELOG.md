# Changelog

## [v1.2.16](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.16)
### XX/XX/2026

**New:**
* The Page Table of Contents highlights the section being read as the page scrolls, or the section a link goes straight to, while it is beside the page
* The Continue where you left off link can show on the Modules page instead, as a Last viewed link to the last module opened (the `page` and `remember` settings)
* Font Awesome 7.3.1 (was 6.6.0), with its newer icons such as Internet Archive (`:fab fa-internet-archive:`)
* Sites follow each reader's light or dark setting (Auto) by default, as Docsify-This templates and Docsify Site Starter sites do – comment out the Core Dark line in `docs/index.html` for light only
* `card-icons-above` keeps a card's icon on its own line above the title, a little larger, and the ReadMe documents it and `card-titles-plain`
* CPT363-1 and CPT363-2 have a Modules page that shows every module on a card, with its full title, a short description and its week

**Improved:**
* The Page Table of Contents leaves out card titles, and pages with fewer than three headings to list don't show one
* With the Page Table of Contents, text keeps its usual maximum width on wide screens, and the Table of Contents is slightly smaller on sites with a Sidebar
* With a Sidebar, text starts at the same place on pages with and without a Page Table of Contents
* Links in the Page Table of Contents menu on phones are easier to tap, and screen readers announce the Table of Contents by name
* The Sidebar highlights the current page when a link goes straight to one of its sections
* The closed 'On this page' menu of the Page Table of Contents is skipped when using the keyboard
* Pages embedded in an LMS also keep their light link colours, with the dark colour examples in theme.css and custom.css now set to skip them
* Pages embedded in an LMS (`?embedded=true`) are light, as most LMSs are, even when the site follows each reader's light or dark setting – add `&dark-mode=auto` for an LMS with a dark mode
* A card's icon sits beside the title, centred on its first line, and a long title wraps under its first word, not under the icon
* In a list of one card per row, a label such as Section 1 shows just below an icon title
* Secondary and rounded buttons, the sticky Previous/Next bar on phones and the Edit this Page link now also work with the Docsify core theme

## [v1.2.15](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.15)
### 12/18/2026

**Improved:**
* A card's icon sits on its own line above the title, so a long title never wraps under it, and card titles wrap between words, not mid-word
* Card icons are a little larger than the title, in the theme colour, and line up with its left edge; a title on two lines has tighter line spacing
* A card's icon can go at the start of its title link, and a heading that is only a link no longer leaves an empty link for keyboard and screen reader users

## [v1.2.14](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.14)
### 12/17/2026

**Improved:**
* A card list has the same space below it as between its cards, giving a heading after it room

## [v1.2.13](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.13)
### 12/17/2026

**Improved:**
* Every card that is a link shows a theme-coloured border while hovered or focused, as plain-title cards already did

## [v1.2.12](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.12)
### 12/17/2026

**New:**
* Card titles can show in the heading colour, underlined, with a theme-coloured border, only while the card is hovered or focused (`card-titles-plain`, added to a card list)

## [v1.2.11](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.11)
### 12/16/2026

**Improved:**
* Banners grow with large text, such as the 36px of a presented page, so they no longer become a thin strip

## [v1.2.10](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.10)
### 12/14/2026

**New:**
* The Edit this Page link can go to the repository itself instead (`editThisPageLinkTo = 'repo'`), with a folder emoji – one link on every page to the courses' files

## [v1.2.9](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.9)
### XX/XX/2026

**Improved:**
* Embedly's script loads only on pages with a preview card (`embedly-card`), as in Docsify-This
* Mermaid diagrams are on by default, as in Docsify-This – Mermaid still loads only on pages with a diagram

## [v1.2.8](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.8)
### XX/XX/2026

**New:**
* The Edit this Page link can open each page's Markdown as plain text instead (`editThisPageLinkTo`), like the This page as Markdown link in Grav Open Publishing Space

## [v1.2.7](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.7)
### 12/09/2026

**New:**
* Card images on the left in rows (`card-images-side` with `card-list-rows`), as in Grav Open Publishing Space

**Improved:**
* Each course shows Weeks 1 to 9 in its sidebar and links them in the Schedule, and Week 1's banner is the Docsify Open Course Starter Kit's
* Week 8 no longer has the What People Are Really Doing video, as it's no longer available
* Dead readings in Weeks 3, 7, 10 and 11 and the Welcome page use archived copies, and the Welcome pages no longer mention Blackboard Collaborate
* The Home page reminders have the right weekdays (Sun Jun 12, Wed Aug 3rd), and the Schedule spells behaviours as Week 8 does
* Week 1's Recommended Reading is Usability 101, as in its Schedule, and the Week 2 and Week 5 banner credits keep the photographer's name without a link, as the photos are no longer on Flickr
* The README's This Week box and badge examples match the course's Week 4 topic and reminder days
* An icon inside a heading link, such as the calendar before each week in the Schedule, keeps the text colour like the other icons

**Bugfix:**
* The Warning callout shows its icon again, which Docsify 5.1.0 left blank

## [v1.2.6](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.6)
### 12/07/2026

**Improved:**
* Buttons have white text in dark mode too, so they meet WCAG AA contrast
* The footer file has a one-line license, as the Open Publishing Starter Kit's guide describes, and the Contact pages use Your Name

## [v1.2.5](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.5)
### 12/05/2026

**Improved:**
* Week 1's PDF shows on the page in the browser's own PDF viewer, as in Grav, in place of a second link
* Banner images don't zoom when clicked

## [v1.2.4](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.4)
### 12/05/2026

**Improved:**
* Preview cards have a title for screen readers
* Links inside callouts are a little darker in light mode, so they meet WCAG AA contrast
* The Canvas examples point to the current course
* Week 5's reading is the 7 Tips guerilla usability testing article

## [v1.2.3](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.3)
### 12/02/2026

**Improved:**
* The Continue where you left off link starts off, as students go by the week – uncomment its line in `docs/index.html` to turn it on

## [v1.2.2](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.2)
### 12/02/2026

**Bugfix:**
* The Edit this Page link works for Codeberg repositories too

## [v1.2.1](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.1)
### 12/01/2026

**Bugfix:**
* Headings that are links, such as card titles, no longer have an empty link in front of them for keyboard and screen reader users

## [v1.2.0](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.2.0)
### 12/01/2026

**New:**
* `announcement-card` style: add it to an announcement (`class="announcement announcement-card"`) for a calm, evenly spaced card with light-label headings and rounded date pills; plain announcements look as before

**Improved:**
* Sample course homes: the This Week boxes use `announcement-card`, with a rounded button

## [v1.1.2](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.1.2)
### 11/30/2026

**Improved:**
* README: four screenshots of the kit in light and dark, in a new screenshots folder

## [v1.1.1](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.1.1)
### 11/30/2026

**Improved:**
* Embedly cards follow the site's light or dark setting (Light, Auto or Dark), instead of always showing light

## [v1.1.0](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.1.0)
### 11/29/2026

**New:**
* Card list in rows: `card-list-rows` shows one card per row, for cards without images, such as a guide's sections
* Portrait guide cover: `guide-cover-portrait`, added to `guide-cover`, shows a book cover whole at its own shape
* Keep My Place: a Continue reading bar on the home page (on each course's or guide's home page in sites with several), to the Sidebar page last read
* Sticky Previous/Next: add `class="sticky-pagination"` to `<html>` to keep Previous/Next in a bar at the bottom of the screen on phones (off by default)

**Improved:**
* A long site title wraps onto a second line on phones instead of running off the page
* Search stays within the current course or guide on sites with a folder per course or guide
* Course card titles are Markdown links, which also work on GitHub
* Course sidebars list the first five modules
* Updated ReadMe with the Open Publishing Course Space Bridge, at its new address
* A guide cover has a faint edge and soft shadow, as in Open Publishing Space, so a light cover stands out from the page
* A card whose title is a link can be clicked anywhere – on its image, title or text – yet is still one link for keyboard and screen reader users, so its image no longer needs to be a second link
* Course card images on the Courses page are plain images, as the whole card is now clickable
* Updated ReadMe with a note to keep each course's "What's Happening This Week" current, as Docsify doesn't update it by date
* Each page has its own Browser tab title, such as "Week 1 | CPT-363" or "Module 2 | CPT363-1"
* The ← → keys go to the previous and next page
* Badges have WCAG AA contrast: the default background is a little darker
* Previous/Next no longer briefly shows the new page partway down before it scrolls to the top
* Updated ReadMe with how to use simple text cards for the Courses page

**Bugfix:**
* Cards in a list are the same height in each row, even when one has fewer parts (such as no subtitle)

## [v1.0.1](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.0.1)
### 11/17/2026

**Improved:**
* Updated ReadMe

## [v1.0.0](https://github.com/hibbitts-design/docsify-open-courses-starter-kit/releases/tag/v1.0.0)
### 11/17/2026

**New:**  
* Welcome to the first release of Docsify Open Courses Starter Kit!