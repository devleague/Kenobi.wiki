This is an example of what the data may look like that generates the current `Functions` Quiz
https://goo.gl/forms/nm729APEWEUgW9ry1

```javascript
let questionStr = {
  score: 0, // default 0
  required: true, // default true
  question: [
    {
      type: 'text',
      syntax: 'plain',
      content: 'Select all functions that contain correct syntax.'
    },
    {
      type: 'code',
      syntax: 'javascript',
      content: `function add(2, 3) {
  return 5;
}

function subtract( a, b ){
  return a - b;
}

function multiply( 1stArg, 2ndArg ){
  return 1stArg * 2ndArg;
}

function divide(a, b){
 return a / b;
}`
    }
  ],
  answer: {
    type: 'multipleChoice',
    singleChoice: false,
    options: [
      { text: 'add', correct: false }, // we might need to allow weight or let it be calulated
      { text: 'subtract', correct: true },
      { text: 'multiply', correct: false, feedback: 'arguments can not start with a number' },
      { text: 'divide', correct: true }
    ]
  }
}
```
```javascript
console.log(JSON.stringify(questionStr));
```
```json
{
  "score": 0,
  "required": true,
  "question": [{
    "type": "text",
    "syntax": "plain",
    "content": "Select all functions that contain correct syntax."
  }, {
    "type": "code",
    "syntax": "javascript",
    "content": "function add(2, 3) {\n  return 5;\n}\n\nfunction subtract( a, b ){\n  return a - b;\n}\n\nfunction multiply( 1stArg, 2ndArg ){\n  return 1stArg * 2ndArg;\n}\n\nfunction divide(a, b){\n return a / b;\n}"
  }],
  "answer": {
    "type": "multipleChoice",
    "singleChoice": false,
    "options": [{
      "text": "add",
      "correct": false
    }, {
      "text": "subtract",
      "correct": true
    }, {
      "text": "multiply",
      "correct": false,
      "feedback": "arguments can not start with a number"
    }, {
      "text": "divide",
      "correct": true
    }]
  }
}
```