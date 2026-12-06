# FW.js

FW.js (FireworksJS) is a browser framework for building data-driven web applications such as forms, grids, charts and modal windows. It is written in ES2015 (classes and class properties). It ships with a small command-line tool, `fwjs`, which bundles an application with Browserify and Babel.

> Status: early development (version 0.1.0). The API may change, and there is no test suite yet.

## Features

- **Custom UI elements**: form fields, labels, buttons, data grids, charts, menus, tab panels, modal windows, notifications, spinners and progress bars. Each one is a class with a `fw-*` tag name.
- **Declarative templates**: write HTML that uses `fw-*` tags, and FW.js creates and configures the matching element instances.
- **Data binding**: `DataSource` keeps form elements and an `ObjectModel` in sync, and runs validation.
- **Models and networking**: `Model`, `Ajax`, `RestStore`, `AjaxSource` and the other sources, all tied to service URLs that the `Application` registers.
- **Internationalization**: dictionaries per locale, which can be loaded remotely and cached. English and French translations of the built-in elements are included.
- **Utilities**: a Promise implementation, an EventEmitter, a Queue, a Cache, DOM helpers, type checks and object utilities.

## Requirements

- Node.js, for the `fwjs` build tool.
- A browser that supports `MutationObserver` or the legacy Custom Elements v0 API (`document.registerElement`).

## Installation

```sh
git clone https://github.com/desweemerl/fw.js
cd fw.js
npm install
npm link      # optional: puts `fwjs` on your PATH
```

## Building an application

Run `fwjs` with an entry file and a target bundle:

```sh
fwjs [options] <entry> <target>
fwjs -d -w src/main.js dist/app.js
```

`fwjs` also reads settings from `fw.config.js` in the current directory, or from the file passed with `-c`. Despite the `.js` extension, the file must contain **JSON**. If `entry` and `target` are set in the config file, you can leave them off the command line:

```json
{
    "entry": "src/main.js",
    "target": "dist/app.js",
    "debug": true,
    "jshint": true
}
```

On each build, `fwjs`:

1. Copies the framework's `src/` folder to `<entry directory>/fw`, replacing any copy already there. This is why application code imports modules as `require('fw/...')`.
2. Bundles `entry` with Browserify, adding the entry directory to the module search paths.
3. Compiles the code with Babel. It always uses the `transform-es2015-modules-commonjs` and `transform-class-properties` plugins, and adds the `es2015` preset unless `--es6` is given. Plugins and presets resolve from `fwjs`'s own dependencies first, so the application doesn't have to install them.
4. Writes the bundle to `target`. With `--uglify`, it also writes a minified `<target>.min.js`.

| Option | Config key | Description |
| --- | --- | --- |
| `-c, --config <path>` | — | Path to the config file |
| `-d, --debug` | `debug` | Add inline source maps |
| `-j, --jshint` | `jshint` | Lint every bundled file with JSHint and print warnings |
| `-p, --paths <a,b>` | `paths` | Extra directories Browserify searches for modules: comma-separated on the command line, a string or an array in the config file |
| `-u, --uglify` | `uglify` | Also write a minified bundle. Ignored with `--es6`. |
| `-w, --watch` | `watch` | Rebuild when the source changes (watchify) |
| `--es6` | `es6` | Output ES6 instead of transpiling to ES5 |
| `--babel-plugins "<a> <b>"` | `babelPlugins` | Extra Babel plugins |
| `--babel-presets "<a> <b>"` | `babelPresets` | Extra Babel presets |

Options and positional arguments given on the command line override or extend the ones in the config file.

## Usage

### The `fw` function

Importing `fw/Core` defines a global `fw` function (`window.fw`):

```js
var fw = require('fw/Core');

fw('div');                         // wraps a new <div> in an FwNode
fw(document.body);                 // wraps an existing node or element
fw('fw-textfield', { name: 'x' }); // creates an instance of a registered element
```

The DOM helpers, type checks, utilities and `ElementFactory` functions are available on `fw` too, for example `fw.documentReady()`, `fw.isEmptyString()`, `fw.extendObject()`, `fw.registerElement()`, `fw.html()` and `fw.createStore()`.

`FwNode` has a small jQuery-like API: `append`, `prepend`, `detach`, `replaceWith`, `html`, `addClass`, `removeClass`, `hasClass`, `getById`, `getByClass`, `getByTag`, `getByName`, `children` and `empty`.

### Application

```js
var Application = require('fw/Application');

Application.create({
    load: function() {
        // Return a promise; initialize() runs once it settles
        return SomeController.load();
    },
    initialize: function() {
        Application.addServiceURL('https://api.example.com');           // default service
        Application.addServiceURL('auth', 'https://auth.example.com');  // named service
    },
    netTimeout: 10000,
    netBeforeSend: function() { /* show a spinner */ },
    netDone: function(info) { /* hide the spinner */ },
    netFail: function(info) { /* report the error */ }
});
```

`Application.createURL([serviceName], suffix)` joins a registered base URL and a path. Models call it for every request.

### Elements and templates

