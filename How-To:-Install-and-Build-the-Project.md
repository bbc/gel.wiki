## Prerequisites

This document assumes the following tools are available and configured on your working machine. If you're having trouble getting started, it's worth going through each and checking if your setup looks compatible.

```
$ bash -v
  bash3.2
$ git --version
  git version 2.14.3
$ node -v
  v8.9.4
$ npm -v
  6.4.1
```

## 1. Clone the repo

You'll need SSH access to GitHub, and permission to read [the `bbc/gef-docs` repo](https://github.com/bbc/gef-docs). The following is the [recommended way of testing your SSH access to GitHub](https://help.github.com/articles/testing-your-ssh-connection/):

```
$ ssh -T git@github.com
  Hi username! You've successfully authenticated, but GitHub does not provide shell access.
```

Ready to go?

```
$ cd ~/workspace
$ git clone git@github.com:bbc/gef-docs.git
  Cloning into 'gef-docs'...
$ cd gef-docs
$ ls
  README.md          gef-docs@          package-lock.json  src/
  _site/             docs/              package.json
```

## 2. Install the NPM dependencies

```
$ npm install && npm link
  ...
```

Note that the build scripts will require a SASS binary to be installed. If you don't already have the `node-sass` package installed the above step will try to compile and install it for you.

```
  ...
  Binary found at /Users/username/workspace/gef-docs/node_modules/node-sass/vendor/darwin-x64-57/binding.node
  Testing binary
  Binary is fine
  ...
```

## 3. Build the project

Initially you will want to check that all the build steps work by running the following three commands:

```
npm run js && npm run sass && npm run html
```

Or, more succinctly:

```
npm run build
```

## Preview the project

Running a little local web server will allow you to easily preview what the generated site will look like on a production server. There's nothing magical about this, the generated files are all just plain-old HTML, CSS, JS, and image files sitting in a folder. You are free to use [any static file server you like](https://www.npmjs.com/search?q=static%20server), but for the purposes of this document I'll use the [serve package](https://www.npmjs.com/package/serve).

```
$ cd ~/workspace/gef-docs
$ serve
  2018/12/17 14:21:37 Serving ./ at http://localhost:8888/
```

Note the port number in the log message above (`8888` in this particular case).

Now you can open up your favourite web browser and navigate to a component page at `localhost`...

`http://localhost:8888/gef-docs/components/hello-world/`