I am changing the purpose of this directory. I want to keep here big scaffolding projects. Most likely created using Jinja2 or tera templates. The current purpose is to have a directory per project type and save in there all the templates and most likely a script to generate the whole project or parts of it. It would be a mix between `hop` and `webgum`.

For jinja2, I know I can for example create json like this:

```
const data = {{ data | tojson(indent=2) }};
```

Or unquote the keys and add a comma at the end of each element with:

```
{% macro render(value, level=0) %}
{% set pad = "  " * level %}
{% if value is mapping %}
{
{% for key, item in value.items() %}
{{ "  " * (level + 1) }}{{ key }}: {{ render(item, level + 1) }},
{% endfor %}
{{ pad }}}
{% elif value is sequence and value is not string %}
[
{% for item in value %}
{{ "  " * (level + 1) }}{{ render(item, level + 1) }},
{% endfor %}
{{ pad }}]
{% else %}
{{ value | tojson }}
{% endif %}
{% endmacro %}
const data = {{ render(data) }};
```

