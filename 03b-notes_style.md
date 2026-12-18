# Obsidian Notes Style

Template for Zotero papers imported into Obsidian with ZotLit. Copy this into your ZotLit note template settings.

## How the template works

ZotLit fills the template with information from the Zotero item, including its title, authors, year, tags, abstract, and annotations.

- **Synthesis** is for your summary of the paper: its contribution and main takeaway.
- **Abstract** imports the abstract recorded in Zotero.
- **Personal Notes** is a space for your own reflections.
- **Annotations** imports the item’s Zotero annotations.
- **Publication info** contains the citation details and can be collapsed in Obsidian.

### Statistics section

If the Zotero item has the tag `stats`, the template adds a **Method** callout and a **Key formulas** section. The formulas section is formatted for LaTeX: write equations between `$$` delimiters, and add explanations of symbols under *Notation*.

For example, adding the `stats` tag to a Zotero item causes these sections to appear in the generated Obsidian note. Without that tag, they are omitted.

## ZotLit template

```liquid
{% raw %}
# {{ zt.title }}

<small>{% for author in zt.authors limit:1 %}{{ author.fullName | split: " " | last }}{% endfor %}{% if zt.authors.size > 1 %} et al.{% endif %}, {{ zt.date | date: "%Y" }}</small>

> [!Synth]
> **Contribution**::  
> **Take-home message**::  
> **Tags**:: {{ zt.tags | map: "name" | join: ", " }}

> [!Abstract]
> {{ zt.abstract | replace: "\n", " " }}

{% assign tagnames = zt.tags | map: "name" %}
{% if tagnames contains "stats" %}
> [!Method]
> **Model / approach**::  
> **Key assumptions**::  
> **Compared against**::  
> **Software**::

## Key formulas

$$
$$

*Notation*:  

{% endif %}

# Personal Notes

# Annotations

{% for annotation in zt.annotations %}
{% render_annotation annotation %}
{% endfor %}

---

> [!md]- Publication info
> **Citation**:: {{ zt.authors | map: "fullName" | join: "; " }} ({{ zt.date | date: "%Y" }}). {{ zt.title }}. *{{ zt.containerTitle }}*.
> **Authors**:: {{ zt.authors | map: "fullName" | join: "; " }}
> **Year**:: {{ zt.date | date: "%Y" }}
{% endraw %}
```
