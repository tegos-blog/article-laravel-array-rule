An API update could erase a product name. Validation passed, the API answered 200, and the name was an empty string.

The rule on that field was `array`. I read it as "an array of translations". Laravel reads it as "a PHP array". A JSON list and a JSON object both become a PHP array, so `array` can't tell you which one the client sent.

## The Problem

I work on an API where another system pushes products to us. The name is translatable, so the contract was an object with locale keys:

```json
{"name": {"uk": "Масляний фільтр", "pl": "Filtr oleju"}}
```

But the same data can also come as a list, and our validation had nothing against it:

```json
{"name": [{"uk": "Масляний фільтр"}, {"pl": "Filtr oleju"}]}
```

The old form request looked like this (simplified):

```php
protected function prepareForValidation(): void
{
    $locales = ['uk', 'en', 'pl'];

    // Keep only the locales we know.
    $name = array_intersect_key($this->input('name', []), array_flip($locales));

    $this->merge(['name' => array_filter($name)]);
}

public function rules(): array
{
    return [
        'name' => ['array'],
    ];
}
```

A list has the keys `0` and `1`. Neither is a locale, so the filter removes everything and `name` becomes `[]`. An empty array is still an array, so the rule passes.

So the filter erased the name, and `array` was the check that should have stopped it. There is a second bug in the same lines: if the request has no `name` at all, the default `[]` gets merged in and saved too.

This was in 2023 and I don't have the logs anymore. As far as I remember, the name was just empty. So I ran the same logic on a clean Laravel 13.50 with `spatie/laravel-translatable`:

| Request | Status | `name` in the database | `$product->name` |
|---|---|---|---|
| object with locales | 200 | `{"uk":"...","pl":"..."}` | the name |
| list of objects | 200 | `[]` | `''` |
| no `name` | 200 | `[]` | `''` |

No exception, no validation error. The client thinks the update worked.

## Our First Fix Was Wrong

We didn't reject the list. We already had a helper for another field that accepted both shapes and merged a list back into an object, so we used it for products too. It fixed the list. It didn't fix the missing `name`, because it had the same `[]` default.

On products it stayed for about two years. The contract said "object", the code said "object, or a list, we'll figure it out", and nobody sending a list would ever know it was wrong.

In 2025 I removed the helper. This is the rule I'd use now.

## An Object: Name the Keys

`array` takes a list of allowed keys. If the field is a keyed object, always pass them:

```php
public function rules(): array
{
    return [
        'name' => ['array:uk,en,pl', 'required_array_keys:uk'],
        'name.*' => ['string', 'max:200'],
    ];
}
```

`array:uk,en,pl` rejects any other key, and that includes `0` and `1`. But it still accepts an empty array, because an empty array has no wrong keys. That's why `required_array_keys:uk` is there:

| Payload for `name` | `array` | `array:uk,en,pl` | with `required_array_keys:uk` |
|---|---|---|---|
| `{"uk":"Oil filter"}` | pass | pass | pass |
| `["Oil filter"]` | pass | fail | fail |
| `[{"uk":"Oil filter"}]` | pass | fail | fail |
| `[]` or `{}` | pass | pass | fail |

Delete the `prepareForValidation()` filter too. The rules have to see what the client really sent. Without the filter, a request with no `name` skips these rules and the old name stays, so partial updates work.

Two things get stricter. `uk` must be there every time `name` is sent, and an empty locale like `"pl": null` now fails on `string`. The old filter dropped it silently.

Heads up: the default message is "The name field must be an array." The client did send an array, so that's confusing. Write your own:

```php
public function messages(): array
{
    return [
        'name.array' => 'The name field must be an object with these keys only: uk, en, pl.',
    ];
}
```

## A List: Use `list`

Lists have the same problem. This looks strict:

```php
'ids' => ['array'],
'ids.*' => ['integer'],
```

But `{"ids": {"1": 2}}` passes. Save it with an `array` cast, return it from the API, and it's still an object. Then the frontend calls `ids.map()` and gets `TypeError: ids.map is not a function`.

For ids, tags and other lists there is a separate rule, `list`. It has been in Laravel since 11.0.3, and I still see `array` almost everywhere:

```php
'ids' => ['list'],
'ids.*' => ['integer'],
```

You don't need `array` next to it. `list` already fails on a string or `null`.

| Payload for `ids` | `array` | `list` | Back in JSON |
|---|---|---|---|
| `[1,2]` | pass | pass | `[1,2]` |
| `{"1":2}` | pass | fail | `{"1":2}` |
| `{"a":1}` | pass | fail | `{"a":1}` |
| `{"0":1,"1":2}` | pass | pass | `[1,2]` |
| `[]` | pass | pass | `[]` |
| `{}` | pass | pass | `[]` |

Look at `{"0":1,"1":2}` and `{}`. They are JSON objects, and `list` lets them through. Laravel decodes the body first, and after that `{}` and `[]` are the same empty PHP array. `list` only checks that the keys go 0, 1, 2.

Usually that's fine, because the value goes back out as a real list. But if an empty list means "clear this field" in your API, `{}` clears it too. If empty is never valid, add `required`, or `filled` when the field itself is optional. Both reject `[]` and `{}`.

## Before You Replace Every `array`

Check your HTML forms first. `ids[]=1&ids[]=2` is a list. But if the indexes don't run 0, 1, 2 in order, `list` rejects it. Checkboxes named `ids[5]` and `ids[9]` break this way.

## TL;DR

- `array` means "a PHP array". JSON lists and JSON objects both pass.
- For an object, name the keys: `array:uk,en,pl`. Add `required_array_keys` if empty is not allowed.
- Don't clean the input before validation. The rule should see what the client sent.
- For ids and tags, use `list`. `{}` still passes, and HTML forms with their own indexes can break.
- If a client sends the wrong shape, return a 422. Don't write a helper that repairs it, or you'll keep it for two years like we did 😅

💡 Search your form requests for `'array'` without parameters. For each one, ask: list or object?

---

- [Laravel docs: the `array` rule](https://laravel.com/docs/13.x/validation#rule-array) and [the `list` rule](https://laravel.com/docs/13.x/validation#rule-list)
- [laravel/framework PR #50454: add the `list` rule](https://github.com/laravel/framework/pull/50454)
- [PHP manual: array_is_list()](https://www.php.net/manual/en/function.array-is-list.php)
- [Vincent Schmalbach: How Do You Require a Laravel Input to Be a List?](https://www.vincentschmalbach.com/require-laravel-input-to-be-a-list/)

## Author's Note

Thanks for sticking around!
Find me on [dev.to](https://dev.to/tegos), [linkedin](https://www.linkedin.com/in/ivan-mykhavko/), or you can check out my work on [github](https://github.com/tegos).

**Laravel, after the happy path.**
