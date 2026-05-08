# Jekyll Site Manager CLI

A powerful command-line interface for managing Jekyll-based websites with features for creating posts, managing drafts, checking links, and optimizing SEO.

## Features

- 📝 Create new posts and pages with proper front matter
- 🔍 Validate internal and external links
- ⚡ Optimize images and assets
- 📊 Generate site analytics and reports
- 🏷️ Manage tags and categories
- 🔄 Deploy to GitHub Pages or other hosting providers
- 🎨 Theme and plugin management
- 📋 Draft management workflow

## Installation

```bash
# Install globally via npm
npm install -g jekyll-site-manager

# Or install locally for your project
npm install --save-dev jekyll-site-manager
```

## Usage

### Creating a new post
```bash
jekyll-site-manager new post "My Awesome Blog Post"
```

### Creating a draft
```bash
jekyll-site-manager new draft "Work in Progress Ideas"
```

### Checking links
```bash
jekyll-site-manager check links
```

### Optimizing images
```bash
jekyll-site-manager optimize images
```

### Generating reports
```bash
jekyll-site-manager report traffic
```

### Deploying site
```bash
jekyll-site-manager deploy
```

## Configuration

Create a `jekyll-site-manager.config.json` in your project root:

```json
{
  "source": "./",
  "destination": "./_site",
  "posts_dir": "_posts",
  "drafts_dir": "_drafts",
  "collections_dir": "_collections",
  "data_dir": "_data",
  "layouts_dir": "_layouts",
  "includes_dir": "_includes",
  "assets_dir": "assets",
  "plugins": [
    "jekyll-seo-tag",
    "jekyll-sitemap",
    "jekyll-feed"
  ],
  "deploy": {
    "provider": "github-pages",
    "branch": "gh-pages",
    "repo": "username/repository"
  }
}
```

## Commands

### Post Management
- `new post <title>` - Create a new published post
- `new draft <title>` - Create a new draft
- `edit <file>` - Edit an existing post or draft
- `publish <draft-file>` - Move a draft to _posts
- `unpublish <post-file>` - Move a post to _drafts

### Site Maintenance
- `check links` - Validate all links in the site
- `check images` - Validate and optimize images
- `clean` - Clean generated site files
- `build` - Build the Jekyll site
- `serve` - Serve the site locally for development

### Optimization
- `optimize images` - Compress and optimize images
- `optimize css` - Minify CSS files
- `optimize js` - Minify JavaScript files
- `optimize html` - Minify HTML output

### Reporting
- `report traffic` - Generate traffic analytics report
- `report seo` - Generate SEO audit report
- `report performance` - Generate performance metrics
- `report broken-links` - List all broken links

### Deployment
- `deploy` - Deploy site to configured provider
- `rollback` - Rollback to previous deployment
- `status` - Check deployment status

## Development

### Setting up the development environment
```bash
git clone https://github.com/yourusername/jekyll-site-manager.git
cd jekyll-site-manager
npm install
npm run build
```

### Running tests
```bash
npm test
```

### Building for production
```bash
npm run build
```

## Contributing

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/amazing-feature`)
3. Commit your changes (`git commit -m 'Add amazing feature'`)
4. Push to the branch (`git push origin feature/amazing-feature`)
5. Open a Pull Request

Please read [CONTRIBUTING.md](CONTRIBUTING.md) for details on our code of conduct and the process for submitting pull requests.

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

## Acknowledgments

- Inspired by the Jekyll community
- Built with Node.js and Commander.js
- Special thanks to all contributors