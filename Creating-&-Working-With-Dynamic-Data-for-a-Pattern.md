Creating & Working With Dynamic Data for a Pattern

The PHP version of Pattern Lab utilizes [Mustache](http://mustache.github.io/mustache.5.html) as the template language for patterns. In addition to allowing for the [inclusion of one pattern within another] it also gives pattern developers the ability to include variables. This means that attributes like image sources can be centralized in one file for easy modification across one or more patterns. The PHP version of Pattern Lab uses a JSON file, `source/data/data.json`, to centralize these attributes.

## Introduction to JSON & Mustache Variables

The best reference for this topic is the [Mustache documentation](http://mustache.github.io/mustache.5.html) but this should provide a good beginner's primer.

### Simple Variables

At its core JSON is a simple key-value store. This means that any piece of data in JSON has a key and a value. The key is the name of an attribute and the value is what should be shown when that attribute is referenced. Here's a simple example:

    "src": "../../images/fpo-avatar.png"

In this case the key is `src` and the value is `../../images/fpo-avatar.png`. Let's look at how we might reference this data in a pattern template. Mustache variables are denoted by the double-curly braces (or mustaches).

    <img src="{{ src }}" alt="Avatar">

The Mustache variable is `{{ src }}`. Note that `src` matches the name of the key in our JSON example. When the PHP version of Pattern Lab compiles this template the end result will be:

    <img src="../../images/fpo-avatar.png" alt="Avatar">

Note that `{{ src }}` was replaced by the value for `src` found in our JSON example. 

### Nested Variables

We may want our JSON file to be a little more organized and our Mustache variable names to be a little more descriptive. For example, maybe we have multiple image sizes that we want to provide image sources for. We might organize our JSON key-values this way:

    "square": {
        "src": "../../images/fpo-square.png",
        "alt": "Square"
    },
    "avatar": {
        "src": "../../images/fpo-avatar.png",
        "alt": "Avatar"
    }

Note how their are attributes ( `src`, `alt` ) nested within a larger container ( `square` ). Also note how the attributes are separated by commas. If we wanted to use the attributes for the square image in our pattern we'd write:

    <img src="{{ square.src }}" alt="{{ square.alt }}">

This would compile to:

    <img src="../../images/fpo-square.png" alt="Square">

This nesting makes it easier to read how the attributes are organized in our patterns. The default `data.json` file has several examples of this type of nesting of attributes.

### Rendering HTML in Variables

You may want to include HTML in your variables. By default, Mustache will convert HTML mark-up to their HTML entity equivalents. For example, our JSON may look like:

    "lyrics": "Just <em>good ol' boys</em>, wouldn't change if they could, <strong>fightin'</strong> the system like a true modern day Robin Hood."

Based on our previous Mustache examples you would probably write out your template like so:

    <h2>TV Show Lyrics</h2>
    <p>{{ lyrics }}</p>

Unfortunately, that would compile as:

    <h2>TV Show Lyrics</h2>
    <p>Just &lt;em&gt;good ol' boys&lt;/em&gt;, wouldn't change if they could, &lt;strong&gt;fightin'&lt;/strong&gt; the system like a true modern day Robin Hood.</p>

In order to make sure the mark-up doesn't get converted you must use _triple_ curly brackets like so:

    <h2>TV Show Lyrics</h2>
    <p>{{{ lyrics }}}</p>

Now it would compile correctly:

    <h2>TV Show Lyrics</h2>
    <p>Just <em>good ol' boys</em>, wouldn't change if they could, <strong>fightin'</strong> the system like a true modern day Robin Hood.</p>

## Default Mustache Variables: Pattern Links & Simple List Items

There are two types of data that come pre-built in the PHP version of Pattern Lab, Pattern Links and Simple List Items.

### Pattern Links

You can build patterns that link to one another to help simulate using a real website. This is especially useful when working with the Pages and Templates pattern types. Rather than having to remember the actual path to a pattern you can use the same shorthand syntax you'd use to include one pattern within another. **Important:** Pattern links _do not_ support the same fuzzy matching of names as the shorthand partials syntax does. The basic format is:

    {{ link.pattern-name }}

For example, if you wanted to add a link to the `article` template from your `blog` template you could write the following:

    <a href="{{ link.templates-article }}">Article Headline</a>

This would compile to:

    <a href="/patterns/templates-layouts-article/templates-layouts-article.html">Article Headline</a>

As you can see, it's a much easier way of linking patterns to one another.

### Simple Lists

Many more complicated patterns may include lists of objects. For example, comments or headlines. The PHP version of Pattern Lab comes with a simple way to fill out these lists with dynamic data so that you can quickly stub them out. The list data can be found in `source/data/listitems.json` and is accessed in Mustache with the `listItems` key. Lists are randomized each time the Pattern Lab website is generated. Let's look at a simple example of iterating over a list. In your template you might have:

    <ul>
    {{# listItems.four }}
        <li> {{ title }} </li>
    {{/ listItems.four }}
    </ul>

Let's break this down before showing the results. The `#` denotes that Mustache needs to loop over the given key that contains multiple values, in this case `listItems.four`, and write-out the corresponding value {{ title }}. The `/` denotes the end of the block that's being rendered. The PHP version of Pattern Lab supports the keys `one` through `ten`. If you need more than ten items for a given list you'll need to add your own data. **Important**: the keys `one` through `ten` are Pattern Lab-specific and not a general feature of Mustache.

The above would compile to:

    <ul>
        <li> Rebel Mission to Ord Mantell</li>
        <li> Help, help, I'm being repressed!</li>
        <li> Bacon ipsum dolor sit amet turducken strip steak beef ribs shank</li>
        <li> Nullizzle shizznit velizzle, hizzle, suscipit own yo', gravida vizzle, arcu.</li>
    </ul>

If you wanted six items in your list you'd write:

    <ul>
    {{# listItems.six }}
        <li> {{ title }} </li>
    {{/ listItems.six }}
    </ul>

The list text attributes were built using several lorem ipsum generators. The image attributes utilize [placeimg.com](http://placeimg.com). The available attributes are:

    title
    description
    link
    img.avatar
    img.square
    img.rectangle

The aspect ratio for `img.rectangle` is 4x3. Hopefully this gives pattern developers an easy way to build out dynamic lists for testing.