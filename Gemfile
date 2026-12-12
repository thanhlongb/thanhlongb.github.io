source "https://rubygems.org"

gem "jekyll", "~> 4.2"

# Locked to avoid surprise major bumps in transitive dependencies.
gem "kramdown-parser-gfm", "~> 1.1"

# Ruby 3 dropped webrick from the standard library, and `jekyll serve`
# needs it to serve the site. The jekyll/jekyll Docker image does not
# ship it either, so this line is required for `make serve` to work.
gem "webrick", "~> 1.8"

# Windows and JRuby do not ship zoneinfo data.
gem "tzinfo", ">= 1", "< 3", platforms: [:mingw, :x64_mingw, :mswin, :jruby]
gem "tzinfo-data", platforms: [:mingw, :x64_mingw, :mswin, :jruby]
