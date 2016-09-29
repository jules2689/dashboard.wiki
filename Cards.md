Cards can be used in a few ways. Here is an overview of the types.

## Card Classes

| | Inversed | Outline | Type |
| --- | --- | --- | --- |
| **Exaplanation** | Makes the background a solid colour and changes the text to white | Only renders outline in colour | Which colour to use |
| **Usage** | `inverse: true` | `outline: true` | `type: '[primary, success, info, warning, and danger]` |
| **Example** | ![inversed](https://cloud.githubusercontent.com/assets/3074765/18936983/3e9eaabe-85ba-11e6-93a7-12d86643d8c0.png) | ![Outline of cards](https://cloud.githubusercontent.com/assets/3074765/18936995/4ec73fdc-85ba-11e6-83a9-2a272ebcda03.png) | ![Types](https://cloud.githubusercontent.com/assets/3074765/18937055/a7fd1f04-85ba-11e6-8f19-2487bd662af8.png) |

#### Other
- Text can be centred by adding `centred: true`

Basic Card
---

![Card](https://cloud.githubusercontent.com/assets/3074765/18899558/d5e4ce34-8507-11e6-8bc1-1937b47d5f1c.png)

The card can take a few properties (`header`, `footer`, `sub_header`, as well as anything defined above):

```erb
<%= render 'dashboard/cards/card', header: "My Header", sub_header: 'My Sub Header", footer: "My Footer" do %>
  <!-- Some HTML/ERB Content -->
<% end %>
```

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

Number Card
---

![Number Card](https://cloud.githubusercontent.com/assets/3074765/18937085/fb9320be-85ba-11e6-8dbc-77cd18acb443.png)

The number card can take a few properties (`header`, `sub_header`, as well as the classes defined above).
The primary way to put information in this card is through the `number` property.

```erb
<%= render 'dashboard/cards/number', header: "My Header", sub_header: 'My Sub Header", number: "My Count" %>
```