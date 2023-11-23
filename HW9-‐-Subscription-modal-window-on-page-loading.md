# Links

* [Issue](https://github.com/serhii-chernenko/gustav-vaimo-internship/issues/29)
* [Call record](https://drive.google.com/file/d/1Vm_R_IH7o_s4jopgDavCRBUrVdDxpqY4/view) (only for Vaimo users)
* YouTube videos:
    * [JS basic + jQuery widgets](https://youtu.be/jP-uzfVw8NE?t=4227&si=1ec9JxmCp30WwXgr)
    * [Form validation + cookies](https://youtu.be/odukfh9c0G4?t=35&si=GXl4nRreQthl_wPN)
* Adobe Commerce Docs:
    * [Init custom JS](https://developer.adobe.com/commerce/frontend-core/javascript/init/)
    * [Modal widget](https://developer.adobe.com/commerce/frontend-core/javascript/jquery-widgets/modal/)
    * [Form validation](https://developer.adobe.com/commerce/frontend-core/guide/validations/)

# Examples of usage

## Cookies

Original file `'mage/cookies'`:
```
lib/web/mage/cookies.js
```

Example:
```
vendor/magento/module-cookie/view/frontend/web/js/notices.js
```

## Modal

Original file `'Magento_Ui/js/modal/modal'`:
```
vendor/magento/module-ui/view/base/web/js/modal/modal.js
```

Example:
```
vendor/magento/module-theme/view/frontend/web/js/cookie-status.js
```

## Validation

Original file `'validation'`:
```
lib/web/mage/validation/validation.js
```

Example (find `isValid`):
```
vendor/magento/module-checkout/view/frontend/web/js/view/authentication.js
```

# Original subscription form

Used in the footer. Enable hints to find the original one.