Here's how we handle time on Brown Pages.

## General timestamps
These are formatted as absolute dates in plain language, using the following `Intl.DateTimeFormat` options:

```js
// Example from eleventy.js for the last-published date:
    config.addGlobalData('generatedDate', () => {
        let now = new Date();
        return new Intl.DateTimeFormat(
            'en-GB', { dateStyle: 'full' }
        ).format(now);
    });
```


## Content timestamps
We format content update timestamps relatively client-side if a user has JavaScript enabled (as per our progressive enhancement principles). Otherwise we show a readable, fixed-date, format like the above.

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

We use `navigator.language` where possible (instead of `'en-GB'` or `'en-US'`).