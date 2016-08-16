### Publishing changes to developer.snaplogic.com

 1. Commit your changes to the markdown source: `git commit -a -m "Update index.md"`
 2. Push the *markdown source* changes to Github master branch: `git push`
 3. Run `./deploy.sh`

Done! Your changes should now be live on http://developer.snaplogic.com.

### Publishing developer.snaplogic.com to local server

You can publish documents to your own server using ```bundle exec middleman build --clean```. Middleman will build your website to the `build` directory of your project, and you can copy those static HTML files to the server of your choice.

Another alternative is to use the [middleman-deploy](https://github.com/middleman-contrib/middleman-deploy) gem. 