---
layout: page
title: Project Presentation Schedule
permalink: /course-project/presentation-schedule/
---

Each student has **5 minutes** to present their contribution and key results. Upload your slides **before 12:00 noon on your presentation day** (Beijing time) using the link for your week.

[Week 15 · Dec 16](#week-15) · [Week 16 · Dec 23](#week-16) · [Week 17 · Dec 30](#week-17)

{% for session in site.data.project_presentations %}
<section class="project-session" aria-labelledby="week-{{ session.week }}">
  <h2 id="week-{{ session.week }}">Week {{ session.week }} · <time datetime="{{ session.date }}">{{ session.date | date: "%A, %B %-d, %Y" }}</time></h2>
  <p class="project-notice"><a lang="zh-CN" href="{{ session.upload | escape }}">第 {{ session.week }} 周展示课件上传链接</a></p>
  <table class="presentation-schedule project-order">
    <thead>
      <tr><th scope="col">Order</th><th scope="col">Presenter</th><th scope="col">Project paper</th></tr>
    </thead>
    <tbody>
      {% for talk in session.talks %}
      <tr>
        <td>{{ forloop.index }}</td>
        <td lang="zh-CN">{{ talk.presenter | escape }}</td>
        <td>{{ talk.paper | escape }}</td>
      </tr>
      {% endfor %}
    </tbody>
  </table>
</section>
{% endfor %}

[Back to Course Project]({{ '/course-project/' | relative_url }})
