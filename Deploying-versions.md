Note to self:

1. Clone repo fresh
2. Remove everything that's not needed in production
3. Install vendor dependencies using optimization flag  
  `composer install -a`
4. remove `.git` folder(s) recursively:
  `( find . -type d -name ".git" && find . -name ".gitignore" && find . -name ".gitmodules" ) | xargs rm -rf` 
5. create new git history `git init`
6. add everything `git add -A`
7. commit with the tag name `git commit -m '7.0.0-alpha.3'`
8. force push to build branch `git push -f git@github.com:directus/api.git master:build`
