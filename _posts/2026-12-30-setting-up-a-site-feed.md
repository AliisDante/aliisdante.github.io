---
title: Setting up a site feed
date: 2026-12-30
---

Every blog needs a feed. Feeds are some of the most **amazing** technology I've seen!

The Internet was intended as a way to share information and communicate. Yet, today, so much of our communication happens through a few centralised providers, like Instagram for social media and WhatsApp for messaging. Blogs are a great way for individuals like you and me to break up this centralisation and establish our voice in the world outside of these monopolies. But how can we follow all these blogs? With feeds!

Each blog can publish its own feed for anyone to subscribe. Subscribers can use any reader and configure it to their personal liking, whether in update frequency or filtering certain articles by keywords, so the ultimate control lies with the consumer. I use [Feeder](https://github.com/spacecowboy/Feeder) personally and follow blogs from people, developer teams, organisations, and my local news. It feels so empowering to manage my internet consumption with dials I can control, unlike the algorithms of mainstream social media. Too bad that feeds are also getting killed by tech monopolies for being too good, like the Reddit feeds for subreddits. Luckily, there are still plenty of blogs supporting feeds, especially those on major blogging platforms like Wordpress and Medium.

As such, I will also be publishing my own sitewide feed for this blog, at <{{ site.url }}/atom.xml> . This XML is generated using the built-in features of Jekyll, my current site generator and thus, requires no extra dependencies. If I need more utility, I could add plugins but so far I think this is fine.

Hope you will subscribe to my feed and thank you for reading!
