The [logger](https://github.com/EliasSchaut/Discord-Bot-Template/blob/main/js/logger.js) helps logging text in console or log_file.\
See also: https://github.com/winstonjs/winston (library of used logger)

There are multiple ways to access the logger:
* `message.client.logger.log("<class>", "<log_message>")`, if you have the Discord Message attribute
* `client.logger.log("<class>", "<log_message>")`, if you have the Discord Client attribute
* `require("<path-to-logger>").log("<class>", "<log_message>")`

`<class>` stands for the type of message.\
Default availible classes: `ready, debug, warn, error`\
More classes are addable via the [file](https://github.com/EliasSchaut/Discord-Bot-Template/blob/main/js/logger.js)!