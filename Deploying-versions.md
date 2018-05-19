Note to self:

1. Clone repo fresh (OR REMOVE OWN CONFIG)
4. Install vendor dependencies using optimization flag  
  `composer install -a`
2. Remove everything that's not needed in production
  things that need to stay:
  * vendor
  * src
  * public
  * config
  * logs 
  * migrations
  * bin
3. Update the version number in `package.json`
3. Clone and build the extensions repo, and copy `dist` into `/public/extensions/core`
5. remove `.git` folder(s) recursively:
  `( find . -type d -name ".git" && find . -name ".gitignore" && find . -name ".gitmodules" ) | xargs rm -rf` 
6. create new git history `git init`
7. add everything `git add -A`
8. commit with the tag name `git commit -m '7.0.0-alpha.3'`
9. force push to build branch `git push -f git@github.com:directus/api.git master:build`

NOTE to future self: don't make the dumb mistake of deleting/overwriting the live api config _again_ 🤗 