## Questions
```javascript
// text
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
## Answers
```javascript
// mulitiple choice
answer: {
  type: 'multipleChoice'
  singleChoice: true, // will determine if radio or checkbox is rendered
  options: [
    {
      { text: 'subtract', correct: true, userResponse: true },
      { text: 'multiply', correct: false, userResponse: false, feedback: 'arguments can not start with a number' }
    }
  ]
}

answer: {
  type: 'shortAnswer',
  userResponse: '', // captured answer,
  feedback: 'you might have answered like this.'
  keywords: ['inheritance', 'encapsulation'] // this might be something we want to include.
  minCharacters: 10
}
```
Then `answer:` property with `userResponse` would be stored in table that relates `Users` to Question `Answers`