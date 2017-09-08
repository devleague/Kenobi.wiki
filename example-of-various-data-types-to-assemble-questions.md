```javascript
{
  type: 'text',
  syntax: 'plain'
  content: 'This is a question'
}

{
  type: 'text',
  syntax: 'markdown'
  content: 'This is a __question__'
}
// code
{
  type: 'code',
  syntax: 'javascript',
  content: `function foo(bar) {
  return bar + ' baz';
}`
}

// image
{
  type: 'image',
  title: 'something cool',
  url: 'https://someS3bucket.com'
  //maybe dimensions
}
```