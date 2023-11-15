# Links

* [Issue](https://github.com/serhii-chernenko/gustav-vaimo-internship/issues/27)
* [Call record](https://drive.google.com/file/d/1DxM9p94WcIjVrZAzooT2XnybB073yQf_/view) (Only for Vaimo users)
* [YouTube video](https://youtu.be/HF04gnRNLT0?si=icXwhsFTMzQ4YpkU)
* [XML Guide](https://docs.google.com/document/d/1jl4r9L2QaXQIDDnW_6ftpqP4eDy0W8YbSp7q-rsgcZU/edit?usp=sharing) (only for Gustav)
* [Adobe Commerce Docs](https://developer.adobe.com/commerce/frontend-core/guide/layouts/xml-instructions/)

# Custom page layout

See examples there:
- vendor/magento/module-page-builder/view/frontend/layouts.xml
- vendor/magento/module-page-builder/view/frontend/page_layout/cms-full-width.xml

# Extend an existing layout

Use the `update` directive before `body`:

```xml
<update handle="empty"/>
```