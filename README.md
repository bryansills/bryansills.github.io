# My dumb website
## Setup
First, you gotta have everything for Jekyll. 
See: [https://jekyllrb.com/docs/installation/]()

GitHub Pages requires specific versions of Ruby, Jekyll, and other libraries.

Confirm you are running the expected version of Ruby by running the following commands:
```
rbenv version
ruby -v
gem env home
```

The output from each command should reference the same version.

After that, run:
```
bundle install
```
## Development
Just run:
```
bundle exec jekyll serve
```