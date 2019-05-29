## uf.ConvertSecsToMins(seconds, dontshowfulltime)
Converts an `integer`, `seconds`, into a `string` converting it into minutes. If `dontshowfulltime` is true, the function will return the number sent for 'seconds' instead of doing any string manipulation.

# Example

The following would print "1:00" into the output:

`
print(uf.ConvertSecsToMins(60))
`
>1:00

This would print"1:25":

`
print(uf.ConvertSecsToMins(85))
`
>1:25

And this would print "60" into the output:

`
print(uf.ConvertSecsToMins(60, true))
`
>60