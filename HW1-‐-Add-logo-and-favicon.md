# Links

- Ticket: [HW1 - Add logo and favicon](https://github.com/users/serhii-chernenko/projects/2/views/1?pane=issue&itemId=42395599)
- Staging: https://gustav-vaimo-internship.chernenko.work/
- Call records (only for Vaimo users):
    - [Magento 2 files structure and logo | Part 1](https://drive.google.com/file/d/1Hwj2jwd2-fn8QKl2ryo-I9Lk02dYr9kf/view)
    - [Magento 2 files structure and logo | Part 2](https://drive.google.com/file/d/1sjNVanfTntUYBYKNI5Ih--YVuRKbOc9i/view)
    - [Git workflow](https://drive.google.com/open?id=17vbhv9lxQk_r967xM3Q3XVwDzGBhjpI2)
- Adobe Commerce Documentation:
    - [Create theme](https://developer.adobe.com/commerce/frontend-core/guide/themes/create-storefront/)
    - [Themes inheritance](https://developer.adobe.com/commerce/frontend-core/guide/themes/inheritance/)
    - [Add logo and change attributes](https://developer.adobe.com/commerce/frontend-core/guide/themes/create-storefront/#theme-logo)
    - [Add favicon](https://developer.adobe.com/commerce/frontend-core/guide/themes/favicon/)
- [YouTube video](https://youtu.be/XjwNW4G26Cw?si=XPi_YWfZXxj_6n7N)

# Assets

<table>
<thead>
<tr>
<th>Logo Black</th>
<th>Logo White</th>
<th>Favicon</th>
</tr>
</thead>
<tbody>
<tr>
<td>
<img src="https://github.com/serhii-chernenko/gustav-vaimo-internship/assets/28815318/7a78d033-dd6a-4a2a-ad34-9c9c4836c35d" width="100"/>
</td>
<td>
<img src="https://github.com/serhii-chernenko/gustav-vaimo-internship/assets/28815318/42afd8e2-788e-4097-b7c4-397a2f095c47" width="100"/>
</td>
<td>
<img src="https://github.com/serhii-chernenko/gustav-vaimo-internship/assets/28815318/84a7ad83-6986-48e3-92e1-a5aec7093a40" width="100">
</td>
</tr>
</tbody>
</table>


# Favicon

If you put the favicon.svg to your theme:
```
app/design/frontend/VaimoInternship/gustav/web/images/favicon.svg
```

And include that in the file:
```
app/design/frontend/VaimoInternship/gustav/Magento_Theme/layout/default_head_blocks.xml
```
```xml
<?xml version="1.0"?>
<page xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
      xsi:noNamespaceSchemaLocation="urn:magento:framework:View/Layout/etc/page_configuration.xsd"
>
    <head>
        <link src="images/favicon.svg" rel="icon" type="image/svg+xml" sizes="any"/>
    </head>
</page>
```
it won't be working, 'cause Magento 2 doesn't support this kind of type `image/svg+xml` for images. 

It parses that as a font:
<img width="1240" alt="image" src="https://github.com/serhii-chernenko/gustav-vaimo-internship/assets/28815318/993afc44-3c93-4d16-a87c-659ea6f14308">

So to add the favicon, you have to use a service for generating ICO and PNG images from the SVG one, e.g.:
https://realfavicongenerator.net/

Then insert them into your theme following the documentation.