Cards can be used in a few ways. In the end, we get this:

![Card](https://cloud.githubusercontent.com/assets/3074765/18899558/d5e4ce34-8507-11e6-8bc1-1937b47d5f1c.png)

## Basics
The basic way to use a card is to define a few properties (`header`, `footer`, `sub_header`):
```erb
<%= render 'dashboard/cards/card', header: "My Header", sub_header: 'My Sub Header", footer: "My Footer" do %>
  <!-- Some HTML/ERB Content -->
<% end %>
```

## Card Class
You can also override `card_class`, with a variable. While the card will always get the `card` class, the other default is `text-xs-center`. Use `card_class` to override this.

## Additional Footers/Headers

Shown below is a way to inject content before/after the main card content. `additional_footer` or `additional_header` may be used.

```erb
<%= render 'dashboard/cards/card', header: "My Header", footer: "My Footer", additional_header: capture { %>
  <!-- Some HTML/ERB Content For Additional Header -->
<% }, additional_footer: capture { %>
  <!-- Some HTML/ERB Content For Additional Footer -->
<% } do %>
  <!-- Some HTML/ERB Content -->
<% end %>
```