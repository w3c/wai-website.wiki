_(Putting this here temporarily until we figure out a better place permanently...)_

**_Draft (for consensus among Eric & Shawn):_**
* When link goes to page that has a WAI logo linking to the WAI home page (e.g., QuickRef, Eval Tools list, Report Tool), no icon.
* When link goes to W3C page without WAI logo (e.g., /TR/), @@ icon with alt text "to W3C site".
* When link goes off W3C site, @@ icon with alt text "off W3C site".

@@ action item eric: make the alt text for those 2 icons as is above

Generally, links do not open in new window. Exception: links to translator info. 

Markdown for icons:
 <blockquote>to W3C site: <nowiki>{% include_cached different.html %}]</nowiki><br>
 off site: @@ </blockquote>

Can specify different alt text with 'label', e.g.:
 <blockquote><nowiki>{% include_cached different.html label="different alt here" %}]</nowiki>  <-@@??</blockquote>

