`client:on('messageCreate', function(message)`
	`if message.content == '!ping' then`
		`message.channel:send('pong!')`
	`end`
`end)`