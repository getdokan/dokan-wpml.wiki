- [Text Detected in WPML String List but Not Translating after saving from Menu Manager](https://github.com/getdokan/dokan-wpml/wiki/Dokan-WPML-Guides#wpml-issue-text-detected-in-wpml-string-list-but-not-translating-after-saving-from-menu-manager)
- [JS String translation issue](https://github.com/getdokan/dokan-wpml/wiki/Dokan-WPML-Guides#wpml-javascript-translation-issue) 
- [Dynamic text translation not working for large content](https://github.com/getdokan/dokan-wpml/wiki/Dokan-WPML-Guides#wpml-issue-dynamic-text-translation-not-working)
- [Custom String Translation Guide](https://github.com/getdokan/dokan-wpml/wiki/Dokan-WPML-Guides#dokan-wpml---customdynamic-string-translation-guide)
- [Translate product categories for vendor product add/edit page by WPML](https://github.com/getdokan/dokan-wpml/wiki/Dokan-WPML-Guides#wpml-issue-product-category-translation-issue-for-different-languages)


***


## WPML issue: Text Detected in WPML String List but Not Translating after saving from Menu Manager

### Issue Description:  If any specific text is not being translated even when detected in the string list using WPML after saving the Menu manager

### Solution 
1. Go to WPML → String Translation.
2. Click on the **"Translate texts in admin screens"** link at the bottom of the page.
<br />**(Applicable for versions below v4.7)**
3. Expand **"Not seeing strings that you are looking for?"** & click on the **"Admin Texts Translation"** located at the bottom of the expanded details.
<br />**(Applicable for version v4.7 and above)**
4. Search for the text you want to translate on the next page.
5. Select the text and click "Add to String Translation".
6. Go back to String Translation and proceed to translate the selected text.

I hope this helps resolve your issue! 👍🏻

` Note:` For the first time, this menu will function perfectly without requiring any steps.

***

# WPML JavaScript Translation Issue

## Overview of the Problem

WPML (WordPress Multilingual Plugin) currently has a limitation in its handling of JavaScript translations. While WPML successfully translates strings in PHP files, it does not automatically generate the necessary JSON files for translating strings in JavaScript files.

## Detailed Description

1. **WordPress Translation Function**: WordPress introduced the `wp_set_script_translations()` function to facilitate translations for JavaScript files.

2. **WPML's Current Behavior**: 
   - WPML generates `.mo` files for PHP strings in the `/wp-content/languages/wpml` directory.
   - However, WPML does not create the required JSON translation files for JavaScript strings.

3. **Result**: JavaScript strings are not automatically translated by WPML, even when properly set up using WordPress's built-in localization functions.

## Reference

This issue is documented in WPML's official errata:
[WPML Errata: Translating strings from JavaScript files using wp_set_script_translations()](https://wpml.org/errata/translating-strings-from-javascript-files-using-wp_set_script_translations/)

https://wpml.org/errata/woocommerce-checkout-block-fails-to-translate-some-values/

## Impact

- Multilingual websites using WPML may have inconsistent translations, with PHP-based content correctly translated but JavaScript-based content remaining in the original language.
- This can affect user experience, especially in dynamic parts of the website that rely heavily on JavaScript.

## Current Workaround

Until WPML addresses this issue, 

**Loco Translate: An Alternative Solution:**

Unlike WPML, Loco Translate does support the creation of JSON files for JavaScript translations. This makes it a viable alternative for projects that heavily rely on JavaScript and require multilingual support.

- Install and activate the Loco Translate plugin.
- In your JavaScript file, use WordPress i18n functions as normal:
- In PHP file, set up script translations:
- `wp_set_script_translations('your-script-handle', 'your-text-domain', plugin_dir_path(__FILE__) . 'languages')`; 
- Use Loco Translate's interface to provide translations for your strings.
- Loco Translate will generate both .mo and .json files in your language directory.
- After translating strings from Loco, we need to import that translated `.po` file from WPML .po importers.

**Video Reference:** [**Link**](https://www.awesomescreenshot.com/video/33516481?key=65a6dfdfae5988e8769cf3a66f586a21)

## Long-term Solution

The permanent solution to this issue requires action from the WPML development team:

1. WPML needs to implement support for generating JSON translation files for JavaScript strings.
2. These JSON files should be automatically created alongside the existing `.mo` files.
3. WPML should ensure compatibility with WordPress's `wp_set_script_translations()` function.

***

## WPML issue: Dynamic Text Translation Not Working
### Issue Description:  If any dynamic text shows on WPML but not translate after language shifting. 
### Solution 
1. Navigate to WPML → String Translation.
2. Find the text that you need to translate.
3. Check the name of that string (Note: The string will not translate without a name).
4. If the name is correct, search the code for any preset text(if any) and check the length of the concatenated value we use for the register. If the key or name length exceeds 260 characters, WPML cannot translate it.

I hope this will help you to resolve your issue! 👍🏻

For more, you can check out this issue and the related PR: https://github.com/getdokan/client-issue/issues/182

***

# Dokan WPML - Custom/Dynamic String Translation Guide

This guide explains how to register and retrieve custom translatable strings using the Dokan WPML integration.

## Overview

Dokan WPML provides two main methods for handling custom string translations:

1. `register_single_string()` - Registers a string for translation
2. `get_translated_single_string()` - Retrieves a translated string

## Registering Custom Strings

### Method Signature
```php
public function register_single_string( $context, $name, $value )
```

### Parameters

- `$context` (string) - A grouping identifier for the string (e.g., 'dokan')
- `$name` (string) - Unique identifier/name for the string
- `$value` (string) - The actual string content to be translated

### Example Usage

```php
// Register a button text for translation
$this->register_single_string(
    'dokan', 
    'Dokan Request Quote Button Text: ' . $rule_id,  
    $button_text
);

// Register a shipping status
$this->register_single_string(
    'dokan',
    'Dokan Shipping Status: ' . $status,
    $status
);
```

## Retrieving Translated Strings 

### Method Signature
```php
public function get_translated_single_string( $original_value, $domain, $name, $language_code = null )
```

### Parameters

- `$original_value` (string) - The original untranslated string
- `$domain` (string) - The context used when registering (e.g., 'dokan')
- `$name` (string) - The unique identifier used when registering
- `$language_code` (string|null) - Optional language code to retrieve specific translation

### Example Usage

```php
// Get translated button text
$translated_text = $this->get_translated_single_string(
    $text,
    'dokan',
    'Dokan Request Quote Button Text: ' . $rule->id
);

// Get translated shipping status
$translated_status = $this->get_translated_single_string(
    $status,
    'dokan',
    'Dokan Shipping Status: ' . $status
);
```

## Implementation Workflow

# In Dokan/ Dokan-pro

1. DO action to register string .

example : after creation of RFQ rule . 
path:modules/request-for-quotation/includes/Helper.php

```php
 do_action( 'dokan_quote_rule_created', $inserted, $args, $wpdb->insert_id );
```
2. Filter Text to get translatable string with required arguments
example : To get button text of RFQ rule button text .
path:modules/request-for-quotation/includes/Helper.php

```php
     $rule->button_text = apply_filters( 'dokan_request_quote_button_text', $rule->button_text, $rule );
```


# In Dokan Wpml : 
Path : dokan-wpml.php

1. Register String:
```php
// In your action/hook handler
public function register_quote_button_text($action, $args, $rule_id) {
    if (!$action) {
        return;
    }
    $button_text = $args['button_text'];
    $this->register_single_string(
        'dokan',
        'Dokan Request Quote Button Text: ' . $rule_id,
        $button_text
    );
}
```

2. Add Action Hook:
```php
add_action('dokan_quote_rule_created', [$this, 'register_quote_button_text'], 10, 3);
```

3. Retrieve Translation:
```php
// In your display/render function
public function get_translated_dokan_request_quote_button_text($text, $rule) {
    return $this->get_translated_single_string(
        $text,
        'dokan',
        'Dokan Request Quote Button Text: ' . $rule->id
    );
}
```

4. Add Filter:
```php
add_filter('dokan_request_quote_button_text', [$this, 'get_translated_dokan_request_quote_button_text'], 10, 2);
```

## Best Practices

1. **Consistent Context**: Use consistent context strings (first parameter in registration) to group related translations.

2. **Unique Names**: Create unique identifiers for strings by combining a descriptive prefix with dynamic IDs or Uniqe name:
   ```php
   'Dokan Request Quote Button Text: ' . $rule_id
   ```


## Troubleshooting

1. If translations aren't appearing:
   - Verify string registration is successful
   - Check WPML String Translation module is active
   - Clear WPML's string translation cache
   - Ensure proper language is set

2. For debugging, use WPML's string translation interface to verify:
   - String registration status
   - Correct context and name
   - Translation availability

3. Common Issues:
   - Missing string registration
   - Incorrect context/name matching
   - Cache issues
   - WPML configuration problems


## Related issue link
https://github.com/getdokan/client-issue/issues/220

***

## WPML issue: Product category translation issue for different languages.

### Issue Description: Translate vendor dashboard product categories & set category hierarchy for multiple languages.

### Solution 
1. (WPML Multilingual CMS, WooCommerce Multilingual & Multicurrency, Dokan - WPML Integration) plugins is required.

**(Applicable for versions below v4.7)**

2. Go to WPML → Settings → Taxonomies Translation → Product categories (product_cat) <<<-------- (set as translatable)
3. Go to WooCoomerce → WooCommerce Multilingual & Multicurrency → Categories → Translate all categories → Hierarchy Synchronization → Translate with base language    <<<------------    (translate categories with base lang not translated lang)
4. Flash the object/transient cache using `Redis object cache` plugin for maintain category hierarchy perfectly.
5. Go to WoooCommerce Products → Categories <<<------------ (check the order of categories by visiting the translated category page)
6. Set it up according to hierarchy, and re-check it in your vendor product edit/add page.

**(Applicable for version v4.7 and above)**

2. Go to **WooCoomerce → WooCommerce Multilingual & Multicurrency → Multilingual**
3. Click on **Translate Taxonomy → Select Product Categories (as taxonomy)**
4. Translate all the Categories in your selected language.
5. Click on **Hierarchy Synchronization → Update Taxonomy Hierarchy** (see the output)

I hope this helps resolve your issue! 👍🏻

### Fixed PR Link
[#2364](https://github.com/getdokan/dokan/pull/2364)


