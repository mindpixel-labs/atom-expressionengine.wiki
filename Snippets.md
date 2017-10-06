All snippets will correspond to the shortest prefix possible for easier memorization. Typically, a snippet will be the first keyword without the bracket.

Due to Atom's advanced fuzzy search, you won't even have to finish typing the full snippet prefix, just a few characters that match will typically be enough to display the snippet/suggested results menu and then you can just select and hit enter to autocomplete.

![](https://media.giphy.com/media/3ov9jNzlhauq0P4etO/giphy.gif)

Cursors will be positioned appropriately for added convenience.

## Snippets inside attributes/quotes
When trying to run a snippet inside of an html attribute or quotes, the auto-complete package in Atom runs a bit differently. You will have to hit tab to complete the snippet instead of hitting enter from the suggested results menu.

## Variables

### var-pair
    {variable}
    {/variable}

## Global Variables

### path
    {path='...'}

### encode
    {encode='...'}

### site_url
    {site_url}

### redirect
    {redirect="..."}

### route
    {route=""}

### paginate
    {paginate}
      {pagination_links}
    {/paginate}

### paginate-pair
    {paginate}
      {pagination_links}
        <ul>
          {first_page}
            <li><a href="{pagination_url}" class="page-first">First Page</a></li>
          {/first_page}

          {previous_page}
            <li><a href="{pagination_url}" class="page-previous">Previous Page</a></li>
          {/previous_page}

          {page}
            <li><a href="{pagination_url}" class="page-{pagination_page_number} {if current_page}active{/if}">{pagination_page_number}</a></li>
          {/page}

          {next_page}
            <li><a href="{pagination_url}" class="page-next">Next Page</a></li>
          {/next_page}

          {last_page}
            <li><a href="{pagination_url}" class="page-last">Last Page</a></li>
          {/last_page}
        </ul>
      {/pagination_links}
    {/paginate}

### embed
    {embed="..."}

**Note:** The path variable uses single quotes inside the brackets to avoid affecting the a parse order, as this will typically be placed inside an anchor tag href attribute surrounded by double quotes.

## Conditionals

### if
    {if condition}
      ...
    {/if}

### elseif
    {if:elseif}

### else
    {if:else}

## Channel Entries Tag

### exp
      {exp:channel:entries channel="..."}
        ...
      {/exp:channel:entries}

## Layout Tag

### layout
    {layout="..."}

### layout-set
    {layout:set name="..." value="..."}

### layout-set-pair
    {layout:set name="..."}...{/layout:set}

### layout-var
    {layout:}
