# Prerequisites
This guide is for getting a development environment set up on an Apple OS X based computer.  If you need to develop on another machine, please reach out to us at: [kagyu-monlam-web@googlegroups.com](mailto:kagyu-monlam-web@googlegroups.com).

Our development environment is a command-line based workflow.  Don't worry, we only need to know a few commands.  To get set up, however, it helps to have some familiarity.  Here is a friendly guide:

[Introduction to the Mac OS X Command Line](http://blog.teamtreehouse.com/introduction-to-the-mac-os-x-command-line)

## Node.js
Node.js is a tool for building fast network applications. It’s known as a “JavaScript runtime environment” which simply means it lets you write JavaScript code that can run on your computer free of any web browser. Node.js is used to create fast web servers by companies like Walmart, eBay and Netflix.

But because Node.js can be used on your desktop computer, programmers have created useful Node-based tools that help with the process of building web sites.

To find out if you have Node.js, enter the following in the terminal:

    $ node -v

If you see something like this:

    $ node -v
    v5.4.1

Then you have Node.js installed.  If you have Node.js installed, skip to [Cloning Project Code](TODO).

Before you can install Node, you’ll need to install two other applications. Fortunately, once you’ve got these on your machine, installing Node takes just a few minutes.

## XCode
Apple’s XCode development software is used to build Mac and iOS apps, but it also includes the tools you need to compile software for use on your Mac. XCode is free and you can find it in the Apple App Store here: [XCode in the Apple App Store](https://itunes.apple.com/us/app/xcode/id497799835?mt=12)

## Homebrew
When XCode is finished installing, we'll need to install Homebrew.

[Homebrew](http://brew.sh/) is a package manager for the Mac — it makes installing most open source software (like Node.js) very simple.

To install Homebrew, open Terminal and paste in:

    ruby -e "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install)".

You’ll see messages in the Terminal explaining what you need to do next.

Now we need to install Node.js which is the platform used for our development environment.

# Installing Node.js

1. Open the Terminal app, type `brew install node`, and press return.
1. Sit back and wait. Homebrew downloads some files and installs them. And that’s it.

Now that you have Node.js installed, you are ready to clone the project files and get started developing!

## Cloning Project Files
First, you'll need to download the project from GitHub.  One way to do this is using the [GitHub app for OS X](https://desktop.github.com/).  You can find more info here: [Getting Started with GitHub Desktop](https://help.github.com/desktop/guides/getting-started/).

Make sure you have a GitHub account and are signed in on the GitHub app.

### Fork the kagyumonlam.org Respository
1. Go to the [kagyumonlam.org GitHub project page](https://github.com/karmapa/kagyumonlam.org)
2. Click on "Fork" and wait for the fork to complete.
3. In the GitHub app select "File -> Clone Repository", you should see your fork of the kagyumonlam.org project in the list.  Select it and choose a location on your computer to save the website files.

### Installing project dependencies
Great!  You are almost done!

Now that you have the project files on your computer, we can run the website locally, we just have to perform a few steps:

In a terminal window, navigate to the directory where the project files are stored.  The `cd` command changes the current directory to the one specified.  On my computer it looks like this:

`cd "/Users/colin/Projects/kagyumonlam.org"` (then press return)

Now that we have navigated to the project folder, we can see all of the files by running the `ls` command:

```bash
$ ls
LICENSE.txt          builder.js           lib/                 package.json
README.md            source/
```

Next, to install the project dependencies:

```bash
$ npm install
```

This will install all of the dependencies for this project into the `node_modules/` directory.

### Running website locally in development mode
Now, to run the website locally:

```bash
$ npm run develop
```

This builds the website and starts up a development server, so you can go to [http://localhost:8080](http://localhost:8080) in your web browser to see the website.

Now you are ready to go!  Each time you make a change to the website code, it will automatically be reflected in your web browser.

## Credit
Lots of the tutorial above was taken from: http://blog.teamtreehouse.com/install-node-js-npm-mac
