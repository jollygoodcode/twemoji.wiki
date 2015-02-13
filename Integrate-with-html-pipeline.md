## Integrate with [html-pipeline](https://github.com/jch/html-pipeline)

Make a filter, let it be `HTML::Pipeline::Twitter::EmojiFilter`, pass options and defaults like so:

```ruby
module HTML
  class Pipeline
    module Twitter
      class EmojiFilter < HTML::Pipeline::Filter
        def call
          Twemoji.parse(doc,
            file_ext:   context[:file_ext]   || '.svg',
            image_size: context[:image_size] || '36x36',
            class_name: context[:class_name] || 'emoji',
            img_attr:   context[:img_attr],
          )
        end
      end
    end
  end
end
```

Include this filter in your filter chain:

```ruby
HTML::Pipeline.new [
  HTML::Pipeline::MarkdownFilter,
  HTML::Pipeline::SanitizationFilter,
  ...
  HTML::Pipeline::Twitter::EmojiFilter
], { gfm: true, **options }
```

Then HTML String or Nokogiri `DocumentFragment` contains emoji:

```
I like chocolates :heart_eyes:
```

after passing the `HTML::Pipeline::Twitter::EmojiFilter`, `:heart_eyes:` will be transformed into:

```html
<img class="emoji" draggable="false" alt=":heart_eyes:" src="https://twemoji.maxcdn.com/16x16/1f60d.png">
```

attributes on `img` depends on the options you passed in.