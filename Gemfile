source "https://rubygems.org"

# Used for both local builds and the GitHub Actions deploy; the workflow runs
# `bundle exec jekyll build` against this file.
gem "jekyll", "~> 4.4.1"

# The theme is vendored directly in _layouts / _includes / _sass.

group :jekyll_plugins do
  # RSS at /feed.xml. Emits markup only, no scripts.
  gem "jekyll-feed", "~> 0.12"

  # sitemap.xml. Emits markup only, no scripts.
  gem "jekyll-sitemap", "~> 1.4"

  # Meta, Open Graph and JSON-LD structured data. The JSON-LD is emitted as a
  # <script type="application/ld+json"> data block.
  gem "jekyll-seo-tag", "~> 2.8"
end

# No Windows/JRuby platform blocks: developed on macOS, built on ubuntu-latest.
