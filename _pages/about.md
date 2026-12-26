---
layout: homepage
permalink: /
title: "About Me"
description: "Chenyu Li is an undergraduate in Informatics at UT Austin, interested in large language models, responsible AI, computational social science, AI+X, and LLM evaluation."
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

<span aria-hidden="true">👋</span> Hi!
{: .profile-greeting}

I am Chenyu Li, an undergraduate at [The University of Texas at Austin](https://www.utexas.edu/). I study Informatics in the [School of Computing](https://computing.utexas.edu/), with a concentration in Human-Centered Data Science.

My research explores what large language models can do, how they affect society, and how we can develop and use them responsibly. As AI systems become more capable, I’m increasingly interested in how autonomous agents can advance scientific research and help automate AI alignment.

I’m deeply grateful to my advisors, mentors, collaborators, and everyone who has supported me along the way. I hope to pay it forward in whatever ways I can. If you’d like to discuss research ideas, explore potential collaborations, or simply chat about getting started in research or transferring to another university, please feel free to reach out at [chenyu157@utexas.edu](mailto:chenyu157@utexas.edu).

## <span class="profile-section-icon" aria-hidden="true">🔬</span> Research Interests
{: #research-interests}

- **Agents:** developing long-horizon AI agents for complex tasks, including scientific discovery and AI-for-AI research.
- **Responsible AI:** studying model safety, alignment, reliability, and responsible use of AI.
- **Computational social science:** investigating human behavior, social dynamics, and the societal impacts of AI.
- **AI+X:** integrating AI with other disciplines, such as law and psychology, to address domain-specific challenges.
- **LLM evaluation:** assessing model capabilities, limitations, and behaviors across these research directions and diverse contexts.

## <span class="profile-section-icon" aria-hidden="true">🎓</span> Education
{: #education}

<div class="profile-entries">
{% for entry in site.data.profile.education %}
  <div class="profile-entry profile-education{% if entry.logos %} profile-entry--with-logo{% endif %}">
    {% include personal-logos.html logos=entry.logos %}
    <div class="profile-entry__body">
    <div class="profile-entry__heading">
      <h3>{{ entry.institution | escape }}</h3>
      <span class="profile-entry__date">{{ entry.dates | escape }}{% if entry.status %} ({{ entry.status | escape }}){% endif %}</span>
    </div>
    <p>{{ entry.program | escape }}{% if entry.detail %}, {{ entry.detail | escape }}{% endif %}</p>
    <p class="profile-entry__detail">GPA: {{ entry.gpa | escape }}</p>
    </div>
  </div>
{% endfor %}
</div>

## <span class="profile-section-icon" aria-hidden="true">📄</span> Publications
{: #publications}

{% include personal-publications.html %}

## <span class="profile-section-icon" aria-hidden="true">🏆</span> Honors & Awards
{: #honors-awards}

<ul class="profile-awards">
{% for award in site.data.profile.awards %}
  <li>
    <time class="profile-awards__year" datetime="{{ award.year }}">{{ award.year }}</time>
    <div class="profile-awards__body">
      <strong class="profile-awards__title">{{ award.title | escape }}</strong>
      <div class="profile-awards__meta">
        <span class="profile-entry__detail">{{ award.institution | escape }}</span>
        {% if award.amount %}<span class="profile-awards__amount">{{ award.amount | escape }}</span>{% endif %}
      </div>
    </div>
  </li>
{% endfor %}
</ul>

## <span class="profile-section-icon" aria-hidden="true">💼</span> Selected Experience
{: #experience}

{% for entry in site.data.profile.experience %}
{% include personal-experience.html entry=entry %}
{% endfor %}
