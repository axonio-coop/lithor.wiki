Modify the `lithor.json`  file to change lithor’s behavior.

***

## `name`

Project name. This name may appear on the pages’ title.

***

## `commands`

### `title`

#### `name`

Define how should the title command be called. Only accepts A to Z 0 to 9 and _ characters.

#### `template`

Define how the title displays. You can use these variables:

- `$title$`: Page title
- `$name$`: Project name

### `content`

Define how should the content command be called. Only accepts A to Z 0 to 9 and _ characters.

***

## `paths`

### `build`

Define where the build directory is located. You can use this variable:

- `$src$` - Source directory path

### `commands`

Define where the commands directory is located. You can use this variable:

- `$src$` - Source directory path

### `public`

Define where the public directory is located. You can use this variable:

- `$src$` - Source directory path

### `src`

Define where the source directory is located.

### `pages`

Define where the pages directory is located. You can use this variable:

- `$src$` - Source directory path

### `templates`

Define where the templates directory is located. You can use this variable:

- `$src$` - Source directory path

### `main`

Define where the main template is located. You can use this variable:

- `$src$` - Source directory path

***

## `watch`

### `port`

Define the HTTP port that the Watch server is located. Only accepts an integer from 0 to 65535.

### `wsPort`

Define the HTTP port that the Watch WebSocket server is located. Only accepts an integer from 0 to 65535.

### `open`

Whether it should try to open the Watch URL.