# newspage-page-header

This extension extends [b13/newspage](https://github.com/b13/newspage) with more functionality.

It shows newspage related fields directly in the page layout view in the page module.

In the page module layout view, the most important properties (title, category, media, slug, date) can be edited without leaving the layout view.
To customize the fields, use the dedicated `tx_newspage_layout` palette:

```php
$GLOBALS['TCA']['pages']['palettes']['tx_newspage_layout']['showitem'] = 'title,abstract,slug';
```

## Credits

This extension is maintained by [b13 GmbH](https://b13.com/?utm_source=readme&utm_medium=referral&utm_campaign=newspage-edit-in-layout), Stuttgart, Germany.

[Find more TYPO3 extensions we have developed](https://b13.com/typo3-extensions?utm_source=readme&utm_medium=referral&utm_campaign=newspage-edit-in-layout)
that help us deliver value in client projects. As part of our work, we focus on
testing and best practices to ensure long-term performance, reliability, and
results in all our code.
