---
layout: default
---

Hi! I'm Isaac.

I want to share my interests and my current projects on this blog as a way to put myself out there. I also want to practise writing as I hope it will [improve my thought process](https://paulgraham.com/words.html), especially in this AI age - so trust that there will be no AI written prose here (although some short-term code may be a different story). I'm interested in a variety of things, but am currently doing #androidapps #secureblue #passkeys.

I'm also kinda new to Markdown so please forgive any formatting mistakes.

Thank you and hope you enjoy reading!

# Posts

{% for post in site.posts %}
[{{ post.title }}]({{ post.url | relative_url }}) on {{ post.date | date_to_long_string: "ordinal" }}

{% endfor %}
