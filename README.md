

Initial setup on macOS:

```
brew install rbenv
rbenv init
rbenv install $(cat .ruby-version)

# re-open the shell to enable rbenv
bundle install
```

Run:

```
bundle exec jekyll serve
```

