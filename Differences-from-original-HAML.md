`hamplify` has a few minor differences from the original HAML implementation.

For clarity, 'HAML' will refer to the original Ruby implementation, and `hamplify` will refer to this repository.

## Comments
In HAML, an [HTML comment](http://haml.info/docs/yardoc/file.REFERENCE.html#html-comments-) is made using `/`, and a [template-only/silent comment](http://haml.info/docs/yardoc/file.REFERENCE.html#haml-comments--) is made using `-#`. In `hamplify`, the two are reversed, such that `/` is a silent comment, and `-#` is an HTML comment.

This was changed because HTML comments tend to be used less often than HAML comments, so it's easier to type `/` than `-#`.

## Doctypes
In HAML, the default [doctype](http://haml.info/docs/yardoc/file.REFERENCE.html#doctype-) when writing `!!!` is XHTML 1.0 transitional. This was changed in `hamplify` to be HTML5 instead, the equivalent to writing `!!! 5` in HAML.

`hamplify` supports the following doctypes (case insensitive):
- HTML5: `!!!` or `!!! 5`
- XHTML 1.0: `!!! 1.0`
- XHTML 1.0 Strict: `!!! strict`
- XHTML 1.0 Frameset: `!!! frameset`
- XHTML 1.1: `!!! 1.1`
- XHTML 1.1 Basic: `!!! basic`
- XHTML 1.2 Mobile: `!!! mobile`
- XHTMl RDFa 1.0: `!!! rdfa`

## Whitespace
HAML provides a [whitespace removal](http://haml.info/docs/yardoc/file.REFERENCE.html#whitespace-removal--and-) syntax which strips excess whitespace around and inside a tag. This functionality does not exist within `hamplify` because whitespace is automatically stripped.

Keep in mind that if you're using a template engine like Jinja or Django, whitespace will still be preserved if you're inserting content using `{{}}` tags. The excess whitespace is only removed when the HAML template is converted to an HTML template.