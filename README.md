https://felixsihombing.github.io/slap_ai_slop/

Felix Sihombing - Mulia Research Group (MRG) <a href="https://www.mrg.earth/" target="_blank" rel="noopener noreferrer">https://www.MRG.earth/</a>

A collection of vibe-coded apps and games that might be slap or slop.

{% assign files = site.static_files | where: "extname", ".html" | sort: "basename" -%}

<details open>
  <summary><strong>🛠️ Apps</strong></summary>
  <ul>
  {% for file in files -%}
  {% if file.path contains '/apps/' -%}
    <li><a href="{{ file.path | relative_url | uri_escape }}">{{ file.basename | replace: "_", " " | replace: "-", " " }}</a></li>
  {% endif -%}
  {% endfor %}
  </ul>
</details>

<details open>
  <summary><strong>🎮 Games</strong></summary>
  <ul>
  {% for file in files -%}
  {% if file.path contains '/games/' -%}
    <li><a href="{{ file.path | relative_url | uri_escape }}">{{ file.basename | replace: "_", " " | replace: "-", " " }}</a></li>
  {% endif -%}
  {% endfor %}
  </ul>
</details>
