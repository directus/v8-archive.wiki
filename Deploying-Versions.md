1. Clone repo fresh (OR REMOVE OWN CONFIG)
4. Update the version number in `package.json` and `src/core/Directus/Application/Application.php` (`DIRECTUS_VERSION` constant)
2. Install vendor dependencies using optimization flag  
  `composer install -a`
2. Install and build extensions (`cd extensions && npm install && npm run build`)
3. Remove everything that's not needed in production. Things that need to stay:  
  * `bin`
  * `config`
  * `logs `
  * `migrations`
  * `public`
  * `src`
  * `vendor`

REMEMBER TO PUSH TO BUILD INSTEAD OF OVERWRITING

6. ~Remove `.git` folder(s) recursively:~
  ~`( find . -type d -name ".git" && find . -name ".gitignore" && find . -name ".gitmodules" ) | xargs rm -rf`~ 
7. ~Create new git history `git init`~
8. ~Add everything `git add -A`~
9. ~Commit with the tag name `git commit -m '7.0.0-alpha.3'`~
10. ~Force push to build branch `git push -f git@github.com:directus/api.git master:build`~
