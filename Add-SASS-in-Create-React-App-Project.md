## install Ruby and SASS

Ruby is already pre-installed in Mac, just need to install SASS
```
sudo gem install sass
```

File structure changes:
```
#new-folder: src/styles
#new-folder: src/styles/css
#new-folder: src/styles/scss
#rename/move index.css: src/styles/scss/index.scss
#rename & move App.css: src/styles/scss/App.scss
```

Next we’ll update our `src/index.js` file to `import index.css` from the correct location. We need to change the line `import './index.css'` to `import './styles/css/index.css'`

We don’t currently have an index.css file, we’ll get to that in a moment.

Let’s update the index.scss file. By default it has a small block of body styling. I prefer to move that into the App.scss file

We’re going to use the Sass watch mode to keep an eye on our scss folder zand have it compile our stylesheets to the css folder for us. To do that, we’ll add a script to the `package.json` file.

```
"sass" : "sass --watch src/styles/scss:src/styles/css" 
```

In one you’ll run `yarn start` to start the dev server and in another you’ll run `yarn run sass` to start Sass in watch mode.

Building for production/deployment

Adding another script to your `package.json` that will do a one-time build of your styles:
```
"sass:build": "sass — update src/styles/scss:src/styles/css",
```
```
"build": "yarn sass:build && react-scripts build",
```
SASS will run when build the app.
```
yarn build
```

## Reference

https://hackernoon.com/using-sass-with-create-react-app-without-ejecting-b5f4f827ed9e