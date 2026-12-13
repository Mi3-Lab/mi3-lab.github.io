# Mi3 Lab Website

Official website for the Mi³ Lab (Machine Intelligence, Interaction & Imagination) at UC Merced.

**Live site:** https://mi3-lab.github.io

## Setup

This site uses [Jekyll](https://jekyllrb.com/) and is hosted on GitHub Pages.

### Local Development

1. Install Ruby and Jekyll
2. Clone this repository
3. Run `bundle install` (if using a Gemfile)
4. Run `jekyll serve`
5. Visit `http://localhost:4000`

### Deployment

Push to the `main` branch and GitHub Pages will automatically build and deploy the site.

## Structure

```
├── _config.yml          # Site configuration
├── _layouts/
│   └── default.html     # Main layout template
├── assets/
│   ├── css/
│   │   └── style.css    # Main stylesheet
│   └── images/          # Image assets
├── index.html           # Homepage
├── people.html          # Team members
├── publications.html    # Research publications
├── news.html            # News and events
├── prospective.html     # Info for prospective members
└── gallery.html         # Photo gallery
```

## Customization

- Edit `_config.yml` to update site metadata and navigation
- Add team photos to `assets/images/` and update `people.html`
- Add publications to `_data/research_map.json` (see below)
- Add news items to `news.html`
- Add gallery photos to `assets/images/gallery/`

## Adding a Publication

Papers live in one place, `_data/research_map.json`. The Publications page and the Research Map are both built from it. Add an entry to the `papers` list:

```json
{
 "title": "Paper Title",
 "year": 2026,
 "venue": "IEEE Intelligent Vehicles Symposium (IV)",
 "authors": "A. Author, R. Greer",
 "url": "https://arxiv.org/abs/XXXX.XXXXX",
 "award": "Best Paper Award",
 "topics": ["vla", "langbench"]
}
```

`url` and `award` are optional. `topics` lists the most specific categories the paper belongs to, using the `id` values in the `themes` tree at the top of the file. A paper can have several. The Publications page groups papers by year automatically; within a year, papers appear in the order they are listed in the file.

## Contact

For questions about this website, contact rossgreer@ucmerced.edu
