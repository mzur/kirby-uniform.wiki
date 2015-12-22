The calc guard will reject all requests where a simple arithmetic problem is not solved correctly. You can set it up like this:

```php
uniform('contact-form',	array(
   'guard' => 'calc',
   'actions' => array(
      // ...
   )
));
//...
<label for="_captcha" class="required">Please calculate <?php echo uniform_captcha($form) ?></label>
<input<?php e($form->hasError('_captcha'), ' class="erroneous"')?> type="number" name="_captcha" id="_captcha" required/>
```

The `uniform_captcha()` function will generate a new arithmetic problem for the form and store the correct result in a session variable each time it is called.