> ## THIS IS A DRAFT
>
> Please refer to the [official documentation](https://github.com/lacolonia/binda/wiki)

### Components

`Components` are instances of a `Structure`.

To retrieve a `Components` you can:

```Ruby
# if you have installed friendly_id gem in your application you can do:
@component = Binda:Component.friendly.find('my-first-component')

# if you don't want to install it you can do:
@component = Binda:Component.where("slug = 'my-first-component'").first
```

### Add to view (TODO)
### Hierarchy (TODO)
