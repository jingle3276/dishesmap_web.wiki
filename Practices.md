## Coding Style
***
### Formatting
* Configure your editor accordingly:
* tabs = 4 spaces
* 120 characters per line
* unix line endings

## Templates
Templates are written in EJS. If a template does not need to include any other templates, it doesn't need a javascript class, and can be rendered directly with the renderTemplate function. renderTemplate takes the template id (which matches its file name) and as an optional second argument, a dictionary of variables that will be accessible when the compiled template is rendered.
`
hesitation_counter_template.ejs:
<div class="hesitation_counter" style="display:none">
    <% _.each(_.range(1, seconds + 1), function (index) { %>
    <div class="hesitation_counter_tick tick<%= index %>">&nbsp</div>
<% }); %>
</div>
hesitation_counter_template.ejs:
<div class="hesitation_counter" style="display:none">
    <% _.each(_.range(1, seconds + 1), function (index) { %>
    <div class="hesitation_counter_tick tick<%= index %>">&nbsp</div>
<% }); %>
`