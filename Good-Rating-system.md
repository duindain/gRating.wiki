This jQuery plugin creates beautiful simple rating systems with minimal html and JavaScript.
It is highly customizable if needed and integrates with font-awesome icons
It requires jQuery any version 1.8 onwards

Include the plugin

`<script src="jQuery-gRating.min.js"></script>`

Add a html element for each rating needed

`<div class="rating" value="3"></div>`

Initialize the plugin for elements on the page you want to be gRated

`<script>`
    `$(".rating").grating();`
`</script>`
	
That's it!

The plugin supports chaining so you can use normal jQuery functions after initializing gRating

You can get the current value, enable or disable, initialize many ratings on a page in one call

Ratings are character based so you can use any character, html element or Font Awesome icon definitions

Methods
* enable(true|false) - Set the collection of ratings to enabled or disabled
* val() - Get the collection of ratings current value or a single value
