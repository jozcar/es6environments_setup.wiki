##Creating a Webpack Environment with es6

Once webpack has been install on your local environment, and you have created your package.json file, to verify that webpack has been install do the following:
- create a main.js file on your directory
- write some js code
- then on the terminal type the following: webpack main.js ./bundle.js  
- the comment above tell webpack to grab the contents from main.js and create a bundle.js file with the content of main.js
- If a file call bundle is created in your working directory then webpack has been install successfully.

##Things to Consider when using webpack
- You can use a style-loader and css-loader to load css to your component.  if you do, just npm the as follow:
  npm i style-loader css-loader --save-dev, You also need to update the loaders: section in the module section on the    webpack.config.js

- You can also use webpack to load images, the claim here, is that you would save trips to the server, to this you need to npm the following loaders as follow: npm i url-loader file-loader --save-dev 

##Creating Code Splits in Webpack
This is just a fancy name for managing multiple js files within your environment, typically almost all application development there will be a need to create many .js files for many pages, each page might have a unique .js file that might not be used on other pages, so it is wise to create multiple bundle files to handle this type of cases. All of this gets done on the webpack.config.js file. for reference see the [webpack.config.js](https://github.com/jozcar/es6environments_setup/blob/master/webpack.config.js)

## Optimization features available on WebPack
Webpack provides some few neat optimization features that can be configured easily in the webpack.config.js. the following are two common useful features.
- Webpack can generate a bundle file that contains the most common code that is re-use within multiple js files, it will extract all the common code and create a new bundle, that can be reference with in your page.
- You can easily bundle all the vendor libraries and reference this in your page.

 
 

