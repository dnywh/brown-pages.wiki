## General
These are formatted as absolute dates in plain language, using the following `Intl.DateTimeFormat` options:

```js
// Example from eleventy.js for the last-published date of the site:
    config.addGlobalData('generatedDate', () => {
        let now = new Date();
        return new Intl.DateTimeFormat(
            'en-GB', { dateStyle: 'full' }
        ).format(now);
    });
```

Note that the above example uses a hardcoded `'en-GB'`. We only use that when we have to, and use `navigator.language` wherever possible. That way we can match how users expect time, dates, or text to be written or formatted.

## Content
We format the last update timestamps for guides relatively and client-side if a user has JavaScript enabled (as per our progressive enhancement principles). Otherwise we show a readable, fixed-date, format (like the above) for last update timestamps.

Here's how we handle the relative timestamps when JavaScript is enabled:

On the layout file we pass the timestamp (full date) as a [custom data attribute](https://html.spec.whatwg.org/#custom-data-attribute):

```njk
<span class="relative-date" data-iso-date="{{ page.date | toISOString }}">on {{ page.date | readableDate }}</span>
```

On the JavaScript side we receive this data within a `Date` object, pass it through a formatter (to determine whether to show the date relatively or not), and then apply the changes to HTML:

```js
const isoDate = new Date(item.getAttribute("data-iso-date"))
const formattedDate = formatDate(isoDate)
item.textContent = formattedDate
```

### Modified

As mentioned, we show dates (relative or fixed) for guides as “when was this content last updated”. Not ”when was this content created”.

This wasn’t as easy as it sounds, and may play up in the future. For now, my solution is to set the following default frontmatter in guides.njk:

```json
  "date": "git Last Modified",
```

The previously used `"Last Modified"` value seemed to update to whenever a guide’s template was updated (i.e. when any of its generated HTML changed). That’s obviously going to happen much more frequently than the guide’s actual content. So I’m hoping the `git ` part will focus the date on when the actual inputted (Markdown) file has changed. Stay tuned.