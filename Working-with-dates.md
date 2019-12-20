Hugo has several built in functions (or Go-derived functions) for dealing with and formatting dates. On serenabell's book page single template, there are implementations of the time function (which takes various standard formats and makes them subject to mathematical comparisons) and the dateFormat function (which lets you format dates however you want). 

The dateFormat function needs a reference date, which is basically some version of January 2, 2006. For more on this, look here: 

https://golang.org/pkg/time/#pkg-constants