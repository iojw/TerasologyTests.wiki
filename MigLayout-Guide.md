This page will provide a quick introduction to the `MigLayout` NUI widget in Terasology. Make sure to check out our [NUI Quick Start](https://github.com/Terasology/TutorialNui/wiki/Quick-Start) page if you're not familiar with the NUI framework.

# Adding Components to the Grid

Adding components to a `MigWidget` is as simple as writing text and follows the same basic principle. If you
just add them they will end up on the same row. When you want to change to next row you specify the
constraint "newline" and the next component will be on the next row. For example:

```
"type": "migLayout",
        "layoutConstraints": "",
        "colConstraints": "[min][pref][min][pref][grow]",
        "rowConstraints": "[min]",
        "debug": true,
        "contents": [
            {
                "type": "UILabel",
                "id": "",
                "text": "",
                "layoutInfo": {
                    "cc": ""
                }
            },
            {
                "type": "UILabel",
                "id": "",
                "text": "disabled",
                "layoutInfo": {
                    "cc": ""
                }
            },
            {
                "type": "UILabel",
                "id": "",
                "text": "min",
                "layoutInfo": {
                    "cc": ""
                }
            },
            {
                "type": "UILabel",
                "id": "",
                "text": "pref",
                "layoutInfo": {
                    "cc": ""
                }
            },
            {
                "type": "UILabel",
                "id": "",
                "text": "grow",
                "layoutInfo": {
                    "cc": "grow"
                }
            },
            {
                "type": "UILabel",
                "id": "",
                "text": "UILabel",
                "layoutInfo": {
                    "cc": "newline"
                }
            }
```



