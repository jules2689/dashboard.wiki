Desktop and Mobile Layouts are provided.

| Desktop Layout | Mobile Layout |
|---|---|
| ![Desktop Layout](https://cloud.githubusercontent.com/assets/3074765/18899416/d9dd7d0c-8506-11e6-8f7e-35515337f09b.png) | ![Mobile Layout](https://cloud.githubusercontent.com/assets/3074765/18899610/41c398d8-8508-11e6-844b-1a5041dadb8b.png) |

I opted not to use the classic hamburger menu, rather to introduce a thumb-accessible tab bar to follow current mobile trends for accessibility and ease of use.

## Layout

```erb
<%= render 'dashboard/layout', sidebar_image: image_tag('my_url'), sidebar_title: 'Title', sidebar_links: navigation_links %>
```

## Navigation Links

Should be provided as a hash in this format:
```ruby
{
  "Link Title"  => { link: "url", icon: "globe", active: true/false, method: 'get' },
  "Sign Out" => { link: destroy_user_session_path, icon: "sign-out", method: 'delete' },
}
```

Basically, the `link` is the URL, the `icon` is the FontAwesome class name, `active` is true/false (the current page or not), and you can define the http verb via `method`.

This will be used in the side bar and mobile thumb bar.
