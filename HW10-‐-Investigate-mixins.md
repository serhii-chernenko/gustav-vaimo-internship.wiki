# Links

* [Issue](https://github.com/serhii-chernenko/gustav-vaimo-internship/issues/30)
* Call records (only for Vaimo users):
    * https://drive.google.com/file/d/1kad08sDQQOZqorRxmJ7EaLRR6Iwqx33P/view
    * https://drive.google.com/file/d/113fyCMqEw2mJYUTSsl9C0TwllNcwEY95/view
* [My JS guide](https://docs.google.com/document/d/1Ezrb9zx_5zK3e63mqrqHjzDueOEtxYL4MFhIG3wyF0s/edit?usp=sharing) (only for Gustav)
* YouTube video:
    * [requirejs-config.js](https://youtu.be/jP-uzfVw8NE?t=2861&si=UYHnl-6oIhqNMl3-)
    * [Mixins](https://youtu.be/jP-uzfVw8NE?t=6174&si=bciVKT8oxYicQIey)
* [Adobe Commerce Docs](https://developer.adobe.com/commerce/frontend-core/javascript/mixins/)

# Examples of returned types

## Function

```js
define([], () => {
    return function () {
        console.log('returned function');
    }
});
```

## Object

```js
define([], () => {
    return {
        customMethod() {
            console.log('custom method of returned object');
        }
    }
});
```

## jQuery widget

```js
define(['jquery', 'jquery-ui-modules/widget'], ($) => {
    $.widget('custom.custom', {
        _init() {
            console.log('returned jquery widget');
        }
    });

    return $.custom.custom;
});
```