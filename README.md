**Felix Sihombing - Mulia Research Group (MRG)**
https://www.mrg.earth/

# Vibe-coded & AI-slop collection
https://felixsihombing.github.io/slap_ai_slop/

A collection of vibe-coded apps that might be slap or slop.

## Playable Apps
{% assign apps = site.static_files | where: "extname", ".html" | sort: "basename" -%}
{% for app in apps -%}
* <a href="{{ app.path | remove_first: '/' | uri_escape }}" target="_blank" rel="noopener noreferrer">{{ app.basename | replace: "_", " " | replace: "-", " " }}</a>
{% endfor %}
