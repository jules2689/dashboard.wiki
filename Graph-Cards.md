![Graph Card](https://cloud.githubusercontent.com/assets/3074765/18938655/33450bdc-85c8-11e6-959f-2a76fae517ad.png)

Graph Cards work by using [chartkick](https://github.com/ankane/chartkick) in combination with [hightop](https://github.com/ankane/hightop) and [groupdate](https://github.com/ankane/groupdate).

Chartkick is a simple rendering engine that works on top of [chart.js](http://www.chartjs.org/).

Accepting all the parameters from classes in [cards](https://github.com/jules2689/dashboard/wiki/Cards), this graph card will also accept `chart_type`, `header`, and `data`.
 
`chart_type` can be one of `line`, `pie`, `column`, `bar`, `area`, `scatter`

Additional values may be passed to chartkick as entries in the hash. You can see what it accepts [here](https://github.com/ankane/chartkick#options).

**Note:** For non-default card types (so primary, info, success, danger) and when not using outline, we automatically set the axes and the text to white.

```erb
<%= render 'dashboard/cards/graph', type: 'primary',
                                    chart_type: 'line',
                                    inverse: true,
                                    header: 'News articles over time',
                                    data: NewsArticle.group_by_day(:created_at, timezone: 'Toronto').count %>
```

## Data

[Hightop](https://github.com/ankane/hightop) and [groupdate](https://github.com/ankane/groupdate) provide some awesome utilities to be able to group things by days, weeks, etc.

This allows us to have better control over our data for use in Chartkick.

Each of these libraries have been made to work with Chartkick as well, so instant compatibility is a bonus.

The READMEs for the gems as well as [chartkick's readme](https://github.com/ankane/chartkick#charts) has some good insight into how to add data.


