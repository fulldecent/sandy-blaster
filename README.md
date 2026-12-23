# Sandy Blaster

## Running

```sh
# Install rv, e.g. brew install rv
rv ruby install
rv run bundle install
rv run bundle exec jekyll serve --livereload
```

Now access <http://localhost:4000> in your browser.

## References

1. This project is built based on [best practices documented in github-pages-template](https://github.com/fulldecent/github-pages-template), release 1.9.1. [.ruby-version](.ruby-version) holds the GitHub Pages series, and `rv` installs the latest patch of that series. The lint workflow is that release's .github/workflows/lint.yml. Jekyll build scripts from the template are omitted.
