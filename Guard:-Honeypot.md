The honeypot guard will reject all requests where a special (visually hidden) form field was filled out. The default name of the honeypot field is `website` to attract the attention of the bots. With the `honeypot` option you can change the default name to whatever you like but you should try to make it sound interesting for the bots. Example:

```php
uniform('contact-form',	array(
   'honeypot' => 'fill-me',
   'actions' => array(
      // ...
   )
));
//...
<input type="text" name="fill-me" id="fill-me" class="uniform__potty" />
```

The honeypot guard is activated in the default setup of Uniform.