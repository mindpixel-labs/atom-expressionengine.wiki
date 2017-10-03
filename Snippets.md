All snippets will correspond to the shortest prefix possible for easier memorization. Typically, a snippet will be the first keyword without the bracket.

Cursors will be positioned appropriately for added convenience.

## Variables

### var-pair
    {variable}
    {/variable}

## path
    {path='...'}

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

## Embed Tag

### embed
    {embed="..."}
