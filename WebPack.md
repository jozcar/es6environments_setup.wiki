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

##Creating Code Splits in Webpack
This is just a fancy name for managing multiple js files within your environment, typically almost all application development there will be a need to create many .js files for many pages, each page might have a unique .js file that might not be use on other pages, so it is wise to create multiple bundle files to handle this type of cases. All of this gets done on the webpack.config.js file. below is an example of how the file would like.

`var webpack = require('webpack');
var path = require('path');

module.exports = { 
    entry: {
        about: './dist/about',
        contact: './dist/contact'
    }, 
    // './src/main.js',
    //output: { 
      //  path: 'build',
        //filename: 'bundle.js'
    //},

    output: {
        path: path.join(__dirname,'build'),
        filename: '[name].bundle.js'
    },
     module:{ 
         loaders: [ 
             {
                 test: /.js?/,
                 loader: 'babel-loader', 
                 exclude: /node_modules/,
                 query: {
                        presets: ['es2015','react']
                 }
             },
             {
                test: /\.(png|jpg)$/,
                loader: 'url-loader?limit=2000'
             },
                 {
                     test: /\.css$/,loader: 'style-loader!css-loader'
                 }
              
        ] 
    } 
      
}`