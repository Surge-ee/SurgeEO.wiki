#Tags
There are available tags. Note that any parameters surrounded by square brackets "[ ]" are optional parameters (just like in PHP documentation). Don't actually write those in your code.

1. Title
2. Keywords
3. Description
4. Canonical
5. Robots

***

## Basic Tags

###Title

    {exp:seo:title 
        [entry_id="{entry_id}"] 
        [prepend="override prepend"] 
        [append="override append"] 
        [fallback="override fallback title text"]
        [url_title="url segment"]
    }

Sample Output:

    An Article - MySite.com

Note that use of prepend / append parameters will **override** the global append / prepend options.  If defined, fallback text will be used in the case that a title is not defined in the seo tab of the entry.  Otherwise,
text will fallback to the title of the entry first, then to the default title text defined in seo's settings.

***

###Keywords

    {exp:seo:keywords 
        [entry_id="{entry_id}"]
        [url_title="url segment"]
    }

Sample Output:

    these,are,my,keywords

***

###Description

    {exp:seo:description 
        [entry_id="{entry_id}"]
        [url_title="url segment"]
    }

Sample Output:

    This is my short description that will show up in the SERPS

***

## Page Tags

###Title

    {exp:seo:page_title 
        [prepend="override prepend"] 
        [append="override append"] 
        [fallback="override fallback title text"]
        [url_title="url segment"]
    }

Sample Output:

    An Article - MySite.com

Note that use of prepend / append parameters will **override** the global append / prepend options.  
If defined, fallback text will be used in the case that a title is not defined for a matched page.

***

###Keywords

    {exp:seo:page_keywords [url_title="url segment"]}

Sample Output:

    these,are,my,keywords

***

###Description

    {exp:seo:page_description [url_title="url segment"]}

Sample Output:

    This is my short description that will show up in the SERPS

***

## Other Tags
###Canonical Links

    {exp:seo:cononical url="{title_permlink='some/template'}"}

Sample Output:

    <link rel="canonical" href="http://mysite.com/template/a_specific_article" />

***

###Robots

    {exp:seo:robots}

Sample Output:

    <meta name="robots" content="index,follow" />