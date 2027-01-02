# Laravel's array Rule Doesn't Check the Shape You Think

![Laravel's array Rule Doesn't Check the Shape You Think](assets/poster.jpg)

An API update could erase a product name. Validation passed, the API answered 200, and the name was an empty string.

The rule on that field was `array`. A JSON list and a JSON object both become a PHP array, so it can't tell you which one the client sent.

## What's Inside

- How a list of translations, or no `name` at all, passed `array` and saved an empty name, reproduced on Laravel 13.50
- The helper that accepted both shapes, and why it was the wrong fix
- `array:uk,en,pl` with `required_array_keys` for keyed objects, and a clearer error message
- `list` for ids and tags, with a table of six JSON payloads, including two JSON objects it still lets through
- HTML forms that break when you swap `array` for `list`

## 📎 Read Full

[Laravel's array Rule Doesn't Check the Shape You Think](https://dev.to/tegos/laravels-array-rule-doesnt-check-the-shape-you-think-11em)
