## Jails CLI helps you to:

- Scaffold Jails modules easily
- Build your Js project
- Install modules from Jails-org repository

## Installing CLI

```
sudo npm i jails-cli -g
```

That's it... Now you're able to run `jails` command. To uninstall just use the same command above but using uninstall npm command.

## Scaffolding

There's some modules that can be scaffolded.

- Apps
- Components
- Controllers
- Filters
- Config file
- Modules

```
jails new app my-app
```

That command above will create an app on your `apps` folder named **my-app**.

It will generate the following snippet:

```js
define(['jails'], function( jails ){

    jails.app('my-app', function(html, data){

        this.init = function(){

        };
    })
});
```

You can also save that in a specific folder:

    jails new controller product/box

Saving at: ** assets/js/controllers/product/box.js **

The options available are : `app`, `component`, `controller`, `filter`, `config`, `modules`.

## Installing Repository Modules

You can also get the **Jails-org** components, apps, filters and modules, you can do it easily just by running `install` command.

Like scaffolding, it will take an module type, such as :`app`, `component`, `controller`, and the target file.

In the following example, the command will get the `submitter` component from Repository and install at your **components/** folder.

    jails install component submitter

If you want to install your module in a specific folder:

    jails install component form/submitter

Saving at: **assets/js/components/form/submitter.js**

You can look for modules, components and stuff on [Jails-org]('//github.com/jails-org')

## Building your Project

Jails uses RequireJs in order to make all AMD modules working.
You can choose to build an app page and generate a single js minified file with all the modules within.

- You need to change your config file and **include** `config` and `requirejs` to the compilation step.

```js
require.config({

	baseUrl :'assets/js/',
	deps    :['jquery', 'jails', global.page],
	include :['config', 'lib/requirejs'],

    (...)
```

- Then, point your script file to your min js file:

```html

<script type="text/javascript">
    var global = {
        page :'apps/home'
    };
</script>

<script type="text/javascript" src="assets/js/min/home" data-main="apps/home"></script>

```

Run build command, pointing to your app, like `home`:
```
jails build home
```

It will generate a **assets/js/min/home.js** minified file.

You can also run build task without any parameters to build all apps:
```
jails build
```

The flag 'dev' can be used to generate expended files, very usefull for debugs.
```
jails build -d
```
or
```
jails build --dev
```
or
```
jails build home -d
```

# Watching

The watching task is still on developing yet and doesn't let you to use many options for now, but it's quite usefull when you
just need to build the application after changing some file.

```
jails watch <app>
```
App should be the application you're working, for now, the watching task will look for any changes on assets/js and descendents and build project. `<app>` parameter is required, in the future it will have more options.

For instance, to build the app called `home` when anything changes:
```
jails watch home
```

To quit watching on terminal just enter `ctrl+c`.


# Help
For more information and detailed options just hit:
```
jails
```
or

```
jails -h
```
