# fib(35)

> mostly copied from [gopher-lua](https://github.com/yuin/gopher-lua/wiki/Benchmarks) benchmarks

Performance measurements in script languages on Go.

Machine: OS X 10.10.4 (14E46), 2,7 GHz Intel Core i5, 8 GB 1867 MHz DDR3

Go version: 1.4.2
* [otto](https://github.com/robertkrimen/otto)
* [anko](https://github.com/mattn/anko)
* [agora](https://github.com/PuerkitoBio/agora/)
* [GopherLua](https://github.com/yuin/gopher-lua/)
* go-duktape

| prog        | time  |
| ------------|-------|
|[otto](https://github.com/robertkrimen/otto)|200.13s|
|[anko](https://github.com/mattn/anko)|231.19s|
|[agora](https://github.com/PuerkitoBio/agora/)|149.33s|
|[GopherLua](https://github.com/yuin/gopher-lua/)|8.39s|
|**go-duktape**|**9.80s**|

fib.js

```javascript
function fib(n) {
  if (n < 2) return n;
  return fib(n - 2) + fib(n - 1);
}

console.log(fib(35));
```

```bash
$ time ./bin/otto fib.js 
9227465
./bin/otto fib.js  200.13s user 4.01s system 101% cpu 3:21.48 total
```

fib.ank

```javascript
func fib(n) {
  if n < 2 {
    return n
  }
  return fib(n - 2) + fib(n - 1)
}

println(fib(35));
```

```bash
$ time ./bin/anko fib.ank 
9227465
./bin/anko fib.ank  231.19s user 8.61s system 102% cpu 3:53.68 total
```

fib.agr

``` 
fmt := import("fmt")

func fib(n) {
  if n < 2 {
    return n
  }
  return fib(n-2) + fib(n-1)
}

fmt.Println(fib(35))
```

```bash
$ time ./bin/agora run fib.agr
9227465

= nil (runtime.null)
./bin/agora run fib.agr  149.33s user 10.51s system 105% cpu 2:31.72 total
```

fib.lua

```lua
local function fib(n)
    if n < 2 then return n end
    return fib(n - 2) + fib(n - 1)
end

print(fib(35))
```

```bash
$ time ./bin/glua fib.lua
9227465
./bin/glua fib.lua  8.39s user 0.13s system 99% cpu 8.541 total
```

```bash
$ time ./bin/go-duk fib.js 
9227465
./bin/go-duk fib.js  9.80s user 0.06s system 99% cpu 9.952 total
```