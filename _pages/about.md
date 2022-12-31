---
permalink: /
title: "About Me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
  
tweets:
  - https://twitter.com/dhh/status/1162426045405921282
  - https://twitter.com/rails/status/1205565185739673600
a_tweet: https://twitter.com/rubygems/status/518821243320287232
---

I am a Master's student in demography at the University of Montreal, working with Professor Nadine Ouellette on questions surrounding mortality and longevity. I am particularly interested in the evolution of the modal age at death, drivers of mortality heterogeneity in a population and alternative data sources, mainly from digital traces.

Since the beginning of my Master's program, I have also worked as an analyst for the Italian Consulate and for Statistics Canada. On my free time, I enjoy making and sharing data visualizations. All the code of my projects can be found on my [Github](https://github.com/PietroViolo). Please have a look at my work under the portfolio tab.

Twitter
======

{% for tweet in page.tweets %}
  {% twitter tweet align=right width=350 %}
{% endfor %}

{% twitter page.a_tweet %}