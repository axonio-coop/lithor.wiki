Assuming you’ve installed [Node.js](https://nodejs.org/), run the following command:
```
$ npx lithor init
```
This command will ask a few questions in order to initialize your lithor project.

`Create new directory? (y, n)`

- Type `y` to create a new directory for the project. The name of the directory will be queried after this and it'll be located inside the current directory.
- Type `n` to use the current directory for the project.

`Script: (js, ts)`

- Type `js` if you’d like to use JavaScript.
- Type `ts` if you’d like to use TypeScript.

This only affects the initial files. You can use both languages in your project.

`Style: (css, scss)`

- Type `css` if you’d like to use CSS.
- Type `scss` if you’d like to use Sass.

This only affects the initial files. You can use both languages in your project.

**Your lithor project is ready!** You can now start the development server.

```
$ npx lithor watch
```