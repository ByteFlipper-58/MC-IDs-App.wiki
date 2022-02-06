### Documentation for building to your needs

The application does not yet have the ability to use your content, but you can change the source code for yourself, and this article will help you with this.

***
### JSON file with data for displaying content
Let's first look at the JSON structure:
```json5
{
  "name": "Minecraft IDs", 
  "author_name": "InfinityByte", 
  "version": "1.18", 
  "web_site": "vk.com/infinitybyte", 
  "description": 
  {
    "ru": "Это ID для Майнкрафт", 
    "en": "This is IDs for Minecraft" 
  },
  "content" {...}
}
```
> `name` must contain the name of your application, or the name of the game whose item id you want to provide

> `author_name` must contain the name of the author

> `version` must contain the version of the game for which the id is relevant

> `web_site` should contain a link to your site, if not, then to your social network

> `description` (optional), must contain a description, two languages `ru` and `en` are available, but you can expand them at will

> `content` is an object that contains arrays with data to display, more details in the next paragraph

JSON file must be located in the assets folder, the name can be anything, but then do not forget to specify a new file name in the code, for example: `content.json`
***
### Content
As I said, `content` is an object that contains arrays with data to display, let's look at its structure:
```json5
...
"content": {
    "items": [
      {
        "item_image": "items/apple.png",
        "item_name": {
          "ru": "Яблоко",
          "en": "Apple"
        },
        "item_string_id": "minecraft:apple",
        "item_number_id": "1"
      },
      {...}
    ]
...
```
> `items` this is an array with objects describing the item id

> `items_image` this is the image/icon for the id, it must contain the path to the image/icon, and the name of the image/icon with the format, for example: `items/apple.png`
keep in mind all images and icons should be in the `images` folder, in the `assets` directory

> `item_name` this is an object containing the localized name of the `item`, currently localization is available for `ru` and `en`, but you can expand them at will

> `item_string_id` must contain the string id of the item

> `item_number_id` must contain a numeric item id

***
