`client:on("messageCreate", function(message)`
    `local content = message.content`
    `local author = message.author`
    `if content == ",embed" then`
        `message:reply {`
            `embed = {`

                
                `title = "co chcesz",`
                `description = "opis czego chcesz",`
                `author = {`
                    `name = author.username,`
                    `icon_url = author.avatarURL`
                `},`
                `fields = { -- array of fields    `
                `{`
                        `name = "co chcesz",`
                        `value = "co chcesz",`
                        `inline = true`
                    `},`
                    `{`
                        `name = "co chcesz",`
                        `value = "co chcesz",`
                        `inline = false`
                    `}`
                `},`
                `footer = {`
                    `text = "tu też co chcesz"`
                `},`
                `color = 0xB8FF00 -- hex color code`
            `}`
        `}`
    `end`
`end)`