Once your new site is installed, you can configure and start to add your articles and make any changes.
Consider that every articles has is own `id` and it is associated with another artcile. The id is mandatory, can not be assigned. The ids are stored in a [Json file](https://github.com/kalwalt/gatsby-starter-i18n-bulma/blob/master/src/data/articles/articles.json) 
Let see an example:

```json
{
  "title": "home",
  "articles": [{
      "id": "01",
      "en": "/",
      "it": "/"
    },
    {
      "id": "02",
      "en": "blog",
      "it": "blog"
    },
    {
      "id": "03",
      "en": "about",
      "it": "presentazione"
    }]
}
```

Every markdown article must have an id in the frontmatter:

````yaml
---
id: '01'
title: "English home page"
description: "My wonderful Home page"
templateKey: home
"
"
"
---
````

to be continued....