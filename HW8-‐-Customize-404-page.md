# Links

* [Issue](https://github.com/serhii-chernenko/gustav-vaimo-internship/issues/27)
* [Call record](https://drive.google.com/file/d/1DxM9p94WcIjVrZAzooT2XnybB073yQf_/view) (Only for Vaimo users)
* [YouTube video](https://youtu.be/HF04gnRNLT0?si=icXwhsFTMzQ4YpkU)
* [XML Guide](https://docs.google.com/document/d/1jl4r9L2QaXQIDDnW_6ftpqP4eDy0W8YbSp7q-rsgcZU/edit?usp=sharing) (only for Gustav)
* [Adobe Commerce Docs](https://developer.adobe.com/commerce/frontend-core/guide/layouts/xml-instructions/)

# Tips

## Custom page layout

See examples there:
- vendor/magento/module-page-builder/view/frontend/layouts.xml
- vendor/magento/module-page-builder/view/frontend/page_layout/cms-full-width.xml

## Extend an existing layout

Use the `update` directive before `body`:

```xml
<update handle="empty"/>
```

## Override block's template

### Default way

Somewhere in vendor:
```xml
<block name="custom.block" template="Magento_Module::original-template.phtml"/>
```

In your project theme:
```xml
<referenceBlock name="custom.block" template="Magento_Module::custom-template.phtml"/>
```

### Action

> This way is already deprecated, but sometimes it's still used in vendor and it has the highest priority of the template setting. So, if you see that some blocks have a declared template via the action, you have to override the template in the same way!

Somewhere in vendor:
```xml
<block name="custom.block">
    <action method="setTemplate">
        <argument name="template" xsi:type="string">Magento_Module::original-template.phtml</argument>
    </action>
</block>
```

In your project theme:
```xml
<referenceBlock name="custom.block">
    <action method="setTemplate">
        <argument name="template" xsi:type="string">Magento_Module::custom-template.phtml</argument>
    </action>
</referenceBlock>
```

## Get handles of current page

1. Create a new block in the `default.xml` handle to see the block on all pages.
2. Create a new template for this block.
3. Go to your template and put the content

```php
print_r($block->getLayout()->getUpdate()->getHandles());
```

See the result on each page.

> Don't forget to move your block to the `content` container to see the result!