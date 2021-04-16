Jasmine is a Behavior Driven Development testing framework for JavaScript. It does not rely on browsers, DOM, or any JavaScript framework. Thus it's suited for websites, Node.js projects, or anywhere that JavaScript can run.

Documentation & guides live here: http://jasmine.github.io For a quick start guide of Jasmine, see the beginning of http://jasmine.github.io/edge/introduction.html

TO RUN TESTS: npm test

For the Jasmine NPM module:
https://github.com/jasmine/jasmine-npm

After installation, add the following to your HTML file:

<link rel="shortcut icon" type="image/png" href="lib/jasmine-{#.#.#}/jasmine_favicon.png">
<link rel="stylesheet" type="text/css" href="lib/jasmine-{#.#.#}/jasmine.css">

<script type="text/javascript" src="lib/jasmine-{#.#.#}/jasmine.js"></script>
<script type="text/javascript" src="lib/jasmine-{#.#.#}/jasmine-html.js"></script>
<script type="text/javascript" src="lib/jasmine-{#.#.#}/boot.js"></script>


Referenced from https://jasmine.github.io/pages/getting_started.html



Using Jasmine with node
The Jasmine node package contains helper code for developing and running Jasmine tests for node-based projects. Jasmine 3.x supports Node versions 10, 12, and 14. (Odd-numbered Node versions aren’t supported, but will probably work.)

Install
You can install Jasmine using npm locally in your project:

npm install --save-dev jasmine
With the above local installation you can invoke the CLI tool using npx jasmine ... commands.

Optionally you can also install jasmine globally so that you can invoke the CLI tool using jasmine ... commands.

npm install -g jasmine
Init a Project
Initialize a project for Jasmine by creating a spec directory and configuration json for you.

jasmine init
Note that if you installed Jasmine locally use npx jasmine instead of jasmine in any of these examples, like so:

npx jasmine init


Referenced from https://jasmine.github.io/setup/nodejs.html