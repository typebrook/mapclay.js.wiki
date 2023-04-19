## bookmarklet

<pre class="map">
center: [121, 24]
</pre>

```map
center: [121, 24]
```

## hugo

[hugo][] is a popular static site generator. Write markdown files, 
then you get well-organized web pages. Just a little tweak, then you can write 
configuration in Code Blocks and get map quickly in generated pages.

Put a [render hook][] file called `render-codeblock-map.html` into `layouts/_default/_markup/`
in your hugo project. With the following contents:

```html
<div>
  <pre class="map">
    {{- .Inner | safeHTML }}
  </pre>
</div>
{{ .Page.Store.Set "hasMap" true }}
```

This override the default markdown rendering behavior of hugo. Now if a markdown
file contains Code Blocks marked `map` like this:

    ```map
    width: 500px
    height: 500px
    center: [142.73, 43.83]
    zoom: 10
    ```

Then this creates a `<pre>` tag and put
codes inside it. Also this marks the web page `hasMap=true` property.

Then in each necessary templates (said `layouts/_default/single.html`),
put the following contents at the end:

```html
{{ if .Page.Store.Get "hasMap" }}
<script type="module" src="https://unpkg.com/mapclay@{VERSION}/js/mapclay.js"></script>
{{ end }}
```

So each page marked `hasMap=ture` would has `mapclay.js` loaded after DOM parsed.
Then you'll have rendered map in generated pages.

[hugo]:         https://gohugo.io/
[render hook]:  https://gohugo.io/templates/render-hooks/
