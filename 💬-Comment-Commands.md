HTML comments that are replaced by their result during build time.

```html
<h1>&pi;</h1>
<p>Pi is roughly equal to <!-- #EVAL: Math.PI --></p>
```

The commands name is a string of capital letters, numbers and underscores. The arguments, if needed, is a string of any characters. This is how you invoke them:

```html
<!-- #[COMMAND]: [arguments] -->
```

Apart from the system commands, the command name references a file with the same name under the commands directory.

## Default commands

Some commands come with the default installation of a lithor project.

### `TEMPLATE`

```html
<!-- #TEMPLATE: [template] -->
```

Input the name of a file in the templates directory to replace the command with the HTML of that file.

### `EVAL`

```html
<!-- #EVAL: [javascript] -->
```

Run JavaScript inline. This code will be ran by Node.js during the build.

## System commands

### `TITLE`

```html
<!-- #TITLE: [title] -->
```

Assign a title to the page. On the main file, write this command with no arguments to indicate where should the title be placed.

### `CONTENT`

```html
<!-- #CONTENT -->
```

Only available on the main file. Indicates where should the page code should be placed.

## Developing commands

Start by creating a JavaScript or TypeScript file in the commands directory with the command name on the filename. You should only use letters, numbers and underscores. The name is case insensitive.

If you’re using JavaScript, paste this code:

```jsx
module.exports = function(args, ctx){
    // code
}
```

If you’re using TypeScript, paste this code:

```tsx
import { Context } from 'lithor';

export default async function(args: string, ctx: Context){
    // code
}
```

The function receives two parameters:

- `args`: The argument string written in the comment command.
- `ctx`: An object that includes:
    - `config`: The current lithor configuration.
    - `render`: A function turns HTML with comment commands into rendered HTML.

Commands are run server side during the build meaning you can use everything that Node.js offers.