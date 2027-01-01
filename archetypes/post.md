---
title: "{{ replace (replaceRE `\.ko$` "" .File.ContentBaseName) "-" " " | title }}"
description: ""
date: {{ time.Now.Format "2006-01-02" }}
categories: [programming]   # finance or programming
draft: true                 # delete this line when it is ready to publish
---
