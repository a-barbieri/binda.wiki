> ## THIS IS A DRAFT
>
> Please refer to the [official documentation](https://github.com/lacolonia/binda/wiki)

## General rules

In order to contribute you need to have NodeJs and NPM installed.

If you are using NVM you can run the folloing command from the application root to detect the version specified on the repository.

```bash
$ nvm use .
```

If you are planning to work on the javascript files you need to open a terminal window and execute the following command. You need to keep that window open otherwise you will have to run the command every time you save a javascript file.

```bash
$ npm install
$ webpack
```

The main entry point is the `index.js`. To know more about how Webpack works please head to the [official documentation](https://webpack.js.org/).

Please comment your code as much as possible, so anyone that comes next can understand what you were doing.


### Tests 
To test the application run `rspec` from `test/dummy`.