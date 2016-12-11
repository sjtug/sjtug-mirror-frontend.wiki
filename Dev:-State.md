All states are specified in `src/states.js`, and any mutation of states should only be defined in `src/mutations.js`. Other files can either or both:
- Read states
- Mutate states by calling functions in `src/mutations.js`

## State list
```js
export default {
    mirrorList: [],
    helps: {},
    helpfiles: [],
    news: {},
    newsfiles: [],
};
```

### mirrorlist
```js
[{
                    name: worker,
                    display_name: worker,
                    last_sync: lastSync,
                    status_class: statusClass,
                    status,
},
...
]
```

### helps
```js
{
    "repo_name": "help_html",
    ...
}
```

### helpfiles
```js
[ "repo_name1_which_has_help", ... ]
```

### news
```js
{
    "news_filename1": {
        "title": "title",
        "date": "date",
        "content": "contentHTML"
    },
    ...
}
```

### newsfiles
```js
[
        {
            "title": "新的软件源界面",
            "filename": "rewrite_frontend",
            "date": "2016-05-15"
        },
        {
            "title": "喜迎校庆 SJTUG Mirrors加入Arch Linux镜像源",
            "filename": "celebration_for_anniversary",
            "date": "2016-04-07"
        },
        {
            "title": "SJTUG Demo镜像源成立",
            "filename": "established",
            "date": "2016-03-17"
        }
    ]
```