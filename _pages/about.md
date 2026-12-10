---
layout: about
title: About
permalink: /
subtitle: PhD Researcher · <a href="https://www.ru.nl/en/cls">Center for Language Studies, Radboud University</a>

profile:
  align: right
  image: profile_picture.jpeg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>Radboud University</p>
    <p>Nijmegen, The Netherlands</p>
    <p>aditya[dot]parikh[at]ru[dot]nl</p>

# Rendered in the page body below (not by the theme layout) so the heading can be capitalized.
selected_papers: false
social: true # includes social icons at the bottom of the page

announcements:
  # Rendered in the page body below (not by the theme layout) so the heading can be capitalized.
  # scrollable/limit are still read by the theme's news include.
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
---

I am a PhD researcher in speech technology and language learning, with a focus on **Automatic Speech Recognition (ASR)**, **Mispronunciation Detection and Diagnosis (MDD)**, and **Computer-Assisted Pronunciation Training (CAPT)**.

I am broadly interested in building robust, interpretable speech systems that can support second-language learners, helping learners receive meaningful, fine-grained feedback on their speech. My work draws on deep learning, acoustic-phonetic modeling, and human-in-the-loop evaluation to bridge the gap between speech research and real-world language education.


Feel free to reach out via [email](mailto:aditya.parikh@ru.nl) or connect with me on [LinkedIn](https://www.linkedin.com/in/aditya-parikh/).

<h2><a href="{{ '/news/' | relative_url }}" style="color: inherit">News</a></h2>

{% include news.liquid limit=true %}

<h2><a href="{{ '/publications/' | relative_url }}" style="color: inherit">Selected Publications</a></h2>

{% include selected_papers.liquid %}
