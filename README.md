Felix Sihombing - Mulia Research Group (MRG) <a href="https://www.mrg.earth/" target="_blank" rel="noopener noreferrer">https://www.MRG.earth/</a>

# Vibe-coded & AI-slop collection
https://felixsihombing.github.io/slap_ai_slop/

A collection of vibe-coded apps that might be slap or slop.

{% assign files = site.static_files | where: "extname", ".html" | sort: "basename" -%}

<details>
  <summary><strong>Apps</strong></summary>
  <ul>
  {% for file in files -%}
  {% if file.path contains '/apps/' -%}
    <li><a href="{{ file.path | relative_url | uri_escape }}">{{ file.basename | replace: "_", " " | replace: "-", " " }}</a></li>
  {% endif -%}
  {% endfor %}
  </ul>
</details>

<details>
  <summary><strong>Games</strong></summary>
  <ul>
  {% for file in files -%}
  {% if file.path contains '/games/' -%}
    <li><a href="{{ file.path | relative_url | uri_escape }}">{{ file.basename | replace: "_", " " | replace: "-", " " }}</a></li>
  {% endif -%}
  {% endfor %}
  </ul>
</details>
