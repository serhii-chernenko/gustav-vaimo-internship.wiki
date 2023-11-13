# Links

* [Call record](https://drive.google.com/file/d/1elRi5GOIIqp-9N5WX4ZWwS2ftnOioraU/view) (only for Vaimo users)
* [PHTML guide](https://docs.google.com/document/d/1JxmQBknZL7hbXWw40o2vkHeTeM7kB8tr8OrM_OwuhxE/edit?usp=sharing) (only for Gustav)
* [YouTube video](https://youtu.be/LOrGrBVik1I?si=tqxaMEGMny_jnOWm) (in Ukrainian with auto-generated English subtitles)
* [Adobe Commerce docs](https://developer.adobe.com/commerce/frontend-core/guide/templates/)

# Tips

## Children render

You have to always remember the main difference between `container` and `block`.
The `container` directive renders every child automatically without any additional manipulations.
The only thing that's related to the `container` directive, is if the `container` doesn't have any child elements, it won't be rendered even in the case when it has `htmlTag` and `htmlClass` or `htmlId` attributes.

Block doesn't render any child elements automatically! To call any child elements, you have to use the method
```php
echo $block->getChildHtml('element.name.the.same.as.in.xml')
```
E.g.
```xml
<block name="parent.block">
    <block name="child.block"/>
    <container name="child.container"/>
</block>
```
```php
$childBlockHtml = $block->getChildHtml('child.block');
echo $childBlockHtml;
$childContainerHtml = $block->getChildHtml('child.container');
echo $childContainerHtml;
```
> `$childContainerHtml` is empty, so it returns just an empty string.

```xml
<block name="parent.block">
    <block name="child.block"/>
    <container name="child.container">
        <block name="sub.child.block1"/>
        <block name="sub.child.block2"/>
    </container>
</block>
```
```php
$childBlockHtml = $block->getChildHtml('child.block');
echo $childBlockHtml;
$childContainerHtml = $block->getChildHtml('child.container');
echo $childContainerHtml;
```
> `$childContainerHtml` has 2 blocks with PHTML templates, if they're not empty, they will be rendered automatically because the `container` renders its children.