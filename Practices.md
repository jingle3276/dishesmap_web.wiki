## Coding Style
### Formatting
* Configure your editor accordingly:
* tabs = 4 spaces
* 120 characters per line
* unix line endings

## Templates
Templates are written in EJS. If a template does not need to include any other templates, it doesn't need a javascript class, and can be rendered directly with the renderTemplate function. renderTemplate takes the template id (which matches its file name) and as an optional second argument, a dictionary of variables that will be accessible when the compiled template is rendered.

```javascript
var renderTemplate = wgen.assess.common.templates.renderTemplate;
//somecode
var content = renderTemplate('hesitation_counter_template', {seconds: 3});
```

 ```html
hesitation_counter_template.ejs:
<div class="hesitation_counter" style="display:none">
    <% _.each(_.range(1, seconds + 1), function (index) { %>
        <div class="hesitation_counter_tick tick<%= index %>">&nbsp</div>
    % }); %>
</div>
 ````

Templates that need to include other templates need javascript classes that extend the Template class. Classes should include a templateId property. The base Template class specifies a render method that renders the template with that id, using itself as the context. This makes functions and properties of the template available from EJS.

```javascript
wgen.assess.dibels.templates.DibelsTimedAssessmentHeaderTemplate = Template.extend({
    templateId : "dibels_timed_assessment_header_template",

    mrSay : function () {
        return renderTemplate('mr_say_template');
    },

    timer : function () {
        return renderTemplate('timer_template');
    },

    hesitationCounter : function () {
        return renderTemplate('hesitation_counter_template', {seconds: 3});
    }
});
```

```html
<div class="assessment_header page_header">
    <div class="buttons">
        <div class="ticks_container"><%= hesitationCounter() %></div>
            <div class="timer_container">
                <%= timer() %>
            </div>
            <div class="done_button" style="display:none">
                <%= wgen.assess.lib.i18n("Done") %>
            </div>
        <div class="quit_button"> </div>
    </div>
    <div class="header_messages">
        <div class="mr_say_container"><%= mrSay() %></div>
        <div class="messages"></div>
    </div>
</div>
```