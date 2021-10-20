## How to make a command addressable via Slash Commands
1. Add the [`enable_slash: true`](https://github.com/EliasSchaut/Discord-Bot-Template/wiki/Command-Structure#command-modificators) modificator to the command
1. If the needs arguments you have, add slash options. There are two ways to do that.
   * Create an [option model](#How-to-add-an-option-model)
   * Autcreate options with the modificators [`min/max-args-needed`](https://github.com/EliasSchaut/Discord-Bot-Template/wiki/Command-Structure#command-modificators), if `auto_slash_options` in [config file](https://github.com/EliasSchaut/Discord-Bot-Template/wiki/Config-File) is true.
1. Restart/Start Programm

## How to add an option model
* Create a new JS file in [`option_models`](https://github.com/EliasSchaut/Discord-Bot-Template/js/slash_commands/option_models) folder called `\<name-of-command>.js`
* Copy the [option model sceleton](#option-model-sceleton) and past it into that file
* Fill in the gaps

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

| Key | Description | Value-Type |
  --- |         --- |   ---
| name | Displayed name of the option | String |
| description | Displayed description the option | String |
| required | The option must be set or is optional | Boolean |
| choices | A list of choices for this option. If it's not empty, the user must use one of the given choices instead of something else | List |
| choices.name | Displayed name of the choice | String |
| choices.value | Value of the choice used in code later | String |