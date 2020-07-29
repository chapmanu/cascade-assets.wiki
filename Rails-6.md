# Rails 6

## Install

For first time setup run the command `npm install`. Ruby version is set to 2.7.0 if using rbenv or other ruby version manager. 

## Javascript
With the upgrade to Rails 6 webpack is now used as the asset pipeline to bundle and serve Javascript using the webpacker gem. Javascript moving forward can be written in the `app/javascript/src/` directory

```
--app
|--assets
|--controllers
|--data_definitions
|--helpers
|--javascript
   |--images
   |--packs
   |--src
```

Javascript written in the `src` directory can be organized but must be imported into the `/packs` directory as packs directory is special and is treated as entry points by Webpacker. [see file here](https://github.com/chapmanu/cascade-assets/pull/680/files?file-filters%5B%5D=.br&file-filters%5B%5D=.css&file-filters%5B%5D=.db&file-filters%5B%5D=.eot&file-filters%5B%5D=.erb&file-filters%5B%5D=.gif&file-filters%5B%5D=.gz&file-filters%5B%5D=.html&file-filters%5B%5D=.jpeg&file-filters%5B%5D=.jpg&file-filters%5B%5D=.js&file-filters%5B%5D=.json&file-filters%5B%5D=.map&file-filters%5B%5D=.otf&file-filters%5B%5D=.png&file-filters%5B%5D=.rake&file-filters%5B%5D=.rb&file-filters%5B%5D=.scss&file-filters%5B%5D=.svg&file-filters%5B%5D=.ttf&file-filters%5B%5D=.txt&file-filters%5B%5D=.vm&file-filters%5B%5D=.woff&file-filters%5B%5D=.yml&file-filters%5B%5D=No+extension&file-filters%5B%5D=dotfile&hide-deleted-files=true#diff-c0a98e77a42efd669302853444d5c362)

### Gotchas
Since we have legacy javascript from Rails 4 with sprockets as the asset pipeline which we still need to bundle and serve. This is done using the `manifest.js` located in `app/assets/config/manifest.js` see [file here](https://github.com/chapmanu/cascade-assets/pull/680/files?file-filters%5B%5D=.br&file-filters%5B%5D=.css&file-filters%5B%5D=.db&file-filters%5B%5D=.eot&file-filters%5B%5D=.erb&file-filters%5B%5D=.gif&file-filters%5B%5D=.gz&file-filters%5B%5D=.html&file-filters%5B%5D=.jpeg&file-filters%5B%5D=.jpg&file-filters%5B%5D=.js&file-filters%5B%5D=.json&file-filters%5B%5D=.map&file-filters%5B%5D=.otf&file-filters%5B%5D=.png&file-filters%5B%5D=.rake&file-filters%5B%5D=.rb&file-filters%5B%5D=.scss&file-filters%5B%5D=.svg&file-filters%5B%5D=.ttf&file-filters%5B%5D=.txt&file-filters%5B%5D=.vm&file-filters%5B%5D=.woff&file-filters%5B%5D=.yml&file-filters%5B%5D=No+extension&file-filters%5B%5D=dotfile&hide-deleted-files=true#diff-ee08f9e934d1ac4b14c919775fc3a5d0) For more details on how this works see [sprockets 4 documentation](https://github.com/rails/sprockets/blob/master/UPGRADING.md#manifestjs)

### Development mode
In order to use the proper environment file the global variable `NODE_ENV` needs to be set to `development` otherwise webpacker will default to using production config for development [see webpacker documentation](https://github.com/rails/webpacker#custom-rails-environments)

`NODE_ENV=development`

To start the rails server for development run the command `bundle exec rake serve`

#### Output Files

When running the command `bundle exec rake serve` the command `./bin/webpack-dev-server` is also run which uses the config located `config/webpack/development.js` [see here for setup](https://github.com/chapmanu/cascade-assets/pull/680/files?file-filters%5B%5D=.br&file-filters%5B%5D=.css&file-filters%5B%5D=.db&file-filters%5B%5D=.eot&file-filters%5B%5D=.erb&file-filters%5B%5D=.gif&file-filters%5B%5D=.gz&file-filters%5B%5D=.html&file-filters%5B%5D=.jpeg&file-filters%5B%5D=.jpg&file-filters%5B%5D=.js&file-filters%5B%5D=.json&file-filters%5B%5D=.map&file-filters%5B%5D=.otf&file-filters%5B%5D=.png&file-filters%5B%5D=.rake&file-filters%5B%5D=.rb&file-filters%5B%5D=.scss&file-filters%5B%5D=.svg&file-filters%5B%5D=.ttf&file-filters%5B%5D=.txt&file-filters%5B%5D=.vm&file-filters%5B%5D=.woff&file-filters%5B%5D=.yml&file-filters%5B%5D=No+extension&file-filters%5B%5D=dotfile&hide-deleted-files=true#diff-d7040c450c5bd7711fd100bcdbc8d76e). The output file for the JS file in development is set to `master-webpack.js` usually the output file is fingerprinted, but due to the setup of the development environment the output javascript file name needs to be consistent across changes and each change to any js file in `app/javascript/src` triggers a refresh and is hot reloaded [see article about hmr here](https://medium.com/rubyinside/hot-module-reloading-with-webpacker-b663643a60b1). For modular cascade-assets the file `app/views/_cascade/blocks/html/_cascade_assets.html` is used to link the script for the js files which includes the sprockets asset pipeline js file and webpacker output js file [see file here](https://github.com/chapmanu/cascade-assets/pull/680/files#diff-9f38544be9fb2c7827db9e88d26f351a)

Similarly the SaSS files output name is set to `css/masters.css` with no fingerprinting in order to persist with the same file name across hot reloading due to changes in the SCSS files [see file here](https://github.com/chapmanu/cascade-assets/pull/680/files#diff-9f38544be9fb2c7827db9e88d26f351a)

### Production mode
Running the `bin/build` mode now also triggers the webpack bundle trigger as well. To bundle the correct production version then `NODE_ENV` file is set to production in the rake build process [see here](https://github.com/chapmanu/cascade-assets/pull/680/files#diff-fc8710b9801df28d74bc6315d70b5278) which uses [the production environment config](https://github.com/chapmanu/cascade-assets/pull/680/files#diff-2f0be8bdcc2ac49bb84f6cb05245e696) with the fingerprint being hashed in order to output the file to the appropriate path to prevent css and js files being overwritten to enable correct referencing of previous css and js files in cascade.

### Analysis Mode

Run the command `NODE_ENV=analysis bin/webpack` to see the js file size analysis and breakdown using [Webpack Bundle Analyzer](https://github.com/webpack-contrib/webpack-bundle-analyzer) for initial setup see [medium article](https://medium.com/flatiron-labs/faster-page-loads-90c347ec952f)

## Images (Development)

Images for development are served out of the images in the folder `app/javascript/images` webpacker will compile the images located here and add them to the `manifest.json` for runtime location in development.
