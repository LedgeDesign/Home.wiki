Welcome to the Home wiki!
Each category is listed in the Nav.
1. Start with the _config.yml file. 
```
collections:
  new_collection_name:
    output: true/false  #false for drafts
  old_name_collections
    output: true
```
2. change or add the directory folder leading with an underscore
3. create a new .html file with the same name such as new_collection_name.html 
```
---
layout: page
title: Title that shows in NAVBAR
order: 5 # obvious
---
<div class="row">
{% assign sorted_collection = site.new_collection| sort:"order" %}
{% for item in sorted_collection %}
{% include portfolio.html %}
{% endfor %}
</div>
```


