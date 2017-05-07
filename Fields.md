> ## THIS IS A DRAFT
>
> Please refer to the [official documentation](https://github.com/lacolonia/binda/wiki)

### Field types

Every field setting is based on a field type. You can create several field settings based on a single field type. Here below a list of field types available:

| Field setting | Details |
|---|---|
| String | Store a string. No formatting options available. |
| Text | Store a text. TinyMCE let's you format the text as you like.   |
| Asset | Store image. (TODO store file). |
| Gallery (TODO) | Create a collection of images. |
| Radio (TODO) | Store a value based on a list of elements. |
| Select (TODO) | Store one or multiple values based on a list of elements. |
| Color (TODO) | Store an RGB color. |
| Date | Store a date. |
| Time | Store a time. |
| Repeater | Store multiple instances of a field or a collection of fields |


### How to get field content

Every field setting has a unique `slug`. The default `slug` is made of the * structure name + field group name + field setting name *. If it's a child of a `repeater` the slug will include the `repeater` slug as well. You can customise the `slug` as you like keeping in mind that there every `slug` can be attach to only one field setting. 

In order to retrieve a field content you can use a component helper.

In your controller you can access the `component` instance (at the moment `component` is named `page`, but it will change to `component` in the upcoming release):

```Ruby
# controller
@component = Binda:Component.find(1)

# view
@component.get_text('description')
# => 'Hellow world'
```

### Component helpers

Here below a list of helpers. These helpers are methods of the `Binda:Component` and the must be called on an instance in order to work. See [How to get field content](How-to-get-field-content).

| String | |
|---|---|
| `has_text( slug )`| Returns 'true/false' |
| `get_text( slug )`| Returns the text. Use [`simple_format`](https://apidock.com/rails/ActionView/Helpers/TextHelper/simple_format) to maintain HTML tags. |

| Text | |
|---|---|
| `has_text( slug )`| Returns 'true/false'. |
| `get_text( slug )`| Returns the text. Use [`simple_format`](https://apidock.com/rails/ActionView/Helpers/TextHelper/simple_format) to maintain HTML tags. |

| Asset | |
|---|---|
|`has_image( slug )`| Returns `true/false`.|
|`get_image_url( slug )`| Returns the url of the image. |
|`get_image_path( slug )`| Returns the path of the image. |

| Date ||
|---|---|
|`has_date( slug )`| Returns `true/false` |
|`get_date( slug )`| Returns the date in `datetime` format. Use [`strftime`](https://apidock.com/rails/ActiveSupport/TimeWithZone/strftime) to change date format. |