Register each element before you use it, then render a template. The `name` attribute in the template selects which per-element config applies:

```js
var fw = require('fw/Core');
var TextField = require('fw/ui/form/TextField');
var Button = require('fw/ui/form/Button');
var DataSource = require('fw/source/DataSource');

fw.registerElement(TextField);
fw.registerElement(Button);

var dataSource = new DataSource({ object: { firstName: 'Ada' } });

// fw.html(parent, html, [sharedConfig], config) returns a Store of the created elements
var store = fw.html(document.getElementById('app'),
    '<fw-textfield name="firstName"></fw-textfield>' +
    '<fw-button name="save"></fw-button>',
    { dataSource: dataSource },                     // shared config; Sources are bound to every element
    { firstName: { property: 'firstName', required: true } });

store.el('firstName');  // the TextField instance
```

To write your own element, extend `fw/ui/Element` and give it a `tagName`, which must contain a hyphen:

```js
var FwElement = require('fw/ui/Element');

class Hello extends FwElement {
    static tagName = 'my-hello';
    static className = 'my-hello';

    initialize() { this.who = this.config.who || 'world'; }  // runs first
    buildUI()    { this.node.textContent = 'Hello ' + this.who; }
    bindUI()     { this.on('click', () => alert(this.who)); }
}
```

The lifecycle hooks run in this order: `initialize`, then `processNode` (only when the element wraps an existing node), then `buildUI`, then `bindUI`. When the node enters or leaves the document, FW.js calls `triggerAttach` and `triggerDetach`.

#### Built-in elements

| Category | Tags |
| --- | --- |
| Form fields | `fw-textfield`, `fw-textareafield`, `fw-passwordfield`, `fw-numberfield`, `fw-integerfield`, `fw-currencyfield`, `fw-datefield`, `fw-timefield`, `fw-timestampfield`, `fw-selectfield`, `fw-checkbox`, `fw-searchfield`, `fw-searchlist`, `fw-fileuploadfield` |
| Labels and links | `fw-label`, `fw-datelabel`, `fw-timelabel`, `fw-timestamplabel`, `fw-currencylabel`, `fw-emaillabel`, `fw-link`, `fw-button` |
| Data | `fw-datagrid`, `fw-editabledatagrid`, `fw-scatterchart` |
| Layout and feedback | `fw-menu`, `fw-tabpanel`, `fw-windowmodal`, `fw-notification`, `fw-message`, `fw-spinner`, `fw-progressbar` |

### Models and controllers

```js
var Model = require('fw/Model');
var RestStore = require('fw/net/RestStore');

class UserModel extends Model {
    initialize() {
        this.users = this.createNetProviderInstance(RestStore, { serviceName: 'api', url: 'users' });
    }
    fetchProfile() {
        return this.ajax({ serviceName: 'api', url: 'me' });  // the request is tracked, and abortAll() cancels it
    }
}
```

`Controller` (in `src/Controller.js`) creates an instance of its static `Model`. Its static `load()` waits for the model's loaders and its own `loaders`, and `destroy()` aborts every request still pending on the model.

### Data sources

| Source | Purpose |
| --- | --- |
| `DataSource` | Binds form elements to an `ObjectModel` and handles validation, reset and default values |
| `ArraySource` / `PaginatedArraySource` | Feed grids from local arrays |
| `AjaxSource` / `NetSource` | Load data over HTTP |
| `SearchSource` | Backs search fields and lists |
| `ChartSource` | Feeds charts |
| `FileUploadSource` | Drives file uploads |

The validators (`RequiredValidator`, `NumberValidator`, `CheckValidator`) are registered through `ValidatorFactory`.

### Internationalization

```js
var I18n = require('fw/i18n/I18n');

I18n.addDictionary('app', {
    default: { hello: 'Hello' },
    fr:      { hello: 'Bonjour' }
});
I18n.setLocale('fr');
I18n.tr({ message: 'hello', dictionary: 'app' }); // "Bonjour"
```

`I18n.registerDictionary(name, locales, url)` and `I18n.loadDictionary` fetch dictionaries from a server. Elements and controllers mix in `Translator`, so `this.createMessage(key, args)` resolves a key against the class's `i18n` dictionary.

## Project layout

```
bin/fwjs          Build CLI (Browserify + Babel)
src/Core.js       `fw` entry point
src/Application.js, Controller.js, Model.js, ObjectModel.js, ArrayModel.js
src/ui/           Elements: Element base class, form/, grid/, chart/, menu/, panel/, window/, component/
src/source/       Data sources
src/net/          Ajax, Loader, RestStore
src/i18n/, nls/   Internationalization and built-in translations
src/validator/    Validators
src/type/         Value types (Currency, Date, Integer, Number, Time, Timestamp)
src/error/        Error classes
jsdoc-conf.json   JSDoc configuration
```

## Documentation

The source carries JSDoc comments. To generate the API docs into `docs/`:

```sh
npx jsdoc -c jsdoc-conf.json
```

## License

[MIT](LICENSE) © Ludovic Desweemer
