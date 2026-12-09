---
title: Schedule
wide: true
---
{%- assign s = site.data.schedule -%}
{%- assign td = s.fieldtrip.date | date: "%Y%m%d" -%}
{%- assign prev = "00000000" -%}
{%- assign unit = 0 -%}

# Schedule

The course week by week, {{ s.year }}. Framework and game names link to their handouts.

The **Set in class** column shows the written assignment a class launches, and the learning log entry you write at the end of it. The **Due** rows are deadlines, in date order between classes. They match up only in part. The first draft is set in Class 4 and due on 28 February. The research proposal is set in Class 9 and due in the exam period. Log entries 1, 2 and 4 are written in class and have no deadline. Log entries 3 (DuST) and 5 (after the poster session) are written outside class, so they show up only under Due. Prep tasks and readings are in BrightSpace.

<table class="schedule">
<thead><tr><th>Date</th><th>Class</th><th>Topic</th><th>Set in class</th><th>Due</th></tr></thead>
<tbody>
{%- for c in s.classes %}
{%- assign cd = c.date | date: "%Y%m%d" -%}
{%- assign trip_here = false -%}
{%- if td > prev -%}{%- if td < cd -%}{%- assign trip_here = true -%}{%- endif -%}{%- endif -%}
{%- for d in s.deadlines -%}
{%- if d.date != "" -%}
{%- assign dd = d.date | date: "%Y%m%d" -%}
{%- if dd > prev and dd <= cd -%}
{%- if trip_here == false or dd < td %}
<tr class="due"><td class="nowrap">{{ d.date | date: "%a %-d %b" }}</td><td></td><td></td><td></td><td class="what">{% if d.url %}<a href="{{ d.url | relative_url }}">{{ d.label }}</a>{% else %}{{ d.label }}{% endif %}{% if d.time != "" %}, {{ d.time }}{% endif %}</td></tr>
{%- endif -%}
{%- endif -%}
{%- endif -%}
{%- endfor -%}
{%- if trip_here %}
<tr class="trip"><td class="nowrap">{{ s.fieldtrip.date | date: "%a %-d %b" }}</td><td>Trip</td><td colspan="2">{{ s.fieldtrip.name }}, {{ s.fieldtrip.place }} (replaces the {{ s.fieldtrip.replaces | date: "%a %-d %b" }} class)</td><td></td></tr>
{%- for d in s.deadlines -%}
{%- if d.date != "" -%}
{%- assign dd = d.date | date: "%Y%m%d" -%}
{%- if dd >= td and dd <= cd %}
<tr class="due"><td class="nowrap">{{ d.date | date: "%a %-d %b" }}</td><td></td><td></td><td></td><td class="what">{% if d.url %}<a href="{{ d.url | relative_url }}">{{ d.label }}</a>{% else %}{{ d.label }}{% endif %}{% if d.time != "" %}, {{ d.time }}{% endif %}</td></tr>
{%- endif -%}
{%- endif -%}
{%- endfor -%}
{%- endif -%}
{%- if c.unit != unit -%}
{%- assign unit = c.unit -%}
{%- assign u = s.units | where: "n", c.unit | first %}
<tr class="unit"><td colspan="5">Unit {{ u.n }}: {{ u.name }}</td></tr>
{%- endif %}
{%- assign t = c.topic -%}
{%- assign extra = "" -%}
{%- for r in c.read -%}
{%- assign href = r.url | relative_url -%}
{%- assign link = '<a href="' | append: href | append: '">' | append: r.label | append: '</a>' -%}
{%- if t contains r.label -%}{%- assign t = t | replace: r.label, link -%}{%- else -%}{%- assign extra = extra | append: '<br>' | append: link -%}{%- endif -%}
{%- endfor %}
<tr><td class="nowrap">{{ c.date | date: "%a %-d %b" }}</td><td>{{ c.n }}</td><td>{{ t }}{{ extra }}</td><td>{% if c.assign %}<a href="{{ c.assign.url | relative_url }}">{{ c.assign.label }}</a>{% if c.log %}<br>{% endif %}{% endif %}{% if c.log %}<a href="{{ '/assignments/learning-log/' | relative_url }}#entry-{{ c.log }}">Learning log, entry {{ c.log }}</a>{% endif %}</td><td></td></tr>
{%- assign prev = cd -%}
{%- endfor -%}
{%- for d in s.deadlines -%}
{%- assign dd = "99999999" -%}
{%- if d.date != "" -%}{%- assign dd = d.date | date: "%Y%m%d" -%}{%- endif -%}
{%- if dd > prev %}
<tr class="due"><td{% if d.date != "" %} class="nowrap"{% endif %}>{% if d.date != "" %}{{ d.date | date: "%a %-d %b" }}{% else %}{{ d.short }}{% endif %}</td><td></td><td></td><td></td><td class="what">{% if d.url %}<a href="{{ d.url | relative_url }}">{{ d.label }}</a>{% else %}{{ d.label }}{% endif %}{% if d.time != "" %}, {{ d.time }}{% endif %}</td></tr>
{%- endif -%}
{%- endfor %}
</tbody>
</table>
