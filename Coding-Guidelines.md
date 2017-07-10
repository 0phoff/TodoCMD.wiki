![TodoCMD](https://rawgit.com/0phoff/TodoCMD/master/assets/logo.svg)

  Contributing Guidelines

---

Please open issues for any bug you find, or any feature request you would like to see added!  
If you would like to help even further, you can clone this repository and help to fix bugs, add features, etc.  
This page is here to provide some basic information about what you need to know in order to contribute to this project.

## Setup
Follow these steps to get your workspace up and running!  

First, fork this project to your own account by pressing the fork button on the top right corner of this page.
```bash
cd /working/directory/for/your/project
git clone https://github.com/YOUR_USERNAME/TodoCMD.git .
npm install
npm install xo -g
```
This is all you need to do to have a basic setup.

## Contributing
Here are a few guidelines for contributing to this project.
  1. This project loosely follows [this git model](http://nvie.com/posts/a-successful-git-branching-model). Always try to work from the latest version of the develop branch and always merge with `--no-ff`. (Except for local rebases)
  2. This projects follows a slightly modified XO coding style (see [XO](https://github.com/sindresorhus/xo) and [package.json](https://github.com/0phoff/TodoCMD/blob/master/package.json))
  3. This project uses mocha as a testing suite and follows a TDD model. Please create tests for every new feature and run `npm test` before sending in pull requests.
  4. Organise the files in separate modules and keep the same structure as the existing files (imports, public, private, exports)
  5. Try to use ES6 where possible

