# uf.SortTableGreatestToLeast(table)

Sorts `table` from greatest to least by `index`.

## Example:
Let's assume we had the following `dictionary`:

`local t = {`
`[2] = "Me",`
`[1] = "You",`
`[3] = "Them"`
`}`

Using `SortTableGreatestToLeast()`, we could put this table into order like so:

`t = uf.SortTableGreatestToLeast(t)`

And then upon printing the contents of the table:

`for i,v in pairs(t) do`

`print(i)`

`end`

**>3**

**2**

**1**
