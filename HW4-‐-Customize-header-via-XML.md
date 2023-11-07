# Links

* [Issue](https://github.com/serhii-chernenko/gustav-vaimo-internship/issues/16)
* Call records (only for Vaimo users)
    * https://drive.google.com/file/d/1M5Yr5rp1u1R6y3wKMW4Gy5LAv61fjQTb/view
    * https://drive.google.com/file/d/1wvF3ODU5WkqJP_FnsHcJw2PcPnsRJMCQ/view
* [YouTube video](https://youtu.be/HF04gnRNLT0?si=icXwhsFTMzQ4YpkU)
* [XML Guide](https://docs.google.com/document/d/1jl4r9L2QaXQIDDnW_6ftpqP4eDy0W8YbSp7q-rsgcZU/edit?usp=sharing) (only for Gustav)
* [Adobe Commerce Docs](https://developer.adobe.com/commerce/frontend-core/guide/layouts/xml-instructions/)

# Tips

Use only directives:

* `referenceContainer`
* `referenceBlock`
* `move`

Don't forget that the `move` directive has 2 required attributes:

* `element`, not `name`
* `destination`

> `referenceContainer` and `referenceBlock` have to have the required attribute `name`.

To move some elements before or after a specific element, use attributes:

* `before`
* `after`

> If you don't know what element name has to be set to `before` or `after`, you can use the dash symbol `-` as a value. But it doesn't give you a 100% guarantee that it'll be really the first or last element in the order. So, try to specify the element name explicitly.