SEO for entries (Using the SEO tab)

##Step 1: Add Data
Adding SEO data to an entry is as simple as heading over to your Surgeeo Tab and entering in the relevant information.
![Entry Img](https://raw.github.com/Surgeapps/Surge-E-O/master/img/entry_filled.jpg)

There, that was easy.

##Step 2: Retrieving Data
How do you get this wonderful, top of the SERPs SEO data into your templates? Here are two basic ways.

**URL Title**
Here you have a template who's purpose is to show a blog post, or an article, or any one entry. We know that the URL Title of the entry is always in the [third segment](http://expressionengine.com/user_guide/templates/globals/url_segments.html).

```html
{embed="site/_header" 
	title="{exp:surgeeo:title url_title='{segment_3}'}" 
	keywords="{exp:surgeeo:keywords url_title='{segment_3}'}" 
	description="{exp:surgeeo:description url_title='{segment_3}'}"
}
<body>
	<div class="container">
		<div class="row">
			{exp:channel:entries channel="some_channel"}
			<article>
				<h2>{title}</h2>
				{content}
			</article>
			{/exp:channel:entrie}
		</div>
	</div>
</body>
```

Note that we are using the {segment_3} variable for the `url_title` parameter of our add-on tags. This tells SurgeEO to look at the third URL segment to find the URL Title corresponding to our SEO'ed entry.