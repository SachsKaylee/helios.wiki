# Okay, how do I get started with Helios?

Alright. Before we get started just make sure to have [`git`](https://git-scm.com/) and [`node.js`](https://nodejs.org/en/) installed.
Having [Visual Studio Code](https://code.visualstudio.com/) installed also helps, but feel free to use your own Text Editor.
If you are on Windows, make sure to also add them to your `PATH`.

We need git to clone this repository and node.js to actually run the Helios server, since it's written in JavaScript.

## I've installed them - Let's go!

Great, let's first clone the repository.

```
$ git clone https://github.com/PatrickSachs/helios.git
$ cd helios
```

We now have the source code of Helios locally. 

Why do we need the source code if we 'just' want to use Helios?_ Due to the way Helios works the configuration files are compiled into the website itself. This means that we have to adjust the configuration files and then compile it ourselves. Sounds complex, but it isn't. I promise.

## So, how do I edit these configuration files then?

Helios has two configuration files: The file for the server, and the file for the client(=browser). 