---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if site.author.googlescholar %}
  <div class="wordwrap">You can also find my articles on <a href="{{site.author.googlescholar}}">my Google Scholar profile</a>.</div>
{% endif %}

{% include base_path %}

<!-- Add preprints and ongoing work on top -->
{% assign ongoing = site.publications | where: "pub_type", "ongoing" %}

<!-- List "Under Review" items first, then everything else. Without this the two
     stages interleave, because all ongoing entries share the same date and so
     fall back to filename order. -->
{% assign ongoing_under_review = ongoing | where: "ongoing_stage", "Under Review" | reverse %}
{% assign ongoing_remaining = ongoing | where_exp: "item", "item.ongoing_stage != 'Under Review'" | reverse %}
{% assign ongoing_sorted = ongoing_under_review | concat: ongoing_remaining %}


<h2>Submitted and Ongoing Work</h2>
{% if ongoing_sorted.size > 0 %}

  <ul>
    {% for post in ongoing_sorted %}
      {% include archive-single.html %}
    {% endfor %}
  </ul>
  
{% else %}
  <p>No ongoing work or preprints available at the moment. Please refer to the year-wise list below for my publications.</p>
{% endif %}


<!-- group by publication year -->
<h2>Publications by Year</h2>

{% assign publications_by_year = site.publications | group_by_exp:"post", "post.date | date: '%Y'" %}
{% for year in publications_by_year reversed %}
  {% assign year_items = year.items | where_exp: "item", "item.pub_type != 'ongoing'" %}
  {% if year_items.size == 0 %}
    {% continue %}
  {% endif %}
  <h3>{{ year.name }}</h3>
  <ul>
    {% assign year_sorted = year.items | sort: "date" | reverse %}
    {% for post in year_sorted %}
    {% unless post.pub_type == "ongoing" %}
      {% include archive-single.html %}
    {% endunless %}
    {% endfor %}
  </ul>
{% endfor %}