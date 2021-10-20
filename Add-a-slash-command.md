## How to make a command addressable via Slash Commands



## Option Model Sceleton
```js
module.exports = [
    {
        "name": "<option1>",
        "description": "<description1>",
        "required": false,
        "choices": [
            { "name": "<choice1>", "value": "<choice1>" },
            { "name": "<choice2>", "value": "<choice2>" }
        ]
    },
    {
        "name": "<option2>",
        "description": "<description2>",
        "required": false,
        "choices": []
    }
]
```