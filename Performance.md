# Performance

Perfectly Masked
--------------

We manually evaluated this model. So we should make a rule.
- Rule 1. When it classified an item as wrong, ```FALSE```
- Rule 2. When it masked item below 50%, ```FALSE```

![1](https://user-images.githubusercontent.com/44195740/85227054-b27beb80-b415-11ea-9e1f-6973d4a1046b.png)

Set of clothes
----------------

We checked whether image has both upper and lower or whole.

```ruby
    upper = 0
    lower = 0
    whole = 0
    for x in r['class_ids']:
        t = x-1
        if t<5:
            upper += 1
        elif t<9:
            lower += 1
        elif t<13:
            whole += 1
    if whole>0 or (upper>0 and lower>0):
        data.append(r)
        url_data.append(url)
```

![2](https://user-images.githubusercontent.com/44195740/85227055-b445af00-b415-11ea-9e0d-cd89a02d5f91.png)
