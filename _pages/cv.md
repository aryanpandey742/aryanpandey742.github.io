---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---
{% include base_path %}
<p><a class="btn btn--primary" href="{{ site.author.cv }}">Download Full CV (PDF)</a></p>

{% for sec in site.data.cv %}
<h2>{{ sec.title }}</h2>
{% if sec.note %}<p class="cvnote">{{ sec.note }}</p>{% endif %}
<ul class="cvlist">
{% for it in sec.items %}<li><span class="cvy">{{ it.y }}</span><span>{{ it.t }}</span></li>
{% endfor %}</ul>
{% endfor %}

<p class="cvnote">Grants are listed on the <a href="{{ base_path }}/projects/">Projects &amp; Grants</a> page, and keynotes on the <a href="{{ base_path }}/talks/">Talks &amp; Media</a> page.</p>
