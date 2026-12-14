# frozen_string_literal: true

source "https://rubygems.org"

gem "jekyll-theme-chirpy", "~> 7.5"
# Pin kramdown < 2.6 to avoid raw HTML nesting limit (>200) on angle-bracket headings
gem "kramdown", ">= 2.3.1", "< 2.6"

gem "html-proofer", "~> 5.0", group: :test

platforms :windows, :jruby do
  gem "tzinfo", ">= 1", "< 3"
  gem "tzinfo-data"
end
