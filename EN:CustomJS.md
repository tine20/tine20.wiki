# customJS

Custom JS is there to place small snippets of custom js in your installation without the need to build your own release.

Place an array of javascript files in your ```config.inc.php``` like

```
    'fatClientCustomJS' => [
        __DIR__ . '/custom.js'
    ],
```

Example ```custom.js```:

```
// This two lines are required in each customJS file
Tine = Tine || {};
Tine.customJS = Tine.customJS || [];

Tine.customJS.push(function () {
    Ext.getBody().setStyle({
        'border': '5px solid red',
        'box-sizing': 'border-box'
    });
});
```

In the client initialisation (```tineInit.js```) customJS (init) functions will be called in the order of inclusion. 