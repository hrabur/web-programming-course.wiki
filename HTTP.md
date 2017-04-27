# HTTP и REST – базови концепции

## Що е то URL (aka URI)

URL е съкратено от Universal Resource Locator. Дефиниран е в стандарт [RFC 3986](https://tools.ietf.org/html/rfc3986).

Накратко един URL се декомпозира на следните части:
protocol://host[:port][/path][?query][#fragment]
например:
- https://github.com/hrabur/web-programming-course/wiki#%D0%9A%D0%BE%D0%BD%D1%81%D0%BF%D0%B5%D0%BA%D1%82

- client/server, aka request/response protocol
- stateless, i.e. request/response
- text based

Основни характеристики на HTTP протокола