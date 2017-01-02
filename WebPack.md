##Creating a Webpack Environment with es6

Once webpack has been install on your local environment, and you have created your package.json file, to verify that webpack has been install do the following:
- create a main.js file on your directory
- write some js code
- then on the terminal type the following: webpack main.js ./bundle.js  
- the comment above tell webpack to grab the contents from main.js and create a bundle.js file with the content of main.js
- If a file call bundle is created on your working directory then webpack has been install successfully.

##Things to Consider when using webpack
- You can use a style-loader and css-loader to load css to your component.  if you do, just npm the as follow:
  npm i style-loader css-loader --save-dev, You also need to update the loaders: section in the module section on the    webpack.config.js

- You can also use webpack to load images,the claim here, is that you would save trips to the server,to this you need to npm the following loaders as follow: npm i url-loader file-loader --save-dev 
