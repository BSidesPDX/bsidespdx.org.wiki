Do you want to develop for [BSidesPDX](http://bsidespdx.org)? 

Before you submit a pull request or commit to the repo, ensure the site renders properly without any errors or warnings and looks the way you intend. 

```
git clone git@github.com:BSidesPDX/bsidespdx.org.git
cd bsidespdx.org
bundle install
<make edits to site>
bundle exec jekyll serve --watch
```

This will render the Jekyll site on 127.0.0.1:4000 and will watch `bsidespdx.org` for any local changes. 