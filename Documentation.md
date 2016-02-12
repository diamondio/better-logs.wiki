Here's the full details about how this logger works!

There are a lot of neat little things in here; so I'm glad you decided to take a look! If you see something you don't like, feel free to contribute!

The idea is that you should section your logs based on functionality. For example, all of your syncing code should use one section called 'sync' and the server requests should come in a section called 'server'. This way when you want to hide/show logs, you don't need to actually remove lines of code, you can just edit the log config!

#### Modes
```js
log.config({
  mode: 'normal',
  modes: {
    silent: [],
    production: ['warn', 'error'],
    normal: ['info', 'debug', 'production']
  }
})
```
The `mode` config sets the default mode for the logger. Normal is the default, which will emit all logs. You can define more modes in the `modes` config as we have done above. Note how the normal mode contains another mode in its definition! In fact, you can put modes, sections or groups in this array.

#### Groups
```js
log.config({
  groups: {
    web: ['http', 'server', 'xml', 'json']
  },
  hide: ['web']
})
```
This will hide all logs in the web group!
